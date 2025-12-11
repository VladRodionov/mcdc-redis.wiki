# Internal Training and Reservoir Sampling

MC/DC uses **online sampling and background dictionary training** to build high‑quality Zstandard dictionaries without blocking Redis/Valkey request processing.

Training is fully asynchronous and designed to be **low‑overhead, non‑blocking, and bounded in memory**.

---

## Overview

1. **Client writes** flow normally through Redis/Valkey.
2. When training is active, selected values are **sampled online** and added to a bounded reservoir.
3. A background **trainer thread** periodically checks whether the sampling window has completed.
4. Once complete, the trainer builds a Zstd dictionary from the reservoir and installs it atomically.

At no point does MC/DC block client commands or require a stop‑the‑world phase.

---

## Reservoir Sampling Algorithm

MC/DC uses a **time‑bounded reservoir sampling algorithm** derived from classic *Algorithm R*, adapted for:

- **Byte‑bounded capacity** (not item‑count bounded)
- **Thread‑safe, non‑blocking inserts**
- **Streaming workloads with unknown size distribution**

### Key properties

- The reservoir has a **maximum byte budget**, not a fixed number of samples.
- Sampling proceeds in two phases:
  1. **Warm‑up (fill phase)**
  2. **Reservoir (replacement phase)**

---

### Phase 1: Warm‑Up (Fill)

- Samples are appended sequentially.
- Sampling continues until **either**:
  - the byte budget is reached, or
  - the maximum slot limit is reached (safety cap only).

When either limit is hit:

- The reservoir is **frozen**.
- The current number of stored samples becomes the fixed reservoir size `k`.

No evictions occur during warm‑up.

---

### Phase 2: Reservoir Mode (Algorithm R)

Once frozen, MC/DC applies classic reservoir replacement logic:

- Let `i` be the total number of items seen so far.
- Let `k` be the frozen reservoir size.
- Each new candidate is accepted with probability:

```
P = k / i
```

- If accepted, a **uniform random slot in [0, k)** is replaced.
- If rejected, the sample is discarded.

This ensures that **every value observed during the training window has equal probability of being included**, regardless of arrival time.

---

### Why Byte‑Bounded Reservoirs

Using a fixed number of samples is unsafe for real workloads:

- Item sizes vary widely.
- A fixed slot count can easily exceed memory budgets.

MC/DC instead:

- Freezes the reservoir **once the byte limit is first reached**.
- Performs **only replacements**, never growth or eviction beyond that point.

This keeps memory usage stable while preserving statistical correctness.

---

## Training Completion

A sampling session is considered **ready** when:

- At least one sample was collected, **and**
- The configured training time window has elapsed

Dictionary training never starts early, even if the reservoir fills quickly. This guarantees that **all data observed during the window participates fairly in sampling**.

---

## Configuration Parameters

### `training_window_duration`

- **Type:** duration (accepted formats: seconds, minutes (example: 10m), hours (example: 5h)
- **Meaning:** length of time a training session remains active

Behavior:

- Sampling starts when training is enabled.
- Sampling stops strictly after the window expires.
- Dictionary training begins only after the window ends.

A longer window increases sample diversity but delays dictionary availability.
> Note: if your workload experience periodic patterns use period duration to collect all the relevant samples

---

### `sample_p`

- **Type:** probability in range `(0.0, 1.0]`
- **Meaning:** Bernoulli pre‑filter applied *before* reservoir insertion

Behavior:

- Each candidate value is first accepted with probability `sample_p`.
- Accepted candidates are then processed by the reservoir algorithm.

Purpose:

- Reduce CPU and allocation pressure on extremely write‑heavy workloads.
- Control sampling rate without affecting correctness of reservoir selection.

Setting `sample_p = 1.0` disables pre‑filtering.

### `min_training_size`

**Type:** bytes  \
**Default:** `0` (auto-calculated)

`min_training_size` defines the **minimum amount of sampled data (in bytes)** that must be collected before MC/DC allows dictionary training to start.

It acts as a **safety floor** to prevent training a Zstd dictionary from an insufficient or unrepresentative sample set.

Training will not begin until **both** conditions are met:

1. The reservoir sampling window has completed (`training_window_duration` expired), and
2. The total size of samples in the reservoir is **≥ `min_training_size`**.

---

Default Behavior (`min_training_size = 0`)

When `min_training_size` is set to `0`, MC/DC computes it automatically using the following rule:

```
min_training_size = max(dict_size × 100, 100 MB)
```

Where:

- `dict_size` is the configured Zstd dictionary size
- The `×100` factor follows Zstd’s recommended heuristic for stable dictionary training
- `100 MB` is a hard lower bound to avoid under-training with very small dictionaries

This ensures:

- Sufficient statistical coverage of the dataset
- Stable dictionary quality across heterogeneous workloads
- Predictable compression behavior

---

Purpose

- Too small a training set leads to **overfitting** and poor compression
- Too early training amplifies sampling bias
- Enforcing a minimum size ensures dictionaries reflect **actual workload diversity**, not transient traffic

`min_training_size` therefore complements `training_window_duration`:

- **Time** controls *when* sampling stops
- **Size** controls *whether* training is allowed

Both must be satisfied before dictionary generation begins.

---

When to Override

You may want to set `min_training_size` explicitly if:

- Your dataset has very large values (e.g. multi-KB blobs)
- You want faster retraining cycles with acceptable quality loss
- You operate in memory-constrained environments

Otherwise, the default auto-calculated value is recommended.


---

## Guarantees

- **Non‑blocking:** sampling never blocks client threads
- **Bounded memory:** reservoir size is strictly limited by byte budget
- **Fairness:** every value in the window has equal selection probability
- **Deterministic lifecycle:** no hidden evictions or mid‑window training

---

This design allows MC/DC to build **high‑quality, workload‑specific dictionaries** while remaining safe for production Redis/Valkey deployments.

