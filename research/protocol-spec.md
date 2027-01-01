---
title: "Protocol Specification"
description: "Canonical specification of the QBTC chain: state, ingestion, claim verification, taint propagation, emission, and governance."
---

Specification of the QBTC chain code for implementers and researchers. If this page and the code differ, the code is correct.

Citations refer to the QBTC source code at `github.com/qbtc-net/qbtc`.

## 1. Consensus

QBTC consensus is **CometBFT** with ML-DSA (CRYSTALS-Dilithium, FIPS 204) in place of Ed25519 throughout the consensus signing path.

* Source: upstream `github.com/cometbft/cometbft` v0.40.0, package `crypto/mldsa65`.
* ML-DSA-65 is used for validator consensus keys, vote signing, and block-commit signatures. `consensus_params.validator.pub_key_types` is `["ml_dsa_65"]`, and the chain refuses a transaction that changes it.
* ML-DSA-65 parameter set (NIST security category 3).
* Signature size: 3309 bytes (~3.3 KB). Public key size: 1952 bytes (~1.9 KB). Per FIPS 204.

The consensus path has no ECDSA or Ed25519 dependency. Validators sign with ML-DSA from genesis.

### 1.1 Validator set

* Standard Cosmos `x/staking` for bonding and validator selection.
* Validator consensus key: ML-DSA-65.
* Account keys, including the validator operator key: ML-DSA-65 only. The chain rejects every other signer type, including secp256k1, ed25519 and multisig. QBTC sent to an address without an ML-DSA-65 key can never be spent.
* Maximum validator set size and unbonding period: 100 validators and 21 days on mainnet. Governance can change both.

## 2. The custom module: `x/qbtc`

Single custom module covering everything QBTC-specific:

| Subfolder | Responsibility |
|---|---|
| `keeper/` | State and message handlers for claims, UTXO mirror, network rewards |
| `types/` | Protobuf message types, validation |
| `module/` | Cosmos module wiring, genesis state loader |
| `zk/` | PLONK circuits, on-chain verifier |
| `btcreader/` | Bitcoin reader: fetches blocks from the validator's own Bitcoin node for vote extensions |

### 2.1 The Bitcoin UTXO mirror

The chain state contains a mirror of the Bitcoin UTXO set:

* **Initial state**: mainnet loaded a bootstrap seed of the Bitcoin UTXO set at Bitcoin block 980,433 (`genesis-980433.bin`), built by the `utxo-indexer` binary. The seed is not a snapshot for eligibility. Eligibility is live with no snapshot date: whoever controls an eligible unspent output at claim time can claim it.
* **Continuous updates**: each new Bitcoin block is ingested after validator attestation in vote extensions, and the mirror is updated (new outputs added, spent outputs reconciled).
* **Per-UTXO claim entry**: each UTXO has an `EntitledAmount` field representing its outstanding QBTC claim. Set at ingestion, decremented to 0 upon successful claim.

### 2.2 Block ingestion (vote extensions)

Each validator's `qbtcd` runs a Bitcoin reader (`x/qbtc/btcreader`). It fetches each block from the validator's own Bitcoin Core node after `confirmation_depth` confirmations (default 6), checks the block hash and merkle root, and caches the block.

* **Attest.** In `ExtendVote`, each validator lists its cached blocks (up to 16 heights) in a CometBFT vote extension, signed with its ML-DSA-65 consensus key.
* **Include.** In `PrepareProposal`, the proposer tallies the previous height's extended commit. It includes a block when validators with more than **2/3 of voting power** voted for the same block, up to 8 blocks per QBTC block. It injects them as one `MsgBtcBlock`.
* **Check.** `ProcessProposal` and `FinalizeBlock` check the vote evidence again. They recompute every txid and the merkle root, check that the header links to the stored tip, and check the proof of work at Bitcoin's difficulty retarget rule.
* **Anchor.** The chain starts from a Bitcoin block set at genesis (`btc_initial_height`, `btc_anchor_header`). It does not start from Bitcoin's genesis block. On mainnet the first processed block is 980,434.
* **Finality.** A processed block is final. The chain does not handle Bitcoin reorgs deeper than `confirmation_depth`.

Source: `docs/BTC_BLOCK_INGESTION.md` in the chain repository.

The block is then injected as a special transaction in the next QBTC block via `PrepareProposal`/`ProcessProposal`.

### 2.3 Claim mechanism

A holder claims QBTC by submitting a `MsgClaimWithProof` transaction. Per `proto/qbtc/qbtc/v1/msg_claim_with_proof.proto`:

* The message contains a ZK PLONK proof attesting ownership of a Bitcoin address, that address, a list of up to **50 UTXOs** at it, a destination QBTC address, and an optional referrer.
* The on-chain verifier rebuilds the digest of the BIP-137 claim message `qbtc-claim-v1|<chain-id>|<bitcoin address>|<destination>[|<referrer>]` and checks the proof against the public inputs.
* For each referenced UTXO, the handler checks:
  1. The UTXO exists in QBTC's state.
  2. Its `EntitledAmount > 0` (not previously claimed).
  3. Its address matches the one proven.
  4. It has at least `MinUtxoConfirmationBlocks` Bitcoin confirmations (4,320 on mainnet, about 30 days; the code default is 144).
* A UTXO that fails a check is skipped. The claim fails if none is left. The cumulative `EntitledAmount` of the others is minted to the destination QBTC address, and each of their entries is set to 0.
* Claims are accepted only while `ClaimWithProofDisabled` is `0`. It is `1` on mainnet until a governance vote changes it.

The zero-knowledge self-claim supports P2PKH (`1…`) and P2WPKH (`bc1q…`) addresses today.

The handler is `x/qbtc/keeper/handle_msg_claim_with_proof.go`. The proof is verified in the ante handler, `x/qbtc/keeper/claim_verification.go`.

Public inputs to the ZK circuit:

* The digest of the claim message.
* The SHA-256 of the compressed BTC public key. The chain checks that its RIPEMD-160 matches the BTC address.

Hidden inputs to the ZK circuit:

* BTC public key.
* ECDSA signature.

In the current clients, the wallet signs a digest with the Bitcoin key and sends the signature to a proving service. The service builds the zero-knowledge proof and broadcasts the claim. The Bitcoin public key never goes on chain.

### 2.4 Double-claim prevention and taint propagation

A claimed UTXO's `EntitledAmount` is set to 0. Subsequent attempts to claim the same UTXO are skipped by the handler.

When the chain ingests a new Bitcoin block, the claimed status propagates to descendant UTXOs. If a transaction spends from any claimed UTXO, the outputs of that transaction inherit the claimed status in proportion to the value contributed by claimed inputs. A child of a fully-claimed parent has `EntitledAmount = 0` and cannot be claimed.

Propagation makes governance reclamation (§2.5) permanent: once a UTXO is reclaimed, the Bitcoin holder cannot recover the QBTC entitlement by spending the UTXO through Bitcoin to a new address.

### 2.5 Minting paths, the Reserve Module, and validator emission

There is one mint at genesis and two minting paths after it.

**Genesis mint.** Genesis minted 200 QBTC, 50 to each of the four genesis validators, to secure the chain during the genesis period.

**Path 1: User claim.** A successful `MsgClaimWithProof` mints QBTC into the claimer's account, equal to the sum of the referenced UTXOs' BTC values.

**Path 2: Governance reclamation.** Through standard `x/gov` proposals, validators vote on which UTXOs to reclaim. The stated policy is outputs that have not moved for more than 17 years and whose public key is visible on chain. The 17-year rule is a governance commitment, not a check in the code, which lets a vote reclaim any unclaimed output: each proposal writes the cutoff as a Bitcoin block height, lists the outputs it reclaims, and needs a passing vote. Later votes can move the cutoff forward. The voting period is a governance parameter. When a proposal passes:

1. Each referenced UTXO is marked as claimed in the mirror (`EntitledAmount → 0`), identically to a user claim.
2. QBTC equal to the reclaimed BTC value is minted on the chain and split 90 / 5 / 5:
    * **90% → Reserve Module** (funds validator emission)
    * **5% → development fund**
    * **5% → marketing fund**

    The 5% shares are fixed in code. The two fund addresses are governance parameters (`DevFundAddress`, `MarketingFundAddress`). If a fund address is not set, its 5% goes to the Reserve.
3. Descendant UTXOs inherit the claimed status via the propagation described in §2.4.

The Reserve Module is the only direct source of per-block validator emission. The two funds are the only project share of QBTC.

#### Validator emission, from the Reserve Module

Per `x/qbtc/keeper/network_manager.go`:

* `ProcessNetworkReward()` is called per block.
* It computes:
  ```
  release = reserve_balance / (EmissionCurve × BlocksPerYear)
  ```
* The released amount is transferred from `ReserveModuleName` to the standard Cosmos fee collector, which then distributes to validators and delegators via `x/distribution`.

`EmissionCurve` and `BlocksPerYear` are on-chain parameters. A governance vote can change them. On mainnet `BlocksPerYear` is `4,950,000`, and governance proposal 1 set `EmissionCurve` to `0`, which stops emission until a later proposal sets a positive value.

The Reserve Module's balance evolves as a function of governance activity: it grows when reclamation proposals pass and decreases as validators are paid.

#### Cap invariant

At any time:

```
total_QBTC_minted = genesis mint (200) + sum(user claims) + sum(governance reclamations)
                  ≤ 21,000,000 QBTC
```

The cap holds because no Bitcoin UTXO can be claimed twice (the `claimed_flag` propagates per §2.4), each claim mints exactly the BTC amount of that UTXO, and Bitcoin's total supply is capped at 21M.

No inflationary minting exists anywhere in the chain code.

See [Tokenomics](/research/tokenomics) for the economic framing.

### 2.6 Governance

QBTC uses **standard Cosmos `x/gov`**. Proposals follow the standard voting period, deposit requirements, and threshold rules.

Dormant-UTXO reclamation proposals (§2.5 Path 2) are enacted through `x/gov` rather than as automatic chain rules. Each proposal lists the outputs it reclaims and its cutoff block height.

## 3. Tokenomics summary

* **Total supply cap**: 21 million QBTC.
* **Claim mirror**: tracks the live Bitcoin UTXO set. It starts from a bootstrap seed.
* **Reserve Module**: a module account that holds QBTC reclaimed by governance, drawn down per block to validators via the emission formula above.
* **Development fund** (5%) and **marketing fund** (5%) from each governance reclamation.
* One mint at genesis: 200 QBTC, 50 to each of the four genesis validators, to secure the chain during the genesis period. No sale, no investor allocation, no team allocation at genesis, no vesting.

See [Tokenomics](/research/tokenomics) for the full breakdown.

## 4. Modules in use (Cosmos SDK standard)

| Module | Purpose |
|---|---|
| `auth` | Accounts |
| `bank` | Native token transfers |
| `staking` | Validator bonding |
| `slashing` | Validator misbehavior penalties |
| `distribution` | Reward distribution |
| `gov` | On-chain governance |
| `upgrade` | Coordinated upgrades |
| `evidence` | Misbehavior evidence |
| `feegrant` | Fee delegation |
| `authz` | Authorization grants |
| `consensus` | Consensus parameters |
| `epochs` | Time-based triggers |

Standard SDK semantics apply for all of these. IBC, CosmWasm and `tokenfactory` are not enabled. They are planned for a later governance software upgrade.

## 5. Binaries

| Binary | Purpose |
|---|---|
| `qbtcd` | Chain daemon |
| `proof-service` | PLONK prover (HTTP service) |
| `zkprover` | PLONK prover (CLI) |
| `utxo-indexer` | Builds the bootstrap seed of the UTXO mirror |

## References

* `github.com/qbtc-net/qbtc` (chain implementation)
* `github.com/cometbft/cometbft` v0.40.0 (consensus engine)
* Standard Cosmos SDK documentation at `docs.cosmos.network`.
* NIST FIPS 204 (ML-DSA specification).
