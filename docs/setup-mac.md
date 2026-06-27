# Setup: the Mac

> **For the agent reading this:** You are running on the **Mac**. Work through
> these phases with the user. The Linux box should already be set up via
> [`setup-linux-box.md`](setup-linux-box.md) — you'll need a few values from it
> (the box's Syncthing **Device ID**, the **Tailscale hostname**, the **username**).
> Confirm each phase before moving on.

This guide connects your Mac to the box: **Tailscale** for private networking,
**Herdr remote** for working on it, and **Syncthing** for file mirroring.

**Placeholders** — replace everywhere:
- `<tailnet>` → the user's Tailscale tailnet DNS name, usually something like `example.ts.net`
- `<user>` → the box's Linux username
- `ai-box.<tailnet>.ts.net` → the box's Tailscale MagicDNS hostname

---

## Phase 0 — Prerequisites

```bash
# Install Homebrew if needed: https://brew.sh
brew install --cask tailscale
brew install syncthing
```

You'll also need your **IDE** and **[Herdr](https://herdr.dev/)** installed.

✅ **Checkpoint:** Tailscale is installed and `syncthing --version` works.

---

## Phase 1 — Join the tailnet

Open Tailscale and sign in with the same account/tailnet as the Linux box:

```bash
open -a Tailscale
```

Verify the Mac can see the box:

```bash
/Applications/Tailscale.app/Contents/MacOS/Tailscale status
ping ai-box.<tailnet>.ts.net
ssh <user>@ai-box.<tailnet>.ts.net
```

If you prefer a short SSH alias, add this to `~/.ssh/config`:

```sshconfig
Host ai-box
    HostName ai-box.<tailnet>.ts.net
    User <user>
```

Then connect:

```bash
ssh ai-box
```

✅ **Checkpoint:** `ssh ai-box` drops you into a shell on the box.

---

## Phase 2 — Herdr in remote mode

[Herdr](https://herdr.dev/) is what makes the box feel local. Point it at the box
over the SSH connection you just verified.

1. Open **Herdr** and choose **remote mode**.
2. Use the `ai-box` SSH host (the alias from Phase 1) as the connection target.
3. Open your project folder **on the box** (e.g. `~/remote-projects/<project>`).

Now commands, terminals, and agents you start run **on the box**, while you drive
them from the Mac. Closing the Mac doesn't stop work running on the box (especially
if you started it inside `tmux` — see the box guide).

> **Tip:** keep long-running agents inside `tmux` on the box so a dropped
> connection or a closed laptop never kills them.

✅ **Checkpoint:** A command run via Herdr (e.g. `hostname`) reports the **box's**
name, not the Mac's.

---

## Phase 3 — Syncthing pairing (file mirror)

This keeps a project folder on the Mac identical to the one on the box, so edits
the agent makes on the box appear in your Mac IDE within seconds.

Start Syncthing on the Mac:

```bash
brew services start syncthing
# Web UI: http://127.0.0.1:8384
```

**Reach the box's Syncthing UI** (it's localhost-only on the box) by tunneling it
over your SSH alias:

```bash
ssh -L 8384:127.0.0.1:8384 ai-box
# now open http://127.0.0.1:8384 on the Mac — but note BOTH UIs use 8384.
```

> If both UIs collide on `8384`, forward the box to a different local port, e.g.
> `ssh -L 8385:127.0.0.1:8384 ai-box` and open `http://127.0.0.1:8385` for the box.

**Pair the two devices:**

1. In the Mac UI → **Add Remote Device** → paste the box's **Device ID**
   (from `syncthing --device-id` on the box).
2. In the box UI → accept the Mac as a device.
3. **Share the folder:** on the box, share `~/remote-projects`; on the Mac, accept
   it and point it at your local projects folder (e.g. `~/remote-projects`).
4. Add a `.stignore` (both sides) to skip junk:

   ```
   node_modules
   .git
   dist
   build
   *.log
   .DS_Store
   ```

✅ **Checkpoint:** Create a file on the box → it appears on the Mac within seconds
(and vice-versa).

---

## Phase 4 — View apps running on the box

Any dev server the box exposes through TSDProxy is reachable from the Mac (or any
tailnet device) over Tailscale HTTPS — **no public domain, no public tunnel,
no same-network requirement**:

```
https://review-dev.<tailnet>.ts.net      → box's localhost:3001
https://storybook-dev.<tailnet>.ts.net   → box's localhost:6006
```

Just open the URL in a browser while connected to Tailscale. If the service node
was just created, the user may need to approve it in the Tailscale admin console
or authenticate it through the TSDProxy dashboard.

✅ **Checkpoint:** A browser on the Mac loads an app served from the box.

---

## You're done — the daily loop

1. Open **IDE + Herdr** on the Mac → connected to the box.
2. Start an **agent / build / dev server** → it runs **on the box**.
3. File changes mirror back via **Syncthing** → visible in your Mac IDE.
4. Open `https://<app>-dev.<tailnet>.ts.net` to see running apps.
5. **Close the Mac whenever.** The box keeps working. Reconnect later, anywhere.

---

## Troubleshooting quick hits

- **`ssh ai-box` fails** → confirm Tailscale is running on both devices and
  MagicDNS resolves `ai-box.<tailnet>.ts.net`.
- **`ssh` prompts for a password** → install your public key in
  `~/.ssh/authorized_keys` on the box; the box guide disables password auth.
- **Browser cannot resolve `<app>-dev.<tailnet>.ts.net`** → make sure the Mac is
  connected to Tailscale and the TSDProxy service node exists/was approved.
- **Files not syncing** → both devices must show **Connected** in Syncthing; check
  the folder is shared *and accepted* on both sides.
- **App URL gives 502** → the dev server isn't running on the box, or it's bound
  to `127.0.0.1` instead of `0.0.0.0`. See the box guide, Phase 5.
- **Syncthing UIs collide** → forward the box UI to a different local port (8385).

⬅️ Box not set up yet? Start with [`setup-linux-box.md`](setup-linux-box.md).
