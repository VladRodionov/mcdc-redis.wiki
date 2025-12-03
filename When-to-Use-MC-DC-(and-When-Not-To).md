# When to Use MC/DC (and When Not To)

## Overview
MC/DC (Memcached/Redis Dictionary Compression) trades a small amount of CPU for **significantly reduced memory usage**—often 2× or more—by applying dictionary‑based compression to cache values.

It is **not** a universal performance booster. Its value is clearest when memory is the main bottleneck.

This guide summarizes which workloads benefit most from MC/DC, and which ones probably should not use it.

---

## Great Fit: When You Should Use MC/DC

### **1. Your cache is RAM‑bound (not CPU‑bound)**
Most large caches hit **memory limits** long before they hit CPU limits. If your main constraint is memory (e.g., cost of RAM, number of Redis nodes, cluster size), MC/DC is an excellent match.

> If storing more data per node matters more than raw per‑core QPS, MC/DC helps.

### 2. Your data is highly compressible

MC/DC delivers the biggest gains with:
- JSON documents
- DB query results
- Feature-store / ML metadata
- Search metadata
- User/session objects
- Text-heavy structures
- Repetitive keys or structured logs

Real membench results show that on compressible datasets, Redis+MC/DC achieves:
- **250K–900K reads/sec** (per M1 CPU core)
- **110K–500K writes/sec**

In Async mode, for batched Read/Write operations:

- **600K–1.1M reads/sec** (per M1 CPU core)
- **250K–620K writes/sec**

while cutting memory by **30–70%+** depending on dataset.

### 3. Your per-node throughput is < 100K ops/sec
This describes the majority of real-world Redis deployments.

If your node handles:
- **30K–50K ops/sec** → MC/DC overhead is negligible.
- **~100K ops/sec** → MC/DC is still a net win if data is compressible.

Because compression increases cache capacity, MC/DC often **reduces replication pressure**, **reduces cache churn**, and can **avoid re-sharding events**.

### 4. You want to reduce infrastructure cost

Common outcomes:
- Cut node count by ~2×
- Fit entire dataset into memory on fewer machines
- Reduce cloud RAM spend
- Run smaller node sizes

For cloud environments (AWS, GCP, Azure), RAM is expensive—and MC/DC helps a lot.

---

## Probably Not a Fit: When You Should *Not* Use MC/DC

### 1. You run a CPU‑bound cache
If you regularly push:
- **> 300K–500K ops/sec per core** (especially writes)
- **> 1M ops/sec per node**

then MC/DC’s compression work may become a throughput bottleneck.

### 2. Your values are small (< 32 bytes)

MC/DC intentionally does **not** compress:
- integers stored as strings
- short flags
- counters, INCR/DECR workloads
- bitmaps created by SETBIT

These workloads do not benefit from compression and MC/DC will detect and bypass them.

### 3. Your dataset is already non-compressible

Binary blobs, encrypted data, images, hashes of hashes → MC/DC provides little value.

### 4. You application is write heavy

MC/DC module was designed for read-heavy applications. 

---

## Real-World Performance Snapshot
Using [**membench**](https://www.github.com/carrotdata/membench) (9 datasets, avg sizes from 76B to ~3.5KB):

### **Redis (baseline)**
- Reads: **1.7×–4× faster** than Redis+MC/DC
- Writes: **2×–7× faster**

> Note: MC/DC Async mode reduces this gap by at least 2x

### **Redis + MC/DC module**
- Reads: **250K–900K ops/sec**
- Writes: **110K–500K ops/sec**

In Async mode, for batched Read/Write operations:

- Reads: **600K–1.1M ops/sec** (per M1 CPU core)
- Writes: **250K–620K ops/sec**

MC/DC is implemented as a Redis **module**, not a fork, so some additional overhead is unavoidable—but manageable.

---

## Bottom Line
> If your workload is **RAM-bound**, **compressible**, and typically **under 100K ops/sec per node**, MC/DC will likely reduce costs and increase logical cache capacity.

> Even at 100–200K ops/sec, MC/DC remains attractive for highly compressible datasets.

> Above ~300K ops/sec per core, you trade too much CPU for memory unless compression ratios are exceptional.

---
