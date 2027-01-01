---
title: "For BTC Holders"
description: "What Bitcoin holders need to know about claiming QBTC: 1:1 for eligible outputs, supported address types, no fees to the project, no signup, and a claim that keeps your Bitcoin public key off chain."
---

<Check>
**1 BTC in an eligible output = 1 QBTC claimable.** Supported today: P2PKH (`1…`) and P2WPKH (`bc1q…`). No signup. No fees to the project.
</Check>

<Info>
**Claims are not open yet.** Mainnet (`qbtc-1`) has been producing blocks since December 24, 2026. Claims are not open yet: a governance vote switches them on. No date is set for that vote. You do not need to take any action right now. Your BTC is yours.
</Info>

## The short version

Once claims open, whoever controls Bitcoin in an eligible output can claim an equal amount of QBTC. You claim with a zero-knowledge proof of control of your Bitcoin address. The claim does not publish your Bitcoin public key on chain.

Eligibility is live, with no snapshot date: whoever controls an eligible unspent output at the time of the claim can claim it. A new output needs 4,320 Bitcoin confirmations (about 30 days) before it can claim. Governance can change that number.

Once claims open, holders can claim right away, wait years, or never claim. **Waiting carries one risk.** Governance can vote to reclaim the entitlement of any output that has not been claimed. The stated policy today covers only dormant exposed-key BTC: outputs that have not moved for more than 17 years and whose public key is visible on chain. That is a policy, not a rule of the chain, and a later vote can go beyond it. A reclaim never touches the coins on Bitcoin.

**Claiming QBTC cannot cost you any Bitcoin.** Nothing about the process moves, spends, or locks your BTC. The claim never sends a Bitcoin transaction.

## What you need to know

* **You own the claim if you own the BTC.** The claim is computed from the Bitcoin UTXO set, not from a registration or signup. Whoever controls the private key for a Bitcoin address controls the corresponding QBTC claim.
* **You claim with the [claim app](#the-claim-app), or from a wallet that supports QBTC claims.** The wallet signs a digest with your Bitcoin key and sends the signature to a proving service. The service builds the zero-knowledge proof and broadcasts the claim. No Bitcoin transaction is sent.
* **Your BTC public key does not go on chain.** The claim transaction shows only the hash of the address being claimed and the destination QBTC address.
* **Every QBTC account is post-quantum.** QBTC accounts use ML-DSA-65 keys, and the chain accepts no other key type. Claim to an address from a wallet that supports ML-DSA-65. Vultisig supports ML-DSA-65 from launch. QBTC sent to any other kind of address can never be spent.
* **You can batch claims.** A single transaction can claim up to 50 UTXOs from the same Bitcoin address.

## The claim app

The claim web app is at `https://claim.qbtc.net`, for use once claims open. It takes you through five steps: your Bitcoin address, the outputs to claim, the QBTC address that receives the coins, the signature, and the claim itself.

* **Browser wallets and Ledger** sign in the app: UniSat, OKX Wallet, Xverse and Ledger. In Xverse, use the Native SegWit (`bc1q…`) address, because its default `3…` address cannot claim.
* **Other wallets** work by copy and paste: copy the claim message, sign it in a wallet such as Sparrow, Electrum, Trezor Suite, Coldcard or Bitcoin Core, and paste the signature back.
* **The signature must be a BIP-137 (ECDSA) message signature.** Wallets that sign only with BIP-322 cannot be used.

The app asks you to sign a message, never a Bitcoin transaction. It never needs your seed phrase or private key. Check the address in your browser before you sign.

## Where do I hold my BTC?

The right action depends on how you currently custody your Bitcoin.

### On a software self-custody wallet

You control your private keys. Once claims open, you can claim with the [claim app](#the-claim-app) or a wallet that supports QBTC claims, if your output is P2PKH or P2WPKH. No action required now.

### On a hardware wallet (Ledger, Trezor, etc.)

You control your keys, so you control your claim. The [claim app](#the-claim-app) works with Ledger directly, and with other devices by pasting a signature.

### On a paper wallet or seed phrase you can still access

You hold the keys. If you can access the private key and the output is a supported type, you can claim.

### On an exchange (Coinbase, Binance, Kraken, etc.)

**The exchange controls the keys, which means the exchange controls the claim.** Whether they pass it on to you, sell it, or ignore it is up to them. This has been the pattern with prior airdrops: some exchanges credit users, others do not.

Eligibility is live: whoever controls the output at the time of the claim can claim it. To claim yourself, you must control the keys when you claim. Standard caveats apply: only self-custody if you're comfortable managing your own keys.

### In a custodial product (Fidelity Wise Origin, BlackRock IBIT, etc.)

ETF and similar wrapped products do not pass through to the underlying holder. The custodian holds the BTC and thus holds the claim. Each issuer will decide independently whether and how to handle it.

## What you should do now

Nothing is required. If you want to be prepared:

1. **Make sure you control your BTC keys.** To claim yourself, you must control the keys when you claim.
2. **Follow [@qbtc_net on X](https://x.com/qbtc_net)** to hear when claims open and which wallets support them, or join the [Discord](https://discord.gg/anMfAjtCPZ).
3. **Read the [Quantum Threat](/learn/quantum-threat) page** so you understand why this matters even if you never plan to claim.

## Read next

* [What is QBTC?](/learn/what-is-qbtc), the full explanation.
* [The Quantum Threat to Bitcoin](/learn/quantum-threat), why this needs to exist.
* [Roadmap](/learn/roadmap), what's built and what's coming.
* [FAQ](/learn/faq), specific questions.
