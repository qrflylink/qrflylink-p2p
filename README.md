# QrFlyLink (`qrflylink.com`)

Direct browser-to-browser file, folder, note, and prompt sharing via QR code.

**Live App:** [qrflylink.com](https://qrflylink.com)

## Features
- **Instant Pairing:** Local room and key generation using `crypto.randomUUID()`.
- **RAM-Only Storage:** No backend database; temporary blobs clear on tab close or page unload, with confirmation prompts before accidental refreshes, clears, or room resets.
- **Auto-Redaction:** Masks emails, phone numbers, Bearer tokens, and common API keys (`sk-`, `sk-ant-`, `ghp_`, `AIza`, `AKIA`, `sk_live_`, `xox...`) locally before sending, with a live redaction count.
- **Print-Only & Remote Wipe:** Renders PDFs onto off-screen canvases to hide browser PDF download toolbars, auto-wipes after printing, and supports sender-triggered remote wipe.
- **Fast Input & Folder Auto-Zip:** Drag-and-drop files or entire folders (automatically zipped client-side via `fflate`), clipboard paste (`Ctrl+V`), and P2P transfers up to **500 MB** (subject to available device RAM).

## Security & Privacy
- **Hash-Only Credentials:** Room parameters stay strictly in `#room=...&key=...` (any `?room=` or `?key=` query parameters are stripped immediately without being read) so HTTP servers never log them.
- **Encrypted Channels:** Decentralized signaling via [Trystero](https://github.com) over encrypted WebRTC (DTLS/SRTP) with configurable STUN/TURN ICE servers.
- **Hardened Page:** Strict CSP headers, SHA-512 script integrity, deterministic `fileId` metadata matching, and XSS-safe DOM rendering.
- **No Tracking:** Zero cookies, analytics, or `localStorage`.

> WebRTC reveals peer IPs to connected devices, and browsers cannot block screenshots. Only pair with trusted devices.

## Self-Hosting
Serve the static `index.html` file over HTTPS or `localhost`:

```bash
python3 -m http.server 8080
```

## License
[MIT](LICENSE)
