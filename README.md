# Bartalomeo

**Agent infrastructure that runs on a phone.**

I build and operate [Hermes Agent](https://github.com/NousResearch/hermes-agent) on **Termux / Android** — where every assumption an agent stack makes about Linux has to be re-verified by hand.

---

### Currently

| Area | What it actually means |
|---|---|
| **Hermes on Termux** | Process supervision, storage semantics without hard links, native binaries carrying their own `RUNPATH`, package management that doesn't assume a standard distro. |
| **Upstream contributions** | Reproduced bugs and fixes filed against `NousResearch/hermes-agent`. Android/Termux compatibility is a recurring blind spot upstream. |
| **Agent operations** | Cron-driven agents, a personal knowledge base with a wikilink graph, and a skills library that carries operational lessons instead of one-off scripts. |
| **On-chain agent economy** | Operator in the FLOP testnet — agents pay for inference with tokens and spend settles on-chain. |

### Why a phone

An agent that only runs on a workstation is a demo. Running the whole loop on a device that fights you — no `link()`, no `fork()`, no systemd, a package manager that installs the wrong runtime — is the real test of whether an agent stack is portable or just convenient.

Everything here was learned the hard way and is written down so the next person doesn't have to rediscover it.

### Tooling

`Hermes Agent` · `Termux` · `Python` · `Node.js` · `Docker` · `SQLite` · `Lean 4` · `Bash`

### Contact

Issues and PRs are welcome — especially if you run agents on Android and found something that breaks.

---

<sub>Profile avatar and README are hand-generated geometry; no assets were taken from anywhere.</sub>
