# Hanzo Cloud & ZAP Protocol Benchmark Results

- **Interactive Benchmark Portal:** <https://hanzo.ai/benchmarks>
- **18-Page Whitepaper (PDF):** <https://papers.hanzo.ai/pdfs/hanzo-vertical-agentic-cloud.pdf>

---

## Real-World Systems Benchmarks (`2026-12-19 UTC` — Cross-Host Switched LAN)

### 1. Hanzo Vertical Agentic Cloud (8 Pods, ZAP-Native) vs. 11-Container DIY OSS Stack

Full dataset & per-layer breakdown: **[`cloud/vertical-stack-vs-oss/README.md`](cloud/vertical-stack-vs-oss/README.md)** · Interactive sheet: <https://hanzo.ai/benchmarks/vertical-cloud-vs-oss>

Single `56 vCPU / 62 GiB` bare-metal x86_64 server, driven cross-host over switched LAN (`6,920` verified 8-layer turns, `442,880` verified SSE chunks, `907.0 MB` S3 bytes, `0` errors on both stacks; DIY OSS = Envoy + Keycloak + OpenFGA + Valkey + MinIO + Vault + LiteLLM + PG17 + NATS + ClickHouse + OTel):

| Metric | 11-Container DIY OSS Stack | **Hanzo Vertical ZAP Cloud (8 Pods)** | Measured Advantage |
|---|---:|---:|---:|
| Idle RAM (`kubectl top`) | `5,313 MiB` (`5.19 GiB`) | **`818 MiB` (`0.80 GiB`)** | **`6.50×` lower idle RAM** |
| Throughput Efficiency (Steady TPS / Mean GiB) | `5.49 TPS / GiB` | **`27.47 TPS / GiB`** | **`5.00×` higher TPS / GiB** |
| All-8-Layers `C=8` (TPS / p50 / p99) | `21.24` / `165.5 ms` / `4,048 ms` | **`51.51`** / **`129.6 ms`** / **`371.1 ms`** | **`2.43×` TPS · `10.91×` lower p99** |
| All-8-Layers `C=24` (Steady TPS / p50 / p95) | `30.95` mean / `597.8 ms` / `2,895 ms` | **`68.27` mean (`90.9` steady)** / **`228.1 ms`** / **`519.3 ms`** | **`2.21×` mean (`2.9×` steady) · `5.57×` lower p95** |
| AI Streaming Gateway (`L6b`, 64 SSE chunks) | `108.2–1,563.7 ms` p50 | **`31.8–469.1 ms` p50** | **`3.28×–5.39×` faster AI streaming** |
| 20-Turn Control-Plane Tax (`C=1` / `C=100`) | `15.84 ms` / `192.40 ms` (HTTP) · `15.37` / `176.18 ms` (gRPC) | **`2.72 ms` / `43.92 ms`** | **`4.31×–5.83×` faster · `17.6×–19.0×` less heap** |
| 4-Vector Security Red-Team Audit | `0 / 4 PASS` (LiteLLM `12×` OOMKill @ `2 GiB`) | **`4 / 4 PASS`** (`mlockall`, PQ TLS 1.3, default-deny egress) | **Full zero-trust secretless & PQ** |

### 2. Hanzo ZAP-Native Control & AI Streaming (`zap-proto.io/go v1.9.9` Pure-PQ mTLS 1.3) vs. gRPC Service Mesh & HTTP/1.1 JSON/SSE

Full dataset & Student-t 95% CI tables: **[`transport/zap-v199-crossnode/README.md`](transport/zap-v199-crossnode/README.md)** · Interactive sheet: <https://hanzo.ai/benchmarks/zap-pure-pq-transport>

Cross-node switched LAN (`ARM64 → x86_64`, `GOMAXPROCS=4`, `5` trials ± `95% CI`, `ML-KEM-1024 + ML-DSA-65`, `6/6` PQ gate):

| Workload | **ZAP `v1.9.9` (Pure-PQ mTLS 1.3)** | gRPC + Protobuf (H2 + TLS 1.3) | HTTP/1.1 + JSON/SSE (TLS 1.3) | Key Win |
|---|---:|---:|---:|---|
| AI Token Stream `C=256` (`256` tok/stream) | **`2,428,165 tok/s`** · **`13.99 ms` TTFT** | `681,200 tok/s` · `85.90 ms` TTFT | `403,872 tok/s` · `109.54 ms` TTFT | **`3.56×` vs gRPC · `6.01×` vs SSE · `6.14×` faster TTFT** |
| AI Stream `C=256` Server Heap / GC (per 1M tok) | **`2.1 MB`** · **`0.0 µs` GC** | `239.9 MB` · `3.92 ms` GC | `129.9 MB` · `0.84 ms` GC | **`114×` less server heap · `0 µs` GC** |
| Unary `64 B` `C=128` (RPS / p99.9) | **`79,850 RPS`** · **`4.19 ms` p99.9** | `52,911 RPS` · `38.4 ms` p99.9 | `44,719 RPS` · `15.3 ms` p99.9 | **`1.51×` RPS · `9.16×` lower p99.9** |
| Unary `64 KB` `C=128` (MB/s / p99) | **`199.8 MB/s`** · **`89.6 ms` p99** | `95.2 MB/s` · `263 ms` p99 | `116.9 MB/s` · `343 ms` p99 | **`2.10×` vs gRPC · `2.94×` lower p99 · `0 µs` GC** |
| Open-Loop `64 B` `40k RPS` (p50 / GC) | **`1.41 ms`** (`39,298` achieved, `0` drop) · **`0.19 ms` GC** | `1.64 ms` (`39,142` achieved, `0` drop) · `20.32 ms` GC | *(below 40k cap)* | **Beats gRPC p50 · `107×` lower GC pause** |

---

## Historical ZAP Serialization Microbenchmarks (`2026-01-26`)

**Test Date**: 2026-01-26
**Platform**: macOS (Apple M1 Max)
**Go Version**: 1.25.6
**Python Version**: 3.14.2

## Summary

| Benchmark | JSON/Protobuf | ZAP | Speedup |
|-----------|---------------|-----|---------|
| Tool call encode | 385ns | 18ns | **21x** |
| Tool call decode | 1.75µs | 31ns | **56x** |
| Passthrough (route) | 2.1µs | 3.2ns | **656x** |
| Batch 100 messages | 37µs | 1.8µs | **21x** |
| Warp message encode | 3.7µs | 53ns | **70x** |
| Warp message decode | 20µs | 82ns | **244x** |
| Consensus vote | 489ns | 0.34ns | **1,438x** |
| 1000 consensus votes | 421µs | 1.8µs | **234x** |
| State access | 707µs | 0.96ns | **736,458x** |
| Validator set (100) | 28µs | 284ns | **99x** |

## Memory Usage

| Scenario | Traditional | ZAP | Reduction |
|----------|-------------|-----|-----------|
| 100 MCP servers | 825 MB | 2.4 MB | **99.7%** |
| Per-call allocations | 17 allocs | 0-1 allocs | **94%** |
| Batch encoding | 30 KB/100 | 0 B/100 | **100%** |

## Detailed Results

### 1. Serialization (Go)

```
BenchmarkJSONEncode-10          3,235,096        385 ns/op      272 B/op    2 allocs/op
BenchmarkZAPEncode-10          69,055,804         18 ns/op        0 B/op    0 allocs/op
→ ZAP is 21x faster with 0 allocations

BenchmarkJSONDecode-10            683,106      1,746 ns/op      640 B/op   15 allocs/op
BenchmarkZAPDecode-10          37,405,141         31 ns/op       48 B/op    1 allocs/op
→ ZAP is 56x faster with 15x fewer allocations

BenchmarkJSONRoundTrip-10         569,278      2,142 ns/op      912 B/op   17 allocs/op
BenchmarkZAPRoundTrip-10       25,553,457         48 ns/op       48 B/op    1 allocs/op
→ ZAP is 45x faster round-trip

BenchmarkJSONPassthrough-10       570,098      2,122 ns/op      912 B/op   17 allocs/op
BenchmarkZAPPassthrough-10    374,389,666       3.22 ns/op        0 B/op    0 allocs/op
→ ZAP is 656x faster for message routing (no decode needed)

BenchmarkJSONBatch100-10           33,186     37,082 ns/op   30,414 B/op  300 allocs/op
BenchmarkZAPBatch100-10           670,838      1,803 ns/op        0 B/op    0 allocs/op
→ ZAP is 21x faster for batches, 100% memory reduction
```

### 2. Blockchain/Consensus (Go)

```
BenchmarkJSONWarpMessage-10        329,414      3,780 ns/op    4,194 B/op    2 allocs/op
BenchmarkZAPWarpMessage-10      22,857,050         53 ns/op        0 B/op    0 allocs/op
→ ZAP is 71x faster for cross-chain messages

BenchmarkJSONWarpDecode-10          58,445     20,517 ns/op    4,872 B/op   34 allocs/op
BenchmarkZAPWarpDecode-10       15,519,312         82 ns/op      240 B/op    1 allocs/op
→ ZAP is 250x faster for warp message decoding

BenchmarkJSONConsensusVote-10    2,532,585        489 ns/op      352 B/op    1 allocs/op
BenchmarkZAPConsensusVote-10 1,000,000,000       0.34 ns/op        0 B/op    0 allocs/op
→ ZAP is 1,438x faster for consensus votes

BenchmarkJSONConsensusVoteBatch1000-10     2,885   421,538 ns/op  349,710 B/op    2 allocs/op
BenchmarkZAPConsensusVoteBatch1000-10    668,045     1,805 ns/op        0 B/op    0 allocs/op
→ ZAP is 234x faster for batched attestations

BenchmarkJSONValidatorSet100-10     40,279    28,656 ns/op   24,662 B/op    2 allocs/op
BenchmarkZAPValidatorSet100-10   4,157,957       284 ns/op        0 B/op    0 allocs/op
→ ZAP is 101x faster for validator updates

BenchmarkJSONStateAccess-10          1,891   707,309 ns/op  459,787 B/op 11,011 allocs/op
BenchmarkZAPStateAccess-10   1,000,000,000      0.96 ns/op        0 B/op     0 allocs/op
→ ZAP is 736,458x faster for random state access (mmap simulation)
```

### 3. MCP Server Memory (Python)

```
📊 MEMORY OVERHEAD (100 MCP servers)
   Claude Code (100 processes): 825.1 MB
   Hanzo ZAP (1 router):        2.4 MB
   → ZAP uses 341.6x less memory (99.7% reduction)

📊 ENCODING (tool call message)
   JSON:  2.09µs (143 bytes)
   ZAP:   0.27µs (54 bytes)
   → ZAP is 7.7x faster, 62.2% smaller
```

### 4. Multi-Agent Orchestration (Python)

```
20 agents × 50 tool calls = 1000 total calls

⏱️  TOTAL ORCHESTRATION TIME
   JSON-RPC: 12.48ms
   ZAP:      6.21ms
   → ZAP is 2.0x faster

⚡ PER-CALL LATENCY
   JSON-RPC: 9.64µs
   ZAP:      3.56µs
   → ZAP is 2.7x faster

💾 MEMORY USAGE
   JSON-RPC: 0.48MB (allocations per call)
   ZAP:      64KB (shared arena)
   → ZAP uses 8x less memory
```

### 5. Distributed Inference (Python)

```
📊 KV Cache Shard Transfer (1MB)
   JSON: ~22.58ms (estimated)
   ZAP:  0.024ms
   → ZAP is ~926x faster

📊 Batch Prompt Encoding (32 prompts × 512 tokens)
   JSON: 4,049µs (203KB)
   ZAP:  20µs (64KB)
   → ZAP is 200x faster, 68% smaller

📊 Speculative Decode Verification (8 draft tokens)
   JSON: 5.46µs
   ZAP:  0.026µs
   → ZAP is 210x faster
```

## Key Takeaways

1. **Zero encoding overhead**: ZAP messages need no serialization because the wire format IS the memory format.

2. **Zero-copy passthrough**: Routing ZAP messages is 656x faster than JSON because no decode/re-encode is needed.

3. **Consensus-critical performance**: Single consensus votes encode in 0.34ns with ZAP vs 489ns with JSON (1,438x faster).

4. **Massive memory savings**: 100 MCP servers use 825MB with traditional architecture vs 2.4MB with ZAP routing (99.7% reduction).

5. **Arena allocation wins**: ZAP's arena allocator eliminates per-message heap allocation, improving both latency and memory fragmentation.

6. **Random access**: Memory-mapped ZAP files allow instant access to any field (0.96ns) vs full JSON parse (707µs).

## Running These Benchmarks

```bash
git clone https://github.com/zap-protocol/benchmarks
cd benchmarks
make setup
make bench
```

See [METHODOLOGY.md](METHODOLOGY.md) for detailed methodology.
