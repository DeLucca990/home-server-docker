# 3. SSH Keys (OpenSSH)

Key-based login from each client device to the server, with password login turned off.

---

Tailscale SSH ([1.2](01-tailscale-server.md#12-join-the-tailnet)) covers logins over the tailnet
with no keys at all. OpenSSH is the other way in: it is what answers on the server's LAN address,
and what you fall back on when Tailscale is down or misconfigured — the UFW rule in
[1.10](01-tailscale-server.md#110-hardening) keeps port 22 open for exactly that. Out of the box it
accepts passwords, so anything on the home network can try to guess one. This guide gives each
client device its own key and then turns passwords off.

## 3.1 Which SSH answers where

| You connect to | Who answers | Keys from this guide |
|---|---|---|
| `ssh ubuntu@home-server` (MagicDNS) or `100.x.y.z` | Tailscale SSH, if the server ran `tailscale up --ssh` | ignored — access comes from the tailnet policy |
| `ssh ubuntu@SERVER_IP` (LAN address) | OpenSSH | used |

Without `--ssh`, OpenSSH answers on the tailnet address too, and the keys work there as well.

## 3.2 Check OpenSSH on the server

```bash
sudo apt install openssh-server
systemctl status ssh.socket ssh --no-pager
```

On Ubuntu 22.10 and later, `ssh.socket` is what listens on port 22 and starts `ssh.service` on the
first connection, so `ssh.service` showing `inactive` before anyone has connected is normal.

From the client, confirm that password login works before changing anything:

```bash
ssh ubuntu@SERVER_IP
```

The first connection asks you to confirm the server's fingerprint. Compare it with the one the
server reports, instead of answering `yes` blindly:

```bash
ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub    # on the server
```

## 3.3 Generate a key on the client

One key per device — laptop, desktop — so a lost device can be revoked without touching the others.

Check first whether the device already has one:

```bash
ls ~/.ssh/id_ed25519.pub
```

If it exists, reuse it and skip to [3.4](#34-install-the-public-key-on-the-server). `ssh-keygen`
asks before overwriting, and answering `y` would lock that device out of everywhere the old key
is installed.

macOS / Linux:

```bash
ssh-keygen -t ed25519 -C "$(whoami)@$(hostname -s)"
```

Windows (PowerShell — the OpenSSH client ships with Windows 10 and 11):

```powershell
ssh-keygen -t ed25519 -C "$env:USERNAME@$env:COMPUTERNAME"
```

Accept the default path and **set a passphrase**: the private key is just a file, and the
passphrase is what keeps a copied file from being usable on its own. The agent from
[3.5](#35-client-shortcut) means you will rarely type it.

| File | What it is |
|---|---|
| `~/.ssh/id_ed25519` | private key — never leaves this device |
| `~/.ssh/id_ed25519.pub` | public key — what goes on the server |

The `-C` comment ends up at the end of the public key, and is how you tell devices apart later in
[3.7](#37-add-or-revoke-a-device).

## 3.4 Install the public key on the server

macOS / Linux:

```bash
ssh-copy-id -i ~/.ssh/id_ed25519.pub ubuntu@SERVER_IP
```

It asks for the server password one last time and appends the key to `~/.ssh/authorized_keys` on
the server, with the right permissions.

Windows has no `ssh-copy-id`; pipe the key instead:

```powershell
Get-Content $env:USERPROFILE\.ssh\id_ed25519.pub | ssh ubuntu@SERVER_IP "mkdir -p ~/.ssh && chmod 700 ~/.ssh && cat >> ~/.ssh/authorized_keys && chmod 600 ~/.ssh/authorized_keys"
```

Then confirm the key alone is enough:

```bash
ssh -o PreferredAuthentications=publickey ubuntu@SERVER_IP
```

It must ask for the **key passphrase** (not the server password) and log in. If it answers
`Permission denied (publickey)`, fix that with [3.9](#39-common-problems) before going any further.

## 3.5 Client shortcut

In `~/.ssh/config` on macOS / Linux, or `%USERPROFILE%\.ssh\config` on Windows (create it if it
does not exist):

```text
IgnoreUnknown UseKeychain

Host home-server-lan
    HostName 192.168.1.50
    User ubuntu
    IdentityFile ~/.ssh/id_ed25519
    IdentitiesOnly yes
    AddKeysToAgent yes
    UseKeychain yes
```

From then on, `ssh home-server-lan` is all it takes.

| Option | Why |
|---|---|
| `HostName` | the server's LAN address — the same as `LAN_IP` in `.env` |
| `IdentitiesOnly yes` | offer only this key; an agent holding several can otherwise hit the server's attempt limit first (`Too many authentication failures`) |
| `AddKeysToAgent yes` | after the first passphrase prompt, the agent keeps the key for the rest of the session |
| `UseKeychain yes` | macOS only: stores the passphrase in the Keychain, so it survives reboots |
| `IgnoreUnknown UseKeychain` | lets the same file work on Linux and Windows, whose `ssh` does not know `UseKeychain` |

Do not name the alias `home-server`: that name already resolves through MagicDNS to the tailnet
address, where Tailscale SSH answers ([3.1](#31-which-ssh-answers-where)). If the server runs
without `--ssh`, add a second entry with `HostName home-server` for OpenSSH over the tailnet.

On Windows the agent service is disabled by default, so the passphrase is asked on every
connection until it is enabled (PowerShell as administrator):

```powershell
Get-Service ssh-agent | Set-Service -StartupType Automatic
Start-Service ssh-agent
```

## 3.6 Turn off password login

Only after [3.4](#34-install-the-public-key-on-the-server)'s test passes from every device that
needs access.

> ⚠️ Keep your current SSH session open the whole time and test from a **new** terminal. If
> something is wrong, the open session is how you fix it. Tailscale SSH is not affected by these
> settings and is a second way back in; a keyboard and monitor on the server is the third.

```bash
sudo tee /etc/ssh/sshd_config.d/00-hardening.conf >/dev/null <<'EOF'
PasswordAuthentication no
KbdInteractiveAuthentication no
PermitRootLogin no
PubkeyAuthentication yes
EOF
sudo sshd -t && sudo systemctl restart ssh
```

| Option | Why |
|---|---|
| `PasswordAuthentication no` | no password logins |
| `KbdInteractiveAuthentication no` | closes the PAM prompt that would otherwise still ask for the password |
| `PermitRootLogin no` | root never logs in directly — log in as `ubuntu` and use `sudo` |
| `PubkeyAuthentication yes` | already the default; stated so the file reads as the whole policy |

**Why `00-`.** Ubuntu's `/etc/ssh/sshd_config` includes `sshd_config.d/*.conf` at the top, in
alphabetical order, and for each option sshd keeps the **first** value it reads. Cloud-init and some
installers drop a `50-cloud-init.conf` with `PasswordAuthentication yes`; a file named `99-…` would
lose to it, `00-` wins.

`sshd -t` checks the configuration before the restart — a typo would otherwise leave the service
down. The restart only replaces the listener; open sessions keep running.

Verify the values sshd actually applies:

```bash
sudo sshd -T | grep -Ei '^(passwordauthentication|kbdinteractiveauthentication|permitrootlogin|pubkeyauthentication) '
```

Each of the four must show the value from the file. Then, from the client in a new terminal:

```bash
ssh -o PubkeyAuthentication=no ubuntu@SERVER_IP    # must fail: Permission denied (publickey)
ssh home-server-lan                                  # must log in with the key
```

## 3.7 Add or revoke a device

**Adding.** Generate the key on the new device ([3.3](#33-generate-a-key-on-the-client)). With
passwords off, `ssh-copy-id` from the new device can no longer authenticate, so install the key
from somewhere that already has access:

- Copy the new device's `id_ed25519.pub` to a device that already logs in — it is a public key,
  any channel will do — and append it from there:

  ```bash
  ssh home-server-lan 'cat >> ~/.ssh/authorized_keys' < id_ed25519.pub
  ```

- Or, if the new device is already on the tailnet, log in with Tailscale SSH
  (`ssh ubuntu@home-server`) and paste the key as a new line in `~/.ssh/authorized_keys`.

**Revoking.** On the server, list the installed keys with their comments:

```bash
ssh-keygen -lf ~/.ssh/authorized_keys
```

Then delete the line of the lost or retired device:

```bash
nano ~/.ssh/authorized_keys
```

## 3.8 Optional — port 22 only from the LAN

The UFW rule in [1.10](01-tailscale-server.md#110-hardening) (`sudo ufw allow 22/tcp`) accepts SSH
from anywhere that can reach the server. Narrow it to the home subnet (adjust to yours — check with
`ip route`), adding the new rule before removing the old one:

```bash
sudo ufw allow from 192.168.1.0/24 to any port 22 proto tcp
sudo ufw delete allow 22/tcp
sudo ufw status
```

Tailscale SSH keeps working: it arrives on `tailscale0`, which `allow in on tailscale0` already
covers.

## 3.9 Common problems

| Symptom | Likely cause | Fix |
|---|---|---|
| Still asked for the server password after 3.4 | key not installed, or permissions too open | on the server: `chmod 700 ~/.ssh && chmod 600 ~/.ssh/authorized_keys`; the home directory must not be group- or world-writable. `ssh -v` shows which keys the client offered |
| `Permission denied (publickey)` after 3.6 | the client is not offering the installed key | `ssh -v home-server-lan` and look for `Offering public key`; check `IdentityFile` in [3.5](#35-client-shortcut) |
| `Too many authentication failures` | the agent offered other keys first | `IdentitiesOnly yes` ([3.5](#35-client-shortcut)) |
| `Bad configuration option: usekeychain` | `UseKeychain` read by a non-macOS `ssh` | keep `IgnoreUnknown UseKeychain` as the first line of the file |
| `REMOTE HOST IDENTIFICATION HAS CHANGED` | server reinstalled, or another device took the LAN address | confirm the fingerprint on the server ([3.2](#32-check-openssh-on-the-server)), then `ssh-keygen -R SERVER_IP` on the client |
| `ssh ubuntu@home-server` logs in without using the key | that is Tailscale SSH, not OpenSSH | expected — see [3.1](#31-which-ssh-answers-where) |
| Windows asks for the passphrase on every connection | `ssh-agent` service disabled | enable it ([3.5](#35-client-shortcut)) |
| `sshd -t` prints an error | typo in `00-hardening.conf` | fix the file and rerun `sudo sshd -t` until it prints nothing, then restart |
| Locked out entirely | passwords off and no working key | Tailscale SSH (`ssh ubuntu@home-server`) if `--ssh` is on; otherwise keyboard and monitor on the server, then fix `~/.ssh/authorized_keys` or remove `00-hardening.conf` |

---

Previous: [2. Tailscale on the client](02-tailscale-client.md) · Back to [expose index](README.md)
