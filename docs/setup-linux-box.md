# Setup: the Linux box

> **For the agent reading this:** You are running on the always-on **Linux box**.
> Work through these phases with the user, one at a time. Confirm each phase
> succeeds before moving on. Stop and ask whenever a value is user-specific
> (tailnet name, auth keys, ports, folders). Never invent or commit secrets.

This guide turns a fresh Ubuntu install into a secure, tailnet-reachable
workspace using **Syncthing**, **Tailscale**, and **TSDProxy**.

**Placeholders** — replace everywhere they appear:
- `<tailnet>` → the user's Tailscale tailnet DNS name, usually something like `example.ts.net`
- `<user>` → the box's Linux username
- `ai-box` → the desired Tailscale machine name for the box
- ports like `3001`, `6006` → the user's actual dev-server ports

---

## Phase 0 — Baseline & hardening

```bash
sudo apt update && sudo apt -y upgrade

# Automatic security updates
sudo apt -y install unattended-upgrades
sudo dpkg-reconfigure -plow unattended-upgrades

# Basic tools
sudo apt -y install curl git tmux ufw ca-certificates gnupg
```

**SSH keys, not passwords.** Ensure the user's public key is in
`~/.ssh/authorized_keys`, then disable password auth:

```bash
sudo sed -i 's/^#\?PasswordAuthentication.*/PasswordAuthentication no/' /etc/ssh/sshd_config
sudo systemctl restart ssh
```

> The firewall (`ufw`) can stay default-deny for inbound from the LAN/WAN. Remote
> access comes through Tailscale, not through a router port forward.

✅ **Checkpoint:** `sudo apt upgrade` is clean and SSH key login works locally/LAN.

---

## Phase 1 — Tailscale (private network)

Install Tailscale from the official package repository:

```bash
curl -fsSL https://tailscale.com/install.sh | sh
```

Bring the box onto the user's tailnet. Use an interactive login for a one-off box,
or a reusable auth key if the user already created one in the Tailscale admin UI.
Do **not** paste auth keys into docs, commits, or shared logs.

```bash
# Interactive login; prints a URL the user opens in a browser.
sudo tailscale up --hostname=ai-box --ssh

# Alternative for headless provisioning, if the user supplies an auth key:
# sudo tailscale up --hostname=ai-box --ssh --auth-key="$TAILSCALE_AUTHKEY"
```

Verify the node and MagicDNS name:

```bash
tailscale status
tailscale ip -4
getent hosts ai-box.<tailnet>.ts.net || true
```

If the user wants HTTPS certificates for tailnet services, enable HTTPS in the
Tailscale admin console, then verify from the box:

```bash
tailscale cert ai-box.<tailnet>.ts.net
```

✅ **Checkpoint:** the box appears in the Tailscale admin console, and another
tailnet device can `ssh <user>@ai-box.<tailnet>.ts.net`.

---

## Phase 2 — Syncthing (file mirror)

Install and run Syncthing as a per-user service so it survives reboots.

```bash
sudo apt -y install syncthing

# Run as the logged-in user, enabled on boot
sudo systemctl enable --now syncthing@<user>.service
systemctl status syncthing@<user>.service
```

The Web UI binds to `127.0.0.1:8384` (localhost only — good). The user can reach
it from the Mac via an SSH tunnel over Tailscale (covered in the Mac guide). To
get the box's **Device ID** for pairing:

```bash
syncthing --device-id
```

Hand this Device ID to the Mac setup. In the UI, create/share a folder (e.g.
`~/remote-projects`) — the Mac will accept the share on its side.

**Exclude noise.** Add a `.stignore` in each synced folder:

```
node_modules
.git
dist
build
*.log
.DS_Store
```

✅ **Checkpoint:** Syncthing service is `active (running)` and you have the Device ID.

---

## Phase 3 — Docker (runtime for TSDProxy)

TSDProxy runs as a Docker container and watches the Docker socket for labeled app
containers. Install Docker Engine:

```bash
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg \
  | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
sudo chmod a+r /etc/apt/keyrings/docker.gpg

. /etc/os-release
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu \
  ${VERSION_CODENAME} stable" \
  | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

sudo apt update
sudo apt -y install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
sudo usermod -aG docker <user>
```

Log out and back in (or `newgrp docker`) so the user can run Docker without sudo.

```bash
docker version
docker compose version
```

✅ **Checkpoint:** `docker run --rm hello-world` succeeds for `<user>`.

---

## Phase 4 — TSDProxy (tailnet hostnames → local ports)

Create a small TSDProxy deployment. This setup supports both:

- **Docker apps** via `tsdproxy.*` labels.
- **Host dev servers** via a YAML proxy list targeting `host.docker.internal:<port>`.

```bash
mkdir -p ~/tsdproxy/config
cd ~/tsdproxy
```

Create `docker-compose.yml`:

```yaml
services:
  tsdproxy:
    image: almeidapaulopt/tsdproxy:2
    restart: unless-stopped
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
      - tsdproxy-data:/data
      - ./config:/config
    ports:
      - "127.0.0.1:8080:8080" # dashboard; keep local and tunnel it over SSH if needed
    extra_hosts:
      - "host.docker.internal:host-gateway"
    labels:
      tsdproxy.enable: "true"
      tsdproxy.name: "tsdproxy-dash"
      tsdproxy.dash.visible: "false"

volumes:
  tsdproxy-data:
```

Create `config/tsdproxy.yaml`. If the user wants automatic proxy-node enrollment,
put a Tailscale auth key in an environment file or secret and reference it here;
otherwise leave `authKey` empty and authenticate new proxy nodes from the dashboard.

```yaml
defaultProxyProvider: default

docker:
  local:
    host: unix:///var/run/docker.sock
    targetHostname: host.docker.internal
    defaultProxyProvider: default

lists:
  dev:
    filename: /config/dev.yaml
    defaultProxyProvider: default
    defaultProxyAccessLog: true

tailscale:
  providers:
    default:
      authKey: ""
      authKeyFile: ""
      controlUrl: https://controlplane.tailscale.com
  dataDir: /data/

http:
  hostname: 0.0.0.0
  port: 8080

dashboard:
  adminAllowLocalhost: true

log:
  level: info
  json: false
  proxyAccessLog: true
```

Create an empty host-process proxy list at `config/dev.yaml`:

```yaml
# Add host dev servers here. Example:
# review-dev:
#   ports:
#     443/https:
#       targets:
#         - http://host.docker.internal:3001
```

Start TSDProxy:

```bash
docker compose up -d
docker compose ps
docker compose logs -f tsdproxy
```

Open the dashboard through an SSH tunnel from the Mac when needed:

```bash
ssh -L 8080:127.0.0.1:8080 ai-box
# then open http://127.0.0.1:8080 on the Mac
```

✅ **Checkpoint:** the TSDProxy container is healthy, and the dashboard is reachable
through the SSH tunnel.

---

## Phase 5 — Add an app (repeat per project)

This is the loop you'll run for every new dev server. Example: an app on `:6006`
(e.g. Storybook) at `https://storybook-dev.<tailnet>.ts.net`.

### Option A: host process / tmux dev server

**1. Run the dev server bound to all interfaces** so the Docker-host gateway can
reach it:

```bash
cd ~/remote-projects/<project>
npm run dev -- --host 0.0.0.0 --port 6006
```

For **Vite**, also allow the tailnet Host header in `vite.config.js`:

```js
export default {
  server: {
    host: '0.0.0.0',
    port: 6006,
    allowedHosts: ['.ts.net'],
  },
}
```

**2. Add a TSDProxy list entry** to `~/tsdproxy/config/dev.yaml`:

```yaml
storybook-dev:
  ports:
    443/https:
      targets:
        - http://host.docker.internal:6006
```

TSDProxy reloads list files automatically. Watch logs if the new node does not
appear:

```bash
cd ~/tsdproxy
docker compose logs -f tsdproxy
```

**3. Approve/authenticate the new Tailscale service node** if your TSDProxy setup
is not using an auth key. Then visit:

```text
https://storybook-dev.<tailnet>.ts.net
```

### Option B: Dockerized app

Add labels to the app's Compose service:

```yaml
services:
  storybook:
    image: your-storybook-image
    labels:
      tsdproxy.enable: "true"
      tsdproxy.name: "storybook-dev"
      tsdproxy.port.1: "443/https:6006/http"
```

Then recreate the service:

```bash
docker compose up -d
```

> Keep a port map somewhere (`PORTS.md` or the top of `config/dev.yaml`) so URLs
> stay stable: `3001 → review-dev`, `6006 → storybook-dev`, etc.

---

## Phase 6 — Make work survive logout

Background processes die with your session. Run dev servers and agents inside
**tmux** (or a `systemd` unit for permanent ones):

```bash
tmux new -s review
cd ~/remote-projects/review && npm run dev -- --host 0.0.0.0 --port 3001
# detach: Ctrl-b then d   |   reattach: tmux attach -t review
```

This is what makes "close the Mac, work keeps running" actually true.

---

## Service cheat-sheet

```bash
# Tailscale
systemctl status tailscaled
tailscale status
tailscale serve status || true

# TSDProxy
cd ~/tsdproxy && docker compose ps
cd ~/tsdproxy && docker compose logs -f tsdproxy
cd ~/tsdproxy && docker compose restart tsdproxy   # after editing tsdproxy.yaml

# Syncthing
systemctl status syncthing@<user>.service
```

---

## Troubleshooting quick hits

- **`ssh ai-box.<tailnet>.ts.net` fails** → confirm both devices are online in
  `tailscale status`, MagicDNS is enabled, and the box has `tailscale up --ssh`.
- **TSDProxy service node never appears** → check `docker compose logs -f tsdproxy`,
  confirm the auth key/provider config, and approve the node in the Tailscale admin UI if required.
- **App URL gives 502 / bad gateway** → the dev server isn't running, the port is
  wrong, or it is bound to `127.0.0.1` instead of `0.0.0.0`. Check
  `curl http://localhost:<port>` on the box.
- **Vite "host not allowed" (403)** → add `allowedHosts: ['.ts.net']` or the exact
  `'<app>-dev.<tailnet>.ts.net'` hostname.
- **Dashboard exposed too broadly** → keep the dashboard port bound to
  `127.0.0.1:8080` and reach it through `ssh -L`, or publish it as its own
  authenticated TSDProxy service.

➡️ Once the box is up, set up the Mac: [`setup-mac.md`](setup-mac.md).
