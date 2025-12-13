## Current Status

MC/DC is fully supported on **standalone Redis/Valkey** and **primary–replica setups**.

Cluster support is **experimental** because the MC/DC dictionary engine requires:

- Cluster-safe dictionary IDs
- Cluster-safe metadata keys
- Synchronized dictionary distribution across nodes

Redis Cluster provides no native per-cluster shared metadata storage. Therefore MC/DC must rely on an **external dictionary registry** to coordinate IDs and metadata safely across hash slots.

## Running MC/DC on Redis/Valkey Cluster (Experimental)

Although not officially supported, **you can run MC/DC in Cluster today** if you use the following constraints:

### 1. **External Dictionary Registry**

You must provide an external component that handles:

- Global dictionary ID allocation  
- Namespace → dictionary ID mapping  
- Dictionary & manifest storage  
- Training data collection

This registry replaces MC/DC’s internal dictionary coordination, which cannot operate safely in a sharded environment.

### 2. **External Dictionary Training**

Because Cluster doesn't allow MC/DC to sample data across slots, you must:

- Train dictionaries externally (offline or online)
- Publish updated dictionaries into the registry

### 3. **Manual Dictionary Distribution**

You must copy dictionaries and manifests manually (or via script) to each Cluster node before compressed values appear on those nodes.
Until MC/DC provides a dedicated Cluster distribution mechanism, this is required.

### 4. **MC/DC Local Compression**

Once a dictionary is inserted manually into each node:

- MC/DC fully compresses values locally
- GET/SET/HSET/HGET/async commands behave normally
- Nodes operate independently with their local dictionaries

Read more about External Dictionary Training here: [External Training](https://github.com/VladRodionov/mcdc-redis/wiki/Dictionary-Training#external-training).

This architecture solves all core problems for reliable Cluster support:

- Cluster-safe dictionary IDs. The registry assigns unique IDs without relying on Redis keyspace coordination.
- Cluster-safe metadata keys. Dictionary metadata lives *outside* the cluster, avoiding slot-move issues entirely.
- No cross-slot communication. MC/DC runs cleanly inside each node without requiring cross-node calls.
- Supports Redis, Valkey, Memcached clusters the same way. The design is generic.

---

## Roadmap for Full Cluster Support

The planned full implementation will include:

1. **Cluster-aware dictionary loaders**  
   Automatic boot-time hydration from the registry.

2. **Failover-safe dictionary rehydration**  
   When a replica becomes primary, it pulls its dictionary from the registry.

3. **Background metadata sync**  
   Nodes periodically reconcile dictionary manifests with the registry.

---

## Summary

- **Standalone and HA Replicated Redis/Valkey = fully supported**  
- **Cluster = experimental**, but **usable today** with:
  - External dictionary registry  
  - External training  
  - Manual (or script-driven) dictionary distribution  

This provides a workable path for early adopters while we finalize full Cluster support.
