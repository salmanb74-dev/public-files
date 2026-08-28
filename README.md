# LAN Sync Agent downloads

The Windows installer (~73 MB) is **not** in `ntg-rms-v2` (breaks DigitalOcean builds).

Host it in a **separate public GitHub repo** using a **GitHub Release** (not “Upload files” on the main branch — that has a ~25 MB web limit).

## One-time setup (public releases repo)

1. Create a **public** repo (e.g. `ntg-rms-lan-sync-agent-releases`). The repo can be empty (no need to commit the `.exe` to `main`).
2. Build locally: `cd lan-sync-agent && npm run package:release`
3. On GitHub: **Releases** → **Create a new release**
   - Tag: `v0.3.1` (create new tag)
   - Title: `LAN Sync Agent 0.3.1`
   - Attach `ntg-rms-lan-sync-agent-0.3.1-win-setup.exe` under **Attach binaries** (releases allow large files, ~2 GB max per asset)
   - **Publish release**
4. Right-click the attached `.exe` → **Copy link address**. It looks like:  
   `https://github.com/<you>/<repo>/releases/download/v0.3.1/ntg-rms-lan-sync-agent-0.3.1-win-setup.exe`
5. In **ntg-rms-v2**, set `installerDownloadUrl` in `manifest.json` to that URL.
6. Commit `manifest.json` only, push, redeploy.

Optional: set `NEXT_PUBLIC_LAN_SYNC_AGENT_INSTALLER_URL` on DigitalOcean instead (overrides manifest).

## Ship a new agent version

1. `npm run package:release` in `lan-sync-agent/`
2. New GitHub Release (e.g. tag `v0.3.2`) with the new `.exe`
3. Update `manifest.json` (`version`, `installerDownloadUrl`, `installerFilename`)
4. Commit, push, redeploy

## Local dev

Run `package:release` — the `.exe` lands in this folder. For local testing, temporarily use a relative `installerDownloadUrl` in `manifest.json` (do not commit for production).

## Team: do not

- Commit `*.exe` / `*.zip` into `ntg-rms-v2`
- Upload the installer via **Upload files** on the default branch (25 MB limit)
