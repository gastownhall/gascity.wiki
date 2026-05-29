# Gas City

> **Composable orchestration infrastructure for multi-agent coding workflows.**

[![Stars](https://img.shields.io/github/stars/gastownhall/gascity?style=flat-square)](https://github.com/gastownhall/gascity/stargazers) [![Forks](https://img.shields.io/github/forks/gastownhall/gascity?style=flat-square)](https://github.com/gastownhall/gascity/network/members) [![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](https://github.com/gastownhall/gascity/blob/main/LICENSE)

Gas City is an orchestration-builder SDK for multi-agent systems. It extracts the reusable infrastructure from Gas Town into a configurable toolkit — with runtime providers, work routing, formulas, orders, health patrol, and a declarative city configuration — so you can scale your coding agents as far as your machine will take you.

---

## 🏙️ What You Get

| Feature | Description |
|---|---|
| **Declarative config** | Define your city in `city.toml` — agents, packs, rigs, and runtime providers all in one place |
| **Multiple runtimes** | tmux, subprocess, exec, ACP, and Kubernetes — run your agents wherever you want |
| **Beads work tracking** | Reliable, durable work queues backed by Dolt or a file store |
| **Formulas & orders** | Compose reusable workflows and schedule periodic or triggered tasks |
| **Controller loop** | A supervisor reconciles desired state to running state automatically |
| **Packs ecosystem** | 21 example packs available; share, reuse, and compose building blocks for your city |

---

## ⚡ Quickstart

```sh
brew install gastownhall/gascity/gascity
gc init ~/my-city
cd ~/my-city
gc start
```

Or build from source (requires `make` and Go 1.25+):

```sh
make install
```

See the full [Installation Guide](https://github.com/gastownhall/gascity/blob/main/docs/getting-started/installation.md) and [Quickstart](https://github.com/gastownhall/gascity/blob/main/docs/getting-started/quickstart.md) for details.

---

## 📊 Project at a Glance

*As of the latest [Dashboard](Dashboard) snapshot (v1.1.0):*

| Signal | Value |
|---|---|
| ⭐ Stars | 828 |
| 🍴 Forks | 264 |
| 📥 Release downloads | 3,776 total |
| ✅ CI success rate (7d) | 80.5% |
| 👥 Unique visitors (14d) | 2,711 |
| 🌱 Community profile score | 87% |

---

## 📖 Wiki Pages

### 📊 [Dashboard](Dashboard)

A live project health dashboard that tracks executive signals, reach & adoption, CI metrics, community activity, and security alerts — all automatically updated on a weekly cadence. Use it to get a quick read on how the project is doing across every dimension: traffic, CI health, PR throughput, and more.

---

### 🗺️ [Roadmap](Roadmap)

The forward-looking plan for Gas City's evolution. Current focus areas include reliability and efficiency improvements (CPU/RAM, data integrity, agent efficiency), a v3 orchestration layer upgrade with parallel convoy review, a new recommended Gas City starter pack (Plan, Design, Implement, Bug Fix, PR Review), factory-floor visualization tooling, a pack registry for discovery and sharing, and longer-term team-based usage patterns. All aspirational — community input welcomed!

---

## 🤝 Contributing

We'd love your help! Read [CONTRIBUTING.md](https://github.com/gastownhall/gascity/blob/main/CONTRIBUTING.md) and the [contributor guide](https://github.com/gastownhall/gascity/blob/main/engdocs/contributors/index.md) before opening a PR.

```sh
make setup
make check
make test-integration
```

Issues, feature requests, and discussion all welcome — 275 open issues and counting. Check out [Discussions](https://github.com/gastownhall/gascity/discussions) to connect with the community.

---

## 📚 Key Docs

- [Installation](https://github.com/gastownhall/gascity/blob/main/docs/getting-started/installation.md)
- [Quickstart](https://github.com/gastownhall/gascity/blob/main/docs/getting-started/quickstart.md)
- [Coming from Gas Town?](https://github.com/gastownhall/gascity/blob/main/docs/getting-started/coming-from-gastown.md)
- [Tutorial 01](https://github.com/gastownhall/gascity/blob/main/docs/tutorials/)
- [Architecture](https://github.com/gastownhall/gascity/blob/main/engdocs/)
- [Repository Map](https://github.com/gastownhall/gascity#repository-map)

---

*Gas City is MIT licensed. Built with ☕ by [gastownhall](https://github.com/gastownhall) and [contributors](https://github.com/gastownhall/gascity/graphs/contributors).*