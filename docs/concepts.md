# Concepts — how the pieces fit together

Read this once and the two setup guides will make sense. The whole system is just
four tools cooperating. Here's what each one is for and why it's there.

---

## The mental model

There are two machines:

- **The Mac** — where you work. IDE, terminal, where you edit and review.
- **The box** — an always-on Linux mini PC where the actual work runs: agents,
  builds, dev servers, tests.

The goal: make the box feel like a natural extension of your Mac, reachable from
anywhere, while keeping it private.

```
   MAC                                             LINUX BOX
   ───                                             ─────────
   IDE + terminal  ──── Herdr (SSH over TS) ─────▶ shell, agents, servers
   project folder  ◀─── Syncthing ──────────────▶ project folder (mirror)
   browser         ◀─── Tailscale HTTPS ────────▶ TSDProxy ──▶ localhost:PORT
```

---

## 1. Herdr (remote mode) — the connection

[Herdr](https://herdr.dev/) in remote mode connects your local environment to the
box over **SSH**. You drive everything from the Mac, but commands, agents, and
processes execute on the box.

- **Why it matters:** you get the box's compute and persistence with your Mac's
  comfort. Start an agent through Herdr, and it's running on the box — not your laptop.
- **Key property:** because the process lives on the box, **closing your Mac
  doesn't kill it.** (Pair with `tmux`/`systemd` on the box for true persistence.)

---

## 2. Syncthing — the file mirror

[Syncthing](https://syncthing.net/) continuously syncs chosen folders between the
Mac and the box — **peer-to-peer, encrypted, no cloud**.

- **Why it matters:** an agent on the box edits a file → Syncthing pushes it to
  the Mac → it appears in your IDE within seconds. You edit on the Mac → it lands
  on the box. Both sides always hold the same files.
- **Mental model:** like a private, two-way Dropbox that you fully control.
- **Gotcha:** sync ≠ backup. Use `.stignore` to exclude `node_modules`, build
  artifacts, and anything huge or machine-specific.

---

## 3. Tailscale — the private network

[Tailscale](https://tailscale.com/) creates a WireGuard-based private network
(tailnet) between your devices. The Mac and the Linux box get stable names like:

```
ai-box.<tailnet>.ts.net
```

- **Why it matters:** you can reach the box from anywhere **without opening router
  ports, needing a static IP, or putting dev services on the public internet.**
- **What rides the tailnet:** SSH, Syncthing discovery/traffic, TSDProxy hostnames,
  and any other private service you choose.
- **Security:** only devices/users in your tailnet can connect by default. Keep it
  that way unless you intentionally enable Tailscale Funnel for a public service.

```
Mac SSH/browser ──▶ Tailscale mesh ──▶ ai-box.<tailnet>.ts.net ──▶ box
```

---

## 4. TSDProxy — tailnet names → local ports

[TSDProxy](https://almeidapaulopt.github.io/tsdproxy/) is a reverse proxy that
creates Tailscale nodes for your services and routes each one to a local target.
It can discover Docker containers via labels, and it can also read a YAML list for
host processes that are not running in Docker.

- **Why it matters:** you run many apps on the box (`:3000`, `:5173`, `:6006`…).
  TSDProxy lets each one have a clean HTTPS URL like
  `app-dev.<tailnet>.ts.net` instead of juggling port numbers.
- **Add an app = add a list entry or Docker labels.** TSDProxy reloads list files
  automatically, and Docker labels are picked up from the Docker socket.

Static host-process example:

```yaml
review-dev:
  ports:
    443/https:
      targets:
        - http://host.docker.internal:3001
```

Docker-container example:

```yaml
labels:
  tsdproxy.enable: "true"
  tsdproxy.name: "storybook-dev"
  tsdproxy.port.1: "443/https:6006/http"
```

---

## Hostname scheme

Use service names that make sense in your tailnet:

```
review-dev.<tailnet>.ts.net     → localhost:3001 on the box
storybook-dev.<tailnet>.ts.net  → localhost:6006 on the box
```

Unlike a public DNS + CDN setup, you do not need a public domain or wildcard DNS
record for every app. TSDProxy creates Tailscale-backed hostnames, and Tailscale's
MagicDNS resolves them for devices in your tailnet.

---

## How a new app goes live (the 30-second version)

For a host process:

1. Run the dev server on the box, bound to `0.0.0.0:<port>`.
2. Add `<app>-dev` to the TSDProxy proxy list with target `http://host.docker.internal:<port>`.
3. Open `https://<app>-dev.<tailnet>.ts.net` from any tailnet device.

For a Docker container:

1. Add `tsdproxy.enable=true`, `tsdproxy.name=<app>-dev`, and any needed
   `tsdproxy.port.*` labels.
2. Recreate the container.
3. Open `https://<app>-dev.<tailnet>.ts.net` from any tailnet device.

Full commands are in [`setup-linux-box.md`](setup-linux-box.md).

---

## Putting it together: a day in the life

1. Morning, coffee shop. Open IDE + Herdr on the Mac → connected to the box.
2. Tell an agent to refactor a service. It runs **on the box**.
3. Watch files change live in your IDE (Syncthing mirroring them over).
4. Open `https://app-dev.<tailnet>.ts.net` to see the running result.
5. Laptop battery dying? Close it. The agent keeps going on the box.
6. Evening, home. Reconnect. The work finished hours ago.

Next: pick your machine and follow its guide —
[box](setup-linux-box.md) or [Mac](setup-mac.md).
