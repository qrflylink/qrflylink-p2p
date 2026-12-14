# QrFlyLink (`qrflylink.com`)

Direct browser-to-browser file, note, and prompt sharing via QR code.

[![License: MIT](https://shields.io)](LICENSE)
[![Zero Dependencies](https://shields.io)](#self-hosting)

**Live App:** [qrflylink.com](https://qrflylink.com)

## Features
- **Instant Pairing:** Local room and key generation using `crypto.randomUUID()`.
- **RAM-Only Storage:** No backend database; temporary blobs clear on tab close.
- **Auto-Redaction:** Masks emails, phone numbers, and common API tokens before sending.
- **Print-Only & Wipe:** Hides download buttons for print jobs and supports remote wipe.
- **Fast Input:** Drag-and-drop, clipboard paste, and file transfers up to 100 MB.

## Security & Privacy
- **Hash Credentials:** Room parameters stay in `#room=...&key=...` so servers never log them.
- **Encrypted Channels:** Decentralized signaling via [Trystero](https://github.com) over encrypted WebRTC.
- **Hardened Page:** Strict CSP headers, SHA-512 script integrity, and XSS-safe DOM rendering.
- **No Tracking:** Zero cookies, analytics, or `localStorage`.

> WebRTC reveals peer IPs to connected devices, and browsers cannot block screenshots. Only pair with trusted devices.

## Self-Hosting
Serve the static `index.html` file over HTTPS or `localhost`:

```bash
python3 -m http.server 8080
```

## License
[MIT](LICENSE)
