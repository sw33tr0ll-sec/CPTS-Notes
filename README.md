# CPTS Notes Vault

Obsidian-based knowledge base for Hack The Box CPTS study notes, managed in Git.

This vault contains command references, tool notes, methodologies, and cheatsheets organized by CPTS module.

## Scope & Authorization

The commands, payloads, and techniques in these notes are for **educational, defensive, and authorized security testing purposes only**. Use them only on systems you own or have **explicit written permission** to test (such as Hack The Box labs, CTF environments, or approved engagements). Do not use this material against systems without authorization.

## Structure

- `File Transfers/` — file transfer methods and detection-evasion notes
- `Information Gathering/`
  - `Footprinting/`
  - `Information Gathering - Web Edition/`
  - `Network Enumeration & Scanning/`
- `Password Attacks/` — credential extraction, cracking, network/service attacks, and Windows/Linux password attack notes
- `Pivoting And Tunneling/` — tunneling, routing, and pivoting workflows/tools
- `Web/`
  - `File Inclusion/`
  - `Fuzzing/`

## Usage

- Open the repository as an Obsidian vault.
- Browse by module folder or search by tool/technique name.
- Use the cheatsheets as copy-paste references during labs, adjusting placeholders like `<TARGET_IP>`, `<PORT>`, `<DOMAIN>`, `<USER>`, and `<PASSWORD>`.

## Formatting & Maintenance

Vault conventions are documented in [[CPTS Vault Instructions]] (`CPTS Vault Instructions.md`), including:

- Required YAML frontmatter (`module`, `category`, `os`, `tags`)
- Markdown/Obsidian formatting rules
- Command block and placeholder conventions
- Editing workflow (preserve technical content, do not rename files)

## Notes

- Keep filenames stable to avoid breaking `[[wikilinks]]`.
- Prefer Obsidian edits for note content so changes are easy to review.
- Avoid storing backups/scratch files as `.md` notes; use a non-`.md` extension if needed (e.g., `.md.bak`).
