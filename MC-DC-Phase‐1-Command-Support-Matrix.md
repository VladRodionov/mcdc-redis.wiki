
This document describes **exactly which Redis/Valkey commands MC/DC supports in Phase 1**, how each command behaves under dictionary compression, and any constraints or special handling.

Phase 1 supports **Strings and Hashes** with transparent Zstd dictionary compression.

MC/DC stores values as:

```
[2‑byte dictID][zstd frame]
```

Where:
- `dictID = 0` → **raw Zstd compression** (no dictionary)
- `dictID > 0` → dictionary‑based compression for the key's namespace

Namespaces are determined by **key prefix**.

---

## 1. Supported As‑Is (no need to inspect the value)
These commands work natively because they do not decode or mutate values.

### Key lifetime / housekeeping
- `EXPIRE`, `PEXPIRE`, `EXPIREAT`, `PEXPIREAT`, `PERSIST`
- `TTL`, `PTTL`, `EXPIRETIME`, `PEXPIRETIME`
- `DEL`, `UNLINK`
- `EXISTS`, `TOUCH`
- `RANDOMKEY`
- `TYPE`, `OBJECT` (encoding will show standard Redis types)
- `FLUSHDB`, `FLUSHALL`

### Transactions / Lua / Functions
Work automatically because the underlying commands are filtered:
- `MULTI`, `EXEC`, `DISCARD`, `WATCH`, `UNWATCH`
- `EVAL`, `EVALSHA`, `FUNCTION`, `FCALL`

No special module logic required.

---

## 2. Fully Supported (Decode → Operate → Encode)
These commands define Phase‑1
functionality.

### **2.1 String Reads**
MC/DC decompresses values transparently.
- `GET`
- `MGET`
- `GETEX` (all modifiers supported)
- `GETDEL`
- `STRLEN`

### **2.2 String Writes**
MC/DC recompresses the value before storing.
- `SET` with all flags:
  - `EX|PX|EXAT|PXAT|NX|XX|KEEPTTL|GET`
- `MSET`
- `MSETNX`
- `SETNX`
- `PSETEX`
- `SETEX`
- `GETSET`

### **2.3 Numeric Operations**
Supported **without compression**, because MC/DC never compresses short numeric strings (<32 bytes):
- `INCR`, `DECR`
- `INCRBY`, `DECRBY`
- `INCRBYFLOAT`

Values remain raw Redis strings → behavior identical to Redis.

### **2.4 Hash Commands**
All implemented using decode/encode logic:
- `HGET`, `HSET`, `HSETNX`
- `HMGET`, `HMSET`
- `HGETEX`, `HSETEX`
- `HGETALL`, `HVALS`, `HSTRLEN`
- `HGETDEL`
- `HRANDFIELD`

All other Hash commands (except HSCAN) are supported as-is because they do not read or write values

---

## 3. Namespace‑Constrained Commands
These can move keys and therefore may cross namespaces.

### RENAME / RENAMENX / COPY
Supported when:
- Source and destination are in **the same namespace**, or
- Both keys are in the **`default` namespace`** (no prefix)

If namespaces differ:
The operation is **allowed**, but will produce a **read error** on next access, because the value uses a dictID that does not belong to the new namespace.

We do *not* block the command.

Phase 2 will implement automatic recompression for cross‑namespace moves.

---

## 4. Bitmap Support
MC/DC bypasses bitmap commands entirely.
Redis handles them natively.

Bitmaps work **correctly** if created with:
- `SETBIT`
- `SETRANGE`
- `mcdc.setraw`

All bitmap commands behave exactly like Redis:
- `GETBIT`, `SETBIT`
- `BITCOUNT`, `BITPOS`, `BITOP`
- `BITFIELD`, `BITFIELD_RO`

---
## 5. MIGRATE / RESTORE / DUMP
They **work as‑is** because:
- MC/DC stores binary payloads that Redis treats normally
- The RDB loader restores exactly what MC/DC wrote
- Replicas receive the already‑compressed value

No special handling is required.

---

## 6. Unsupported, but properly handled Commands

`APPEND` / `GETRANGE` / `SETRANGE` / `SUBSTR`

---

## 7. Unsupported in Phase 1 (Will Be Added Later)
Not implemented yet:
- `LCS`, `SCAN`, `HSCAN`

## 8. Edge‑Case Semantics
### **dictID semantics**
- `dictID = 0` → raw Zstd compression without dictionaries
- `dictID > 0` → dictionary namespace compression

### **Binary Transparency**
Raw values and MC/DC values are distinguished unambiguously by the dictID prefix & Zstd content size probe.

### **Replication / AOF**
Fully safe. Replicas receive the final compressed value.

### **Pipelining / WATCH / MULTI**
Supported automatically because the filter runs per command.

---