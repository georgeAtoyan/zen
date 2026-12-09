---
title: Incident 01 - Service ignores SIGTERM, systemctl stop hangs for 90 seconds
description: Description
pubDate: 2026-12-09
tags: ["linux", "systemd", "signals", "troubleshooting"]
---

| | |
|---|---|
| **Service** | `lab01.service` (Python heartbeat daemon) |
| **Environment** | Ubuntu VM, homelab, systemd + journald |
| **Severity** | Medium — service could not be stopped/restarted cleanly; every stop ended in a forced kill |
| **Status** | Resolved |

## Summary

Stopping `lab01.service` took **1 minute 30 seconds** and always ended with systemd force-killing the process with SIGKILL. The application had been configured to **ignore SIGTERM**, so systemd's normal stop request had no effect and it fell back to a hard kill after the default 90-second `TimeoutStopSec`. The root cause was identified from outside the application, using the journal and the process's signal masks in `/proc`, then fixed with a graceful-shutdown handler. Stop time dropped from **90.4 s to 1.2 s**, and the service now exits cleanly.

## Symptom

`systemctl stop` hung with no output for 90 seconds:

```
$ time sudo systemctl stop lab01
real    1m30.352s
```

The journal showed that systemd gave up waiting and killed the process:

![Journal](/zen/incident01-journal.png)

Impact: every restart or deploy of this service would take 90 seconds and kill the app mid-work, with no chance to finish or clean up.

## Investigation

**1. Read the journal.** The journal answers *what* happened:

- `stop-sigterm timed out`: systemd sent SIGTERM and the process never exited.
- `status=9/KILL`: the process was ended by signal 9 (SIGKILL). It did not exit on its own.
- `result 'timeout'`: systemd classifies this as a failed stop.
- The 1m30s duration matches systemd's default `TimeoutStopSec` of 90 s.

The journal can't explain *why* the process didn't react. A hung process, a slow shutdown and a deliberately ignored signal all look the same here.

**2. Inspect the live process's signal state.** Before stopping the service (so the evidence wouldn't be lost), I captured its signal masks from the kernel:

```
$ grep Sig /proc/5777/status
```
![Signal](/zen/incident01-signal.png)


Each mask is a bitmap: bit *n* set means signal *n+1*. Decoding `SigIgn = 0x1005000`:

| Hex digit | Bits set | Signal |
|---|---|---|
| `5` (bits 12–15) = `0101` | bit 12, bit 14 | 13 **SIGPIPE**, 15 **SIGTERM** |
| `1` (bits 24–27) = `0001` | bit 24 | 25 **SIGXFSZ** |

`SigCgt = 0x2` → bit 1 → signal 2 (SIGINT), which is Python's built-in Ctrl+C / `KeyboardInterrupt` handler.

So the process was **ignoring SIGTERM**, the exact signal `systemctl stop` sends.

**3. Control experiment: which ignored signals are normal?** Three signals were ignored, but the application code wasn't expected to touch SIGPIPE or SIGXFSZ. To separate the application's behaviour from the interpreter's, I started a plain Python process with no signal code and compared:

```
$ python3 -c "import time; time.sleep(300)" &
$ grep SigIgn /proc/$!/status
SigIgn: 0000000001001000      # SIGPIPE, SIGXFSZ
```

| Process | Ignored signals |
|---|---|
| Baseline Python | SIGPIPE, SIGXFSZ |
| `lab01` | SIGPIPE, **SIGTERM**, SIGXFSZ |

SIGPIPE and SIGXFSZ are ignored by Python by default and are normal. **SIGTERM was the only difference**, so it was set by the application.

## Root cause

The service set SIGTERM to ignored (`signal.signal(signal.SIGTERM, signal.SIG_IGN)`), so systemd's stop request had no effect and the unit was force-killed with SIGKILL once the 90 s `TimeoutStopSec` expired. This was confirmed by comparing the process's `SigIgn` mask against a baseline Python process: SIGTERM was the only extra ignored signal.

## Fix

**Application: graceful shutdown handler.** Instead of ignoring SIGTERM, the app now catches it and sets a flag. The main loop checks the flag, finishes its current iteration and exits normally (exit code 0).

```diff
 import signal
 import time

-signal.signal(signal.SIGTERM, signal.SIG_IGN)
-
 counter = 1
-while True:
+running = True
+
+def handle_sigterm(signum, frame):
+    global running
+    print("received SIGTERM, shutting down", flush=True)
+    running = False
+
+signal.signal(signal.SIGTERM, handle_sigterm)
+
+while running:
     print(f"heartbeat {counter}", flush=True)
     time.sleep(2)
     counter += 1
+
+print("Shut down cleanly", flush=True)
```

The handler only sets a flag rather than exiting directly. A signal can arrive at any point, and the flag lets the current unit of work finish before shutdown.

**Unit file: safety net.**

![Unit file](/zen/incident01-lab01service.png)


## Verification

| Evidence | Before | After |
|---|---|---|
| `SigIgn` | `0x1005000`: PIPE, **TERM**, XFSZ | `0x1001000`: PIPE, XFSZ (matches baseline) |
| `SigCgt` | `0x0002`: INT | `0x4002`: INT, **TERM** |
| `systemctl stop` time | 1m30.352s | 1.225s |
| Result | `status=9/KILL`, `result 'timeout'` | `Deactivated successfully` |

Journal after the fix:

![Journal update](/zen/incident01-journal-update.png)


The `0x4000` bit (SIGTERM) moved from `SigIgn` to `SigCgt`, which confirms at the kernel level that the signal is now caught instead of ignored.

**Why 1.8 s and not instant?** The process spends almost all its time in `time.sleep(2)` (state `S`, interruptible sleep). When SIGTERM arrives, Python interrupts the sleep and runs the handler immediately, then resumes the remaining sleep time (Python ≥ 3.5 behaviour) before the `while running:` check sees the flag. Stop time is therefore anywhere from 0 to 2 s, depending on when the signal lands. The gap between "received SIGTERM" and "Shut down cleanly" in `journalctl -o short-precise` matches this.

![Time gap](/zen/incident1-gap.png)

## Prevention

- **`TimeoutStopSec=10`** limits the damage if a future change makes shutdown hang again: a stop would take 10 s instead of 90 s.
- **Checking signal masks** (`grep Sig /proc/<pid>/status`) is now part of my checklist for any service that won't stop cleanly.
- **Graceful shutdown as a default:** any long-running service should handle SIGTERM explicitly rather than relying on default behaviour.

## Setup issues encountered

| Error | Cause | Fix |
|---|---|---|
| `Unit lab01.service not found` | Unit file was not in `/etc/systemd/system/` | Moved it there, then ran `systemctl daemon-reload` |
| `Executable path specifies a directory: /usr/bin/python3` | Trailing `/` after the python3 path in `ExecStart=` | Removed the slash; verified with `grep ExecStart` |

## Insight

- `systemctl stop` is a two-step process: a polite SIGTERM, then a SIGKILL after `TimeoutStopSec`. SIGKILL can't be caught or ignored.
- `/proc/<pid>/status` exposes a process's signal handling directly, so you can find this class of bug without access to the source code.
- A **baseline comparison** separates "abnormal" from "normal but unfamiliar" (SIGPIPE/SIGXFSZ here) and turns a guess into proof.
- Collect evidence *before* stopping or restarting a broken process, because it disappears with the process.
- Output from Python under systemd is buffered; `flush=True` makes log lines appear in the journal immediately.
