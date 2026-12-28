<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/hero-light.svg">
  <img alt="y0uall: Rust Systems, Offensive Security, and Autonomous Agents" src="assets/hero-dark.svg" width="100%">
</picture>

<br>

I build in **Rust** because I want single binaries, predictable behavior, and direct access to the operating system. Lately that means automating recon workflows, engineering low-level security tooling, and building self-hosted AI agents that run reliably on your own hardware.

## Selected Work

### [pwnbox](https://github.com/y0uall/pwnbox)
<sub>`Public` &nbsp;·&nbsp; `Rust Edition 2024` &nbsp;·&nbsp; `MIT`</sub>

Automated recon and enumeration pipeline for HackTheBox. Built on `tokio` around a 6-phase async workflow covering TCP/UDP scanning, web discovery, and 14 parallel service modules (SMB, LDAP, Kerberos, SSH, WinRM, SQL, and more). Includes default credential checks, shared AD user correlation, text/JSON reporting, and `--fast` / `--resume` / `--watch` modes.

### clawsh Ecosystem
<sub>`Private` &nbsp;·&nbsp; `Rust` &nbsp;·&nbsp; `Linux & Windows`</sub>

Self-contained command-and-control suite built as a zero-dependency Rust workspace: a single-binary async handler, a compact cross-platform implant using raw syscalls and the Windows NT API, and a shared cryptographic wire protocol.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/clawsh-arch-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/clawsh-arch-light.svg">
  <img alt="clawsh ecosystem architecture: clawsh handler connected via clawsh-proto to clawsh-imp implant" src="assets/clawsh-arch-dark.svg" width="100%">
</picture>

### Autonomous AI Agents
<sub>`Private` &nbsp;·&nbsp; `Rust` &nbsp;·&nbsp; `Ongoing R&D`</sub>

Building self-hosted autonomous agent runtimes in Rust, focused on persistent long-term memory, background task orchestration, multi-agent delegation across specialized models, encrypted credential vaults, and explicit approval boundaries for sensitive actions.

## Focus & Tooling

| Area | Stack |
| :--- | :--- |
| **Languages** | Rust (Edition 2024, `tokio`), Python, Bash |
| **Systems & Internals** | Linux (raw syscalls, `memfd`, PTY), Windows (NT API, ConPTY), networking |
| **Security & Crypto** | Offensive recon & enumeration, C2 wire protocols, `X25519`, `ChaCha20-Poly1305`, TLS |
| **Environment** | Linux |
