# Redis Memory Usage: Client‑Side Zstd vs Redis + MC/DC

The following table compares dataset memory usage (in GB) across nine [**membench**](https://www.github.com/carrotdata/membench) datasets when compressed using:

- **Redis 7.2.5 with client‑side Zstd compression** (application compresses values before sending them to Redis)
- **Redis 7.2.5 with MC/DC module** (server‑side dictionary compression with prefix‑based namespaces)

## Memory Usage Comparison

| Dataset | Redis + Zstd (GB) | Redis + MC/DC (GB) | Reduction | Improvement |
|---------|---------------------|----------------------|------------|--------------|
| amazon  | 2.31 | 1.73 | **0.58 GB** | **25% less memory** |
| airbnb  | 5.15 | 2.50 | **2.65 GB** | **51% less memory** |
| arxiv   | 5.36 | 3.20 | **2.16 GB** | **40% less memory** |
| dblp    | 1.89 | 1.07 | **0.82 GB** | **43% less memory** |
| github  | 1.85 | 0.86 | **0.99 GB** | **53% less memory** |
| ohio    | 3.63 | 2.60 | **1.03 GB** | **28% less memory** |
| reddit  | 7.70 | 2.10 | **5.60 GB** | **73% less memory** |
| spotify | 2.48 | 1.10 | **1.38 GB** | **56% less memory** |
| twitter | 6.75 | 3.20 | **3.55 GB** | **53% less memory** |

## Analysis

### 1. **MC/DC dramatically outperforms client‑side Zstd compression**
Even though both approaches rely on Zstandard, MC/DC consistently uses **25–75% less memory** than client‑side Zstd. This happens because:

- Client‑side compression is **per‑value**, missing cross‑value redundancy.
- MC/DC trains **dictionary per namespace**, capturing common substrings across millions of objects.
- MC/DC encodes each value with a **2‑byte dict ID prefix** + a Zstd dictionary frame, giving far better density.

### 2. **Datasets with high structural similarity see massive gains**
Datasets such as **reddit**, **airbnb**, **github**, and **spotify** show **50–75% memory reduction**. These are workloads where:

- Keys share similar JSON/Text structures.
- Many values contain overlapping fields or templates.
- Dictionary‑based coding captures long repeated sequences extremely well.

### 3. **Even compact datasets benefit**
Small, moderately repetitive datasets like **ohio** and **dblp** still see **25–45% savings**, despite values being short (100 - 300 bytes).

### 4. **Real‑world implication**
If your workload is **memory‑bound**, MC/DC effectively:

- Doubles or triples dataset capacity per Redis node.
- Lowers cost per GB of RAM drastically.
- Reduces cluster size / shard count.
- Improves read latency for very large datasets (better cache locality).

### 5. **CPU tradeoff is usually acceptable**
Based on [**membench**](https://www.github.com/carrotdata/membench) benchmarks:

- Redis + MC/DC handles **250–800K reads/sec** and **110–500K writes/sec** per M1 core (5 years old tech).
- With modern x86/ARM cloud CPUs, this translates to **400K–1.2M RPS/core** depending on workload.

For caching workloads below **100K RPS per node** (the vast majority of cache deployments), the memory savings far outweigh the CPU overhead.

## Summary

MC/DC gives **dramatically better memory density** than client‑side Zstd compression because it leverages dictionary compression across the entire keyspace, not per individual value. Across diverse datasets, MC/DC cuts memory use by almost **75%**, enabling:

- higher cache hit ratios,
- fewer nodes,
- lower cloud bills,
- larger datasets per instance.

If memory is your bottleneck—and it almost always is in Redis—MC/DC module provides a **meaningful, measurable, and operationally simple** improvement.
