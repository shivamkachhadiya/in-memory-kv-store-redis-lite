# In-Memory Key-Value Store (Redis-lite)

A multithreaded, sharded in-memory key-value store written in **C++20**, inspired by Redis. Speaks a simple text protocol over TCP, supports TTL-based expiry and LRU eviction, and scales across cores using **sharded locking**.

Benchmarked at **2.45M ops/sec** with a **6.3x throughput improvement** over a single global lock.

---

## Features

- **TCP server** (POSIX sockets) speaking a simple text protocol: `SET`, `GET`, `DEL`, `EXPIRE`
- **Concurrent clients** — thread-per-client, all sharing one store
- **Sharded locking** — the store is split into 16 independent shards, each with its own map, LRU list, and mutex; keys are routed by `hash(key) % 16`. Operations on different shards run fully in parallel.
- **TTL expiry** — both *lazy* (checked on access) and *active* (a background thread sweeps every shard once a second)
- **LRU eviction** — per-shard, O(1) move-to-front using `std::list` + an iterator stored in each entry
- **Thread-safe** throughout via `std::lock_guard` (RAII); a single `std::atomic<bool>` controls the cleanup thread

---

## Benchmark

8 threads, 800,000 operations (50% `SET`, 50% `GET`), measured directly against the store (no network):

| Metric | Single lock (1 shard) | Sharded (16 shards) | Improvement |
|---|---|---|---|
| Throughput | 388,349 ops/sec | **2,453,987 ops/sec** | **6.3x** |
| Total time | 2.06 s | 0.33 s | 6.3x faster |
| Latency P50 | 2,462 ns | **827 ns** | 3x lower |
| Latency P99 | 153,237 ns | **13,605 ns** | **11x lower** |

The P99 result is the headline: under a single global lock, the worst-case request stalls behind every other thread. Sharding cuts tail latency by an order of magnitude.

---

## Architecture

```
            ┌──────────────────────────────┐
 clients ─► │  Server (accept loop)        │
            │  thread-per-client           │
            └───────────────┬──────────────┘
                            │  shared
                            ▼
            ┌──────────────────────────────┐
            │  KVStore                      │
            │  ┌────────┬────────┬────────┐ │
            │  │shard 0 │shard 1 │  ...   │ │   key → hash % 16 → shard
            │  │ map    │ map    │ shard15│ │
            │  │ LRU    │ LRU    │        │ │   each shard: own map,
            │  │ mutex  │ mutex  │        │ │   LRU list, and mutex
            │  └────────┴────────┴────────┘ │
            │  + background cleanup thread  │   sweeps all shards / 1s
            └──────────────────────────────┘
```

Each stored value is an `Entry { value, expireAt, hasExpiry, listIt }`, where `listIt` is an iterator into that shard's LRU list — giving O(1) recency updates without searching.

---

## Build & run

Requires a C++20 compiler and `-pthread` (Linux / WSL).

**Server:**
```bash
g++ -std=c++20 -Iinclude -pthread src/main.cpp src/server.cpp src/parser.cpp src/store.cpp -o server
./server
```

**Client** (in another terminal):
```bash
nc localhost 6379
```

```
SET name shivam     -> OK
GET name            -> shivam
EXPIRE name 5       -> OK
GET name   (after 5s) -> (nil)
DEL name            -> OK
```

**Benchmark:**
```bash
g++ -std=c++20 -Iinclude -pthread src/benchmark.cpp src/store.cpp -o benchmark
./benchmark
```

---

## Project layout

```
include/
  command.h    Command struct + CommandType enum
  parser.h     parse() declaration
  store.h      KVStore class, Entry, Shard
  server.h     Server class
src/
  main.cpp     entry point
  server.cpp   socket setup, accept loop, thread-per-client
  parser.cpp   tokenize + validate commands
  store.cpp    sharded storage, TTL, LRU, cleanup thread
  benchmark.cpp  multithreaded load generator + latency stats
```

---

## Commands

| Command | Effect | Reply |
|---|---|---|
| `SET key value` | store or overwrite | `OK` |
| `GET key` | fetch value | value or `(nil)` |
| `DEL key` | remove key | `OK` or `(nil)` |
| `EXPIRE key seconds` | set a TTL | `OK` or `(nil)` |

---

## Implementation notes

- **Sharding** spreads keys across 16 shards; only the relevant shard's mutex is held during an operation, so unrelated keys never contend.
- **TTL** uses `std::chrono::steady_clock` (monotonic, immune to wall-clock changes). Lazy expiry runs inside `get()`; active expiry is a background thread that locks and sweeps each shard in turn.
- **LRU** keeps a `std::list<std::string>` per shard (front = most recent, back = oldest). Each entry caches its own list iterator, so touch and evict are O(1).
- **Concurrency** is guarded by per-shard `std::mutex` via `std::lock_guard`; the cleanup thread is stopped cleanly through an `std::atomic<bool>` flag joined in the destructor.

Built as a systems-programming exercise in low-latency C++, concurrency, and performance engineering.
