# MC/DC — Replication & Persistence Guarantees

MC/DC integrates deeply with Redis’s replication, failover, and persistence pathways. The design ensures:

> **Values are compressed exactly once—on the master—and replicated or persisted verbatim everywhere else.** There is never double-compression, header duplication, or corruption.

---

## Overview

MC/DC compresses values **only** when Redis is:

- operating as a **master**, **and**
- processing a **direct client write**.

All other contexts—including AOF replay, replication replay, and replica writes—store values **verbatim**.

This is determined using Redis module context flags:

| Flag                               | Meaning                                   |
| ---------------------------------- | ----------------------------------------- |
| `REDISMODULE_CTX_FLAGS_MASTER`     | Server is a master                        |
| `REDISMODULE_CTX_FLAGS_REPLICA`    | Server is a replica                       |
| `REDISMODULE_CTX_FLAGS_REPLICATED` | This command came from replication or AOF |

**MC/DC compresses if and only if:**

```text
(master == true) AND (replicated == false)
```

In all other cases:

```text
Store raw bytes exactly as provided.
```

---

# 🧩 Behavior in All Redis Modes

## Master → Replica Replication

Master stores:

```text
SET key <mcdc-blob>
```

Replication stream transmits that exact blob.

Replica receives:

```text
SET key <mcdc-blob>
```

MC/DC sees:

```text
REPLICA=1, REPLICATED=1 → do not compress
```

Replicas store a **bit-for-bit identical** value.

Reads automatically decompress.

---

## Client Writes on Replicas

If a replica accepts writes (misconfiguration or read-write mode):

```text
REPLICA=1, REPLICATED=0 → do not compress
```

Replica stores raw bytes unchanged. Reads still work due to MC/DC decode fallback.

---

## Failover (Replica → Master Promotion)

Redis updates role flags during promotion.

Next command on promoted node:

```text
MASTER=1, REPLICATED=0 → compress
```

There is **no race**: Redis flips the role before the first post-promotion command is processed.

---

## AOF Replay on Startup

AOF contains the exact commands previously executed:

```text
SET key <mcdc-blob>
```

During AOF loading:

```text
REPLICATED=1 → do not compress
```

MC/DC executes a plain `SET` with the already-compressed blob.

AOF restores perfectly with no double-compression.

---

## RDB Loading on Startup

RDB restores raw key/value pairs **without invoking module commands**.

Because MC/DC stores compressed values as **normal Redis strings**:

- Values are restored verbatim.
- MC/DC commands are not executed.
- Reads continue to work normally.

---

## Replica Full Synchronization (SYNC / PSYNC)

### Phase 1 — RDB bulk load

Identical to normal RDB load: Values restored unchanged.

### Phase 2 — Incremental replication stream

Commands like:

```text
SET key <mcdc-blob>
```

MC/DC detects:

```text
REPLICA=1, REPLICATED=1 → do not compress
```

Replica stores the exact blob sent from the master.

---

# Correctness Summary

MC/DC guarantees:

- **No double-compression ever**
- **Perfect bitwise consistency between master and replicas**
- **Correct behavior under Sentinel/Cluster failover**
- **Correct AOF replay**
- **Correct RDB restore**
- **Deterministic behavior under replication and resync**

### Compression happens once.

Everything else is replication or persistence of the exact same bytes.

