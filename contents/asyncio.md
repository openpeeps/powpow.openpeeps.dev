---
title: Asyncio (futures)
description: "powpow/asyncio: awaitable futures on the powpow loop, structured gather, TaskGroup, sync primitives and threadpool-backed async file I/O."
keywords: ["powpow", "asyncio", "futures", "await", "async", "gather", "TaskGroup"]
---

# Asyncio (futures)

`powpow/asyncio` is a `std/asyncdispatch`-shaped async framework
(`{.async.}`, `await`, `Future[T]`, `waitFor`, `sleepAsync`) driven by a
powpow `Loop` instead of the stock dispatcher. Continuations scheduled on
the loop thread ride the microtask queue (no wake syscall); cross-thread
completions settle on the loop thread via raw-pointer handoff.

```nim
import powpow/asyncio

proc main(): Future[int] {.async.} =
  await sleepAsync(10)
  return 42

echo waitFor(main())
```

Opt-in: `import powpow/asyncio`. Building the library with
`--features:asyncio` additionally switches powpow's own `resolve*Async`
helpers and protocol clients/servers to asyncio futures; the module itself
works without the flag. Passing an explicit loop (`waitFor(fut, loop)`,
`sleepAsync(ms, loop)`) works too; the default loop is thread-local.

## Futures and awaiting

- `newFuture[T]`, `complete`, `fail`, `cancel`, `read`, `addCallback`,
  `readyFuture`, `failedFuture`: same shapes as `std/asyncfutures`.
- `waitFor(fut)` blocks the calling thread driving the loop until the
  future settles, then returns or raises like `read`.
- `sleepAsync(ms)`: `ms > 0` completes on the timer wheel; `ms <= 0` is a
  macrotask-style yield on the deferred queue (never an immediate
  completion, and no I/O poll is guaranteed by the yield). Off-loop-thread
  callers are routed through `completeThreadsafe`/`postRaw`: loop-owned
  queues and the timer wheel stay loop-thread-only.
- `withTimeout(fut, ms)` raises `TimeoutError` and cancels the loser.
- `asyncCheck(fut)` holds a fire-and-forget future and logs its error.
- Scope-local `Future[void]` waiters (locks, queues, events) come from a
  thread-local pool (`acquireVoidFuture`/`releaseVoidFuture`); futures
  that escape to user code are never pooled.

## Structured concurrency: gather, race, TaskGroup

- `gather(futs)`: waits for all futures concurrently and collects values
  in input order. Fails fast: the first error (chronological) cancels
  every unfinished sibling and is re-raised. `gather` over
  `Future[void]` and `allFutures` (discard values) share the semantics.
- `race(futs)`: first settler wins (value or error); losers are cancelled.
  Empty input raises `ValueError`.
- `TaskGroup`: a nursery for futures spawned over time.

```nim
let g = newTaskGroup()
let a = g.spawn(fetchA())   # returns the future itself
let b = g.spawn(fetchB())   # first failure cancels the rest
await g.join()              # re-raises the first member error
discard await a             # individual results still readable
```

`spawn` after `join` raises `ValueError`; `g.cancel()` cancels every
unfinished member and `join` then raises `CancelledError`. Cancelling a
member settles its result future; the async driver drops its stale
continuation, so a cancelled task never double-completes.

## Sync primitives

Single-loop affinity (create and use from one thread/loop):
`AsyncLock` (fair FIFO, `acquire`/`release`), `AsyncEvent`
(`set`/`clear`/`wait`), `AsyncQueue[T]` (`put`/`get`/`tryPut`/`tryGet`,
optional bound), `AsyncSemaphore`. Waiters park on pooled void futures,
so the contended path does not allocate per wait.

## Async file I/O

Regular files are not pollable, so file work runs on a `ThreadPool` and
settles the future on your loop thread (see [concurrency](../concurrency)
for the pool). Every operation opens the path itself on the worker and is
offset-explicit, so concurrent operations do not share a file position:

```nim
import powpow/asyncio
import powpow/threadpool

let pool = newThreadPool(4)
proc main(): Future[void] {.async.} =
  let data = await readFileAsync("/etc/hosts", pool)          # whole file
  let part = await readRangeAsync("/var/log/app.log", 1024, 4096, pool)
  discard await writeFileAsync("/tmp/out.bin", data, pool)    # truncate
  discard await writeFileAsync("/tmp/out.bin", part, pool, appendMode = true)
  discard await writeRangeAsync("/tmp/out.bin", part, 0, pool)  # pwrite at 0
  pool.closeThreadPool()
waitFor main()
```

A nil pool raises `ValueError` synchronously; a shut-down pool and worker
`IOError`s fail the future (message preserved).

## Cross-thread completion rules

Completing a future from a worker thread goes through
`completeThreadsafe(loop, fut, val)` / `failThreadsafe(loop, fut, msg)`.
Only raw pointers cross threads: plain-bits values move through an
`allocShared` slot, `string`/`seq[byte]` travel as byte copies rebuilt on
the loop heap, and other managed types are rejected at compile time (move
complex results via `threadpool.submitWork` or a `Channel`). Pass `loop`
and `fut` transiently in call position on foreign threads
(`cast[Loop](p).completeThreadsafe(...)`); never bind a foreign `ref` to a
named local, which corrupts ORC's per-thread cycle registry. The future
must stay alive on the loop thread until delivery, which an active
`await`/`waitFor` guarantees.

## API reference

Full signatures:
[generated API reference](https://openpeeps.github.io/powpow/theindex.html).
Related: [event loop](../core/event-loop), [concurrency](../concurrency),
[thread pool](../concurrency#thread-pool-threadpool).
