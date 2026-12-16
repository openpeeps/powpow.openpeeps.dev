---
title: Processes
description: "Child-process supervision on the powpow loop: watchChild, spawnChild with stdout/stderr capture and stdin pipe, graceful terminate with escalation."
keywords: ["powpow", "process", "subprocess", "fork", "exec", "CreateProcess", "watchChild"]
---

# Processes

`powpow/process` supervises child processes on an event loop: exit
notification, piped stdout/stderr, an optional stdin pipe, and graceful
termination with escalation. Opt-in: `import powpow/process`.

```nim
import powpow
import powpow/process

let cp = spawnChild(loop, "/bin/echo", ["hello"],
  onExit = proc(pid: int, status: int) =
    echo "exited ", exitCode(status)
    loop.stop(),
  onStdout = proc(data: openArray[byte]) =
    echo "stdout: ", cast[string](data))
loop.run()
```

## Watching a child

```nim
let h = watchChild(loop, pid) do (pid: int, status: int):
  echo "exited, code=", exitCode(status), " signal=", signaled(status)
h.unwatchChild()   # stop watching; no callback fires afterwards
```

`cb(pid, status)` fires once per pid. POSIX reaps through SIGCHLD on the
loop (no polling); an already-exited child is reaped synchronously at
registration. Windows polls the process handle from a 10ms loop timer.
`status` is the raw wait status on POSIX and the process exit code on
Windows; `exitCode(status)` and `signaled(status)` interpret both
(`signaled` is always 0 on Windows).

## Spawning

```nim
let cp = spawnChild(loop, "/bin/cat", [],
  onExit = ...,          # ChildExitCb
  onStdout = ...,        # proc(data: openArray[byte])
  onStderr = ...,        # optional; inherits stderr when nil
  pipeStdin = true)      # optional; inherits stdin when false
discard cp.writeChildStdin("hello\n")
cp.closeChildStdin()     # EOF for the child
```

- Stdout is always piped through an `IoStream` (`cp.stdoutStream`, chunks
  discarded when `onStdout` is nil). Stderr is piped the same way when
  `onStderr` is given, inherited otherwise. With `pipeStdin`, stdin is a
  pipe you write via `writeChildStdin(cp, data)` (or `cp.stdinStream` on
  POSIX) and finish with `closeChildStdin(cp)`.
- `cp.exited` and `cp.status` record the outcome once `onExit` fires.
- Setup failures raise `ProcessError`; an exec failure in the child exits
  127 and surfaces as a normal exit.
- POSIX fork-safety: call `spawnChild` from the loop thread before worker
  threads fork.

## Terminating

```nim
cp.terminateChildProcess(timeoutMs = 3000, onDone = nil)
# POSIX: SIGTERM now, SIGKILL after timeoutMs if still running.
# Windows: TerminateProcess immediately (timeoutMs ignored).
# onDone(pid, status) fires on actual exit; the spawn onExit still fires.
```

`terminateChildProcess` returns false (firing `onDone` synchronously with
the recorded status) when the child already exited. A repeat call while
termination is in progress replaces `onDone`. For one-shot signalling of
any pid, `terminateChild(pid, sig = SIGTERM)` sends a single signal
(ignored parameter on Windows).

`cp.closeChild()` closes the pipe streams without terminating the child.

## Platform notes

- POSIX: fork/exec, SIGCHLD reaping, real signals, `IoStream` pipes.
- Windows: `CreateProcessW`, handle polling for exit, `PeekNamedPipe`
  readers for capture. The `IoStream` fields stay nil (capture arrives
  via the callbacks) and `writeChildStdin` uses `WriteFile`.

## API reference

Full signatures:
[generated API reference](https://openpeeps.github.io/powpow/theindex.html).
Related: [event loop](event-loop), [streams](streams),
[signals](signals).
