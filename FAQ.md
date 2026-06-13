# FAQ

### What is Zefer?
A free, open-source tool that encrypts text and files into password-protected `.zefer` files using AES-256-GCM. Everything happens in your browser — no server ever stores, processes, or transmits your data. Share the encrypted file through any channel; only someone with the passphrase can open it.

### Is it really free?
Yes. Zefer is completely free and open source under the **MIT** license — no accounts, subscriptions, ads, or usage limits. You can also self-host it or use the official `zefer-cli`.

### Is it secure and private?
It uses **AES-256-GCM** authenticated encryption with **PBKDF2-SHA256** key derivation (up to 1,000,000 iterations). It is **zero-knowledge** and **100% client-side**: passphrases and keys never leave your device, there are no cookies or trackers, and security metadata (expiration, IP limits, secret question) is sealed inside the encrypted payload — not the public header. See [Security Architecture](Security-Architecture).

### Do I need an account?
No. No account, no email, no sign-up. Open the site, add your content, set a passphrase of at least 6 characters, and download the `.zefer` file.

### What is a `.zefer` file and how do I open it?
A portable, password-protected encrypted file containing your content plus the salt and IV needed for decryption. To open it, upload it back to Zefer (or use the [CLI](CLI) / [Library](Library)) and enter the correct passphrase. Without the passphrase it is unreadable. See [Binary File Format](Binary-File-Format).

### What can be seen without the passphrase?
Only the public header: format (ZEFB3/ZEFR3), content mode, PBKDF2 iterations, compression method, and any optional public hint/note. Expiration, IP allowlist, secret question, max attempts, and the content itself are sealed inside AES-256-GCM. Inspect any file with the [.zefer File Analyzer](zefer-File-Analyzer).

### What if I forget the passphrase?
It cannot be recovered. There is no backdoor, no reset, and no server-side copy — that is the point of zero-knowledge encryption. Use the [Password Generator and Analyzer](Password-Generator-and-Analyzer) to create and store strong passphrases safely.

### Are files compatible across the web app, CLI, and library?
Yes — identical binary format and cryptographic parameters. A file encrypted in one opens in the others. See [CLI](CLI), [Library](Library), [MCP Server](MCP-Server).

### How large a file can I encrypt?
Files are processed in 16 MB chunks, and the limit is **device-aware** (based on RAM/CPU/GPU). High-end machines can handle multiple gigabytes; the `/device` page shows your machine's limit.

### Is the expiration / IP allowlist a cryptographic guarantee?
The **content** is always protected by AES-256-GCM. Expiration, IP allowlist, and max-attempts are **policy checks** enforced by the client at decryption time (stored encrypted inside the payload). They raise the bar but are not the same as the cryptographic confidentiality of the content. See [Security Features](Security-Features).

### Can AI agents use Zefer?
Yes. `zefer-cli` exposes an [MCP Server](MCP-Server) with five tools (encrypt, decrypt, keygen, analyze, inspect) that runs locally over stdio with zero telemetry.

### How do I report a security vulnerability?
Follow responsible disclosure via the [Security Policy](https://github.com/carrilloapps/zefer/security/policy) / the `/security` page — please don't open a public issue for vulnerabilities.

### Who made Zefer?
[José Carrillo](https://github.com/carrilloapps). The project is open source (MIT) at https://github.com/carrilloapps/zefer.

---

📖 **Glossary — terms on this page:** [AES-256-GCM](Glossary#aes-256-gcm) · [PBKDF2](Glossary#pbkdf2) · [zero-knowledge](Glossary#zero-knowledge) · [public header](Glossary#public-header) · [MCP](Glossary#mcp) · [ZEFB3 / ZEFR3](Glossary#zefb3--zefr3) · [entropy](Glossary#entropy). Full list in the [Glossary](Glossary).
