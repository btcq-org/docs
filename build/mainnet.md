---
title: "Mainnet (qbtc-1)"
description: "QBTC mainnet reference: chain ID, status, public endpoints, genesis and UTXO snapshot, live parameters, and the proving files with their SHA-256 checksums."
---

<Info>
**Mainnet is live. Claims are not open yet.** `qbtc-1` has been producing blocks since December 24, 2026. Claims are switched off on the network until a governance vote switches them on. No date is set for that vote.
</Info>

## Network

| | |
|---|---|
| Chain ID | `qbtc-1` |
| Genesis time | `2026-12-24T09:16:53Z` |
| Block 1 hash | `33924CD8EC75473A87C0D3FB4F223BD2BFBA420F5950326608F531013F46C023` |
| Base denom | `qbtc` (1 QBTC = 100,000,000 base units) |
| Genesis supply | 200 QBTC, 50 to each of the four genesis validators |
| First Bitcoin block processed | 980,434 |
| Source commit | [`822943a`](https://github.com/qbtc-net/qbtc/commit/822943aae48debbdf12ec95dd26ab03f6daaf00c) |
| Cosmos SDK / CometBFT | v0.55.0 / v0.40.0 |

<Note>
The public nodes report the build as commit `88f8c76`. Its source tree is identical to `822943a` in the public repository; only the commit hash differs.
</Note>

## Public endpoints

| Service | URL |
|---|---|
| Cosmos REST | `https://rest.qbtc.net` |
| CometBFT RPC | `https://rpc.qbtc.net` |
| Proof service | `https://proof-service.qbtc.net` |
| Explorer | [explorer.qbtc.net](https://explorer.qbtc.net) |
| Claim app, for use once claims open | `https://claim.qbtc.net` |

Public P2P peers are not published yet, so a node outside the current set cannot sync today. See [Running a Node](/build/running-a-node). Examples for the REST and RPC endpoints are in the [API Reference](/build/api-reference#qbtc-chain-access).

## Genesis files

| File | Source |
|---|---|
| `genesis.json` | The `/genesis` method of `https://rpc.qbtc.net` |
| `genesis.bin` | [`genesis-980433.bin`](https://sgp1.vultrobjects.com/genesis/genesis-980433.bin), 32,517,695,784 bytes |

`genesis.bin` is the bootstrap seed of the Bitcoin UTXO set at Bitcoin block 980,433. It is not an eligibility snapshot: the chain follows every later Bitcoin block.

You do not need a separate checksum for `genesis.bin`. The genesis file holds the SHA-256 of each of its 162 chunks, and `qbtcd` refuses a file that does not match. [Running a Node](/build/running-a-node#download-the-genesis-files) has the commands.

## Proving files

A claim proof is built with a constraint system (`circuit.cs`) and a proving key (`proving.key`). You need both to run [`zkprover`](/build/claim-mechanism#prove-it-yourself) or your own `proof-service` for `qbtc-1`.

```bash
mkdir -p zk-setup && cd zk-setup
curl -fO https://proof-service.qbtc.net/zk/circuit.cs
curl -fO https://proof-service.qbtc.net/zk/proving.key
sha256sum -c <<'SUMS'
a59581b485494ed1b1c4d02b52ab31c55912b79455b4c6874148fb03b2031ef1  circuit.cs
1920f40e3d1c8073a07cdbaf96f5dc8208f69c93aaacf6c82c908904ec00d912  proving.key
SUMS
```

`circuit.cs` is about 35 MB and `proving.key` about 134 MB. Both lines must end in `OK`.

The matching verifying key is part of the genesis and cannot be replaced. To check the key that the chain uses:

```bash
curl -s https://rpc.qbtc.net/genesis \
  | jq -r '.result.genesis.app_state.qbtc.zk_verifying_key' | base64 -d | sha256sum
# → 1f9408039e138003fae07e3d670c5c82296893866e67a134b5a2218dc9701484
```

## Parameters

Values read from the network on January 1, 2027. Governance can change them. Read the current values from the [API](/build/api-reference#chain-parameters).

### `x/qbtc`

| Parameter | Value | Meaning |
|---|---|---|
| `ClaimWithProofDisabled` | `1` | Claims with a proof are off. |
| `MemoClaimDisabled` | `1` | Claims by Bitcoin memo are off. |
| `MinUtxoConfirmationBlocks` | `4320` | Bitcoin confirmations before a new output can claim, about 30 days. |
| `MaxClaimsPerBlock` | `200` | Claim messages allowed in one block. |
| `EmissionCurve` | `0` | Reserve emission is off. Set by governance proposal 1. |
| `BlocksPerYear` | `4950000` | Used by the emission formula. |
| `ReferrerRewardBps` | `500` | Referrer reward: 5% of the claim, paid from the referral pool while it has a balance. |
| `RefereeRewardBps` | `0` | Extra reward for the claimer when a referrer is named. |

### Staking and slashing

| Parameter | Value |
|---|---|
| Max validators | 100 |
| Unbonding period | 21 days |
| Downtime | 1% slash and a 10-minute jail for signing fewer than 50% of the last 10,000 blocks |
| Double-sign | 5% slash and permanent tombstone |

### Governance

| Parameter | Value |
|---|---|
| Voting period | 48 hours (24 hours for an expedited proposal) |
| Minimum deposit | 0.1 QBTC (0.5 QBTC for an expedited proposal) |
| Quorum | 33.4% |
| Pass threshold | 50% (66.7% for an expedited proposal) |
| Veto threshold | 33.4% |

## Test network

A separate public test network runs with chain ID `qbtc`, at `https://rest.qbtc.net/testnet` and `https://rpc.qbtc.net/testnet`. It can be reset at any time, and its parameters differ from mainnet. Test network QBTC is not mainnet QBTC.

## See also

* [Running a Node](/build/running-a-node)
* [API Reference](/build/api-reference)
* [Claim Mechanism](/build/claim-mechanism)
* [Roadmap](/learn/roadmap)
