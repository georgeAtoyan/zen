---
title: "Incident 02: Busy-wait worker pins a CPU core at 100%"
description: Description
pubDate: 2026-12-11
tags: [linux, systemd, cgroups, troubleshooting, python]
---

# Incident 02 — Busy-wait worker pins a CPU core at 100%

| | |
|---|---|
| **Service** | `lab02.service` (Python inbox worker) |
| **Environment** | Ubuntu VM, homelab, 4 vCPUs, systemd + journald |
| **Severity** | Medium — one core permanently busy while the service had no work to do |
| **Status** | Resolved |

## Summary

A worker that should check its inbox folder every 5 seconds was instead checking it **about 90,000 times per second** whenever the inbox was empty, keeping one CPU core at **~100%**. The polling loop only slept after processing jobs, so with no jobs there was no delay between checks. The cause was found from outside the application with `top`, `ps` and `strace`. A `CPUQuota=20%` limit was first applied and verified to contain the damage, then the loop was fixed. CPU use dropped from **99.9% to 0%** and directory checks from **~450,000 per 5 s to 2 per 10 s**.

## Symptom

Reported as "the server feels slow." The load average had been rising steadily over the previous minutes:

![Uptime](/zen/incident02-uptime.png)

## Investigation

The investigation narrowed from the whole machine down to the exact behaviour of one process.

**1. Machine: how busy is it?**

- Load average ≈ 1.0 on **4 cores** means about one process wanted CPU at any moment, so roughly 25% of capacity was in use. The machine was busy but **not overloaded** (that would start around 4.0).
- The trend **0.58 → 0.98 → 1.14** (15 → 5 → 1 min) was rising, so the problem had started within the last few minutes.

**2. Process: which one is responsible?**

![Ps](/zen/incident02-ps.png)

`top` showed the same process at ~99%, yet its summary line showed the machine mostly idle (`us 6.4`, `id 76.7`). Both are true at once:

![Top](/zen/incident02-top.png)


- **Per-process `%CPU`** is measured per core: 100% = one full core (up to 400% on this VM).
- **The `%Cpu(s)` summary line** covers the whole machine: one of four cores busy leaves ~77% idle.

Most of the busy time was not in user space (`us` was only 6.4%), which pointed to a process spending its time in the kernel, i.e. making system calls. Step 4 confirmed this.

**3. State: running or sleeping?**

`STAT` was **`R`** (running/runnable; `s` = session leader, set by systemd for a service's main process).

**4. Behaviour: what is it actually doing?**

```
$ sudo strace -c -p 4441      # ~5 seconds, then Ctrl+C
```

![Strace](/zen/incident02-strace.png)


The four syscalls form one group, and that group is what a single Python `os.listdir()` looks like to the kernel: `openat` the directory → `getdents64` (once to read entries, once more to detect the end) → `fstat` → `close`.

So in about 5 seconds the process listed the inbox **~9,200 times (≈1,840 checks per second)** while receiving **zero** jobs.

There were **no blocking syscall appeared (clock_nanosleep, epoll_wait, poll, select)**, so the process never waited between iterations.

## Root cause

The worker's polling loop only slept after processing jobs. When the inbox was empty there was no delay between checks, so it re-listed the directory about 1,840 times per second and kept one CPU core at 100%. Confirmed with `strace -c`: ~9k `os.listdir()` syscall groups in 5 s and no `clock_nanosleep` calls.

```
while True:
    files = os.listdir(inbox)
    if files:
        for each file: process and delete
        time.sleep(5)          ← only reached when files exist
```

## Fix

### Part A: safety net first, verified on the broken code

systemd places every service in its own **cgroup**, and `CPUQuota=` asks the kernel to cap that cgroup's CPU time. With `20%`, the service may run for 20 ms of every 100 ms window and is throttled for the rest.

```diff
 [Service]
 ExecStart=/usr/bin/python3 /opt/process-lab/02/app.py
+CPUQuota=20%
```

The limit was applied **before** fixing the code, so it could be tested against a real runaway process:

![Fix1](/zen/incident02-partA.png)


CPU dropped from 99.9% to ~20%. `ps` reports `%CPU` as an average over the process's lifetime, and kernel accounting is not perfectly precise, so ~23% is the expected result for a 20% cap. The quota **contains** the problem but doesn't fix it: the loop still spins, just throttled.

### Part B: the real fix

The sleep was moved out of the `if` block so that it runs after **every** check, whether or not jobs were found:

```diff
     if files:
         for name in files:
             path = os.path.join(directory, name)
             print(f"processing {path}", flush=True)
             os.remove(path)
-        time.sleep(5)
+    time.sleep(5)
```

`CPUQuota=20%` was kept in the unit file as prevention.

## Verification

| Evidence | Before | Quota only (Part A) | After fix |
|---|---|---|---|
| `%CPU` | 99.9% | ~23% (capped) | 0% |
| `STAT` | `R` | — | `S` |
| Directory checks (`openat`) | ~450,000 in 5 s | — | 2 in 10 s |
| `clock_nanosleep` | none | — | 2 in 10 s |
| Load average (1/5/15 min) | 1.02 / 0.69 / 0.30, rising | — | 0.10 / 0.57 / 0.55, falling |
| Jobs processed | yes | yes | yes |

![Fix2](/zen/incident02-partB.png)

After the fix, two checks and two sleeps in 10 seconds match the 5-second interval exactly. Test jobs created with `touch` still appeared as processed in `journalctl -u lab02` and were removed from the inbox.

![Journal](/zen/incident02-journal.png)


## Prevention

- **`CPUQuota=20%`** stays in place: if a future change reintroduces a busy loop, the service can take at most 20% of one core instead of a full one.
- **Polling loops always sleep at the loop level**, never only inside a branch.
- **`strace -c` is now part of my checklist** for any process with unexplained high CPU: it shows in seconds whether a process is computing or hammering the kernel with syscalls.

## Insights

- **Load average must be read against the core count.** 1.0 on 4 cores is ~25% busy. The 1 → 5 → 15 min trend shows when a problem started.
- **Per-process `%CPU` is per core, the summary line is per machine**, which explains "a process at 100% on a mostly idle server."
- **`us` vs `sy`**: low user time with a busy core means the work is happening in the kernel on the process's behalf.
- **`R` vs `S`**: a service that should be waiting but sits in `R` is spinning.
- **`ps` %CPU is a lifetime average; `top` shows current use.**
- **Missing evidence is evidence**: the absence of `clock_nanosleep` proved the process never slept.
- **Test the safety net on the broken system.** A limit applied only after the fix has never been shown to work.