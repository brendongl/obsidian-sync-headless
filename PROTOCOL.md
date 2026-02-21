# Obsidian Sync Protocol — Research Notes

## Overview

Obsidian Sync uses a WebSocket-based protocol with end-to-end encryption.

## Authentication

The Obsidian app stores an account token in `localStorage` under `obsidian-account`. This token is used to:

1. Fetch vault list via REST API
2. Authenticate the WebSocket connection

### Fetching Vault Info

```javascript
// From Obsidian's own documentation
let data = await (await fetch('https://sync-xx.obsidian.md/vault/list', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({
    token: accountToken
  })
})).json();

// Returns: { shared: [...], vaults: [...] }
// Each vault has: { id, name, salt, encryption_version }
```

## Transport

- **Protocol:** WebSocket (WSS)
- **Endpoint:** `wss://sync-xx.obsidian.md` (xx = server number)
- **Messages:** Binary format (not JSON)

## Encryption

Source: https://obsidian.md/blog/verify-obsidian-sync-encryption/

- **Algorithm:** AES-256-GCM
- **Key derivation:** PBKDF2 from user password + vault salt
- **Encryption version:** Stored per-vault (currently version 0)
- **Each message** contains encrypted file content

### Key Derivation (from Obsidian's blog)

```javascript
async function getKey(password, salt) {
  const keyMaterial = await crypto.subtle.importKey(
    'raw',
    new TextEncoder().encode(password),
    'PBKDF2',
    false,
    ['deriveBits', 'deriveKey']
  );
  return crypto.subtle.deriveKey(
    {
      name: 'PBKDF2',
      salt: new TextEncoder().encode(salt),
      iterations: 320000,
      hash: 'SHA-256'
    },
    keyMaterial,
    { name: 'AES-GCM', length: 256 },
    true,
    ['encrypt', 'decrypt']
  );
}
```

### Decryption

```javascript
async function decrypt(base64Data, key) {
  const data = Uint8Array.from(atob(base64Data), c => c.charCodeAt(0));
  const iv = data.slice(0, 16);      // First 16 bytes = IV
  const encrypted = data.slice(16);   // Rest = ciphertext + tag
  const decrypted = await crypto.subtle.decrypt(
    { name: 'AES-GCM', iv },
    key,
    encrypted
  );
  return new TextDecoder().decode(decrypted);
}
```

## WebSocket Message Format

**Status: UNKNOWN — needs capture and analysis**

### What we need to discover:
- [ ] Connection handshake / auth message
- [ ] How vault ID is specified
- [ ] File list / manifest request
- [ ] Individual file pull format
- [ ] File push format
- [ ] Change notification format
- [ ] Conflict detection mechanism
- [ ] Version tracking (per-file timestamps? vector clocks?)

### Capture Method

Run Obsidian with DevTools open:
1. Network tab → filter by "Socket" (WebSocket)
2. Find connection to `sync-xx.obsidian.md`
3. Messages tab shows binary frames
4. Right-click → Copy as Base64
5. Decrypt using the key derivation above

## API Endpoints (discovered)

| Endpoint | Method | Purpose |
|---|---|---|
| `https://sync-xx.obsidian.md/vault/list` | POST | List vaults for account |
| `wss://sync-xx.obsidian.md/` | WS | Main sync connection |

## Open Questions

1. How are server numbers (`sync-xx`) assigned? Round-robin? Per-vault?
2. Is there a REST fallback or is WS the only transport?
3. How does selective sync work at the protocol level?
4. What happens on reconnect — full re-sync or delta?
5. Are there rate limits?
