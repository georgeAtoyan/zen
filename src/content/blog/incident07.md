---
title: "Storage Incident 02 — Slow server with an idle CPU"
description: Description
pubDate: 2027-01-02
tags: [linux, troubleshooting, storage, performance, systemd, strace]
---

# Storage Incident 02 — Slow server with an idle CPU

| | |
|---|---|
| Service | ```iolab@1``` to ```iolab@4``` (four copies of a Python script) |
| Environment | Ubuntu VM, homelab, 4 vCPUs (simulated incident) |
| Severity | High - every program that needs the disk has to wait |
| Status | Resolved (The root cause found and fixed in the script. The disk stayed busy until the test workers were stopped) |

## Summary

The load average was high, but the CPU was mostly idle. ```top``` showed a high ```wa``` value, which means processes were waiting for storage. ```iostat``` confirmed that the local disk was busy, and ```iotop``` showed which process was writing: ```app.py```. ```strace``` showed that the script spent 87% of its system call time in ```fsync```, because it waited for the disk after every 4 KB write. The fix was to call ```fsync``` once per 1,000 writes.

## Symptom

![top](/zen/si2_top.png)

| | | |
|---|---|---|
| Value in ```top``` | What I saw | What it means |
| Load average | high | Many processes are running or waiting |
| ```us``` & ```sy``` | low | The CPU is not doing much work |
| ```wa``` | high | The CPU is idle while processes wait for storage |

## Investigation

Each step answered one question and led to the next one.

### 1. Disk: is the local disk really busy?

A high ```wa``` points to storage, but it does not prove that the local disk is the problem. A slow network drive (NFS) can cause it too. So I checked the disk itself:

![iostat](/zen/si2_iostat.png)

INSIGHT: ```%util``` was high, so the local disk was busy.

### 2. Process: who is using it?

```
sudo iotop -o
```

![iotop](/zen/si2_iotop.png)

INSIGHT: The four ```app.py``` workers were writing to the disk.

### 3. Behaviour: what is the process doing?

![strace](/zen/si2_strace.png)

INSIGHT: ```fsync``` took 87% of the system call time. The ```-w``` option measures real time, including the time spent waiting.

## Root cause

The script called ```fsync``` after every 4 KB write:

![script](/zen/si2_script.png)

Data is written in two steps:

```
app.py -- write --> memory -- fsync --> disk
          (fast)              (slow)
```

```write``` only copies the data into memory. ```fsync``` makes the program wait until the data is really on the disk. The script did this after every small write, so it spent most of its time waiting. While it waited, the CPU had nothing to do.

The load average was still high because Linux also counts processes that are waiting for the disk (state ```D```).

## Fix

The script now calls ```fsync``` once per 1,000 writes:

```diff
+BATCH = 1000
+count = 0
...
while True:
    f.write(block)
    f.flush()
-   os.fsync(f.fileno())
+   count += 1
+   if count % BATCH == 0:
+       os.fsync(f.fileno())
```

One large ```fsync``` takes longer than one small one, but it replaces 1,000 of them. Every ```fsync``` has a fixed cost, and the script now pays it once and not 1,000 times.

**Trade-off**: if the server loses power, up to 1,000 recent writes can be lost. That can be acceptable for logs, but not for data such as payments.

## Verification

| | | |
|---|---|---|
| Evidence | Before | After fix |
| Writes per ```fsync``` | 1 | 1,000 |
| ```write``` calls in ```strace``` | 1,300 - 3,400 | 69,000 - 78,000 (Evidence 1) |
| ```fsync``` calls in ```strace``` | 1,300 - 3,400 | 68 - 78 (Evidence 1) |
| Write speed in ```iotop``` | ~ 10 M/s | ~ 237 M/s (Evidence 2) |
| ```wa```, ```%util``` and load average | high | did not drop significantly (Evidence 3, 4) |

**Evidence 1**
![strace_update](/zen/si2_strace_updated.png)

**Evidence 2**
![iotop_update](/zen/si2_iotop_updated.png)

**Evidence 3**
![top_update](/zen/si2_top_updated.png)

**Evidence 4**
![iostat_update](/zen/si2_iostat_updated.png)

**NOTE:** The script became more efficient, but the disk stayed busy. My test script never pauses, so it used the time it saved to write more data. A real service with a limited amount of work would finish sooner and leave the disk free.

## Prevention

- Do not call ```fsync``` after every small write, unless losing that write would be a real problem.
- Group small writes together and save them in one go.
- Monitor ```wa``` and disk usage, not only CPU usage.

## Insights

- A high load average does not always mean a busy CPU. It also counts processes that are waiting for the disk.
- ```wa``` is a clue, not proof. ```iostat``` shows whether the local disk is really the problem.
- Writing to memory and writing to disk are different things. ```write``` is fast, ```fsync``` is the slow part.

## How I reproduced it

1. I wrote ```app.py```, which writes 4 KB blocks to a file and calls ```fsync``` after each one. The file is limited to 100 MB, so it cannot fill the disk.
2. I created a systemd template, ```iolab@.service```, so I could run several copies of the script.
3. I started four workers, one for each CPU core:

```
sudo systemctl start iolab@{1..4}
```