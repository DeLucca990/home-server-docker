# VPN for qBittorrent — gluetun + ProtonVPN

All of qBittorrent's traffic goes through a VPN tunnel run by the `gluetun` container, so peers
see the VPN's address instead of the house's. Nothing else in the stack uses the VPN: Jellyfin,
the `*arr` apps and streaming stay on the normal connection.

ProtonVPN is the provider used here; gluetun supports many others (see [10](#10-other-providers)).

---

## 1. How it fits together

```text
browser / tailscale serve ──► gluetun :8080 ──► qBittorrent Web UI   (one shared network stack)
Radarr / Sonarr           ──► gluetun:8080
qBittorrent ◄══ peers ══► VPN tunnel (tun0) ══► internet             (VPN address, forwarded port)
```

- **Shared network stack.** `qbittorrent` runs with `network_mode: service:gluetun`: it has no
  network of its own and uses gluetun's. That is why the Web UI port `8080` is published on the
  `gluetun` service, and why the other containers reach qBittorrent at the hostname `gluetun`.
- **Kill switch.** gluetun's firewall only lets traffic out through the tunnel. If the VPN drops,
  qBittorrent is cut off instead of falling back to the home connection.
- **Port forwarding.** ProtonVPN forwards a random port through the tunnel, and gluetun sets it in
  qBittorrent through its Web API every time it changes — together with binding qBittorrent to the
  tunnel interface and turning UPnP off. No router port forward, no `6881`.

## 2. Requirements

- A **paid** ProtonVPN plan — the free plan does not allow P2P.
- `/dev/net/tun` on the server (present on a stock Ubuntu Server):

  ```bash
  ls -l /dev/net/tun
  ```

## 3. Generate the WireGuard key

1. Sign in at [account.proton.me → VPN → WireGuard](https://account.proton.me/u/0/vpn/WireGuard).
2. Give the configuration a name (`home-server`) and pick `GNU/Linux` as the platform.
3. Under **VPN options**, enable **NAT-PMP (Port Forwarding)**. A key generated without it never
   gets a forwarded port.
4. Choose any server and create the configuration. The key works for **every** ProtonVPN server —
   gluetun picks the server itself.
5. Copy only the `PrivateKey = …` value from the configuration shown.

The key is a credential to your ProtonVPN account: it goes in `.env` and nowhere else. Deleting the
configuration in Proton's dashboard revokes it.

## 4. Put the key in `.env`

In `.env`, next to the Compose files:

```bash
WIREGUARD_PRIVATE_KEY=<the PrivateKey value>
```

Compose refuses to start the media stack while it is empty. `.env` is listed in `.gitignore`, so
it stays out of the repository.

**Optional — server location.** gluetun picks among ProtonVPN's port-forwarding (P2P) servers
anywhere in the world (`PORT_FORWARD_ONLY: "on"`). To keep latency down, limit it to countries
near you by adding a line to the `gluetun` environment in `compose-medias.yml`, with country names
as ProtonVPN lists them:

```yaml
SERVER_COUNTRIES: Netherlands,Switzerland
```

## 5. Start

```bash
docker compose -f compose-medias.yml up -d
docker logs -f gluetun
```

Within a few seconds the log should report the VPN's public IP address and a forwarded port
number. Note the port.

## 6. Let gluetun set the qBittorrent port

gluetun sets the port by calling qBittorrent's Web API from inside the shared network stack, at
`127.0.0.1:8080`, with no credentials. During the first login
([1.1](../media/01-qbittorrent.md#11-first-login)), in `Tools → Options → Web UI`:

- **Bypass authentication for clients on localhost**: ✅

This is safe here because "localhost" in this network stack is only gluetun and qBittorrent
themselves. Browsers on the LAN, `tailscale serve` and Radarr/Sonarr all connect from
non-loopback addresses — the LAN client, the Docker gateway, another container — so they still
need the password. Leave **Bypass authentication for clients in whitelisted IP subnets** off.

gluetun only sends the port when port forwarding comes up, and the first time that happened the
bypass was not ticked yet. Restart both so it sends it again:

```bash
docker compose -f compose-medias.yml restart gluetun qbittorrent
```

## 7. Verify

**The VPN address is what the internet sees.** The first command runs inside qBittorrent's network
stack, the second on the host:

```bash
docker exec qbittorrent curl -s https://ipinfo.io/ip   # VPN address
curl -s https://ipinfo.io/ip                           # home address — must be different
```

**The forwarded port reached qBittorrent.** In the Web UI:

- `Options → Connection → Port used for incoming connections` = the port from the gluetun log
- `Options → Advanced → Network interface` = `tun0`
- the connection status icon at the bottom of the window is green, not "firewalled"

**The kill switch works.** Stop gluetun and confirm qBittorrent has no way out:

```bash
docker stop gluetun
docker exec qbittorrent curl -s --max-time 10 https://ipinfo.io/ip || echo "no network — kill switch OK"
docker compose -f compose-medias.yml up -d --force-recreate qbittorrent
```

The last command brings gluetun back and reattaches qBittorrent to it.

## 8. Clean up the router

If the router still forwards `6881` to the server, remove that rule: nothing listens there any
more, and incoming peers now arrive through the VPN.

## 9. Day to day

- The forwarded port changes when the VPN reconnects; gluetun updates qBittorrent on its own. Do
  not edit the incoming port or the network interface by hand.
- Updates follow the usual `pull` + `up -d` from the [README](../../README.md#updating-images).
  Compose restarts qBittorrent whenever it restarts gluetun.
- A plain `docker restart gluetun` bypasses Compose and leaves qBittorrent attached to the old
  network stack — Web UI unreachable, no traffic. Fix it with
  `docker compose -f compose-medias.yml up -d --force-recreate qbittorrent`, and prefer
  `docker compose -f compose-medias.yml restart gluetun` next time.

## 10. Other providers

Only the `gluetun` environment in `compose-medias.yml` is ProtonVPN-specific. Another provider
needs its own `VPN_SERVICE_PROVIDER` and credentials, and automatic port forwarding exists only for
some of them — check its page in the
[gluetun wiki](https://github.com/qdm12/gluetun-wiki/tree/main/setup/providers) before switching.

## 11. Common problems

| Symptom | Likely cause | Fix |
|---|---|---|
| Compose refuses to start: `set WIREGUARD_PRIVATE_KEY in .env` | key missing | [4](#4-put-the-key-in-env) |
| gluetun keeps restarting the VPN, never reports a public IP | wrong key, or the configuration was deleted in Proton's dashboard | generate a new one ([3](#3-generate-the-wireguard-key)) |
| VPN up, but no forwarded port in the log | key generated without NAT-PMP | regenerate it with NAT-PMP enabled ([3](#3-generate-the-wireguard-key)) |
| Log shows the port, but qBittorrent keeps the old one; `403 Forbidden` in the gluetun log | localhost bypass not ticked | [6](#6-let-gluetun-set-the-qbittorrent-port) |
| qBittorrent Web UI unreachable after a gluetun restart | qBittorrent attached to the old network stack | `docker compose -f compose-medias.yml up -d --force-recreate qbittorrent` |
| Radarr/Sonarr cannot reach the download client | host still set to `qbittorrent` | Host = `gluetun` |
| Downloads slow | the server picked is far away | `SERVER_COUNTRIES` ([4](#4-put-the-key-in-env)) |

---

Back to [README](../../README.md)
