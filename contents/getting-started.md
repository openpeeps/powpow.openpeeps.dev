---
title: Getting started
description: "Install powpow, write your first HTTP and WebSocket server, and learn the build flags and conventions."
keywords: ["powpow", "getting started", "install", "first server", "hello world"]
---

# Getting started

## Requirements

- Nim **>= 2.2.0**
- `nimble` (comes with Nim)

Dependencies are resolved automatically by nimble:

- `voodoo >= 0.2.0`
- `nimsimd >= 1.3.2`
- `mimedb >= 0.1.5`
- `openparser >= 0.3.8`
- `multipart >= 0.1.4`
- `checksums >= 0.2.2`
- `archive >= 0.1.0`, `buffalo >= 0.1.0`

## Installation

```bash
nimble install powpow
```

If you prefer [clue](https://github.com/openpeeps/powpow), an alternative package manager to Nimble:
```bash
clue install powpow
```

## Your first HTTP server

```nim
import powpow

let server = newHttpServer()          # creates its own loop

proc handler(req: HttpRequest, res: HttpResponse) {.gcsafe.} =
  if req.getPath() == "/":
    res.status(Http200)
       .header("Content-Type", "text/html; charset=utf-8")
       .send("<h1>Hello from powpow!</h1>")
  else:
    res.sendError(Http404)

server.start(handler, Port(9000))
```

Compile and run:

```bash
nim c -r -d:release myserver.nim
curl http://localhost:9000/
```

That's the whole library surface in one handler: `req` gives you the parsed
request, `res` is a fluent response builder.

## Your first WebSocket server

```nim
import powpow

let wss = newWsServer()
wss.onMessage(proc(ws: WsConnection, kind: WsFrameKind, data: openArray[byte]) =
  ws.sendText("echo: " & cast[string](data)))

wss.start()
wss.listen("0.0.0.0", 9001)
```

```bash
nim c -r -d:release wsdemo.nim
websocat ws://localhost:9001
```

## Running the examples

Every example in [`examples/`](https://github.com/openpeeps/powpow/tree/main/examples) is runnable:

```bash
nim c -r examples/httpserver.nim          # HTTP server on :9000
nim c -r --threads:on examples/httpserver_threads.nim   # multi-threaded on :9000
```

See the [examples index](examples) for the full list, ports and test
commands.

## Build flags and notes

- **`--threads:on`**: required for the multi-threaded server
  ([concurrency](concurrency)) and the thread-safety tests. The core event
  loop itself is single-threaded and does not require it.
- **`-d:release`**: always use release for benchmarking or real workloads.
- **`--features:io_uring` / `-d:powpowIoUring`**: Linux only, switches the I/O
  backend to io_uring (submission-based). The same code runs unchanged; see the
  [io_uring guide](io_uring) for the zero-copy options and configuration.
- **`--features:asyncio`**: switches powpow's own `resolve*Async` helpers and
  protocol clients/servers to `powpow/asyncio` futures instead of
  `std/asyncdispatch` (see [asyncio](asyncio)). `import powpow/asyncio` works
  without the flag.
- **`-d:powpowEnableMetrics`**: compile-time opt-in for `LoopStats` counters;
  without it every increment compiles out (zero hot-path cost).
- **Windows**: supported via IOCP, including process supervision and native
  file watching; TLS/DTLS are not available on Windows.
- **Unix domain sockets**: `listenUnix`/`connectUnix` are POSIX-only.

## Running the tests

```bash
nimble test            # the standard suite
nimble testThreads     # thread-safety smoke tests (--threads:on)
nimble testSmuggler    # parser fuzzing with the smuggler package (if installed)
```

See [testing](testing) for the full test-suite map.

## A note on routing

powpow deliberately ships **no router**. Routing is up to you: simple
`if`/`case` on `getPath()`, or a framework such as
[Supranim](https://github.com/supranim/supranim) built on top of powpow's
`OnRequestCallback`. See the [HTTP server guide](http/server) for the routing
idioms used by the examples.

## Where to go next

- [Overview](overview): architecture and the full feature matrix
- [Event loop](core/event-loop): the foundation everything sits on
- [HTTP server](http/server): routing, responses, config
- [HTTP client](http/client): blocking and async requests
- [HTTP/2](http/http2): multiplexed `h2c`/`h2`
- [Examples index](examples): 50+ runnable programs
