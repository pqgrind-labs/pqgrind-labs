![PQGrind Labs — Grinding out proof.](banner.png)

**A social experiment in post-quantum spending on Bitcoin.**

Every PQGrind mint is a withdrawal from a PQSB lock: a Bitcoin output that can only be spent by grinding a hash-based signature until Script accepts it. That spend is the post-quantum part. On top of it, the transaction ID must start with a number of hex zeros that grows wave by wave, in the line of Hashcash and Bitcoin's own proof-of-work. An indexer that anyone can run counts the units.

[Website](https://pqgrind.com) · [Manual](https://docs.pqgrind.com) · [X @PQGrindlock](https://x.com/PQGrindlock)

**Status:** cooking. Minting has not started, and the rules are a draft, pending freeze. Read the [risks](https://pqgrind.com/risks.html) before relying on anything here.

### Repositories

| Repository | What it is | Status |
|---|---|---|
| [`pqgrind-labs.github.io`](https://github.com/pqgrind-labs/pqgrind-labs.github.io) | the website | live |
| [`docs`](https://github.com/pqgrind-labs/docs) | the manual: rules, indexer, minting, wallets | live, rules pending freeze |
| [`miner`](https://github.com/pqgrind-labs/miner) | grinds the lock spend and the txid prefix | not yet published |
| [`indexer`](https://github.com/pqgrind-labs/indexer) | reads blocks, judges mints, keeps balances | not yet published |
| [`wallet`](https://github.com/pqgrind-labs/wallet) | holds and moves units | not yet published |

---

<sub>Built with Espresso’s PQSB method. Not affiliated. Started by anonymous developers, run with anonymous contributors. Nothing here is financial advice.</sub>
