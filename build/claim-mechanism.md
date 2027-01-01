---
title: "Claim Mechanism"
description: "How a BTC holder converts their QBTC entitlement into spendable QBTC: ZK proof of ownership, batch claims up to 50 UTXOs, taint propagation rules."
---

The claim mechanism is how a Bitcoin holder converts their QBTC entitlement into spendable QBTC. Everything described here is implemented in `x/qbtc` in the chain code.

<Info>
**Claims are not open yet on mainnet.** `qbtc-1` rejects claims while `ClaimWithProofDisabled` is `1`. A governance vote switches them on.
</Info>

## What's in QBTC's state

The chain loaded a bootstrap seed of the Bitcoin UTXO set at Bitcoin block 980,433 (`genesis-980433.bin`), and has followed Bitcoin block by block since. Eligibility is live with no snapshot date: whoever controls an eligible unspent output at claim time can claim it. For every tracked UTXO, QBTC stores a claim entry that includes:

* The Bitcoin Hash160 (the 20-byte address hash).
* The UTXO's BTC amount, scaled 1:1 to QBTC.
* An `EntitledAmount` field, initially set to the claim amount and decremented to 0 when claimed.

As new Bitcoin blocks are ingested through validator vote extensions (see [Architecture](/build/architecture)), the mirror updates:

* New UTXOs add new claim entries.
* Spent UTXOs are reconciled.
* Coinbase outputs add new claim entries; Bitcoin miners receive a corresponding QBTC claim.

## Supported today

* **Address types:** P2PKH (`1…`) and P2WPKH (`bc1q…`, 42 characters). A `1…` address must come from a compressed public key. Other address types cannot self-claim today.
* **Confirmations:** a new output needs 4,320 Bitcoin confirmations (about 30 days) before it can claim. This is the mainnet value of `MinUtxoConfirmationBlocks`, which governance can change.

## The proof

To claim, a holder submits a `MsgClaimWithProof` transaction containing:

* A **PLONK zero-knowledge proof** of ownership of a Bitcoin address.
* The list of UTXOs to claim, up to **50 UTXOs per transaction**.
* The Bitcoin address being claimed.
* A destination QBTC address.
* Optionally, the QBTC address of a referrer.

The Bitcoin key signs this text as a BIP-137 "Bitcoin Signed Message":

```
qbtc-claim-v1|qbtc-1|<bitcoin address>|<destination>[|<referrer>]
```

The proof's public inputs:

* The digest of that message. The chain rebuilds it from the claim, so a proof is valid only for this chain, Bitcoin address, destination and referrer.
* The SHA-256 of the compressed Bitcoin public key. The chain checks that its RIPEMD-160 matches the Bitcoin address.

The proof's hidden inputs (not published on chain):

* The Bitcoin public key.
* An ECDSA signature.

The chain verifies control of the address. The Bitcoin public key does not go on chain.

## Validator handling

When a validator receives a `MsgClaimWithProof`, the handler (`x/qbtc/keeper/handle_msg_claim_with_proof.go`) executes:

1. **Proof verification.** The on-chain PLONK verifier checks the proof against the public inputs. An invalid proof never enters the mempool.
2. **For each listed UTXO:**
   * Check that the UTXO exists in QBTC's state.
   * Check that its `EntitledAmount > 0` (not previously claimed).
   * Check that it is at the proven address.
   * Check that it has enough confirmations.

   A UTXO that fails a check is skipped, and the response reports how many were skipped. The claim fails if no UTXO is left.
3. **Atomic disbursement.** The remaining UTXOs are claimed together or not at all. QBTC equal to the cumulative `EntitledAmount` is minted to the destination, and each claimed UTXO's `EntitledAmount` is set to 0.

## Double-claim prevention and taint propagation

A claimed UTXO has `EntitledAmount == 0`. Any subsequent attempt to claim it fails at step 2 of validator handling.

The claimed status also propagates through Bitcoin spends. When the chain ingests a new Bitcoin block, any transaction whose inputs include claimed UTXOs carries the claimed status to its outputs in proportion to the value contributed by claimed inputs. A child of a fully-claimed parent has `EntitledAmount = 0` and cannot be claimed. A child of a partially-claimed set of parents inherits a proportionally-reduced `EntitledAmount`.

Propagation makes governance reclamation (see [Tokenomics](/research/tokenomics)) permanent: once governance reclaims a UTXO, the Bitcoin holder cannot recover the QBTC entitlement by spending the UTXO to a new address.

## What claims do not do

* Claims do not move BTC. Your Bitcoin remains on the Bitcoin chain after claiming.
* Claims have no expiry date. Governance can vote to reclaim unclaimed outputs; the stated policy covers only long-dormant outputs whose public key is visible on Bitcoin (see [Tokenomics](/research/tokenomics)).
* Claims do not cost gas. A claim is a free transaction.
* Claims do not require any prior registration.

## Proof generation

The wallet signs a digest with the Bitcoin key and sends the signature to a proving service. The service builds the zero-knowledge proof and broadcasts the claim. The Bitcoin public key never goes on chain. The private key stays in the wallet.

The public proving service is `https://proof-service.qbtc.net`. The [claim app](/learn/for-btc-holders#the-claim-app), `https://claim.qbtc.net`, uses it, and the service submits the claim for you, so you need no QBTC to claim.

### Prove it yourself

You can build the proof on your own machine, so that no service sees your signature or public key.

1. Build `zkprover` from the [chain repository](/build/running-a-node#build-qbtcd) with `make build-prover`.
2. Download the two [proving files for `qbtc-1`](/build/mainnet#proving-files) and check their SHA-256.
3. Print the claim message and sign it with the wallet that holds the address:

   ```bash
   ./build/zkprover message --chain-id qbtc-1 --bitcoin-address bc1q... --claimer qbtc1...
   ```

4. Build the proof. `--setup-dir` is the folder that holds the two files:

   ```bash
   ./build/zkprover prove --chain-id qbtc-1 --bitcoin-address bc1q... --claimer qbtc1... \
     --utxo <txid>:<vout> --signature '<base64 from the wallet>' \
     --setup-dir ./zk-setup -o claim.json
   ```

5. Once claims are open, submit it with `qbtcd tx qbtc claim-with-proof claim.json --from <key>`.

## References

* `x/qbtc/keeper/handle_msg_claim_with_proof.go`: handler logic.
* `x/qbtc/zk/`: PLONK circuit definition.
* `proto/qbtc/qbtc/v1/msg_claim_with_proof.proto`: message format.
* [Protocol Specification §2.3, §2.4](/research/protocol-spec).
