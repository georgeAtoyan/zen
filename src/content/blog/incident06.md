---
title: "Storage Incident 01 — Disk space not freed after deleting a log"
description: Description
pubDate: 2026-12-31
tags: [linux, troubleshooting, storage, filesystem, lsof, systemd]
---

# Storage Incident 01 — Disk space not freed after deleting a log

| | |
|---|---|
| Service | ```loglab_simulator.service``` (Python script that writes a log) |
| Environment | Ubuntu VM, homelab, 200 MB test filesystem at ```/mnt/loglab``` (simulated incident) |
| Severity | High - if the filesystem fills up, serices can no longer write to it |
| Status | Resolved |

## Summary

A 150 MB log file was deleted, but the space was not freed. ```df``` still reported about 150 MB used, while ```du``` found almost nothing. ```lsof +L1``` showed that the running service still had the deleted file open, so the kernel could not release its space. Restarting the service closed the file and freed the space. If a restart is not possible, the file can be emptied through ```/proc/<PID>/fd/<FD>```.

## Symptom

The log was gone, but the space was still in use:

![ds-free_ds-usage](/zen/si_du_df.png)

## Investigation

The investigation started from the difference between two tools and ended at one open file.

### 1. Space: why do ```df``` and ```du``` disagree?

| | | |
|---|---|---|
| Tool | What it counts | Result |
| ```df``` | Space the filesystem reports as used | about 150 MB |
| ```du``` | Files it can find by name | almost 0 |

Something was using space without having a name in the directory. A likely cause is a deleted file that a process still has open.

### 2. Open files: is a process holding a deleted file?

![lsof](/zen/si_lsof.png)

It showed ```/mnt/loglab/app.log``` marked (```deleted```), with the PID of the service and the file descriptor (FD) number.

### 3. Process: can I confirm it?

![proc_fd](/zen/si_proc_fd.png)

One entry pointed to ```/mnt/loglab/app.log (deleted)```

## Root cause

The log was deleted while the service still had it open. ```rm``` removes only the file's name. The kernel frees the space when no names are left and no process has the file open.

```
    service (still running)
             |
             ▼
name--X--> inode --> data blocks (150 MB)
    rm

du follows names        -> cannot see the file
df counts used blocks   -> the space is still used
```

## Fix

### Option A: restart the service

When the process stops, its files are closed and the space is freed:

```
sudo systemctl restart loglab_simulator.service
```

### Option B: empty the file without a restart

If the service must keep running, the file can be emptied through its file descriptor:

```
sudo truncate -s 0 /proc/3514/fd/3
```

**What went wrong on my first attempt**

I restarted the service, but it created the log file again. ```df``` still showed 150 MB, so the restart looked like it had failed. It had actually worked: the old deleted file was closed and its space was freed. But my script creates a new ```app.log``` and writes 150 MB every time it starts, so the space was used again straight away.

```
restart -> old deleted file closed -> 150 MB freed
        -> script starts again -> new app.log -> 150 MB used
```

Two checks showed the difference: ```lsof +L1``` no longer listed app.log, and ```du``` now also showed 150 MB. This was a new, normal file, not the hidden one.

I also ran ```truncate``` on the old path:

```
truncate -s 0 /mnt/loglab/app.log
```

This could not empty the deleted file, because the name no longer pointed to it. The file can only be reached through ```/proc/<PID>/fd/<FD>```.

## Verification

| | | | |
|---|---|---|---|
| Evidence | Before | After Option A | After Option B |
| ```df``` used | 150 MB (new file) | 150 MB  | 0 MB |
| ```du``` | 0 | 150 MB (new file) | 0 |
| ```app.log``` in ```lsof +L1``` | no | yes (150 MB) | yes (0 MB)
| Service running | yes | yes | yes |

## Prevention

- Do not delete a log that is in use. Empty it instead, or stop the service first.
- Use ```logrotate```, and make sure the service reopens its log after rotation. Otherwise it keeps writing to the old file.
- Monitor disk usage and raise an alert before the filesystem is full.

## Insights

- ```df``` high and ```du``` low suggests a deleted file that is still open. ```lsof +L1``` confirms it.
- ```rm``` removes a name, not the data. The space is freed only when the last process closes the file.
- A path and an open file are not the same thing. After ```rm```, the old path no longer leads to the file the service is using.

## How I reproduced it

a) I created a small separate filesystem, so the real disk was not at risk:

```
sudo mkdir /mnt/loglab
sudo mount -t tmpfs -o size=200M tmpfs /mnt/loglab
```

b) I wrote a Python script that opens ```/mnt/loglab/app.log```, writes about 150 MB and keeps the file open.

c) I ran it as a systemd service.

d) I deleted the log while the service was running:

```
sudo rm /mnt/loglab/app.log
```