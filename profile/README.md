<div align="center">
  <img src="https://raw.githubusercontent.com/HotaruProject/Hotaru/develop/hotaru/assets/banner.png" alt="Hotaru banner" width="100%">
  <br /><br />

[![Hotaru][hotaru-badge]][hotaru-url]
[![Website][website-badge]][website-url]
[![License][license-badge]][license-url]
<br />
[![GoyGram][goygram-badge]][goygram-url]
[![Python][python-badge]][python-url]
[![Community][telegram-badge]][telegram-url]

  <p>Security-first Telegram userbot ecosystem built on GoyGram with Linux namespace isolation.</p>
</div>

> [!TIP]
> Visit the web portal and documentation at **[hotaruproject.github.io](https://hotaruproject.github.io/)**.

> [!NOTE]
> Hotaru isolates third-party userbot modules at the OS level. Each module runs in its own Linux mount and network namespace, so untrusted scripts cannot inspect your session files, encryption keys, or system directories.

## Overview

The Hotaru Project maintains an open-source Telegram userbot runtime focused on process containment, explicit capability privileges, and modular extension development.

Legacy userbot engines execute third-party code in the same interpreter as the core Telegram client, exposing plaintext session strings and encryption keys to untrusted scripts. Hotaru solves this by decoupling the core process from modular workers via Linux namespaces and restricted IPC channels.

## Core Repositories

| Repository | Description | Primary Stack |
| --- | --- | --- |
| **[Hotaru](https://github.com/HotaruProject/Hotaru)** | The core Telegram userbot, supervisor, capability gate, and sandbox runtime | Python 3.13, GoyGram, Linux Namespaces |
| **[hotaruproject.github.io](https://github.com/HotaruProject/hotaruproject.github.io)** | Documentation portal, 292 extended MTProto methods catalog, and AI agent skill | React, Vite, Tailwind CSS, WebGL |
| **[.github](https://github.com/HotaruProject/.github)** | Organization profile and shared community health templates | Markdown, GitHub Workflows |

## Security Architecture

```
Telegram Network
       │
       ▼ (MTProto / GoyGram 0.8.28)
┌──────────────────────────────────────────────────────────┐
│                      Hotaru Core                         │
│  - Multi-Account Supervisor                              │
│  - Encrypted Master Vault (sanctuary/hotaru.vault)       │
│  - Shield Rate Limiter & FloodWait Guard                 │
│  - Singularity Mini App Engine (port 8787)               │
└──────────────────────────┬───────────────────────────────┘
                           │ IPC Gate (UNIX sockets)
       ┌───────────────────┼───────────────────┐
       ▼                   ▼                   ▼
┌──────────────┐    ┌──────────────┐    ┌──────────────┐
│ Worker 1     │    │ Worker 2     │    │ Worker 3     │
│ CLONE_NEWNS  │    │ CLONE_NEWNS  │    │ CLONE_NEWNS  │
│ CLONE_NEWNET │    │ CLONE_NEWNET │    │ CLONE_NEWNET │
│ nobody:65534 │    │ nobody:65534 │    │ nobody:65534 │
│ mod_a.hmod   │    │ mod_b.hmod   │    │ mod_c.hmod   │
└──────────────┘    └──────────────┘    └──────────────┘
```

1. **Linux Namespace Containment**:
   Modules (`.hmod`) execute inside unprivileged worker processes isolated with `CLONE_NEWNS`, `CLONE_NEWIPC`, `CLONE_NEWUTS`, and `CLONE_NEWNET`. Workers run as user `nobody` (`uid: 65534`) on an ephemeral `tmpfs` root.

2. **Capability Security Model**:
   Modules declare requested permissions explicitly in their manifest:
   - `mt`: Access to Telegram MTProto RPC methods on `ctx`.
   - `state`: Scoped SQLite database persistence isolated per module ID.
   - `net`: Outbound HTTP traffic routed through a security proxy. If omitted, the network namespace blocks outbound sockets at the kernel level.
   - `files`: Temporary scratchpad filesystem inside the sandbox.

3. **Master Encryption Vault**:
   Session strings, database entries, and authorization keys are stored on disk encrypted with AES-GCM in `sanctuary/hotaru.vault`. Master secrets are never passed into module worker environments.

4. **Zero Comments Policy**:
   All production code, core modules, and `.hmod` files maintain documentation integrity without inline comment bloat.

## Quick Installation

Run the interactive installer on any supported Linux system:

```bash
curl -fsSL https://raw.githubusercontent.com/HotaruProject/Hotaru/main/install.sh | bash
```

The installer verifies prerequisites, prompts for Telegram API credentials, and configures your preferred runtime (systemd service, Docker Compose, or Proxmox LXC).

## Module Development (.ld)

Modules are loaded live in Telegram without restarting the core process:
1. Save your script with a `.hmod` extension. The `HOTARU = { ... }` manifest must be the very first statement.
2. Send the file document to any chat or Saved Messages.
3. Reply to the document with `.ld`.
4. Hotaru verifies the AST, checks requested capabilities, spawns an isolated worker, and displays an activation card.

Explore all 292 extended MTProto methods and code patterns in the [Developer Documentation](https://hotaruproject.github.io/#docs).

## AI Coding Assistants

We maintain an official instruction file (`SKILL.md`) for AI agents (Antigravity, Cursor, Claude Code, ChatGPT) to write correct, sandboxed `.hmod` modules:

- Download: **[hotaruproject.github.io/skill/SKILL.md](https://hotaruproject.github.io/skill/SKILL.md)**

## Community & Support

- **Telegram Community**: [t.me/HotaruProject](https://t.me/HotaruProject)
- **Security Vulnerability Reports**: See [SECURITY.md](SECURITY.md)

## License

Software published by the Hotaru Project is licensed under the GNU Affero General Public License v3.0 (AGPL-3.0). See [LICENSE](LICENSE) for details.

[hotaru-badge]: https://img.shields.io/badge/Hotaru-Core_Userbot-000000.svg?style=for-the-badge&logo=telegram&logoColor=white
[hotaru-url]: https://github.com/HotaruProject/Hotaru
[website-badge]: https://img.shields.io/badge/Website-hotaruproject.github.io-000000.svg?style=for-the-badge&logo=githubpages&logoColor=white
[website-url]: https://hotaruproject.github.io/
[license-badge]: https://img.shields.io/badge/License-AGPL_3.0-blue.svg?style=for-the-badge
[license-url]: LICENSE
[goygram-badge]: https://img.shields.io/badge/GoyGram-0.8.28-F58220.svg?style=for-the-badge&logo=telegram&logoColor=white
[goygram-url]: https://pypi.org/project/goygram/
[python-badge]: https://img.shields.io/badge/Python-3.13+-3776AB.svg?style=for-the-badge&logo=python&logoColor=white
[python-url]: https://www.python.org/
[telegram-badge]: https://img.shields.io/badge/Telegram-Community-2CA5E0.svg?style=for-the-badge&logo=telegram&logoColor=white
[telegram-url]: https://t.me/HotaruProject
