# Hanzo Vertical Agentic Cloud vs. 11-Container DIY OSS Stack

**Interactive Benchmark Page:** <https://hanzo.ai/benchmarks/vertical-cloud-vs-oss>  
**18-Page Whitepaper (PDF):** <https://papers.hanzo.ai/pdfs/hanzo-vertical-agentic-cloud.pdf>  
**Raw Machine Datasets:**
- [`hanzo-1server-all-layers-benchmark.json`](hanzo-1server-all-layers-benchmark.json) — 1-Server cross-host all-8-layers head-to-head run (`2026-12-19 UTC`)
- [`hanzo-vertical-stack-vs-oss-benchmark.json`](hanzo-vertical-stack-vs-oss-benchmark.json) — 20-turn agentic control-plane tax + live 3-node HA cluster footprint (`2026-12-18 UTC`)

## 1. 1-Server All-8-Layers Head-to-Head (`2026-12-19 UTC`)

**System Under Test (SUT):** Single 56-vCPU, 62 GiB bare-metal x86_64 server (Linux 6.8, containerd/Kubernetes single-node placement).  
**Load Generator & Deterministic Streaming Mock LLM:** Dedicated separate physical client/upstream host driving cross-host switched LAN load (`2.0 ms` TTFT + `64` SSE chunks / `256` tokens at `0.1 ms/chunk`, `~8.4 ms` total responder duration; zero client/SUT CPU or cache interference).  
**Isolation:** Strictly sequential — the **11-Container DIY OSS Stack** (Envoy, Keycloak, OpenFGA, Valkey, MinIO, HashiCorp Vault, LiteLLM 4 uvicorn workers, PostgreSQL 17, NATS JetStream, ClickHouse, OTel Collector) was deployed, bootstrapped, benchmarked, audited, cold-boot timed, and deleted before the **8-Pod Hanzo Vertical ZAP Cloud** (`hanzo-ingress`, `hanzo-cloud` unified IAM+Authz+KMS+Zen+Billing+Audit, `hanzo-egress`, `hanzo-kv`, `hanzo-s3`, `hanzo-sql`, `hanzo-pubsub`, `hanzo-datastore`) was deployed on the exact same bare-metal server.

Every turn exercised **all 8 production cloud layers** end-to-end (`6,920` verified timed turns · `346` 20-turn sessions · `442,880` verified streamed SSE chunks · `907.0 MB` verified S3 bytes · `6,920` SQL commits · `6,920` JetStream acks · `6,920` analytics inserts · **0 errors** on both stacks).

### Headline Comparison

| Metric | 11-Container DIY OSS Stack (LiteLLM + Keycloak + Vault + OpenFGA + Envoy + MinIO + PG17 + NATS + Valkey + ClickHouse + OTel) | **Hanzo Vertical ZAP Cloud (8 Pods, Pure-PQ mTLS / PQ TLS 1.3)** | Measured Advantage |
|---|---:|---:|---:|
| **Idle Memory Footprint** | `5,313 MiB` (`5.19 GiB`) · `498 mCPU` | **`818 MiB` (`0.80 GiB`)** · `348 mCPU` | **`6.50×` lower idle RAM** (`27%` fewer pods) |
| **Under-Load Memory (Mean / Peak)** | `5,929 MiB` mean · `6,485 MiB` peak | **`3,206 MiB`** mean · **`4,470 MiB`** peak | **`1.85×` lower mean RAM · `1.45×` lower peak RAM** |
| **Warm-Image Cold-Boot-to-Ready** | `53.22 s` (`11/11`; Keycloak `39.6 s`, LiteLLM `53.2 s`) | **`11.40 s`** (`7/8` standalone) + `~10 s` `hanzo-cloud` post-SQL (`~21.4 s` seq.) | **`2.5×` faster cold start** (`4.7×` faster data/edge tier) |
| **Throughput @ `C = 1`** (20T × 3 trials) | `6.44 ± 0.08` turns/s · `151.34 ms` p50 | `6.09 ± 2.72` turns/s (`7.9` peak) · **`117.56 ms`** p50 | **`1.29×` lower median turn latency** (`2,575 ms` vs `3,112 ms` / 20T) |
| **Throughput @ `C = 8`** (20T × 3 trials) | `21.24 ± 7.68` turns/s · `165.53 ms` p50 · `4,048 ms` p99 | **`51.51 ± 2.09`** turns/s · **`129.60 ms`** p50 · **`371.12 ms`** p99 | **`2.43×` TPS · `1.28×` lower p50 · `10.91×` lower p99** |
| **Throughput @ `C = 24`** (20T × 3 trials) | `30.95 ± 10.37` turns/s · `597.75 ms` p50 · `2,895 ms` p95 | **`68.27 ± 35.81`** turns/s (`90.9` steady) · **`228.13 ms`** p50 · **`519.3 ms`** p95 | **`2.21×` mean TPS (`2.9×` steady) · `2.62×` lower p50 · `5.57×` lower p95** |
| **Throughput @ `C = 64`** (20T × 3 trials) | `31.77 ± 4.73` turns/s (saturated) · `1,666.5 ms` p50 · `3,691 ms` p95 | **`59.56 ± 22.93`** turns/s (`86.0` steady; `122.5` fresh-DB) · **`722.7 ms`** p50 · **`1,254 ms`** p95 | **`1.87×` mean TPS (`2.7×` steady) · `2.31×` lower p50 · `2.94×` lower p95** |
| **AI Streaming Layer (`L6b`, 64 SSE chunks)** (`C=1 / 8 / 24 / 64` p50) | `108.2` / `118.6` / `521.3` / `1,563.7 ms` | **`31.8` / `36.1` / `96.8` / `469.1 ms`** | **`3.28×–5.39×` faster AI streaming gateway** |
| **Throughput Efficiency (Steady TPS / Mean GiB)** | `5.49 TPS / GiB` (`31.8 TPS / 5.79 GiB`) | **`27.47 TPS / GiB`** (`86.0 TPS / 3.13 GiB`) | **`5.00×` higher throughput per GiB of RAM** |
| **OOM Resilience** | LiteLLM **OOMKilled `12×` at `2 GiB`** (`4,020 MiB` idle, `4,069 MiB` after 1 req; required `6 GiB`) | Unified `hanzo-cloud` (`6` subsystems in 1 Go binary) ran `0 / 6,920` errors at `4 GiB` (`GOMEMLIMIT=3072MiB`) | **`2.5×` smaller control+AI memory ceiling** |
| **4-Vector Security Red-Team Audit** | **`0 / 4 PASS`** (plaintext env keys, `VmLck: 0 kB`, plaintext internal/SQL hops, `0` NetworkPolicies) | **`4 / 4 PASS`** (zero runtime provider keys, `mlockall`, PQ TLS 1.3 `X25519MLKEM768`, default-deny egress) | **Full zero-trust secretless & PQ posture** |

### Transparent Layer Notes (Where DIY OSS Led & Why)

- **L3 Authz (`2.40–2.61 ms` vs `12.09–52.45 ms`) & L8b O11y (`1.38–1.68 ms` vs `42.07–52.31 ms`):** DIY OSS ran OpenFGA in volatile `--datastore-engine=memory` mode (zero persistence, zero audit log) and OTel Collector with a `nop` exporter (dropping spans in RAM). `hanzo-cloud` persisted a cryptographically hash-chained tamper-evident audit record per mutation and queried live persistent `/v1/audit?limit=1`.
- **L7c S3 PUT (`64 KiB`):** Hanzo S3 beat MinIO on median p50 across every concurrency (`5.60–9.71 ms` vs `9.28–15.20 ms`), while both exhibited single-node `emptyDir` disk compaction/fsync tail spikes (`2.9–3.7 s` p99 on MinIO, `5.7–10.2 s` p99 on Hanzo S3 in individual compaction trials). In steady-state non-compaction trials, Hanzo delivered `90.9 TPS / 501 ms p99` at `C=24` and `86.0 TPS / 1,224 ms p99` at `C=64`.
- **Post-Quantum TLS 1.3 at zero latency penalty:** `hanzo-ingress` (`X25519MLKEM768`, strictly rejecting classical-only TLS clients) beat classical Envoy at every concurrency (`2.48–2.60 ms` vs `2.70–3.58 ms`), and `hanzo-sql` (`TLSv1.3 X25519MLKEM768`) beat plaintext PostgreSQL 17 on p99 latency by `3.4×–21×` at `C=8..64`.

---

## 2. 20-Turn Agentic Control-Plane Tax (`2026-12-18 UTC`)

Executing the exact same 6 mandatory per-turn checks (Ed25519 JWT verify, ReBAC Authz, atomic microdollar quota reservation, Kai `/v1/decisions` 6-pool route scoring, AES-256-GCM secret envelope decrypt + HMAC-SHA256 bind, double-entry ledger + O11y span) across **3 topologies** on loopback:

| Concurrency | Topology | 20-Turn Tax Mean ± Std | 20-Turn p99 | Throughput (Turns/s) | Heap / Turn (`testing.B`) | Advantage |
|---|---|---:|---:|---:|---:|---|
| **`C = 1`** | **Hanzo Vertical (5 Embedded + 1 ZAP Pure-PQ mTLS)** | **`2.72 ± 0.54 ms`** | **`5.23 ms`** | **`7,378`** | **`4,316 B` (`54` allocs)** | Baseline |
| | 6-Hop HTTP/1.1 + JSON + TLS 1.3 Mesh | `15.84 ± 6.97 ms` | `64.85 ms` | `1,274` | `75,963 B` (`623` allocs) | **`5.83×` faster · `12.41×` lower p99 · `17.6×` less heap** |
| | 6-Hop gRPC + Protobuf + H2 + TLS 1.3 Mesh | `15.37 ± 2.00 ms` | `22.50 ms` | `1,305` | `81,931 B` (`941` allocs) | **`5.66×` faster · `4.31×` lower p99 · `19.0×` less heap** |
| **`C = 100`** | **Hanzo Vertical (5 Embedded + 1 ZAP Pure-PQ mTLS)** | **`43.92 ± 6.99 ms`** | **`61.84 ms`** | **`43,731`** | **`4,316 B` (`54` allocs)** | Baseline |
| | 6-Hop HTTP/1.1 + JSON + TLS 1.3 Mesh | `192.40 ± 27.46 ms` | `255.80 ms` | `10,142` | `75,963 B` (`623` allocs) | **`4.31×` higher RPS · `4.14×` lower p99** |
| | 6-Hop gRPC + Protobuf + H2 + TLS 1.3 Mesh | `176.18 ± 25.46 ms` | `250.55 ms` | `11,151` | `81,931 B` (`941` allocs) | **`3.92×` higher RPS · `4.05×` lower p99** |

---

## 3. Live 3-Node Bare-Metal HA Production Density (`2026-12-18 UTC`)

Measured via `kubectl top pods` on a live 3-node bare-metal cluster (`1×` Blackwell ARM64 + `2×` x86_64; `108` total vCPUs, `306.5 GiB` RAM):

- **Tier A — AI Routing + Unified Control Plane + Edge + Egress + O11y:** **`20` HA pods · `4.63 GiB` RAM (`4,741 MiB`) · `3.63 vCPU`** (`~6×–10×` lower RAM than published upstream HA documentation minimums of `~30–63 GiB` across `30–48` pods for Keycloak + OpenFGA + Vault + LiteLLM + Kong + Lago + Temporal + Prometheus/Grafana/Loki/Tempo/OTel).
- **Tier B — Full HA Cloud + Stateful Data Plane (`sql` PG19 HA, `quasarkeeper`, `datastore` HA, `s3` HA, `pubsub` HA, `kv` HA, `git`):** **`42` Core HA pods · `31.19 GiB` RAM (`31,943 MiB`) · `14.75 vCPU`** (`50` total namespace pods = `34.87 GiB`, plus `hanzo-cd` GitOps HA `6` pods = `355 MiB`).
- **Blackwell Inference (`hanzo-engine v1.7.116` vs. `vLLM`):** `+41.7%` `B=1` decode throughput, beats `vLLM` at `B=8`, `37×` QSA sparse prefill speedup, built-in `85%` `</think>` guard.
- **Native ZAP Object Store (`hanzoai/s3` `:18901` Pure-PQ):** `716.8 MB/s` sustained throughput with `-49%` heap allocations vs. HTTP SigV4.
