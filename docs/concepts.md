# Concepts — how the pieces fit together

Read this once and the two setup guides will make sense. The whole system is just
four tools cooperating. Here's what each one is for and why it's there.

---

## The mental model

There are two machines:

- **The Mac** — your *cockpit*. IDE, terminal, where you think and review.
- **The box** — your *engine room*. An always-on Linux mini PC where the actual
  work runs: agents, builds, dev servers, tests.

The goal: make the box feel like a natural extension of your Mac, reachable from
anywhere, while keeping it secure.

```
   COCKPIT (Mac)                                ENGINE ROOM (Linux box)
   ─────────────                                ───────────────────────
   IDE + terminal  ──── Herdr (SSH) ──────────▶ shell, agents, servers
   project folder  ◀─── Syncthing ───────────▶ project folder (mirror)
   browser         ◀─── Cloudflare Tunnel ───▶ Caddy ──▶ localhost:PORT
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

## 3. Cloudflare Tunnel — secure ingress with no open ports

A [Cloudflare Tunnel](https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/)
runs as a small daemon (`cloudflared`) on the box. It makes an **outbound**
connection to Cloudflare; all inbound traffic rides back down that tunnel.

- **Why it matters:** you can reach the box from anywhere **without opening a
  single router port, without a static IP, without exposing your home network.**
- **What rides the tunnel:** your SSH route and every web app, each on its own
  hostname.
- **Security:** put **Cloudflare Access** in front so only *you* can reach these
  hostnames — they're on the public internet otherwise.

```
Browser anywhere ─https─▶ Cloudflare edge ─tunnel─▶ cloudflared ─http─▶ Caddy ─▶ app
                          (HTTPS terminates       (outbound conn
                           here, free SSL)          from the box)
```

---

## 4. Caddy — friendly names → local ports

[Caddy](https://caddyserver.com/) is a tiny reverse proxy on the box. The tunnel
forwards all web traffic to Caddy on port 80, and Caddy routes each hostname to
the right local port.

- **Why it matters:** you run many apps on the box (`:3000`, `:5173`, `:6006`…).
  Caddy lets each one have a clean URL like `app-dev.example.com` instead of
  juggling port numbers.
- **Add an app = add a few lines** to Caddy + one DNS record. No tunnel restart.

```caddyfile
http://app-dev.example.com {
    reverse_proxy localhost:5173
}
```

---

## The hostname scheme (and one important gotcha)

Use **single-level** subdomains like `app-dev.example.com`, not two-level ones
like `app.dev.example.com`.

**Why:** Cloudflare's *free* Universal SSL covers the apex (`example.com`) and
**one** wildcard level (`*.example.com`). A two-level name (`*.dev.example.com`)
isn't covered and fails the TLS handshake at the edge unless you pay for Advanced
Certificate Manager.

So the convention throughout these docs is:

```
review-dev.example.com   → localhost:3001
storybook-dev.example.com → localhost:6006
```

One label deep → covered by the free `*.example.com` cert. ✅

---

## How a new app goes live (the 30-second version)

1. Run the dev server on the box, bound to `0.0.0.0:<port>`.
2. Add a DNS route so `<app>-dev.example.com` points at the tunnel.
3. Add a Caddy block mapping that hostname → `localhost:<port>`.
4. Reload Caddy.
5. (Recommended) Protect it with Cloudflare Access.

That's it — reachable over HTTPS from any network. Full commands are in
[`setup-linux-box.md`](setup-linux-box.md).

---

## Putting it together: a day in the life

1. Morning, coffee shop. Open IDE + Herdr on the Mac → connected to the box.
2. Tell an agent to refactor a service. It runs **on the box**.
3. Watch files change live in your IDE (Syncthing mirroring them over).
4. Open `https://app-dev.example.com` to see the running result.
5. Laptop battery dying? Close it. The agent keeps going on the box.
6. Evening, home. Reconnect. The work finished hours ago.

Next: pick your machine and follow its guide —
[box](setup-linux-box.md) or [Mac](setup-mac.md).
