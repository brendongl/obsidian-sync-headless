# obsidian-sync-headless

A lightweight, headless CLI daemon for [Obsidian Sync](https://obsidian.md/sync) — no Electron, no GUI, just your vault synced on a server.

## Why?

Obsidian Sync is great, but it requires the full Obsidian app (~500MB RAM) to run. If you want your vault on a headless server (for backups, AI agents, automation, or CI), you're out of luck.

This project reverse-engineers the Obsidian Sync protocol and implements a minimal Node.js daemon that:

- Authenticates with your Obsidian account
- Connects to the Sync WebSocket endpoint
- Pulls and pushes vault changes
- Watches local files for changes
- Handles E2E encryption/decryption
- Runs as a background service (~20-30MB RAM)

## Status

🔬 **Phase 1: Protocol Research** — Currently reverse-engineering the sync protocol.

See [PROTOCOL.md](./PROTOCOL.md) for documented findings.

## What We Know So Far

| Component | Status | Notes |
|---|---|---|
| Auth endpoint | 🟡 Partial | Token-based, via Obsidian account API |
| Transport | ✅ Known | WebSocket to `wss://sync-xx.obsidian.md` |
| Encryption | ✅ Known | AES-256 with per-vault salt, [documented by Obsidian](https://obsidian.md/blog/verify-obsidian-sync-encryption/) |
| Message format | 🔴 Unknown | Binary messages, needs capture & analysis |
| Conflict resolution | 🔴 Unknown | Version vectors? CRDTs? TBD |
| File watching | ✅ Trivial | fs.watch / inotify |

## Roadmap

- [ ] **Phase 1:** Capture and document the WebSocket protocol
- [ ] **Phase 2:** Implement auth + read-only sync (pull only)
- [ ] **Phase 3:** Implement push (local changes → remote)
- [ ] **Phase 4:** Conflict resolution
- [ ] **Phase 5:** Publish as npm package + Docker image

## Requirements

- Node.js 18+
- An active [Obsidian Sync](https://obsidian.md/sync) subscription
- Your Obsidian account credentials

## License

MIT

## Contributing

PRs welcome! See [CONTRIBUTING.md](./CONTRIBUTING.md) for guidelines.

This project is community-driven. If you've captured WebSocket traffic or have insights into the protocol, open an issue!
