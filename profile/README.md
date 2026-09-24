<div align="center">

**Durable, replicated state — over the Redis protocol.**

Raft-replicated · Quorum-durable · Linearizable by default · RESP2

[Website](https://nexir.com) · [Benchmarks](https://nexir.com/docs/performance/) · [nexir-mvcc on crates.io](https://crates.io/crates/nexir-mvcc) · [API docs](https://docs.rs/nexir-mvcc)

</div>

---

Nexir is a distributed key-value store for state a process has to be able to
trust after a crash — agent checkpoints, run state, leases, idempotency keys.
Every acknowledged write is on disk on a majority of nodes before your code
moves on, reads are linearizable by default, and failures are named rather than
silent. It speaks RESP2, so existing Redis clients work; there is no new SDK.

**Status:** public beta, currently `0.1.0-beta.4`.

The command surface is a deliberately small scalar subset. There is no key
iteration (`SCAN`, `KEYS`), no hashes, lists, sets or streams, no transactions
and no atomicity across keys, and mutual TLS is the only client authentication.
[What Nexir does not do yet](https://nexir.com/docs/limitations/) lists every
current limit together with what to do instead. Beta data should be replaceable.

Nexir's own source is proprietary and the official binaries are free to use,
including in production; the MVCC core below is a separate project and is open
source.

## Open source

| Repository | What it is |
| --- | --- |
| [nexir-mvcc-core](https://github.com/nexirdb/nexir-mvcc-core) | Home of the **`nexir-mvcc`** crate: the deterministic MVCC engine at the core of Nexir — versioning, intents, guarded writes, atomic batches and history retention — released as a standalone Rust library you can put over your own storage backend. Dual-licensed MIT OR Apache-2.0. |

```bash
cargo add nexir-mvcc
```

---

<sub>© 2026 Qualiform Inc. Nexir and the Nexir logo are trademarks of Qualiform Inc.
Redis is a trademark of Redis Ltd.; Nexir is not affiliated with or endorsed by Redis Ltd.</sub>
