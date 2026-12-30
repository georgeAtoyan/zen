---
title: "Network Incident 03: Nginx returns 502 Bad Gateway"
description: Description
pubDate: 2026-12-30
tags: [linux, troubleshooting, networking, nginx, systemd, reverse-proxy ]
---

# Network Incident 03 — Nginx returns 502 Bad Gateway

| | |
|---|---|
| Services | ```nginx.service``` (reverse proxy), ```static-site.service``` (Python ```http.server```) |
| Environment | Ubuntu VM, homelab (simulated incident) |
| Severity | High - the site is unavailable to every visitor |
| Status | Resolved |

## Summary

A static site behind Nginx started returning **502 Bad Gateway**. Both services were running, and both were listening on their ports: Nginx on ```80``` and the backend on ```8000```. The Nginx error log showed that Nginx was trying to reach the backend on port ```8080```, where nothing was listening. The cause was a wrong upstream port in the Nginx configuration. The fix is to point Nginx back to port ```8000```.

## Architecture

Nginx receives the request and passes it to a Python web server, which serves ```index.html```:

```
Expected:
curl localhost -> Nginx (:80) -> static-site.service (:8000) -> index.html

During the incident:
curl localhost -> Nginx (:80) -> :8080, nothing listening -> 502 Bad Gateway
```

## Symptom

![bad_gateway](/zen/ni3_bad_gateway.png)

**NOTE:** The 502 was already a clue. Nginx itself had answered, but it could not get a valid response from the server behind it.

## Investigation

The investigation followed the path of the request, from the two services to the connection between them.

### 1. Services: are they running?

![service_status](/zen/ni3_service_status.png)

Yes, both were active, so this was not a crashed or stopped service.

### 2. Ports: are they listening?

![open_ports](/zen/ni3_open_ports.png)

| | | |
|--|--|--|
| Port | Process | Listening |
| ```80``` | Nginx | yes |
| ```8000``` | Python ```http.server``` | yes |

Each service looked healthy on its own, so the next place to look was the connection between them.

### 3. Logs: what does Nginx say?

![error_log](/zen/ni3_error_log.png)

The latest entries showed Nginx trying to reach the backend on port ```8080```.

### 4. Comparison: do the two sides agree?

| | |
|--|--|
| Source | Backend port |
| Nginx error log | ```8080``` |
| ```static-site.service``` | ```8000``` |

They did not. Nginx was sending requests to a port the backend did not use, which pointed to the Nginx configuration.

## Root cause

The ```proxy_pass``` directive in the Nginx configuration pointed to port ```8080```, while ```static-site.service``` was listening on ```8000```. Nothing was listening on ```8080```, so Nginx could not connect to the backend and returned a 502 for every request.

![nginx_conf](/zen/ni3_nginx_conf.png)

## Fix

Point ```proxy_pass``` back to the port the backend uses:

```diff
location / {
- proxy_pass http://127.0.0.1:8080;
+ proxy_pass http://127.0.0.1:8000;
}
```

Then check the configuration and reload Nginx:

```
sudo nginx -t
sudo systemctl reload/restart nginx
```

![success_curl](/zen/ni3_success_curl.png)

## Verification

| | | |
|---|---|---|
| Evidence | Before | After |
| ```curl localhost``` | 502 Bad Gateway | 200 OK |
| Backend port used by Nginx | ```8080``` | ```8000``` |
| New entries in ```error.log``` | yes | no |

## Prevention

- Send a real request after every configuration change. ```nginx -t``` checks that the configuration is valid, not that the backend is reachable.
- Document which port each service uses, so both sides of the connection can be compared quickly.
- Monitor the site through Nginx, not only the state of each service. Here, both services were running while the site was down.

## Insights

- A running service is not the same as a working site. Both services were active and listening, but the connection between them was broken.
- A 502 points behind the proxy. Nginx was reachable, so the problem was between Nginx and the backend.
- The error log shows what Nginx really tried to do. Its port, compared with the backend's real port, revealed the mismatch.

## How I reporduced it

1. I created a simple ```index.html``` in a working directory called ```test```.
2. I created ```static-site.service```, which serves that directory with Python's ```http.server``` on port ```8000```.
3. I configured Nginx as a reverse proxy for it and confirmed the baseline: ```curl localhost``` returned the page.
4. I changed the backend port in the Nginx configuration from ```8000``` to ```8080``` and applied the change.

![static_site_service](/zen/ni3_static_site_service.png)

