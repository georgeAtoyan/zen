---
title: "Network Incident 01: Default gateway not responding"
description: Description
pubDate: 2026-12-26
tags: [linux, troubleshooting, networking, arp, wireshark ]
---

# Network Incident 01 — Default gateway not responding

| | |
|---|---|
| Affected host | Linux VM, ```192.168.0.199``` (```enp0s3```) |
| Environment | Ubuntu VM, homelab, default gateway ```192.168.0.1``` (simulated incident) |
| Severity | High - without its gateway, the host cannot reach anything outside the local network |
| Status | Resolved |

## Summary

A Linux VM got no reply when pinging its default gateway, although its IP settings were correct. A Wireshark capture showed the pings leaving the host, but addressed to the MAC ```22:22:22:22:22:22```, while the gateway's own ARP request in the same capture showed a different MAC. The host never sent an ARP request for the gateway, which led to its ARP table and an incorrect static entry. Deleting the entry let the host learn the real address again.

## Symptom

Pings to the default gateway failed:

![failed_ping](/zen/ni1_failed_ping.png)

## Investigation

The investigation narrowed from the network traffic down to one entry in the host's ARP table. All packets come from one capture.

### 1. Traffic: are the pings leaving the host?

Yes. Wireshark shows echo requests from ```192.168.0.199``` to ```192.168.0.1```, each marked "no response found". The host was sending, but nothing came back.

![no_response_found](/zen/ni1_no_arp_from_host.png)

### 2. Ethernet: where are the frames being sent?

![dst_mac_address](/zen/ni1_icmp_packet.png)

The destination MAC of the echo request was ```22:22:22:22:22:22```. This alone does not prove the address is wrong, so I needed something to compare it with.

### 3. Gateway: what MAC does it say it has?

![src_mac_address](/zen/ni1_arp.png)

The same capture contained an ARP request from the gateway: "Who has 192.168.0.199? Tell 192.168.0.1". Two packets disagreed about the same IP address:

| Packet | Field | MAC for 192.168.0.1
|---|---|---|
| Echo request from my host | Ethernet destination | ```22:22:22:22:22:22``` |
| ARP request from the gateway | ARP sender MAC | ```XX:XX:XX:XX:9d:84``` |

### 4. ARP: why is the host using a different MAC?

The host answered the gateway's ARP request, but never sent its own request for ```192.168.0.1```. This suggested it already had an entry for the gateway and had no reason to ask.

### 5. ARP table: what does the host believe?

![neigh](/zen/ni1_neigh.png)

The state was ```PERMANENT```, which means the entry was set by hand. An entry learned from the network would normally show a state such as ```REACHABLE``` or ```STALE```.

## Root cause

The host had an incorrect static ARP entry for its default gateway. Every frame for the gateway was addressed to a MAC that did not belong to it, so the gateway never answered. Because the entry was permanent, the host did not use ARP to correct it.

```
ping 192..168.0.1
    -> look up 192.168.0.1 in the ARP table
    -> entry found: 22:22:22:22:22:22 (PERMANENT)
    -> NO ARP request sent     <- the wrong address is never checked
    -> fram send to a MAC that is not the gateway's
    -> no reply
```

## Fix

The incorrect entry was deleted, so the host could learn the real address through ARP:

```
sudo ip neigh del 192.168.0.1 dev enp0s3
```

## Verification

| Evidence | Before | After fix |
|---|---|---|
| Ping replies | None | Success (Evidence 1) |
| ARP request from the host for ```192.168.0.1``` | None | Success (Evidence 2) |
| Destination MAC of echo requests | ```22:22:22:22:22:22``` | ```XX:XX:XX:XX:9d:84``` (Evidence 3) |
| ARP entry state | ```PERMANENT``` | ```REACHABLE``` (Evidence 4) |

**Evidence 1**
![ping_success](/zen/ni1_ping_success.png)

**Evidence 2**
![arp_request](/zen/ni1_arp_request.png)

**Evidence 3**
![icmp_packes_success](/zen/ni1_icmp_packet_success.png)

**Evidence 4**
![default_gateway](/zen/ni1_default_gateway.png)

## Insights

- A correct IP address is not enough. On the local network, frames are delivered by MAC address.
- One capture can be enough. The gateway's own ARP request gave me its MAC, with no earlier baseline to compare against.
- Missing evidence is evidence: the absence of an ARP request from the host pointed straight to its ARP table.

## How I reproduced it

First I captured a working ping as a baseline. Then I replaced the gateway's ARP entry with a fake MAC. ```nud permanent``` stops the kernel from correcting it:

```
sudo ip neigh replace 192.168.0.1 lladdr 22:22:22:22:22:22 dev enp0s3 nud permanent
```