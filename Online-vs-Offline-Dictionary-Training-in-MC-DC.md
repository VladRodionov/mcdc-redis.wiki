# Online vs Offline Dictionary Training in MC/DC

## Overview

MC/DC supports two fundamentally different use cases:

1. **Cache-only namespaces (ephemeral, TTL‑bounded keys)**
2. **Persistent data namespaces (Redis as a datastore)**

These two environments have *completely different* requirements and constraints for compression and dictionary training. This document explains why online (real‑time) retraining is suitable for cache workloads but **not** for persistent data, and why offline training from RDB snapshots is the correct solution there.

---

## Cache‑Only Use Case: Online Training Works

For pure caching workloads:

- Keys are **non‑persistent**.
- Data **expires** via TTL or eviction.
- Data loss is acceptable.
- Value distributions often change over time.

### Why online training makes sense

- Recent traffic represents “current” data distribution.
- Reservoir or Bernoulli sampling can capture a good training set.
- Dictionaries can be trained periodically.
- Old dictionaries will naturally age out as cached keys expire.
- On‑read migration + background scanning are acceptable.
- Occasional decompression failure = a cache miss, which is fine.

### Summary

**Online periodic training is highly effective for caches**, where data is ephemeral and value distributions drift over time.

---

## Persistent Store Use Case: Online Training Fails

Redis is widely used as a persistent system:

- Keys may live for **months or years**.
- Data loss is unacceptable.
- Stored values represent a **mixture of old and new** distributions.

### The problem

Online training only sees **new** traffic.

A dictionary trained on recent samples will be:

- **Optimized for new data**, and
- **Suboptimal for old data**, sometimes dramatically so.

If you try to migrate old keys to the new dict:

- Compression ratio gets worse.
- CPU usage spikes.
- Latency increases.
- The dict is no longer representative of the data stored.

### The result

Periodic online retraining is **not appropriate** for persistent workloads. It biases the dictionary and leads to data encoded with a poor or mismatched model.

---

## Correct Approach for Persistent Data: Offline Training

For persistent namespaces, dictionary retraining should occur **offline**, using a dataset that represents *all* stored values.

### Recommended workflow

1. Take one or more **RDB snapshots**.
2. Extract values for the relevant namespaces.
3. Build a **representative training corpus** including:
   - old values
   - new values
   - long‑lived keys
   - frequently accessed keys
4. Run the Zstd trainer offline.
5. Deploy the resulting dictionary as the new version.
6. Optionally run a slow, background migration to re‑encode old data.

This guarantees that:

- The dictionary is trained on the **whole dataset**.
- Compression remains efficient for both old and new values.
- No portion of the dataset becomes “second‑class.”

### Online training may still be used **only once**

…at system bootstrap, before persistence accumulates. After that, retraining must be offline.

---

## Final Recommendation

### Cache‑only namespaces

✓ Use online training + periodic sampling\
✓ Allow automatic dictionary rotation\
✓ GC old dictionaries\
✓ On‑read migration OK\
✓ Occasional key deletion on decode error OK

### Persistent namespaces

✗ Do **not** use online periodic training\
✓ Retrain only offline from RDB snapshots\
✓ Keep dictionary versions stable\
✓ Migrate values slowly and probabilistically\
✓ Never GC a dict until fully retired (probabilistically safe)

---

## Bottom Line

**Online retraining only makes sense for ephemeral cache data.**\
For persistent Redis datasets, **offline retraining using RDB snapshots is the only correct approach**. This ensures that any new dictionary stays representative of *all* stored values — not just whatever happened to appear recently in traffic.

## Why Persistent-Data Support Matters

Redis is increasingly used for **semantic caching**, **feature stores**, and **LLM memory**, where stored objects are *persistent*, high‑value, and must remain readable indefinitely. MC/DC must therefore support safe, stable dictionary usage for non‑ephemeral workloads.

---

## 1. Semantic Caching (AI / ML Feature Stores)

In semantic caching, Redis stores a variety of persistent ML/AI artifacts:

- **User embeddings**
- **Item embeddings**
- **Feature vectors**
- **Model features or scores**
- **Precomputed inference outputs**
- **User prompts** (critical for RAG and model personalization)
- **Semantic annotations or tags**

These objects:

- are long‑lived
- must not be lost
- influence model accuracy, personalization, and recommendations

Semantic caching is not traditional caching — **it is a read‑heavy, ML-oriented data store**. If MC/DC compresses a value using a dictionary that is later GCed or missing on replicas, the system may:

- lose personalization
- mis-score recommendations
- break ranking pipelines
- cause costly recomputation

Persistent dictionary support is required.

---

## 2. LLM Memory (Long-Term AI Agent State)

LLM agents store long-lived memory in Redis:

- **Conversation history**
- **Extracted facts**
- **User profile + preferences**
- **Goals and plans**
- **Embeddings describing prior interactions**
- **User prompts and tool traces**

These values often have **no TTL** and act as durable state. Losing them breaks continuity:

- The agent may "forget" user details
- Episodic memory becomes corrupted
- Long-term personalization disappears
- The agent may contradict earlier statements

MC/DC must guarantee:

- Decoding always succeeds
- Dictionary versions remain available
- Recompression is safe and controlled
- No online dictionary rotation unless backed by complete offline training

---

## 3. Two Modes of Operation

### **Cache Mode** (ephemeral)
- Online training
- Dictionary rotation & GC allowed
- On-read migration
- Occasional recompression failure is tolerable

### **Persistent Mode** (datastore)
- No online training rotation
- Offline retraining from full RDB snapshot(s)
- Dictionary GC forbidden until fully retired
- Decompression failures must never happen

This dual-mode design ensures correctness across:

- Semantic caches
- ML feature stores
- Embedding databases
- LLM memory systems
- Hybrid inference caches

---
