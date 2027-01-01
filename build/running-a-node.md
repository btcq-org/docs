---
title: "Running a Node"
description: "Run a QBTC mainnet (qbtc-1) node: build qbtcd from source, download the genesis files, configure the built-in Bitcoin reader, the create-validator flow, upgrades, and validator placement for large ML-DSA blocks."
---

<Warning>
**Public peers are not published yet.** Mainnet (`qbtc-1`) is live, but a node outside the current set has no peer to sync from today. You can build `qbtcd`, prepare the node and check the genesis files now. To read chain data, use the [public endpoints](/build/mainnet#public-endpoints). Peer addresses will be added to this page when they are published.
</Warning>

This page covers mainnet. The chain ID, endpoints, files and parameters are on the [Mainnet](/build/mainnet) page.

A QBTC node is one process, **`qbtcd`**: the chain daemon (Cosmos SDK v0.55 and CometBFT v0.40 with ML-DSA-65 keys).

Validators also need a **Bitcoin full node** (Bitcoin Core with RPC enabled). The Bitcoin reader inside `qbtcd` reads new Bitcoin blocks from it, and the validator attests those blocks in its consensus votes. The Bitcoin node can run on the same machine or a separate one. See [Architecture](/build/architecture) for how the parts fit together.

## Prerequisites

* A Linux host with `git`, `curl`, `jq`, and `make`.
* **Go 1.26.8 or later** and a C compiler.
* Disk space for the UTXO snapshot: `genesis.bin` is 32.5 GB, and the node writes a second copy of the same size, split into chunks, when it first starts.
* Validators only: a reachable Bitcoin Core node with RPC enabled (host, port, RPC username, and password).

## Build qbtcd

There are no release binaries for mainnet yet, and the repository's `scripts/install.sh` does not work until there are. Build from the commit that mainnet runs:

```bash
git clone https://github.com/qbtc-net/qbtc.git
cd qbtc
git checkout 822943aae48debbdf12ec95dd26ab03f6daaf00c
make build
sudo install -m 755 build/qbtcd /usr/local/bin/qbtcd
```

`make build` produces `qbtcd` and `utxo-indexer` (builds the bootstrap UTXO seed) in `./build/`. Two more targets build the proving tools:

* `make build-prover` builds `zkprover`, the local ZK proof CLI.
* `make build-proof-service` builds `proof-service`, the HTTP prover.

Both need the [proving files for `qbtc-1`](/build/mainnet#proving-files).

## Initialize the node

```bash
qbtcd init my-node --chain-id qbtc-1
qbtcd config set client chain-id qbtc-1
```

This creates the node home, `~/.qbtc`, with an ML-DSA-65 consensus key.

## Download the genesis files

Replace the generated genesis with the mainnet one and validate it:

```bash
curl -fsS https://rpc.qbtc.net/genesis | jq '.result.genesis' > ~/.qbtc/config/genesis.json
jq -r '.chain_id, .genesis_time' ~/.qbtc/config/genesis.json
# → qbtc-1
# → 2026-12-24T09:16:53Z
qbtcd genesis validate
```

Then download the UTXO snapshot (32.5 GB) as `genesis.bin`:

```bash
curl -f -C - -o ~/.qbtc/config/genesis.bin \
  https://sgp1.vultrobjects.com/genesis/genesis-980433.bin
```

The genesis file holds the SHA-256 of each chunk of `genesis.bin`. On its first start the node splits the file, checks every chunk, and refuses to start if one does not match. It then loads one chunk per block.

You can delete `~/.qbtc/config/genesis.bin` and `~/.qbtc/utxo_chunks/` after the node has logged `loaded genesis UTXO chunk` for the last chunk and has committed a later block.

## Configure the Bitcoin reader (validators)

Validators must turn on the Bitcoin reader and point it at a Bitcoin Core node they trust. Edit the `[btc_reader]` section of `~/.qbtc/config/app.toml`:

```toml
[btc_reader]
# Read Bitcoin blocks and attest them in vote extensions
enable = true

# Bitcoin Core RPC host, port and credentials
bitcoin_host = "127.0.0.1"
bitcoin_port = 8332
bitcoin_rpc_user = "bitcoinrpc"
bitcoin_rpc_password = "securepassword"

# Confirmations a Bitcoin block needs before this node attests it
# (the block itself counts as one)
confirmation_depth = 6

poll_interval = "10s"
max_cached_blocks = 16
rpc_timeout = "30s"
```

The reader fetches each block from your Bitcoin node, checks its hash and merkle root, and caches it. Your validator then attests the cached blocks in its consensus votes. A full node that does not validate can leave `enable = false`.

## Start the node

Once you have a peer, set `persistent_peers` in the `[p2p]` section of `~/.qbtc/config/config.toml`. Then create a `systemd` service:

```bash
sudo tee /etc/systemd/system/qbtcd.service > /dev/null <<EOF
[Unit]
Description=QBTC Daemon
After=network-online.target
Wants=network-online.target

[Service]
User=$USER
ExecStart=/usr/local/bin/qbtcd start --home $HOME/.qbtc
Restart=always
RestartSec=10
LimitNOFILE=65535

[Install]
WantedBy=multi-user.target
EOF
sudo systemctl daemon-reload
sudo systemctl enable --now qbtcd
```

Check status and follow logs:

```bash
sudo systemctl status qbtcd
sudo journalctl -u qbtcd -f
```

## Ports

| Port | Process | Purpose |
|---|---|---|
| `26656` | `qbtcd` | CometBFT P2P. |
| `26657` | `qbtcd` | CometBFT RPC. |
| `1317` | `qbtcd` | Cosmos REST, if enabled in `app.toml`. |
| `9090` | `qbtcd` | Cosmos gRPC. |
| `8332` | Bitcoin node | Bitcoin RPC (the `qbtcd` Bitcoin reader reads from here). |

Open `26656` to peers so your node can sync. Keep `26657`, `1317`, `9090`, and the Bitcoin RPC port firewalled to localhost or trusted hosts.

## State sync (fast bootstrap)

CometBFT **state sync** lets a new node download a recent state snapshot from peers and skip replaying history. It is not available on mainnet yet: it needs peers that serve snapshots, and at least two RPC servers run by different operators to check the trust hash against. Today there is one public RPC server, `https://rpc.qbtc.net`.

When it is available, set these values in the `[statesync]` section of `~/.qbtc/config/config.toml`. Take the trust height and hash from the [explorer's state sync page](https://explorer.qbtc.net/qbtc/statesync) and check that every RPC server reports the same hash:

```toml
[statesync]
enable = true
rpc_servers = "https://<rpc-1>,https://<rpc-2>"
trust_height = <height>
trust_hash = "<hash>"
trust_period = "168h0m0s"
```

State sync runs only on a node without local state. `qbtcd comet unsafe-reset-all` removes the data of a node that has already started.

To serve snapshots to others, set `snapshot-interval` in the `[state-sync]` section of `~/.qbtc/config/app.toml` (for example `1000`; `0` turns it off).

<Warning>
State sync skips verifying the full block history. You trust that the snapshot is correct. Take the trust height and hash from the official explorer or a validator you know personally, not from anonymous posts.
</Warning>

## Local devnet

The chain repository has a helper that starts a throwaway local chain:

```bash
./scripts/start-node.sh
```

## Keeping your node updated

New versions are announced in the [chain repository](https://github.com/qbtc-net/qbtc). There are two kinds of update, and they are handled differently.

<Warning>
Stay current. When the team schedules an on-chain upgrade, a node still running the old binary can halt or fall out of consensus at the upgrade height. Running behind also means missing blocks and risking downtime jailing if you validate.
</Warning>

### Minor / patch releases (no consensus break)

For a routine version bump, you **replace the binaries directly** — no governance proposal. If you run `qbtcd` under Cosmovisor, the binary lives in two places, and both must be updated:

1. `/usr/local/bin/qbtcd`
2. `~/.qbtc/cosmovisor/current/bin/qbtcd`

```bash
# stop the service
sudo systemctl stop qbtcd

# build or download the new binary, then replace both copies
# (skip the second one if you do not use Cosmovisor)
sudo install -m 755 qbtcd  /usr/local/bin/qbtcd
sudo install -m 755 qbtcd  ~/.qbtc/cosmovisor/current/bin/qbtcd

# restart
sudo systemctl start qbtcd
qbtcd version    # confirm the new version
```

### Major / consensus-breaking upgrades (governance)

Consensus-breaking upgrades ship through an on-chain **software-upgrade proposal** and are applied at the scheduled block height. **Cosmovisor** can switch the binary for you. Run it with `DAEMON_NAME=qbtcd`, `DAEMON_HOME=$HOME/.qbtc` and `DAEMON_ALLOW_DOWNLOAD_BINARIES=false`, and stage the new binary ahead of the upgrade height:

```bash
# <upgrade-name> is the name in the passed proposal
mkdir -p ~/.qbtc/cosmovisor/upgrades/<upgrade-name>/bin
install -m 755 qbtcd ~/.qbtc/cosmovisor/upgrades/<upgrade-name>/bin/qbtcd
```

At the upgrade height Cosmovisor stops the old binary, switches the `current` symlink, and (with `DAEMON_RESTART_AFTER_UPGRADE=true`) restarts automatically. Follow the release notes for the exact upgrade name and height.

## Chain ID for transactions

The mainnet chain ID is **`qbtc-1`**. The test network uses `qbtc`. A transaction signed for one is not valid on the other. Pass the chain ID explicitly if your client config does not set it:

```bash
qbtcd tx ... --chain-id qbtc-1
```

## Querying without your own node

To read chain state without running a full node, use the public REST and RPC endpoints in the [API Reference](/build/api-reference#qbtc-chain-access). `qbtcd` can use the RPC endpoint too:

```bash
qbtcd query staking validators --node https://rpc.qbtc.net:443
```

## Becoming a validator

<Warning>
**New validators cannot join yet.** A validator needs QBTC to self-bond. Claims are not open, and the whole supply (200 QBTC) belongs to the four genesis validators. Public peers are not published either. The steps below describe the flow for when both are available.
</Warning>

Validator creation is the **standard Cosmos SDK `x/staking` flow** (`qbtcd tx staking create-validator`), with three QBTC-specific differences:

1. **Consensus keys are ML-DSA-65, not Ed25519.** `qbtcd init` creates an ML-DSA-65 consensus key by default. The validator pubkey you submit has `@type` `/cosmos.crypto.mldsa65.PubKey`. You get it from `qbtcd comet show-validator`, as on any Cosmos chain.
2. **Account keys are ML-DSA-65 only.** The chain rejects all other key types, including secp256k1, ed25519 and multisig. `qbtcd keys add` creates an ML-DSA-65 key by default (`--key-type ml_dsa_65`).
3. **A validator must also run the Bitcoin reader.** Validators attest Bitcoin blocks in their consensus votes (vote extensions). A Bitcoin block enters QBTC state only when validators with more than 2/3 of voting power attest it. Enable the reader before you bond (see [Configure the Bitcoin reader](#configure-the-bitcoin-reader-validators)).

<Warning>
**You do not send tokens to anyone to create a validator.** `create-validator` bonds QBTC **from your own validator account**: it moves your own balance from liquid to bonded (self-delegation). There is no deposit address to pay into.
</Warning>

### Network parameters

Mainnet values, read on January 1, 2027. Governance can change them.

| Parameter | Value |
|---|---|
| Bond denom | `qbtc` (1 QBTC = 100,000,000 base units) |
| Unbonding period | 21 days (`1814400s`) |
| Max validators | 100 |
| Minimum self-delegation | operator-set, can be as low as `1` base unit |
| Inflation | none (no mint module) — rewards come from fees and Reserve emission (emission is switched off today) |
| Downtime slashing | 1% + jail if you sign < 50% of the last 10,000 blocks; 10-minute jail |
| Double-sign slashing | 5% + permanent tombstone |

<Warning>
**Never run the same consensus key on two nodes.** Double-signing is slashed 5% and tombstones the validator permanently. For multiple validators, each needs its **own** node home, its **own** consensus key, its **own** Bitcoin reader configuration, and its **own** funded account.
</Warning>

### Step by step

1. **Sync a full node and enable the Bitcoin reader** (sections above). Wait until `qbtcd` is caught up (`qbtcd status` → `sync_info.catching_up: false`).

2. **Create your validator account key** (this is an ML-DSA-65 key):

   ```bash
   qbtcd keys add my-validator
   # note the qbtc1... address it prints
   ```

   <Tip>
   The HD derivation path for QBTC accounts is `m/44'/118'/0'/0/0`. QBTC derives a 32-byte seed on that path from your BIP-39 mnemonic and uses it to generate the ML-DSA-65 key. The same mnemonic therefore gives a different address on QBTC than on a secp256k1 Cosmos chain. `qbtcd keys add` handles this automatically.
   </Tip>

3. **Fund the account** with your own QBTC, for example by claiming to this address once claims are open. Confirm the balance:

   ```bash
   qbtcd query bank balances "$(qbtcd keys show my-validator -a)"
   ```

4. **Get your consensus pubkey:**

   ```bash
   qbtcd comet show-validator
   # → {"@type":"/cosmos.crypto.mldsa65.PubKey","key":"..."}
   ```

5. **Write `validator.json`** — paste the pubkey output verbatim into the `pubkey` field:

   ```json
   {
     "pubkey": {"@type":"/cosmos.crypto.mldsa65.PubKey","key":"PASTE_FROM_STEP_4"},
     "amount": "1000000000qbtc",
     "moniker": "my-validator",
     "commission-rate": "0.1",
     "commission-max-rate": "0.2",
     "commission-max-change-rate": "0.01",
     "min-self-delegation": "1"
   }
   ```

   `amount` is your self-bond, in base units (`1000000000qbtc` = 10 QBTC). It must be ≤ your funded balance.

6. **Submit the transaction:**

   ```bash
   qbtcd tx staking create-validator validator.json \
     --from my-validator \
     --chain-id qbtc-1 \
     --gas auto --gas-adjustment 1.3
   ```

7. **Verify** you are bonded:

   ```bash
   qbtcd query staking validator "$(qbtcd keys show my-validator --bech val -a)"
   ```

   or through the public REST endpoint: `https://rest.qbtc.net/cosmos/staking/v1beta1/validators`.

### Placement and latency

QBTC blocks are **large**, and this makes network latency a real operational consideration. ML-DSA-65 consensus signatures are about 3.3 KB each (versus 64 bytes for Ed25519), and when a Bitcoin block is ingested it is shipped into a QBTC block that can be very large. A validator that is network-distant from the rest of the active set may not receive and precommit these large blocks within the consensus timeouts — so it **misses precommits and is jailed for downtime**, even while it keeps up fine on small blocks.

This was observed on an earlier test network: a validator with roughly **225 ms RTT** to the majority of voting power consistently missed precommits on large blocks and was jailed, while its small-block participation was unaffected. ML-DSA block sizes magnify latency problems that would be invisible on a standard Cosmos chain.

When choosing where to run your validator, the factors to weigh are:

* **RTT to the current active set.** Query `qbtcd query staking validators` (or the [public REST endpoint](/build/api-reference#qbtc-chain-access)) to see which validators are active, find where they are hosted, and measure round-trip latency from your intended machine before committing to a region. A few hundred milliseconds is enough to miss large blocks during Bitcoin ingestion events.
* **Active set distribution changes over time.** As more validators join, the geographic concentration of voting power may shift. A region that gives low latency today might become higher-latency relative to a future set.
* **Network decentralisation.** A geographically distributed active set is more resilient — geographic diversity has value for the network as a whole, even if it means some individual validators accept higher latency variance.

There is no single right answer here. What matters is that you understand your latency to the peers that hold the majority of voting power before you go live, and that you monitor it as the validator set evolves.

* **Do not change the consensus timeouts on your own.** `timeout_propose`, `timeout_commit`, and related values in `config.toml` are effectively network-wide; the team may tune them to accommodate large post-quantum blocks, so follow the published values rather than diverging unilaterally.

### Running multiple validators

Repeat the whole flow per validator, on separate machines (or separate `--home` directories and ports), each with its own account, its own consensus key, and its own Bitcoin reader configuration. Fund each account separately; each self-bonds independently.

<Info>
The exact subcommand names and flags above follow Cosmos SDK v0.55. If anything differs on your build, the binary is the source of truth — check `qbtcd tx staking create-validator --help` and `qbtcd comet --help`. See [Consensus & Validators](/build/consensus) for the economic model.
</Info>

## See also

* [Mainnet (qbtc-1)](/build/mainnet), endpoints, files and parameters.
* [Architecture](/build/architecture), how `qbtcd`, its Bitcoin reader, and the Bitcoin node fit together.
* [Consensus & Validators](/build/consensus), validator economics and emission.
* [Chain repository](https://github.com/qbtc-net/qbtc), source of truth for the code.
