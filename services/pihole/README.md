# Pi-hole + Unbound

Network-wide ad blocking. Pi-hole blocks bad domains; allowed lookups go to
**Unbound**, which asks each domain's own servers directly (no Cloudflare/Google)
and checks DNSSEC locally.

## Install
```bash
./homeserver install pihole             # needs PIHOLE_PASSWORD in .env
./services/pihole/add-blocklists.sh     # optional: adds the Hagezi lists below
```
- Web UI: `http://<SERVER_IP>:8080/admin` (LAN IP only, not `localhost`)
- In your router: give this server a fixed IP and set it as the DNS server.
- Restore old settings: Web UI > Settings > Teleporter > Import `.zip`.

## Blocklists (`add-blocklists.sh`)
Hagezi Ultimate (ads/trackers/malware), NSFW, TIF (threats), Gambling, Anti-Piracy.
They apply to every device on the network. If a site breaks, check the Query Log
and disable that one list in Web UI > Adlists.

## Tests
- `dig @<SERVER_IP> doubleclick.net` should return `0.0.0.0`
- `dig @<SERVER_IP> dnssec-failed.org` should return `SERVFAIL`

## Notes
- Unbound runs inside Pi-hole's network and listens on `127.0.0.1:5335` there, so
  only Pi-hole can reach it (not the host, not the LAN). Config in
  [unbound/unbound.conf](unbound/unbound.conf). Restarting Pi-hole restarts Unbound too.
- Unbound logs: `journalctl --user -u unbound` (errors only, `verbosity: 1`).
- To use Cloudflare instead of Unbound: set `FTLCONF_dns_upstreams=1.1.1.1;1.0.0.1`
  in [pihole.container.in](pihole.container.in) and install again.
- At boot Pi-hole waits (up to 2 minutes) until the server has `SERVER_IP`, because
  Wi-Fi can connect after Pi-hole starts. If it still fails, it retries every 5 seconds.
- IPv6: Pi-hole also answers on every IPv6 address of the server (`[::]:53`), but
  never returns AAAA answers (`filter-AAAA`). `setup-host.sh` turns off temporary
  IPv6 addresses, so the server has one fixed `2003:...` address (see
  `ip -6 addr show scope global`). Enter it in the router as the DNSv6 server.
  Telekom can change the `2003:` prefix; then update the router.
  Test from another device: `dig @<ipv6-address> example.com`
- Pi-hole uses pasta networking. Other devices can ask it for DNS on `SERVER_IP`,
  but the server itself cannot (its own DNS goes to the router, so that is fine).
  The web UI through Caddy still works.
