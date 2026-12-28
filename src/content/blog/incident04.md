---
title: "Network Incident 02: Domain names not resolving"
description: Description
pubDate: 2026-12-28
tags: [linux, troubleshooting, networking, dns, wireshark, systemd-resolved ]
---

# Network Incident 02 — Domain names not resolving

| | |
|---|---|
| Affected host | Linux VM, ```192.168.0.199``` (```enp0s3```) |
| Environment | Ubuntu VM, homelab, router ```192.168.0.1``` is the gateway and DNS server (simulated incident) |
| Severity | High - anything that uses a domain name fails, although the network itself works |
| Status | Resolved |

## Summary

A Linux VM could ping ```8.8.8.8``` but not ```google.com```, so the network worked and name resolution did not. A Wireshark capture showed DNS queries leaving the host with no replies, all sent to ```10.255.255.1``` instead of the router. Testing both servers directly with dig showed that only that server was the problem, and ```resolvectl status``` showed it was configured on ```enp0s3```. Setting the DNS server back to ```192.168.0.1``` was the fix.

## Symptom

Pinging an IP address worked, but pinging a name failed:

![success_ping_ip](/zen/ni2_ping_ip_success.png)

![failed_ping_domain_name](/zen/ni2_ping_name_failure.png)

## Investigation

The investigation narrowed from "is the network down?" to one setting on one interface.

### 1. Network: is the host online?

Yes. ```8.8.8.8``` replied, so the host's IP settings, gateway and internet connection were working. Only names failed, which pointed to DNS.

### 2. Queries: is the host asking?

DNS queries without replies

Yes. With the display filter ```dns```, Wireshark showed queries for ```google.com``` leaving the host, but no responses.

![dns_query](/zen/ni2_dns_query.png)


### 3. Destination: which server is it asking?

The queries were sent to ```10.255.255.1```. That is not the router, and not a DNS server I recognised.

### 4. Server: is DNS broken, or only this server?

I asked the configured server and a known working public one (Google, 8.8.8.8) the same question:

![dig_command](/zen/ni2_dig_command.png)

| | |
|---|---|
| DNS server | Result |
| ```10.255.255.1``` (in use) | timed out |
| ```8.8.8.8``` (Google) | answer section |

The host could resolve names when it asked a working server, so the problem was the server it was configured to use.

### 5. Configuration: why is the host using it?

```/etc/resolv.conf``` usually shows only ```127.0.0.53``` on Ubuntu, the local address of ```systemd-resolved```. The real server is shown by ```resolvectl```:

![resolvectl](/zen/ni2_resolvctl_status.png)

```10.255.255.1``` was set as the DNS server on ```enp0s3```

## Root cause

The host was configured to use a DNS server that does not answer. Every name lookup was sent to ```10.255.255.1``` and timed out, while traffic to IP addresses was not affected because it does not need DNS.

```
ping google.com
    -> systemd-resolved needs the IP address for google.com
    -> DNS server for enp0s3: 10.255.255.1    <- wrong server
    -> query sent, no reply, retired
    -> lookup fails, so no ping is ever sent
```

## Fix

The DNS server was set back to the router, and the cache was cleared so the next lookup would be a real query:

```
sudo resolvectl dns enp0s3 192.168.0.1
sudo resolvectl flush-caches
```

Insight: Settings made with ```resolvectl dns``` are temporary. If a wrong server came back after a reboot or reconnect, the permanent fix would be in Netplan, NetworkManager or the DHCP server.

## Verification

| | | |
|---|---|---|
| Evidence | Before | After |
| ```ping 8.8.8.8``` | works | works |
| ```ping google.com``` | fails | works |
| Destination of DNS queries | ```10.255.255.1``` | ```192.168.0.1``` |
| DNS responses | none | present |

![dns_query_response](/zen/ni2_dns_query_reply.png)

## Prevention

- Hand out DNS settings through DHCP instead of setting them by hand on each machine.
- Configure a second DNS server, so one that stops answering does not break all lookups.
- Test by IP and by name when something is "offline". It separates network problems from DNS problems in seconds.

## Insights

- "The internet is down" is often DNS. If an IP address works and a name does not, the network is fine.
- Check who is being asked, not only whether there is an answer. The destination IP of the query was the key clue.
- ```dig @server``` tests one server at a time, which separates a broken server from a wrong setting.
- ```/etc/resolv.conf``` does not tell the whole story on Ubuntu. ```resolvectl status``` shows the server really in use.

## How I reporduced it

First I captured a working lookup as a baseline.
Then I pointed the interface at an address where no DNS server answers:

```
sudo resolvectl dns enp0s3 10.255.255.1
sudo resolvectl flush-caches
```