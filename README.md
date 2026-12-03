# Hi, I'm Subham Sharma 👋

**Research · Core systems engineering · DevOps & multi-cloud**

I build small, honest, fully verified systems — every repo here ships with tests, a reproducible pipeline, and a README that says exactly what is real and what is simulated. One new project lands on this profile **every day**.

---

## 🔬 Research

My research interest sits where **machine learning meets infrastructure**: making automated operations *verifiable* — control planes that can prove what they did, prediction with calibrated uncertainty instead of point guesses, and systems that stay safe under failure.

| Project | What it studies |
|---|---|
| [nexus-ops](https://github.com/Subhamsharm25/nexus-ops) | A verifiable, risk-aware agentic control plane for cloud-native CI/CD — code, experiments and results |
| [QuanGAT](https://github.com/Subhamsharm25/QuanGAT) | Federated graph attention network with quantum encodings for DNA mutation prediction |

Ongoing (private until submission): quantum-safe conformally calibrated control planes, reinforcement-learning release gating, energy-aware scheduling for wireless rechargeable sensor networks.

## ⚙️ Engineering highlights

| Project | Area | What it does |
|---|---|---|
| [cloudmirror](https://github.com/Subhamsharm25/cloudmirror) | Multi-cloud reliability | Quorum replication gateway across AWS S3, Azure Blob and GCS — integrity checks, self-repair, automated outage drills; Terraform + Helm + k3d + dual CI (Jenkins & GitHub Actions) |
| [tf-guardrails](https://github.com/Subhamsharm25/tf-guardrails) | Platform security | Policy gate for Terraform PRs on AWS/Azure/GCP — blocks public storage, open SSH/RDP, unencrypted DBs; SARIF output, expiring waivers, composite GitHub Action |

## 📅 Daily builds

Track: **A** DevOps/cloud · **B** research study · **C** core systems.

| Date | Repo | Track | Problem |
|---|---|---|---|
| 2026-12-03 | [burnrate-lab](https://github.com/Subhamsharm25/burnrate-lab) | B | How should you alert on an SLO? A simulated study of 5 strategies: static thresholds sent 844–3,543 false alerts a month to services meeting their SLO, while multi-window multi-burn-rate alerts sent 0 false pages, caught a 10x burn after ~5% of the budget and cleared 2x faster than a 1h window; includes a generator for promtool-tested Prometheus burn-rate rules; every number reproduced in CI |
| 2026-12-02 | [certwatch](https://github.com/Subhamsharm25/certwatch) | A | Expired TLS certificates still cause avoidable outages: certwatch finds expired, expiring, wrong-host, untrusted and key-mismatched certificates on endpoints, PEM files and Kubernetes TLS secrets; Prometheus exporter with promtool-tested alerts, verified end-to-end with compose and k3d |
| 2026-11-29 | [sketch-lab](https://github.com/Subhamsharm25/sketch-lab) | B | How much accuracy do you trade for memory when you sketch a huge stream instead of counting it exactly? Count-Min Sketch and HyperLogLog measured against exact baselines — error ~1/width (never underestimates), heavy hitters recovered, `eps*N` bound held for 100% of items, HLL error tracks `1.04/sqrt(m)`; every number reproduced in CI |
| 2026-11-28 | [consistent-hashring](https://github.com/Subhamsharm25/consistent-hashring) | C | When a server joins or leaves, `hash % N` reshuffles ~90% of keys; this ring moves only 8.75% (measured, ~10x less) — virtual nodes, weights, replicas, property-tested, benchmarked |
| 2026-11-28 | [wal-lite](https://github.com/Subhamsharm25/wal-lite) | C | A write-ahead log that survives torn writes — crash recovery property-tested at every possible byte offset, benchmarked fsync policies |
| 2026-11-26 | [cartsense](https://github.com/Subhamsharm25/cartsense) | app | Blinkit-style quick-commerce demo whose "human sense" engine predicts what you need before you search — every suggestion with a plain-language reason |
| 2026-11-26 | [retry-storm-lab](https://github.com/Subhamsharm25/retry-storm-lab) | B | When do client retries turn a short server brownout into an outage that never ends? Backoff, jitter, retry budgets and LIFO shedding compared in simulation |
| 2026-11-25 | [teampulse](https://github.com/Subhamsharm25/teampulse) | app | Startup hours and attendance dashboard (FastAPI + SQLite, Docker, k8s) |
| 2026-11-24 | [tf-guardrails](https://github.com/Subhamsharm25/tf-guardrails) | A | Policy gate for Terraform PRs on AWS/Azure/GCP |
| 2026-11-23 | [cloudmirror](https://github.com/Subhamsharm25/cloudmirror) | A | Multi-cloud backup/replication with quorums, integrity checks and self-repair |


## 🧰 Stack

`Python` · `Terraform` · `Kubernetes` / `Helm` / `k3d` · `Docker` · `GitHub Actions` · `Jenkins` · `AWS` · `Azure` · `GCP` · `Prometheus` · `PyTorch`

