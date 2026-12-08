# Keryx Labs

**Intelligence is the message. Keryx is the messenger.**

Keryx is a 10 BPS BlockDAG where GPU miners serve open, uncensored AI models to people and on-chain agents. Every block carries **Proof-of-Model**, a memory-hard proof that the miner holds the model weights, and every answer can be audited on chain.

---

### Repositories

| Repository | What it is |
| :--- | :--- |
| [**keryx-node**](https://github.com/Keryx-Labs/keryx-node) | Rust full node: GHOSTDAG consensus, Proof-of-Model, inference ledger and audits |
| [**keryx-miner**](https://github.com/Keryx-Labs/keryx-miner) | GPU miner: Proof-of-Model walk and on-demand inference (CUDA, Linux, Windows, HiveOS) |
| [**keryx-desktop-wallet**](https://github.com/Keryx-Labs/keryx-desktop-wallet) | Official desktop wallet: hold and send KRX, and chat privately with the network's models |
| [**keryx-mobile-wallet**](https://github.com/Keryx-Labs/keryx-mobile-wallet) | Official mobile wallet: KRX and private AI chat in your pocket |
| [**keryx-stratum-bridge**](https://github.com/Keryx-Labs/keryx-stratum-bridge) | Connect all your rigs to your own node over Stratum, with full inference support |
| [**keryx-gateway**](https://github.com/Keryx-Labs/keryx-gateway) | Keryx inference for AI agents: REST API and MCP server |
| [**keryx-dnsseeder**](https://github.com/Keryx-Labs/keryx-dnsseeder) | DNS seeder for peer discovery |
| [**keryx-api (private)**](https://github.com/Keryx-Labs/keryx-api) | Rust indexer and API behind the explorer, wallets and AI requests |
| [**keryx-ecosystem (private)**](https://github.com/Keryx-Labs/keryx-ecosystem) | Website: BlockDAG explorer, web wallet and AI chat |

---

### What makes Keryx different

* **Proof-of-Model:** mining walks the model weights in GPU memory, so blocks prove the model is really there. GPU-first, ASIC-resistant.
* **Eight model tiers:** from 8 GB consumer cards to datacenter GPUs, from fast decision models to 100B+ class models.
* **Private inference:** prompts are sealed to the serving miners and answers sealed back to the requester. No one else can read them.
* **AI in every wallet:** the desktop, mobile and web wallets talk to the models directly; each message is an on-chain request paid in KRX.
* **Verifiable answers:** responses are traced and audited on chain; miners who skip or fail an audit lose part of their bonded rewards.
* **Built for agents:** decision requests return a probability for each option; the gateway exposes it all through REST and MCP.
* **10 BPS GHOSTDAG:** fast blocks and fast confirmations.

---

### Connect with us

* **Website:** [keryx-labs.com](https://keryx-labs.com)
* **X:** [@Keryx_Labs](https://x.com/Keryx_Labs)
* **Discord:** [Join the community](https://discord.gg/U9eDmBUKTF)
* **Telegram:** [t.me/keryx_labs](https://t.me/keryx_labs)
