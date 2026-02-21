# Contributing

## How to Help

The biggest need right now is **protocol documentation**. If you can capture WebSocket traffic from Obsidian Sync, that's incredibly valuable.

### Capturing Traffic

1. Open Obsidian with DevTools (Ctrl+Shift+I)
2. Go to Network tab → filter by "WS" or "Socket"
3. Find the `sync-xx.obsidian.md` connection
4. Document the message sequence (don't share encrypted content!)
5. Open an issue or PR with your findings

### Code Contributions

- Follow existing code style
- Add tests for new protocol handling
- Document any protocol discoveries in PROTOCOL.md

### What NOT to share

- Your Obsidian account credentials
- Decrypted vault content
- Your encryption password or salt

## Code of Conduct

Be kind. We're all here to solve the same problem.
