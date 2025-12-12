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
min_training_size = dict_size × 100
```

Where:

- `dict_size` is the configured Zstd dictionary size
- The `×100` factor follows Zstd’s recommended heuristic for stable dictionary training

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

# External Training

External training is the **operator-controlled** workflow for building and distributing Zstd dictionaries **outside** of the MC/DC runtime. It’s the recommended path for:

- Redis/Valkey **Cluster** deployments (cluster-safe ID/metadata handling)
- Controlled rollouts (stage → canary → prod)
- Reproducible dictionaries (same input corpus → same output dict)
- Environments where you don’t want MC/DC to retain training samples in memory

At a high level:

1. **Collect sample data** (via `mcdc.sampler`, or from an RDB snapshot / replay)
2. **Train dictionary** offline (e.g., `zstd --train` or your own trainer)
3. **Create a manifest** for the dictionary (required)
4. **Distribute dict + manifest** to every node
5. **Reload** dictionaries on each node (`mcdc.reload`)

---

## Manifest files (required)

A **manifest** is a small `.mf` metadata file that MC/DC uses to discover and load dictionaries.

The manifest must be created and distributed **together with** the dictionary file to **every node** where MC/DC should use it.

### Example manifest

```ini
dict_file = arxiv.dict
namespaces = arxiv:
created = 2025-10-13T04:16:52Z
level = 3
id = 6
```

### Fields

- `dict_file` — dictionary filename (relative to the configured dictionary directory)
- `namespaces` — comma-separated list of namespace prefixes this dictionary applies to (e.g., `arxiv:`)
- `created` — RFC3339 timestamp
- `level` — compression level that was intended for this dictionary (informational / compatibility)
- `id` — dictionary ID handling (see below)

> Operational rule: **dict + manifest must be present on every node** (including replicas) before you reload. If you run Cluster, this is part of deployment.

---

## Dictionary ID control (two supported options)

External training also means **you control dictionary IDs**. MC/DC supports two patterns:

### Option 1: Let MC/DC assign the ID (manifest `id` omitted or `0`)

If `id` is omitted or set to `0`, MC/DC treats the dictionary as **externally trained but runtime-assigned**.

- Pros: simplest operational flow
- Cons: **not Cluster-safe by default** unless all nodes end up with a consistent assignment (this usually requires a shared registry / identical state)

Recommended usage:
- Single node / Replica + Sentinel
- Experiments
- Non-cluster deployments

### Option 2: You assign the ID externally (manifest `id = N`)

You pick and manage dictionary IDs **outside** MC/DC, and write the chosen `id` into each manifest.

- Pros: **Cluster-safe** (IDs are stable and consistent across nodes)
- Cons: requires an operator-managed registry / allocation policy

Recommended usage:
- Redis/Valkey **Cluster**
- Fleet deployments where dictionaries are promoted through environments
- Any setup where reproducibility and deterministic ID mapping matters

---

## Collecting training data

### A) Using `mcdc.sampler`

`mcdc.sampler` is designed to **export representative samples** from live traffic (or from stored keys) into MC/DC’s sample file format.

Typical workflow:

1. Enable sampling for the namespaces you care about
2. Run workload (or replay traffic)
3. Export samples to a file
4. Train dictionary externally

> Exact flags/options depend on your current implementation, but the goal is always the same: emit a file containing many `(key,value)` pairs suitable for `zstd --train`.

### B) Using RDB snapshots (alternative)

Another way to build a training corpus is to:

- Take an **RDB snapshot** (or use an existing one)
- Extract keys/values for selected namespaces
- Emit them in the same training sample format (or directly as `zstd --train` input)

This is useful when:

- You can’t (or don’t want to) sample from production traffic
- You want a dictionary trained from a known dataset state
- You need deterministic, repeatable corpora

---

## Distributing dictionaries to nodes

In external training, distribution is your responsibility:

- Copy `<dict>.dict` and `<dict>.mf` into the configured dictionary directory on **every node**
- Ensure permissions allow the Redis/Valkey process to read them
- Keep file names exactly as referenced by `dict_file`

For Cluster:

- Distribute to **all masters and replicas**
- Use **externally assigned IDs** (Option 2) to avoid ID drift

---

## Reloading dictionaries (`mcdc.reload`)

After distributing dict + manifest files, reload dictionaries so the runtime picks them up.

### Usage

- Plain text:

```bash
redis-cli mcdc.reload
```

- JSON output:

```bash
redis-cli mcdc.reload json
```

Expected behavior:

- MC/DC scans the dictionary directory for manifest files
- Loads manifests and their referenced dictionaries
- Updates the in-memory dictionary table used for compression

> In Cluster, you run `mcdc.reload` on **each node** (or via orchestration).

---

## Notes for Cluster support

For Cluster-safe operation, external training is the path forward because it enables:

- **Cluster-safe dictionary IDs** (operator-assigned)
- **Cluster-safe metadata keys / registries** (external registry pattern)
- Deterministic rollouts and rollback

A minimal experimental Cluster workflow today is:

- External training
- External ID assignment
- Manual distribution (dict + manifest)
- Manual reload on all nodes


