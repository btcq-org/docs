---
title: "Roadmap"
description: "QBTC mainnet (qbtc-1) has been live since December 24, 2026. Claims open with a later governance vote. Component-level status table."
---

Mainnet (`qbtc-1`) has been producing blocks since December 24, 2026. Claims are not open yet: a governance vote switches them on. No date is set for that vote.

See [Mainnet](/build/mainnet) for the chain ID, endpoints, genesis files and live parameters.

## Component status

| Component | Status |
|---|---|
| Mainnet (`qbtc-1`) | **Live** since December 24, 2026 |
| Post-quantum consensus and accounts (ML-DSA-65 / FIPS 204) | **Live** |
| ZK PLONK claim verifier (on-chain) | **Built**, used once claims open |
| Bitcoin block ingestion through validator vote extensions | **Live** |
| User claim mechanism (`MsgClaimWithProof`, batch up to 50 UTXOs; P2PKH and P2WPKH outputs) | **Built**, switched off until a governance vote |
| Reserve Module + validator emission formula | **Built**, emission switched off by governance proposal 1 |
| Cosmos `x/gov` governance | **Live** |
| Bootstrap seed of the Bitcoin UTXO set (`utxo-indexer`); eligibility is live, with no snapshot date | **Live** |
| Governance reclamation of dormant exposed-key BTC | **Built**; each reclaim is enacted by a governance vote |
| Security review of the chain code | **In progress** |

Terminology:

* **Live** — running on mainnet today.
* **Built** — deployed on mainnet, but not in use yet.
* **Enacted by a governance vote** — the mechanism is in code, but each use needs an `x/gov` proposal to pass. Each proposal states which outputs it reclaims.

## Governance reclamation of dormant exposed-key BTC

Governance can vote to reclaim the entitlement of any output that has not been claimed. The stated policy today covers only dormant exposed-key BTC: outputs that have not moved for more than 17 years and whose public key is visible on chain. That is a policy, not a rule of the chain, and a later vote can go beyond it.

The cutoff is a Bitcoin block height written into each proposal. Later votes can move it forward. Each reclaim splits 90 / 5 / 5: 90% to the Reserve, 5% to a development fund and 5% to a marketing fund. The Reserve pays validator and staker rewards. A reclaim does not touch the coins on Bitcoin.

See [Tokenomics](/research/tokenomics) for the full design.

## Open research

* Alternative post-quantum signature schemes as the cryptography landscape evolves.
* Optimizations to the ZK claim circuit (proof size, generation time).
* Support for more Bitcoin address types in the self-claim.

## Out of scope

* **A bridge that locks BTC under a custodian or multisig.** This would reintroduce custodial risk and would itself be quantum-vulnerable. See [Why a Parallel Chain](/learn/why-parallel-chain).
* **A fork of Bitcoin.** Bitcoin's chain is not touched.
* **A change to the 21M supply cap.** The cap holds for all time.
