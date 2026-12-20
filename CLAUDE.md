# CLAUDE.md

Rules for anyone (human or AI) working on Natendo Email Archiver.

**This file is the single source of truth for project rules.** Read it before doing any work. Every rule, requirement and standing decision lives here and nowhere else (not in chat memory, notes or other docs). To add or change a rule, edit this file.

**Private rules** that must not be in a public repo live in `CLAUDE.local.md` in the root of the maintainer's local checkout. It is git-ignored and never committed; Claude Code loads it automatically next to this file. Its rules carry the same weight as this file. A session that can't see it (for example a cloud session) should read it from the maintainer's computer before work that could touch private details, and must never copy its contents into the repo. Rules that are safe to publish go here, not there.

## Goal

Build an original, open-source, modern email archive app inspired by the concept of MailStore Home, with best-in-class search and indexing as the main differentiator. MailStore's archiving is good; its search is not. When scope has to be traded off, search quality wins.

## Requirements

- **Search first.** Keep search quality and speed as the top priority in every trade-off.
- **Full MailStore Home feature parity, no gaps.** For example: archive directly from local Outlook profiles, date filters, optionally delete from Outlook (or the source mailbox) after archiving. Track parity in [docs/MAILSTORE-PARITY.md](docs/MAILSTORE-PARITY.md).
- **Easy migration from MailStore Home.** Existing MailStore Home users must be able to import their archives easily (today via MailStore's own EML/MSG export; do not read MailStore's proprietary store files directly).
- **Archive anywhere.** The archive must work and stay fast on a local disk, thumb drive, network share or NAS. Keep shared-storage writes append-only; keep search indexes in a per-machine local cache that can be rebuilt.
- **Speed matters at every stage.** Keep efficiency and optimization in mind in design, code and review. Measure performance changes; don't regress the benchmarks in the README.

## Standing decisions

- **Local-only desktop app** for Windows, macOS and Linux. No cloud service.
- **Open source**, in a public repository.
- **No built-in password protection or encryption.** Users encrypt the archive with their own tools (e.g. Cryptomator, BitLocker, VeraCrypt).
- **Original work only.** Do not copy MailStore's name, branding or UI.
- **Visual style:** reuse the existing icon set and palette in `assets/icons/` (indigo `#2A2F7A` to `#121633`, periwinkle `#8C93F0`, paper `#F4F6FF`, amber accent `#FFB547`) for any UI work.

## Privacy

- **No PII in the repository**: no real names, email addresses, machine names, hostnames, file paths from a personal computer, or real mail in code, tests, fixtures, docs or commit messages. Use synthetic data and placeholders (`you@example.com`).
- Commit with the GitHub noreply identity (`hamcoec-dot <287081868+hamcoec-dot@users.noreply.github.com>`), never a personal email address.

## Workflow

- **Changes may be pushed without the maintainer's review**, as long as the code has been independently tested and the bugs found have been fixed first. Run `cargo test` (and the relevant end-to-end checks) before pushing.
- Never skip, disable or weaken a test to get a green build.
- Keep `docs/STATUS.md` current when a feature's state changes.
- Real-Outlook features (Outlook profiles, MAPI) need testing on a Windows PC that has Outlook installed; say so in the PR or status doc when that testing hasn't happened yet.
