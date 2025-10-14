# XAMPP Load Balancer

A local load-balancing lab on Windows: one Apache instance acts as a **reverse-proxy load balancer** on port 80 and spreads incoming requests across **three backend Apache servers** on ports 8081, 8082 and 8083. All four run from separate XAMPP installs on the same machine.

```
                         ┌──▶ Server 1  (C:\xampp-server1, :8081)
Browser ──▶ Load balancer┼──▶ Server 2  (C:\xampp-server2, :8082)
  :80       (C:\xampp)   └──▶ Server 3  (C:\xampp-server3, :8083)
            mod_proxy_balancer, round-robin by request
```

## Demo

https://github.com/user-attachments/assets/00e34950-dacb-46bd-8b0c-3a0afe5e52e7

Recorded 14 Oct 2025 (12 s): the address stays on `http://localhost/`, and each refresh is answered by a different backend, Server 1 → Server 3 → Server 2. The file is also in [`demo/load-balancer-demo.mp4`](demo/load-balancer-demo.mp4).

## How it works

- `mod_proxy_balancer` defines a cluster `balancer://mycluster` with the three backends as members.
- `lbmethod=byrequests` sends requests to each member in turn, so the load is shared evenly (weighted round-robin).
- `retry=10`: if a backend goes down, the balancer stops sending it traffic and tries it again after 10 seconds, so the site stays up with the remaining servers.
- Each backend has a different coloured page (blue, purple, green) showing its name and port, so reloading the page shows which server answered.
- `/balancer-manager` is a status page, limited to `127.0.0.1`, that shows each member's state and request count.

## Files

```
load-balancer/balancer.conf             block added to the end of C:\xampp\apache\conf\httpd.conf
load-balancer/required-modules.conf     modules that must be enabled on the balancer
backend-servers/server1..3/index.html   test page for each backend
backend-servers/server-config-changes.md  what changes in each backend's httpd.conf
demo/load-balancer-demo.mp4             screen recording of the balancer in action
```

## Setup

1. Install XAMPP to `C:\xampp`, then copy the folder three times to `C:\xampp-server1`, `C:\xampp-server2` and `C:\xampp-server3`.
2. In each `xampp-serverN`, make the changes in [backend-servers/server-config-changes.md](backend-servers/server-config-changes.md) and copy in that server's `index.html`.
3. In `C:\xampp\apache\conf\httpd.conf`, enable the modules in `load-balancer/required-modules.conf` and paste `load-balancer/balancer.conf` at the end.
4. Start Apache in all four installs (each one's `xampp-control.exe` or `apache_start.bat`). Start the three backends first.

## Testing

- Open `http://localhost/` and refresh a few times. The page should change between Server 1, 2 and 3.
- Stop one backend and refresh. The other two keep answering.
- Open `http://localhost/balancer-manager` to see the members and how many requests each one handled.

## Known limitations

- **Balancer manager is behind the proxy:** `ProxyPass /` also catches `/balancer-manager`, so the request may be forwarded to a backend instead of showing the status page. Adding `ProxyPass /balancer-manager !` *above* the `ProxyPass /` line fixes it.
- **Sticky sessions aren't active yet:** `stickysession=ROUTEID` only works if a `ROUTEID` cookie is set. That needs `mod_headers` enabled plus a line such as `Header add Set-Cookie "ROUTEID=.%{BALANCER_WORKER_ROUTE}e; path=/" env=BALANCER_ROUTE_CHANGED`. Without it, every request is balanced independently, which is what you want for this demo anyway.
- **Timestamp isn't rendered:** the test pages are `.html`, so the `<?php echo date(...) ?>` line isn't run by PHP. Renaming them to `index.php` (and listing `index.php` in `DirectoryIndex`) would show the time each server answered.

## Tech

Apache HTTP Server 2.4 (XAMPP) · mod_proxy · mod_proxy_balancer · mod_lbmethod_byrequests · Windows
