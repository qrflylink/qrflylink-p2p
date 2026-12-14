# QrFlyLink P2P (`qrflylink.com`)

**Private, zero-server peer-to-peer file, note, and AI prompt sharing via QR code and encrypted WebRTC.**

[![License: MIT](https://shields.io)](LICENSE)
[![Zero Dependencies](https://shields.io)](#architecture)

QrFlyLink lets you instantly bridge your phone and computer (or two browsers) without accounts, cloud uploads, or app installations. Open the page, scan the QR code, and transfer files or text directly between devices over encrypted WebRTC data channels.

🌐 **Live App:** [https://qrflylink.com](https://qrflylink.com)

---

## ✨ Key Features

- **Instant QR Pairing:** Generates a unique room ID and encryption key locally using `crypto.randomUUID()`.
- **Zero Server Storage:** Files and notes never touch a backend database or cloud bucket. Everything stays strictly in browser RAM (`Blob` URLs) and is wiped on refresh or tab close.
- **Client-Side Auto-Redaction:** Automatically scans and masks emails, phone numbers, and common API key patterns (OpenAI, GitHub, Google, AWS, Stripe) in your browser *before* transmission.
- **Print-Only Mode (No Download) + Remote Wipe:** Send PDFs or images for printing without exposing a download button. Auto-wipes from the receiver's memory after printing, or lets you trigger an instant **Remote Wipe** at any time.
- **Frictionless Desktop & Mobile UX:** Supports drag-and-drop, `Ctrl+V` clipboard file/image pasting, magic-byte MIME type verification, and up to **100 MB** per file.

---

## 🔒 Security & Privacy Architecture

- **URL Fragment Credentials:** Room IDs and keys live exclusively in the URL fragment (`#room=...&key=...`), ensuring they are never sent to HTTP servers or logged in server access logs.
- **End-to-End Encrypted Transport:** Uses [Trystero](https://github.com) for decentralized WebRTC signaling and establishes encrypted peer-to-peer WebRTC (`DTLS`/`SRTP`) data channels.
- **Strict Content Security Policy (CSP) & SRI:** Enforces a tight CSP header, blocks `<object>` embeds, verifies `qrcode.min.js` with a SHA-512 Subresource Integrity hash, and renders all user content via `.textContent` to prevent XSS.
- **Zero Tracking:** No cookies, no analytics, no telemetry scripts, and no `localStorage` persistence.

> **Note on WebRTC & Print-Only Mode:** Direct WebRTC connections inherently expose peer IP addresses to connected devices in the room. Additionally, browsers cannot physically block OS screenshots or "Save as PDF" in the system print dialog—only pair with devices and print shops you trust.

---

## 🛠️ Architecture & Self-Hosting

The entire application lives in a single, dependency-free `index.html` file (~1,260 lines of vanilla HTML, CSS, and ES Modules)—making it trivial to audit or self-host.

### Run Locally
Because WebRTC and ES modules require a secure context (`HTTPS` or `localhost`), serve the directory with any static server:

```bash
# Using Python
python3 -m http.server 8080

# Or using Node.js (npx)
npx serve .
```
Then open `http://localhost:8080` in two browser windows or devices on your network.

---

## 📄 License

Released under the [MIT License](LICENSE).
