---
title: Department File Server - Linux Users, Groups and Permissions
description: Description
pubDate: 2026-12-23
tags: ["linux", "file-permissions", "access-control", "acl", "troubleshooting"]
---

## Project Overview

A small company needs its files separated by department on one Linux server. This lab builds that setup with standard Linux tools, then tests that each person can do what their job needs and nothing more.

## Environment

| | |
|---|---|
| **Environment** | Ubuntu VM |

## Requirements

| Who | Needs | Must not be able to |
|-----|-------|---------------------|
| Department members | Edit each other's files in the department folder | Open other departments' folders |
| All employees | Add files to a shared folder | Delete other people's files |
| Auditor | Read all finance files, including new ones | Change anything |
| Support | Restart ```cron``` and read its logs | Run anything else as root |

## Design

![Design](/zen/design.png)

| Folder | Owner:group | Mode | Why |
|--------|-------------|------|-----|
| ```dev/``` | ```root:dev``` | ```2770``` | New files belong to ```dev```, so the team can edit them |
| ```finance/``` | ```root:finance``` | ```2770``` + ACL | Same, plus read-only access for one auditor |
| ```shared/``` | ```root:company``` | ```3770``` | Same, plus only the owner can delete the file |

**Hint:** How to read the first digit - ```2``` is setgid, ```1``` is the sticky bit, and ```3``` is both.

## Building Stage

### 1. Build Department folder

```
sudo groupadd dev
sudo usermod -aG dev john
sudo usermod -aG dev sam

sudo mkdir -p /srv/company/dev
sudo chown root:dev /srv/company/dev
sudo chmod 2770 /srv/company/dev
```

![dev](/zen/dfs-dev.png)

**Order matters:** create the folder, set its group, then set the mode, all before anyone adds files.

### 2. Build Shared folder

```
sudo mkdir /srv/company/shared
sudo chown root:company /srv/company/shared
sudo chmod 3770 /srv/company/shared
```

![shared](/zen/dfs-shared.png)

### 3. Read-only auditor

A file has only one group, and here that is finance. Opening the files to "others" would include every account on the server. An ACL adds one named exception instead.

```
# Lets the auditor enter and list the folder
sudo setfacl -m u:auditor:rx /srv/company/finance

# Template: new files get their own auditor entry
sudo setfacl -d -m u:auditor:rx /srv/company/finance
```

**Insight:** On new files, ```getfacl``` shows the auditor's ```r-x``` as effective: ```r--```. Files are not created with execute permission, so the ACL mask removes the ```x```. Read-only is the result I wanted.

![facl](/zen/dfs-getfacl.png)

### 4. Limited sudo for support

Each rule has its own file, edited with ```sudo visudo -f /etc/sudoers.d/<file>```.

```/etc/sudoers.d/restart_cron_service```

```
%support ALL=(root) NOPASSWD: /usr/bin/systemctl restart cron
```

```/etc/sudoers.d/journalctl logs```

```
%support ALL=(root) NOPASSWD: /usr/bin/journalctl --no-pager -u cron
```

Why the rules are this narrow:

- **Full arguments**. Allowing plain ```systemctl``` would let support stop any service, reboot the server, or get a root shell.
- ```--no-pager```. Without it, ```journalctl``` can open a pager as root, and a pager can start a shell.
- **No log groups**. Adding support to ```adm``` or ```systemd-journal``` would show them far more than cron's logs, including login records.c

## Tests

| User | Action | Result |
|------|--------|--------|
| john | edit sam's new file in ```dev/``` | Allowed |
| anna | delete alice's file in ```shared/``` | Denied |
| anna | edit alice's file in ```shared/``` | Denied |
| auditor | read a finance file with mode ```660``` | Allowed |
| auditor | edit a finance file | Denied |
| ed | ```sudo systemctl restart cron``` | Allowed |
| ed | ```systemctl restart cron``` | Denied |
| ed | ```sudo systemctl stop cron``` | Denied |
| ed | ```sudo systemctl restart ssh``` | Denied |
| ed | ```sudo cat /etc/shadow``` | Denied |
| ed | ```sudo journalctl --no-pager -u cron``` | Allowed |
| ed | ```sudo journalctl -u cron``` | Denied |
| ed | ```sudo journalctl --no-pager -u ssh``` | Denied |
| ed | ```sudo journalctl --no-pager -u cron -u ssh``` | Denied |

## Incidents

**1. A teammate could not edit a file in the team folder**
- **Symtptom:** John could read Sam's file in ```dev/``` but not edit it, although both were in ```dev```.
- **Cause:** The file's group was ```sam```. New files take the creator's primary group, no the folder's group.
- **Fix:** ```chmod g+s``` on the folder, and ```chgrp dev``` on the existing file.
- **Lesson:** setgid affects only files create after it is set.

**2. Permissions said yes, but the edit was refused**
- **Symtptom:** Alice could not edit Anna's file in ```shared/``` with ```nano```. The file was ```-rw-rw-r--``` with group ```company```, and Alice was in ```company```.
- **Investigation:** ```ls -l``` and ```id``` both looked correct. ```sysctl fs.protected_regular``` returned ```2```.
- **Cause:** This kernel protection can refuse opening another user's file for writing in a group-writable sticky folder, when the program uses the "create if missing" flag.
- **Decision:** I left it on. It is a security feature, and read-only access to colleagues' files suits this folder.

**3. Support could restart cron but not see its logs**
- **Symtptom:** As Ed, ```systemctl status cron``` and ```journalctl -u cron``` showed no log entries.
- **Cause:** System logs are visible only to root and to certain groups such as ```adm``` and ```systemd-journal```.
- **Fix:** One narrow sudo rule instead of membership in a powerful group.

**4. A removed group member still had access**
- **Symtptom:** After I removed Sam from ```dev```, he could still edit files there.
- **Cause:** Group membership is read at login, so his open session kept the old list.
- **Fix:** After a new login, access was denied. For urgent cases, end the user's sessions.

## Offboarding an employee

```
# is the user logged in?
w

# lock the password
sudo passwd -l anna

# expire the account, which also blocks SSH keys
sudo chage -E 0 anna

# end open sessions
sudo loginctl terminate-user anna

# review: hand over, archive or delete
sudo find / -user anna

# add -r if there is a home folder
sudo userdel anna

# check for orphaned files
sudo find /home /srv -nouser
```

**INSIGHT:** Files left behind keep the old user ID. If a new account later gets the same ID, that person becomes the owner of those files.

## Known limits
- The default ACL covers only files created after it was set.
- A file's owner can still block the auditor. For example, ```chmod 600``` clears the ACL mask.
- Users are managed by hand, which does not scale beyond a few servers.