---
title: Event loop
description: "The powpow Loop: timers, deferred and idle hooks, fd events, observers, buffer pooling, and the platform backends."
keywords: ["powpow", "event loop", "timers", "kqueue", "epoll", "loop"]
---

# Event loop

The `Loop` is the heart of powpow. Everything (TCP, UDP, HTTP, WebSocket,
DNS, signals, file watching, timers) is driven by a single `Loop`. It is a
single-threaded non-blocking reactor over the platform's native multiplexer
(`kqueue` on macOS/BSD, `epoll` on Linux, `IOCP` on Windows, `poll` as a
fallback). On Linux the same loop can instead use the opt-in **io_uring**
backend, where I/O is driven by submission/completion ops rather than
readiness events: see the [io_uring guide](../io_uring).

Runnable example: [`examples/timers_scheduler.nim`](https://github.com/openpeeps/powpow/blob/main/examples/timers_scheduler.nim).

## Creating a loop

```nim
let loop = newLoop()
```

Most higher-level helpers can create their own loop for you (`newHttpServer()`,
`newWsServer()`, `newH2Server()`, `newTcpServer()`, `bindUdp()`,
`connectUdp()`, `newFileWatcher()`, `openStream()`, `newStreamPair()`,
`newSignalRelay()`, `newOsSignalRelay()`, the blocking `connect()` family and
the one-shot `resolve*Async` DNS overloads), but passing an explicit `Loop` is
how you compose several services, HTTP, DNS, signals, timers, into one
process and one thread.

Ownership rule shared by all of them: a handle created **without** a loop owns
it (`ownsLoop`): `close()` frees it (stopping first when called from a
callback) and `run()` frees it on exit. A handle created **with** a loop never
closes it; the owner frees the loop. `getLoop()` exposes either loop for
sharing, and `stop()` is the from-a-callback form of `close()`.

## The main loop

```nim
loop.run()          # blocks forever, dispatching events
loop.runOnce()      # run a single iteration of the poll loop
loop.poll(timeoutMs = -1)
loop.stop()         # thread-safe: wake the loop and stop it
loop.isRunning()    # is the loop still active?
```

`stop()` is thread-safe (via `eventfd` on Linux, a self-pipe on macOS/BSD), so
another thread or a signal handler can ask the loop to exit.

## Monotonic clock

```nim
let now = monoMs()      # int64 milliseconds since an arbitrary epoch
```

## Timers and the timer wheel

Timers are backed by a 4-level hierarchical timer wheel with O(1)
insert/fire/cancel.

```nim
proc onTimer(id: int) = echo "fired"

let oneShot  = loop.addTimer(1000, onTimer)      # fire once after 1s
let interval = loop.addInterval(500, onTimer)    # fire every 500ms

loop.cancelTimer(oneShot)                        # never fire
loop.pauseTimer(interval)                        # pause (keeps remaining time)
loop.resumeTimer(interval)                       # resume

loop.timerCount()                                # number of active timers
```

Timer callbacks receive the timer's id (`TimerId`, a distinct `int`).

## Deferred callbacks

Run before the next poll iteration: the "do this as soon as the current event
handling unwinds" queue. Only callbacks queued before a drain begins run in
that drain (re-deferred work waits for the next drain, so a callback cannot
livelock the loop by re-deferring itself). Work queued by I/O callbacks also
drains later in the same turn, before post-wait timers.

```nim
loop.deferCall(proc() = echo "runs before the next poll")
```

## Microtasks

`nextTick` queues a continuation on the microtask queue, drained before
timers and I/O (and again after I/O dispatch). This is where awaited futures
resume on the loop thread, so a settled future does not wait a full extra
turn. Each drain is bounded by `maxMicrotasksPerTurn` (default 512);
overflow waits for the next turn, so a self-requeueing task cannot starve
the loop.

```nim
loop.nextTick(proc() = echo "runs on this turn, before timers")
```

Both queues have optional per-drain budgets, unlimited by default:
`loop.maxDeferredPerTurn` and `loop.maxPostedPerTurn` (0 = unlimited).
Capped leftovers run on the next drain, in order.

## Cross-thread posting

Getting work onto the loop thread from other threads has three sound paths.
Pick by payload:

```nim
# 1. postRaw: static fn pointer + unmanaged data pointer. The only sound
#    worker path for arbitrary payloads (allocShared slot, freed by the
#    callback on the loop thread). No closure envs cross threads.
loop.postRaw(myFn, mySlot)

# 2. postToLoop: closure callbacks for loop-thread-created captures.
#    Workers must not post closures capturing managed state created off
#    the loop thread (ORC per-thread registry corruption); use postRaw
#    or the threadsafe completion helpers instead. Wakes are coalesced:
#    only the empty-to-non-empty transition arms the wake fd.
loop.postToLoop(proc() = echo "runs on the loop thread")

# 3. callSoonThreadsafe + cancel: fire-once post with a cancellable handle.
let h = loop.callSoonThreadsafe(proc() = echo "maybe")
h.cancel()   # safe from any thread, best effort
```

From `powpow/asyncio`, workers settle futures with `completeThreadsafe` /
`failThreadsafe` (plain-bits values directly; `string`/`seq[byte]` by byte
copy; other managed types are rejected at compile time). See
[asyncio](../asyncio).

## Observability: slow callbacks, lag, inspector

```nim
loop.setSlowHook(5, proc(name: string, elapsedMs: int64) =
  echo name, " took ", elapsedMs, "ms")   # 0 disables

loop.setLagHook(50, proc(lagMs: int64) =
  echo "loop lagged ", lagMs, "ms past its wake deadline")

let info = loop.info()   # timers, fds, queues, nextDeadlineMs, lagMs, maxLagMs
echo loop.dump()         # one-line human-readable summary
```

The lag detector samples finite blocking waits only (`poll(0)` and infinite
waits have no deadline to miss), anchored at the poll-start clock sample so
pre-wait callback overrun counts as lag. Counters always update; the hook
only reports. `LoopStats` counters (`loop.stats()`) are compile-out unless
built with `-d:powpowEnableMetrics`.

## Idle handlers

Run when the loop has no I/O events to process.

```nim
let idleId = loop.addIdle(proc() = echo "nothing to do")
loop.removeIdle(idleId)
```

## Observers

Watch a `uint64` value for changes and get a callback.

```nim
var counter: uint64
let obs = loop.observe(addr counter, proc(value: uint64) = echo value)
counter += 1                     # next loop tick notices and fires the observer
loop.cancelObserver(obs)
```

## File descriptor events

`register` wires an fd into the loop with a callback for a set of events.
This is the raw API the higher-level net modules are built on.

```nim
import powpow

proc onFd(fd: int, events: set[EventType]) =
  if Read in events:
    # read from fd, then re-arm if you are edge-triggered
    discard

loop.register(fd, {Read, Error, Hup}, onFd, edgeTriggered = true)
loop.modify(fd, {Read, Write, Error, Hup})     # change the interest set
loop.unregister(fd)
```

`EventType` is `Read`, `Write`, `Error` or `Hup`. Watchers are dispatched by
pointer with generation-counter stale-event detection, so a callback is never
invoked for an fd that was unregistered and reused.

## Cleanup hooks

```nim
loop.addCleanup(proc() = echo "runs when the loop closes")
```

`loop.close()` runs all cleanup hooks (the DNS resolver, the signal source and
the file watchers register their own) and closes the platform backend.

## Public `Loop` fields

- `platform*: Platform`: the active I/O backend
- `bufPool*: seq[ptr UncheckedArray[byte]]`: the shared read-buffer pool
- `dns*: ref RootObj`: the DNS resolver, when created
- `sigSource*: ref RootObj`: the OS-signal source, when created
- `closed*: bool`

## Buffer pooling

The loop carries a pool of shared read buffers used by the TCP layer:

```nim
let buf = loop.acquireBuf()        # ptr UncheckedArray[byte]
# ... read into it ...
loop.releaseBuf(buf)
```

`DefaultBufSize` is 4096 bytes.

## Backends

The platform layer is selected at compile time by `platform.nim`:

| Platform | Backend |
|---|---|
| Linux | `epoll` (with eventfd wake), or opt-in **io_uring** (`-d:powpowIoUring`) |
| macOS / BSD | `kqueue` (edge-triggered) |
| Windows | `iocp` |
| anything else | `poll` |

Every backend exposes the same surface: `Platform.init`, `add`, `remove`,
`modify`, `wake`, `poll`, `close`, plus the `Platform`/`PlatformEvent` types.
You almost never touch these directly: see the [platform API page](https://openpeeps.github.io/powpow/theindex.html).

The **io_uring** backend shares this same `Loop` type and the timer
wheel/deferred/idle machinery; only the I/O driving differs (submission-based
ops instead of readiness events). See the [io_uring guide](../io_uring).

## API reference

Full signatures: [loop API](https://openpeeps.github.io/powpow/theindex.html). Underlying types: [types API](https://openpeeps.github.io/powpow/theindex.html).
