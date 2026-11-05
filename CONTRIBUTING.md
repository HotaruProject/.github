# Contributing to Hotaru Project

Thank you for your interest in contributing to the Hotaru Project. Hotaru is a security-first Telegram userbot runtime built on GoyGram and Linux namespace isolation.

## Core Rules & Invariants

1. **Zero Comments Policy**:
   Production Python files, `.hmod` modules, and web source code must contain zero comments (`#`, `//`, `/* */`). Write clean, self-describing code without placeholder or redundant comments.

2. **Sandbox Boundary Preservation**:
   Never weaken the capability firewall, denylist, or Linux namespace sandbox (`relay/` package). The separation between the core process and module workers is the fundamental security boundary of the project.

3. **Vault and Session Protection**:
   Never output or log vault keys, session strings, or auth tokens. Sensitive credentials must remain encrypted in `sanctuary/hotaru.vault`.

4. **Optional Typing**:
   Type annotations are supported but completely optional for `.hmod` modules. Core contributions should use strict Python 3.13 typing with `from __future__ import annotations`.

5. **First-Statement Manifest Rule**:
   All `.hmod` modules must define the `HOTARU = { ... }` dictionary as the very first executable statement in the file.

## Development Workflow

1. Fork the relevant repository:
   - For core userbot changes: [HotaruProject/Hotaru](https://github.com/HotaruProject/Hotaru)
   - For web portal and documentation: [HotaruProject/hotaruproject.github.io](https://github.com/HotaruProject/hotaruproject.github.io)
2. Create a feature branch from `develop`:
   ```bash
   git checkout -b feat/my-improvement
   ```
3. Test your changes locally:
   ```bash
   uv run python -m hotaru
   ```
4. Run security checks using Semgrep rules:
   ```bash
   semgrep scan --config .semgrep/hotaru-security.yml
   ```
5. Commit with descriptive commit messages following Conventional Commits format (`feat:`, `fix:`, `docs:`, `refactor:`).
6. Open a Pull Request targeting the `develop` branch.

## Reporting Bugs and Proposing Features

- For bug reports: use the [Bug Report template](https://github.com/HotaruProject/.github/issues/new?template=bug_report.yml).
- For security vulnerabilities: please read our [Security Policy](SECURITY.md) and submit a private security advisory.
- For new module ideas: use the [Module Proposal template](https://github.com/HotaruProject/.github/issues/new?template=module_proposal.yml).

## License

All contributions are submitted under the terms of the GNU Affero General Public License v3.0 (AGPL-3.0).
