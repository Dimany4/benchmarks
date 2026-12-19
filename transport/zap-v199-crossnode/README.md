# Hanzo ZAP-Native Control & AI Streaming (`zap-proto.io/go v1.9.9`) vs. gRPC Service Mesh & HTTP/1.1 JSON/SSE

**Interactive Benchmark Page:** <https://hanzo.ai/benchmarks/zap-pure-pq-transport>  
**18-Page Whitepaper (PDF):** <https://papers.hanzo.ai/pdfs/hanzo-vertical-agentic-cloud.pdf>  
**Raw Machine Dataset:** [`sota-zap-v199-crossnode-streaming-bench.json`](sota-zap-v199-crossnode-streaming-bench.json)

## Practical Systems Context

Production agentic clouds spend their hottest network paths on three concrete patterns:
1. **Control-plane RPC hops (`64 B`–`64 KB`):** IAM/Authz checks, rate-limit updates, tool-call routing, and credential binding — where **gRPC + Protobuf + HTTP/2** (Envoy / OpenFGA / Kubernetes service-mesh style) and **HTTP/1.1 + JSON** (REST / LiteLLM proxy style) dominate DIY stacks.
2. **Sustained open-loop SLA traffic (`11k`–`40k RPS` Poisson arrival):** Avoiding coordinated-omission bias under bursts of autonomous agent tool loops.
3. **Concurrent AI token streaming (`C = 1..256` agents × `256` tokens/stream):** Multiplexing live token streams across gateways and routers without choking server heap or triggering GC pauses.

This cross-node benchmark compares **`zap-proto.io/go v1.9.9` (`9e1af9cd`) with mandatory Pure-PQ mTLS 1.3 (`ML-KEM-1024 + ML-DSA-65`)** directly against **gRPC + Protobuf (HTTP/2 + TLS 1.3)** and **HTTP/1.1 + JSON/SSE (TLS 1.3)** over a real physical switched LAN.

## Environment & Statistical Controls (`2026-12-19T07:48:54Z`)

- **Topology:** Cross-node physical switched LAN — ARM64 client host → x86_64 server host (identical CPU-only pod specs: `2–4 vCPU`, `1–2 GiB RAM`, `GOMAXPROCS=4`, zero GPU touch).
- **Physical Switched LAN TCP RTT Floor (`500` pings):** `p50 = 759.8 µs`, `p99 = 1,426.4 µs`.
- **Software Stack:** `go1.27.1`, `zap-proto.io/go v1.9.9` (`9e1af9cd`), `google.golang.org/grpc v1.86.0`, `google.golang.org/protobuf v1.36.12`, `HdrHistogram-go v1.4.0`.
- **Statistical Rigor:** `500 ms` warmup discard + **5 repeated trials** (`1,500 ms` each); `Student-t 95% CI (n=5, df=4, t=2.7764)`; thread-local HDR histograms; below-TLS TCP wire byte counters; client & server `MemStats` + `getrusage`.
- **Pure-PQ mTLS 1.3 Security Gate (`6 / 6 PASS`):** `TLS 1.3` · `MLKEM1024` · `TLS_AES_128_GCM_SHA256` · `peer=ML-DSA-65` · `local=ML-DSA-65` · `classical downgrade rejected=true`.

## Headline Cross-Node Comparison (ZAP `v1.9.9` Pure-PQ vs. gRPC Service Mesh vs. HTTP/1.1 JSON/SSE)

| Workload / Metric | ZAP `v1.9.8` (Pure-PQ) | **ZAP `v1.9.9` (Pure-PQ mTLS 1.3)** | gRPC + Protobuf (H2 + TLS 1.3) | HTTP/1.1 + JSON/SSE (TLS 1.3) | `v1.9.9` Advantage |
|---|---:|---:|---:|---:|---|
| **AI Stream `C=256` (tok/s / TTFT p50)** | `30,966` / `11.42 ms` | **`2,428,165`** / **`13.99 ms`** | `681,200` / `85.90 ms` | `403,872` / `109.54 ms` | **`3.56×` vs gRPC · `6.01×` vs SSE · `6.14×` faster TTFT** (`78.4×` vs `v1.9.8`) |
| **AI Stream `C=256` Server Heap / GC (per 1M tok)** | `2.4 MB` / `0 µs` | **`2.1 MB`** (`2.07 MB`) / **`0.0 µs`** | `239.9 MB` / `3.92 ms` | `129.9 MB` / `0.84 ms` | **`114×` (`116×` exact) less server heap · `0 µs` GC · `3.06×` less CPU (`1.33 s` vs `4.06 s`)** |
| **AI Stream `C=64` (tok/s / TTFT p50)** | `29,319` / `3.876 ms` | **`2,203,536`** / **`3.468 ms`** | `777,411` / `18.73 ms` | `271,648` / `43.47 ms` | **`2.83×` vs gRPC · `8.11×` vs SSE · `5.40×` faster TTFT** |
| **AI Stream `C=24` (tok/s / TTFT p50)** | `26,976` / `2.085 ms` | **`1,641,156`** / **`2.353 ms`** | `724,424` / `6.617 ms` | `178,576` / `25.36 ms` | **`2.27×` vs gRPC · `9.19×` vs SSE · `2.81×` faster TTFT** |
| **AI Stream `C=1` (tok/s / TTFT p50)** | `27,475` / `830.3 µs` | **`23,623`** / **`879.3 µs`** | `126,928` / `1.391 ms` | `22,838` / `1.053 ms` | **`1.58×` faster TTFT vs gRPC** (`107×` less server heap) |
| **Unary `64 B` `C=128` (RPS / p99 / p99.9)** | `14,743` / `19.2 ms` / `41.4 ms` | **`79,850`** / **`3.35 ms`** / **`4.19 ms`** | `52,911` / `6.12 ms` / `38.4 ms` | `44,719` / `8.64 ms` / `15.3 ms` | **`1.51×` vs gRPC · `9.16×` lower p99.9 · `80×` less srv heap** |
| **Unary `64 B` `C=32` (RPS / p99)** | `10,862` / `10.78 ms` | **`23,473`** / **`3.03 ms`** | `16,158` / `10.35 ms` | `18,163` / `6.35 ms` | **`1.45×` vs gRPC · `3.42×` lower p99 · `0 µs` GC** |
| **Unary `64 B` `C=1` (p50 / RPS)** | `772 µs` / `1,209` | **`809.6 µs`** / **`1,104`** | `872 µs` / `1,024` | `895 µs` / `962` | **`50 µs` above physical LAN RTT floor · `0 µs` GC** |
| **Unary `64 KB` `C=128` (RPS / MB/s / p99)** | `1,125` / `140.6` / `162 ms` | **`1,598`** / **`199.8`** / **`89.6 ms`** | `762` / `95.2` / `263 ms` | `935` / `116.9` / `343 ms` | **`2.10×` vs gRPC · `2.94×` lower p99 · `0 µs` GC** |
| **Unary `1 MB` `C=128` (RPS / MB/s / p99)** | `98.6` / `197.3` / `1.39 s` | **`86.6`** / **`173.2`** / **`1.90 s`** | `64.0` / `127.9` / `2.67 s` | `49.4` / `98.8` / `3.57 s` | **`1.35×` vs gRPC · `1.75×` vs HTTP/1.1 · `181×` less srv heap** |
| **Open-Loop `64 B` `40k RPS` (p50 / achieved / GC)** | *(saturated @ 14.2k)* | **`1.41 ms`** / **`39,298`** (`0` drop) / **`0.19 ms`** | `1.64 ms` / `39,142` (`0` drop) / `20.32 ms` | *(below 40k cap)* | **Beats gRPC p50 with `107×` lower GC pause & `80×` less srv heap** |
| **Open-Loop `64 B` `21k RPS` (p50 / p99 / drops)** | `352.9 ms` / `635 ms` / `12,921` | **`1.44 ms`** / **`27.0 ms`** / **`0`** | `1.65 ms` / `33.9 ms` / `0` | `16.50 ms` / `74.1 ms` / `0` | **Zero drops · beats gRPC p50 & p99 · `150×` lower GC** |
| **Open-Loop `64 B` `11k RPS` (p50 / drops / GC)** | `17.40 ms` / `0` / `0 µs` | **`1.12 ms`** / **`0`** / **`0 µs`** | `1.41 ms` / `0` / `3.4 ms` | `103.7 ms` / `0` / `1.8 ms` | **Beats gRPC & `92×` faster than HTTP/1.1 · `0 µs` GC** |

## Detailed `v1.9.9` Unary Sweep (5 Trials ± 95% CI)

| Payload | C | RPS (mean ± 95% CI) | Logical MB/s | p50 | p95 | p99 | p99.9 | p99.99 (merged) | Wire B/op | Server B/op (allocs) | Server GC Pause |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| `64 B` | 1 | `1,103.5 ± 132.6` | `0.1` | `809.6 µs` | `1.609 ms` | `2.485 ms` | `3.385 ms` | `5.362 ms` | `262` | `53` (`1.0`) | `0.0 µs` |
| `64 B` | 32 | `23,472.7 ± 1,744.8` | `2.9` | `1.255 ms` | `1.882 ms` | `3.030 ms` | `4.531 ms` | `124.91 ms` | `225` | `48` (`1.0`) | `0.0 µs` |
| `64 B` | 128 | `79,849.7 ± 7,490.0` | `9.7` | `1.498 ms` | `2.510 ms` | `3.350 ms` | `4.192 ms` | `6.717 ms` | `222` | `49` (`1.0`) | `367.9 µs` |
| `64 KB` | 128 | `1,598.2 ± 37.7` | `199.8` | `76.65 ms` | `87.06 ms` | `89.61 ms` | `113.12 ms` | `137.23 ms` | `131,382` | `104` (`1.0`) | `0.0 µs` |
| `1 MB` | 128 | `86.6 ± 23.8` | `173.2` | `1,342.60 ms` | `1,876.11 ms` | `1,899.39 ms` | `1,910.30 ms` | `3,219.13 ms` | `2,100,102` | `7,792` (`1.1`) | `28.9 µs` |

## Detailed `v1.9.9` AI Token-Streaming Sweep (`256` Tokens/Stream, 5 Trials ± 95% CI)

| Agents (C) | Aggregate Tokens/sec (mean ± 95% CI) | vs. gRPC | vs. HTTP/1.1 SSE | TTFT p50 | TTFT p99 | ITL p50 | ITL p99 | Wire B/tok | Server CPU / 1M tok | Server Heap / 1M tok | Server GC Pause |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| `1` | `23,623 ± 1,620` | `0.19×` | `1.03×` | `879.3 µs` | `3.949 ms` | `0.1 µs` | `574.1 µs` | `59.9` | `37.56 s` | `2.3 MB` | `0.0 µs` |
| `24` | **`1,641,156 ± 216,968`** | **`2.27×`** | **`9.19×`** | `2.353 ms` | `7.622 ms` | `0.1 µs` | `75.0 µs` | `38.1` | `1.55 s` | `2.0 MB` | `20.6 µs` |
| `64` | **`2,203,536 ± 307,111`** | **`2.83×`** | **`8.11×`** | `3.468 ms` | `11.86 ms` | `0.1 µs` | `358.6 µs` | `38.2` | `1.44 s` | `2.1 MB` | `0.0 µs` |
| `256` | **`2,428,165 ± 183,437`** | **`3.56×`** | **`6.01×`** | `13.99 ms` | `50.24 ms` | `0.1 µs` | `1.407 ms` | `38.1` | `1.33 s` | `2.1 MB` | `0.0 µs` |

*Note on `C=1` AI streaming: gRPC pipelines all 256 tokens across HTTP/2 flow-control windows on a single stream (`126.9k tok/s` vs ZAP's `23.6k tok/s` at `C=1`), while ZAP delivers `1.58×` faster TTFT (`879 µs` vs `1.391 ms`) and pulls ahead sharply from `C=24` (`2.27×`) through `C=256` (`3.56×`) via leader-follower `writeLoop` coalescing with `114×` less server heap.*
