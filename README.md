<div align="center">

# Neil Patel

**Full-stack/AI Products**

![UNC Chapel Hill](https://img.shields.io/badge/UNC%20Chapel%20Hill-30363D?style=flat-square)
&nbsp;·&nbsp;
![Computer Science](https://img.shields.io/badge/Computer%20Science-30363D?style=flat-square)

<br/>

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/neil-patel-735132281/)
&nbsp;
[![Email](https://img.shields.io/badge/ndpatel@unc.edu-0078D4?style=for-the-badge&logo=microsoftoutlook&logoColor=white)](mailto:ndpatel@unc.edu)

</div>

---

<div align="center">

🎧 **[See what I'm listening to right now →](https://neilp211.github.io/xonos/)** &nbsp;·&nbsp; [xonos repo](https://github.com/NeilP211/xonos)

</div>

---

## Cool Projects

| Project | What it does | Stack |
|---|---|---|
| **[exfil](https://github.com/NeilP211/exfil)** | Browser-playable authoritative-server extraction shooter with competitive netcode (**64Hz tick**, client prediction, lag compensation). **Self-play RL drives the enemy AI**: a PPO policy trained on the bit-exact sim (**100% win rate** vs scripted/random) is exported and run **natively in the Go server** to control the in-game scavs, with a line-of-sight vision + memory layer. | `Go` `Rust/WASM` `TypeScript` `PyTorch` `RL` |
| **[crypt](https://github.com/NeilP211/crypt)** | Geospatial visual search for haunted places **plus an in-app RAG agent**: ask a question and a **Claude** planner over a hybrid retriever (BGE + BM25, **Reciprocal Rank Fusion**, cross-encoder rerank) answers with cited places pinned on the map, scored by an **LLM-judge** eval harness. Backed by a from-scratch **Rust HNSW** index. | `Rust` `Next.js` `RAG` `Claude` `CLIP` `AWS` |
| **[distkv](https://github.com/NeilP211/distkv)** | From-scratch **Raft** consensus engine: no etcd/raft library. Leader election, log replication, snapshots, joint-consensus membership; verified by a deterministic chaos suite + linearizability checker. Live TUI dashboard, Prometheus/Grafana, Helm/K8s. | `Go` `gRPC` `Raft` `bbolt` `Kubernetes` |
| **[duckgym](https://github.com/NeilP211/duckgym)** | **RL environment** for SQL data agents on **DuckDB** over 5 real public datasets: **12,606** generated tasks, each checked by reference SQL, a second correct query and a plain-Python oracle. Five graders from loose to strict; the strict ones re-run the answer on **hidden database copies**, so **none of 11 scripted cheats scores**. Ships a **GRPO** trainer (LoRA on MLX). | `Python` `DuckDB` `RL` `GRPO` `MLX` |
| **[slipstream](https://github.com/NeilP211/slipstream)** | **LLM inference engine** written from scratch for Apple silicon on **MLX**: its own transformer forward pass, a **paged KV cache** read by **Metal kernels**, continuous batching, prefix caching, **speculative decoding** and an OpenAI-compatible streaming server. Served the same requests in **43% less memory** than mlx-lm. | `Python` `MLX` `Metal` `LLM inference` |
| **[cachetrace](https://github.com/NeilP211/cachetrace)** | Pre-registered measurement study of **KV cache** reuse in LLM agent workloads, built only from public agent trajectories. Hosted caches served **99.2%** of reusable tokens when the agent marks cache breakpoints vs **85.7%** when it does not; the cache simulator matched **mlx-lm** and **slipstream** on all **1,960** calls. | `Python` `KV cache` `Simulation` `LLM agents` |

---

<div align="center">

**[LinkedIn](https://linkedin.com/in/neil-patel-735132281/)** &nbsp;·&nbsp; **[Email](mailto:ndpatel@unc.edu)** &nbsp;·&nbsp; **[GitHub](https://github.com/NeilP211)**

</div>
