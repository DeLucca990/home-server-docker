# 1. Tailscale on the Server

Ubuntu Server, alongside the running Docker stacks. The media stack, Portainer, Uptime Kuma
and Beszel bind their published ports to loopback so they can coexist with Tailscale Serve.

---

## 1.1 Install

```bash
curl -fsSL https://tailscale.com/install.sh | sh
```

The script detects the distribution, adds Tailscale's apt repository and installs
`tailscaled` as a systemd service. Confirm it is running:

```bash
systemctl status tailscaled --no-pager
```

## 1.2 Join the tailnet

```bash
sudo tailscale up --ssh --hostname=home-server
```

This prints a login URL — open it on any machine and authenticate with the identity provider you
want to own the tailnet (Google, GitHub, Microsoft, email).

| Flag | Why |
|---|---|
| `--hostname=home-server` | Fixes the MagicDNS name instead of inheriting whatever the OS hostname is. Lowercase, no dots. |
| `--ssh` | Enables **Tailscale SSH**: you can `ssh ubuntu@home-server` from any tailnet device with no keys to manage, and access is controlled by tailnet policy. Drop it if you prefer plain OpenSSH — [3](03-openssh-keys.md) sets that up with keys. |

For a fully unattended install, generate an auth key in the admin console
(`Settings → Keys → Generate auth key`) and pass `--auth-key=tskey-auth-...` instead of
authenticating in a browser.

Verify:

```bash
tailscale status
tailscale ip -4
```

## 1.3 Stop the node key from expiring

By default a node key expires after 180 days and the machine silently drops off the tailnet —
which, on a headless server you are not sitting in front of, means losing remote access at the
worst possible moment.

In the admin console → **Machines** → `home-server` → `⋯` → **Disable key expiry**.

## 1.4 MagicDNS names

MagicDNS is on by default for new tailnets (admin console → **DNS** if you need to check). Once
it is on, the server answers to:

```text
home-server                          # short name, from any tailnet device
home-server.<tailnet-name>.ts.net    # fully qualified
100.x.y.z                            # stable Tailscale IP, never changes
```

Find your tailnet name at the top of the DNS page in the admin console — it looks like
`tail1a2b3c.ts.net` unless you renamed it.

## 1.5 Reaching the Docker services

Docker does not listen on the Tailscale address for any of the Web UIs: the media services,
Portainer, Uptime Kuma and Beszel are bound to loopback and the LAN address only (see
[Host binding](../../README.md#host-binding)). Joining the tailnet is not enough on its own —
something on the server has to accept the connection on the tailnet side and hand it to the
loopback listener. That is `tailscale serve`, set up in [1.6](#16-serve-the-services-over-https).

| Service | Listens on the tailnet | Over Tailscale |
|---|---|---|
| Jellyfin, qBittorrent, Prowlarr, Radarr, Sonarr, Bazarr, Portainer, Uptime Kuma, Beszel | no — loopback + LAN only | through `tailscale serve` ([1.6](#16-serve-the-services-over-https)) |

Until a port is served, `http://home-server:<port>` gets no answer.

The other way in is the subnet router from
[1.7](#17-optional--subnet-router-for-the-whole-lan): with it, tailnet devices reach the server's
LAN address, so the LAN URLs (`http://SERVER_IP:<port>`) work from anywhere too.

> The container-to-container hostnames from the setup guide (`radarr`, `gluetun`, …) are
> unrelated to this and keep working exactly as before — they are internal to the Compose
> network. Tailscale only changes how *you* reach the host.

## 1.6 Serve the services over HTTPS

`tailscale serve` listens on the tailnet address and proxies to a local port, putting a TLS
terminator in front of it with a real Let's Encrypt certificate issued for your `ts.net` name.
For the services bound to loopback + LAN, this is what makes them reachable over the tailnet at
all. Browsers do not complain, and clients that insist on HTTPS work properly.

Left to itself, `serve` takes over port **443**, which would make the bare
`https://home-server.<tailnet-name>.ts.net` mean Jellyfin. Pass `--https=<port>` explicitly
instead: each service keeps the port number it already has, the URL pattern stays uniform, and
443 stays free for whatever you may want at the root later.

First enable **HTTPS Certificates** in the admin console → **DNS**. Then one command per service,
serving each port onto itself:

```bash
sudo tailscale serve --bg --https=8096 http://127.0.0.1:8096   # Jellyfin
sudo tailscale serve --bg --https=8080 http://127.0.0.1:8080   # qBittorrent
sudo tailscale serve --bg --https=9696 http://127.0.0.1:9696   # Prowlarr
sudo tailscale serve --bg --https=7878 http://127.0.0.1:7878   # Radarr
sudo tailscale serve --bg --https=8989 http://127.0.0.1:8989   # Sonarr
sudo tailscale serve --bg --https=6767 http://127.0.0.1:6767   # Bazarr
sudo tailscale serve --bg --https=3001 http://127.0.0.1:3001   # Uptime Kuma
sudo tailscale serve --bg --https=8090 http://127.0.0.1:8090   # Beszel
sudo tailscale serve --bg --https=9443 https+insecure://127.0.0.1:9443   # Portainer
```

Result — each service keeps its port number, over TLS:

| Service | Over Tailscale |
|---|---|
| Jellyfin | `https://home-server.<tailnet-name>.ts.net:8096` |
| qBittorrent | `https://home-server.<tailnet-name>.ts.net:8080` |
| Prowlarr | `https://home-server.<tailnet-name>.ts.net:9696` |
| Radarr | `https://home-server.<tailnet-name>.ts.net:7878` |
| Sonarr | `https://home-server.<tailnet-name>.ts.net:8989` |
| Bazarr | `https://home-server.<tailnet-name>.ts.net:6767` |
| Uptime Kuma | `https://home-server.<tailnet-name>.ts.net:3001` |
| Beszel | `https://home-server.<tailnet-name>.ts.net:8090` |
| Portainer | `https://home-server.<tailnet-name>.ts.net:9443` |

Portainer is the one backend that already speaks HTTPS, with a self-signed certificate — hence
`https+insecure://`: `serve` connects to it over TLS without validating that certificate, which
is fine over loopback, and presents its own valid `ts.net` certificate to the browser. It used to
listen on every interface instead; it is bound like the rest now because it mounts the Docker
socket, so whoever gets into Portainer is effectively root on the server.

Three consequences worth knowing before you run these:

- **The full name is mandatory.** The certificate is issued for
  `home-server.<tailnet-name>.ts.net`, so the MagicDNS short name gives a certificate mismatch
  in the browser. `https://home-server:8096` will not do — use the FQDN.
- **There is no plain HTTP over the tailnet.** A served port speaks TLS only, and an unserved
  one has nothing listening on the tailnet address. Old `http://home-server:<port>` bookmarks need
  the `https://` + full-name form.
- **LAN access remains direct.** The LAN listener is the address set as `LAN_IP` in `.env`
  (see [Host binding](../../README.md#host-binding)).

Managing it:

```bash
tailscale serve status              # what is currently proxied
sudo tailscale serve --https=8096 off   # remove one
tailscale serve reset               # tear it all down
```

**Jellyfin gotcha:** with `serve` in front, every request arrives from `127.0.0.1`, so Jellyfin
logs one client IP for everyone and may misjudge what counts as a local connection. In
`Dashboard → Networking`, add `127.0.0.1` to **Known proxies**, and set the **Published server
URL** to `https://home-server.<tailnet-name>.ts.net:8096` so clients get sent to the right place.

## 1.7 Optional — subnet router for the whole LAN

Only needed if you want tailnet devices to reach *other* machines on the home network (the
router's admin page, a printer, a NAS), not just this server.

Enable forwarding:

```bash
echo 'net.ipv4.ip_forward = 1' | sudo tee /etc/sysctl.d/99-tailscale.conf
echo 'net.ipv6.conf.all.forwarding = 1' | sudo tee -a /etc/sysctl.d/99-tailscale.conf
sudo sysctl -p /etc/sysctl.d/99-tailscale.conf
```

Advertise the LAN subnet (adjust to match yours — check with `ip route`):

```bash
sudo tailscale up --ssh --hostname=home-server --advertise-routes=192.168.1.0/24
```

Then approve the route in the admin console → **Machines** → `home-server` → **Edit route
settings**. Routes are not active until approved.

Clients also have to accept subnet routes — see
[2.7](02-tailscale-client.md#27-subnet-routes-and-exit-node).

## 1.8 Optional — exit node

Makes the server act as a VPN gateway so a phone on public Wi-Fi can route all its traffic
through your home connection:

```bash
sudo tailscale up --ssh --hostname=home-server --advertise-exit-node
```

Approve it in the admin console the same way, then pick it from the client's menu. Note that
every flag has to be repeated on each `tailscale up` — the command replaces the previous
configuration rather than adding to it.

## 1.9 Funnel — public exposure

`tailscale funnel` takes a service served by `tailscale serve` and publishes it on the **public
internet** at your `ts.net` name, reachable by anyone.

Do not do this for qBittorrent, Portainer, or any `*arr` app: those have weak or no
authentication in front of a torrent client and full filesystem access. Even for Jellyfin it
means exposing a media server, on your home IP, to the open internet — with all the account
hygiene, patching and legal exposure that implies.

Funnel also breaks the port scheme from [1.6](#16-serve-the-services-over-https):
it only accepts **443, 8443 and 10000**, so a funnelled service cannot keep its own port number.

If you do it anyway, enable Funnel for the node in the admin console ACL policy first, then:

```bash
sudo tailscale funnel --bg --https=443 http://127.0.0.1:8096
tailscale funnel status
tailscale funnel reset
```

## 1.10 Hardening

### Restrict who reaches what (ACLs)

The default tailnet policy lets every device talk to every other device on every port. If more
than one person joins the tailnet, tighten it in the admin console → **Access controls**. A
minimal example that gives a family member Jellyfin only, while you keep full access:

```json
{
  "tagOwners": {
    "tag:media": ["autogroup:admin"]
  },
  "acls": [
    {
      "action": "accept",
      "src":    ["autogroup:admin"],
      "dst":    ["tag:media:*"]
    },
    {
      "action": "accept",
      "src":    ["family@example.com"],
      "dst":    ["tag:media:8096"]
    }
  ]
}
```

Apply the tag to the node with `sudo tailscale up --advertise-tags=tag:media ...` (plus the other
flags you already use). Tagged devices are owned by the tailnet rather than by a user, and their
keys do not expire — which also covers [1.3](#13-stop-the-node-key-from-expiring).

### Firewall the host (optional)

UFW with everything incoming denied, except SSH from the LAN and the tailnet. The Web UIs keep
working from the LAN — smart TV, browsers at home — because their ports are not UFW's business
(see below).

Find the LAN subnet, using the interface from `ip route get 1.1.1.1`
([fixed LAN IP, step 1](../network/README.md#1-collect-the-servers-network-details)):

```bash
ip -4 route show dev enp3s0 scope link
```

```text
192.168.1.0/24 proto kernel scope link src 192.168.1.50
```

Then, with that subnet:

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow from 192.168.1.0/24 to any port 22 proto tcp comment 'SSH from the LAN'
sudo ufw allow in on tailscale0 comment 'tailnet'
sudo ufw enable
sudo ufw status verbose
```

If an earlier version of this guide left `22/tcp` open to everyone, remove that rule:
`sudo ufw delete allow 22/tcp`.

> ⚠️ Run it from the LAN or with a keyboard and monitor on the server, and with
> `tailscale status` healthy. The session you run it from survives `ufw enable` — UFW keeps
> established connections — so test SSH from a **new** terminal before closing it.

Port 22 is OpenSSH: [3. SSH keys](03-openssh-keys.md) switches it to key-only login.

What ends up reachable:

| Traffic | From | Result | Decided by |
|---|---|---|---|
| SSH `22` | the LAN | allowed | the UFW rule |
| SSH `22` | anywhere else | blocked | UFW default deny |
| Tailscale SSH, `serve`, subnet routes | the tailnet | only what the ACL grants each user | the [tailnet ACL](#restrict-who-reaches-what-acls), then `allow in on tailscale0` |
| Web UIs (`8096`, `8080`, `9696`, `7878`, `8989`, `6767`, `3001`, `8090`, `9443`) | the LAN, or the tailnet through the subnet router ([1.7](#17-optional--subnet-router-for-the-whole-lan)) | allowed | Docker, bound to `LAN_IP` |
| Web UIs | anywhere else | not reachable | Docker, bound to loopback + `LAN_IP` only |
| qBittorrent peers | the internet | only through the VPN tunnel | gluetun ([VPN for qBittorrent](../vpn/README.md)) |
| Anything else listening on the host, IPv4 or IPv6 | anywhere | blocked | UFW default deny |

**The tailnet is filtered by the ACL, not by UFW.** `tailscaled` drops whatever the policy does
not grant before the packet reaches the kernel, so `allow in on tailscale0` only admits traffic
the ACL already allowed. With the example policy above, a non-admin reaches Jellyfin on `8096`
and nothing else — no SSH, no other Web UI. The subnet route
([1.7](#17-optional--subnet-router-for-the-whole-lan)) goes through the same filter: the LAN
addresses behind it are reachable only by whoever the ACL grants them to.

**Why there are no rules for the container ports.** Docker publishes ports by writing its own
iptables rules, and traffic to a published port is handed to the container before UFW's rules
are consulted. `ufw allow 8096` would change nothing, and `default deny` does not close them
either. What keeps the Web UIs on the LAN is the `host_ip` binding in the Compose files
([Host binding](../../README.md#host-binding)) — so a new service must follow the same loopback +
`LAN_IP` pattern. A bare `- 1234:1234` publishes on every interface, whatever UFW says.

Check from a LAN device:

```bash
ssh ubuntu@SERVER_IP               # logs in
curl -I http://SERVER_IP:8096      # Jellyfin answers
```

If SSH from the LAN times out after `ufw enable`, either the client's address is outside the
allowed subnet (some routers use `192.168.0.0/24` or a wider mask — check `ip route` again), or
the client is connecting over IPv6, for example through a `.local` name; use the IPv4
`SERVER_IP`. To undo everything: `sudo ufw disable`.

---

Next: [2. Tailscale on the client](02-tailscale-client.md) · Back to [expose index](README.md)
