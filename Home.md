# Zefer Wiki

**Zefer** is a 100% client-side encryption tool that turns text and files into password-protected **`.zefer`** files using **AES-256-GCM**. Everything happens in your browser — no server ever stores, processes, or transmits your data. It is free, open source (MIT), and created by [José Carrillo](https://github.com/carrilloapps).

- **Live app:** https://zefer.carrillo.app
- **Repository:** https://github.com/carrilloapps/zefer
- **CLI companion:** https://github.com/carrilloapps/zefer-cli
- **LLM context:** https://zefer.carrillo.app/llms.txt

> Files created by the web app, the CLI, and the library are **fully cross-compatible** — identical binary format and cryptographic parameters.

## What makes Zefer different

- **Zero-knowledge & client-side.** Encryption and decryption run entirely in the browser via the Web Crypto API. Passphrases and keys never leave your device. There are no accounts, cookies, or trackers.
- **Authenticated encryption.** AES-256-GCM with PBKDF2-SHA256 key derivation (300k / 600k / 1,000,000 iterations).
- **Security metadata is sealed inside the ciphertext.** Expiration, IP allowlist, secret question, and max-attempts live *inside* the AES-256-GCM payload — not in the public header — so they cannot be read or tampered with without the passphrase.
- **Four channels, one format.** Use Zefer from the **web app**, the **CLI**, an **MCP server** for AI agents, or as a **Node.js library** — all producing the same `.zefer` files.

## Start here

- **[Getting Started](Getting-Started)** — encrypt and decrypt your first secret.
- **[How It Works](How-It-Works)** — the end-to-end flow, step by step.
- **[Security Architecture](Security-Architecture)** — the cryptographic model in detail.

## Reference

| Topic | Page |
|---|---|
| Cryptography & key derivation | [Security Architecture](Security-Architecture) |
| `.zefer` binary layout | [Binary File Format](Binary-File-Format) |
| Expiration, dual key, reveal key, IP, secret question | [Security Features](Security-Features) |
| Encrypt/decrypt via the URL | [URL Parameters](URL-Parameters) |
| Command line | [CLI](CLI) |
| AI agents (Model Context Protocol) | [MCP Server](MCP-Server) |
| Programmatic Node.js API | [Library](Library) |
| Password generation & strength analysis | [Password Generator and Analyzer](Password-Generator-and-Analyzer) |
| Inspect any `.zefer` without the passphrase | [.zefer File Analyzer](zefer-File-Analyzer) |
| Install, PWA, self-hosting | [Install and Self-Hosting](Install-and-Self-Hosting) |
| Stack, structure, theming | [Architecture and Tech Stack](Architecture-and-Tech-Stack) |
| Privacy, GDPR/CCPA/LGPD | [Privacy and Compliance](Privacy-and-Compliance) |
| Develop & contribute | [Contributing](Contributing) |
| Common questions | [FAQ](FAQ) |

## License

MIT © José Carrillo. See the repository [`LICENSE`](https://github.com/carrilloapps/zefer/blob/main/LICENSE).
