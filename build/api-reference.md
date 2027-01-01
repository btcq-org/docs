---
title: "API Reference"
description: "QBTC developer APIs: the mainnet (qbtc-1) REST and CometBFT RPC endpoints, x/qbtc queries, the proof service, and the Bitcoin risk indexer API."
---

QBTC exposes these HTTP surfaces:

* **The QBTC chain**: standard Cosmos SDK REST at `https://rest.qbtc.net` and CometBFT RPC at `https://rpc.qbtc.net`, both for mainnet (`qbtc-1`).
* **The proof service**: `https://proof-service.qbtc.net`, which builds claim proofs. The claim app, `https://claim.qbtc.net`, uses it.
* **The Bitcoin risk indexer**: statistics about the real Bitcoin UTXO set.

<Info>
Mainnet is live, and claims are not open yet: a governance vote switches them on. The chain ID, genesis files, proving files and parameter values are on the [Mainnet](/build/mainnet) page.
</Info>

## QBTC chain access

The public endpoints serve mainnet and need no API key:

| Endpoint | Serves |
|---|---|
| `https://rest.qbtc.net` | Cosmos SDK REST: every `/cosmos/...` module query and the `/qbtc/v1/...` queries below |
| `https://rpc.qbtc.net` | CometBFT RPC: `/status`, `/block`, `/genesis`, `/consensus_params` and other standard methods |

For production integrations, **run your own node** once public peers are available, and query its local REST (`:1317`) and gRPC (`:9090`). See [Running a Node](/build/running-a-node). gRPC has no public endpoint.

### Example: chain tip and supply

```bash
# Latest block (height, time, chain_id)
curl -s "https://rest.qbtc.net/cosmos/base/tendermint/v1beta1/blocks/latest" \
  | jq '.block.header | {height, time, chain_id}'
# → {"height":"…","time":"…","chain_id":"qbtc-1"}

# The same from CometBFT RPC
curl -s "https://rpc.qbtc.net/status" | jq '.result.sync_info.latest_block_height'

# Total supply (base units; 1 QBTC = 100,000,000)
curl -s "https://rest.qbtc.net/cosmos/bank/v1beta1/supply" | jq -c '.supply'
# → [{"denom":"qbtc","amount":"20000000000"}]
```

### x/qbtc queries

| Path | Returns |
|---|---|
| `/qbtc/v1/params` | All `x/qbtc` parameters |
| `/qbtc/v1/params/{key}` | One parameter |
| `/qbtc/v1/last_processed_block` | Height of the last Bitcoin block the chain processed |
| `/qbtc/v1/utxo/{txid}/{vout}` | The claim entry of a Bitcoin output: `amount`, `entitled_amount`, script and block height |
| `/qbtc/v1/referral/{address}` | Referral statistics of an address |
| `/qbtc/v1/referral_pool` | Referral pool balance and reward rates |

An output with `entitled_amount` above `0` has not been claimed or reclaimed. To look one up:

```bash
curl -s "https://rest.qbtc.net/qbtc/v1/utxo/0e3e2357e806b6cdb1f70b54c3a3a17b6714ee1f0e68bebb44a74b1efd512098/0" \
  | jq '.utxo | {amount, entitled_amount, type: .script_pub_key.type}'
```

### Chain parameters

```bash
curl -s "https://rest.qbtc.net/qbtc/v1/params" | jq '.params'
```

The code defaults live in [`constants/constants.go`](https://github.com/qbtc-net/qbtc/blob/main/constants/constants.go). Genesis and governance override some of them on mainnet: see [Mainnet parameters](/build/mainnet#parameters) for the values and what they mean.

### Test network

The public test network (chain ID `qbtc`) uses the same paths under `https://rest.qbtc.net/testnet` and `https://rpc.qbtc.net/testnet`. It can be reset at any time.

## Proof service

`https://proof-service.qbtc.net` builds claim proofs for `qbtc-1` from a BIP-137 signature.

| Path | Use |
|---|---|
| `POST /prove` | Build a claim proof, and submit the claim if asked to. The [proof-service README](https://github.com/qbtc-net/qbtc/blob/main/proof-service/README.md) has the request format. |
| `GET /health` | Service status |
| `GET /zk/circuit.cs`, `GET /zk/proving.key` | The files to prove on your own machine. See [Proving files](/build/mainnet#proving-files) for their checksums. |

The service receives your signature and can recover your Bitcoin public key from it. To keep both on your machine, [prove it yourself](/build/claim-mechanism#prove-it-yourself).

## Bitcoin risk indexer

A FastAPI service that indexes Bitcoin's UTXO set and classifies it by script type and address reuse. The dashboard at [indexer.qbtc.net](https://indexer.qbtc.net) is a viewer over this API. The source code is in [btc-risk-dashboard](https://github.com/qbtc-net/btc-risk-dashboard).

<Warning>
**The API has no public qbtc.net address right now.** The earlier address, `api.qbtc.net`, is retired, and `indexer.qbtc.net` serves only the dashboard. The examples below use `$INDEXER`, the address of an instance you run yourself.
</Warning>

| Endpoint | Params | Returns |
|---|---|---|
| `/stats/supply` | — | `total_supply_sat` and `script_type_balances` (per-type total value). **Reliable.** |
| `/address/stats` | — | Per-script-type aggregate: `count`, `reused_count`, `total_sat`, `reused_sat`. **Reliable count source.** |
| `/stats/overview` | — | `utxo_count`, `scanned_blocks`, `latest_block`, `script_type_counts`. ⚠️ Counts are partial mid-scan — see caveat below. |
| `/address/status` | `script_type, reused, address, limit, offset` | Address list filtered by type / reuse. |
| `/address` | `q` | UTXO stats for a single address. |
| `/search` | `q` | Search by address / txid. |
| `/latest/utxos` | `limit, spent` | UTXO objects (fields below). |
| `/latest/blocks` | `limit` | Recent blocks. |
| `/latest/addresses` | `limit` | Recent addresses. |

### Example: the vulnerable-set breakdown

```bash
curl -s "$INDEXER/address/stats" \
  | jq '.results[] | select(.script_pub_type=="P2PK")'
```

```json
{
  "script_pub_type": "P2PK",
  "count": 217095,
  "reused_count": 179779,
  "total_sat": 170470366295595,
  "reused_sat": -1130072757777
}
```

`P2PK` outputs put the public key permanently on-chain, so the whole cohort (~217k scripts, ~1.70M BTC) is quantum-exposed. Reused `P2PKH` / `P2WPKH` addresses (where the public key has been revealed by a prior spend) add several million BTC more. See [The Quantum Threat](/learn/quantum-threat) and [Quantum Risk Assessment](/research/quantum-risk-assessment) for how these map to QBTC's claim and governance-reclamation paths.

### Example: a UTXO record

```bash
curl -s "$INDEXER/latest/utxos?limit=1" | jq '.results[0]'
```

```json
{
  "txid": "0e4f5c88...94b0b07b",
  "vout": 0,
  "address": "bc1q4vzcl3ren300gk7hw2wl8gk63a9k5gh9mt48g2",
  "value_sat": 149648,
  "script_pub_type": "P2WPKH",
  "created_block": 954582,
  "created_block_timestamp": 1781978285000000000,
  "spent": false
}
```

### Data-quality notes

* **Use `/address/stats` and `/stats/supply` for numbers.** The `/stats/overview` `script_type_counts` are inconsistent mid-scan (it can report `P2PK: 24`), and `utxo_count` overcounts. Treat overview counts as order-of-magnitude only.
* **`reused_sat` for P2PK is negative** — a known aggregation bug. The `count`, `reused_count`, and `total_sat` fields are sound.
* **`count` is an address/script count, not a UTXO count.** A reused script maps to multiple UTXOs, so the P2PK *UTXO* count is ≥ the reported `count`.
* **There is no dormant / age-filter endpoint.** The ">17-year exposed-key" selection that feeds a governance reclamation proposal is an off-chain query over `script_pub_type` + `created_block` age, not an API call.

## See also

* [Mainnet (qbtc-1)](/build/mainnet), endpoints, files and parameters.
* [Architecture](/build/architecture), how the chain and indexer fit together.
* [Claim Mechanism](/build/claim-mechanism), the claim message and proof flow.
* [Running a Node](/build/running-a-node), to expose your own REST/gRPC.
* [Chain repository](https://github.com/qbtc-net/qbtc), the source of truth.
