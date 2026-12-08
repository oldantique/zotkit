# Instructions for AI agents

You are an AI agent, and your user probably gave you this repository because they want
you to manage their Zotero library with **zotkit**. Proceed as follows.
(To develop zotkit itself, read [CLAUDE.md](CLAUDE.md) instead of this file.)

## 1. Install

```bash
pipx install zotkit    # or: uv tool install zotkit / pip install zotkit
```

Requires Python 3.11+. Works on macOS, Windows and Linux; the Zotero desktop application
is not needed.

## 2. Configure (interactive — involve the user)

Create the credentials file from [.env.example](.env.example) at `./.env`,
`~/.config/zotkit/env`, or `$ZOTKIT_ENV`:

- Ask the user to create an API key with write access at
  <https://www.zotero.org/settings/keys> and to give you the key and the numeric userID
  shown on that page.
- If they sync attachment files through WebDAV, ask them to open the Zotero desktop
  application → **Settings → Sync → File Syncing** and to give you the WebDAV URL,
  username and password; append `/zotero/` to the URL. If they use Zotero Storage, omit
  the `WEBDAV_*` lines; `attach` and `fetch` then use Zotero Storage automatically.
- **Never print, cat, echo, or commit the .env or any credential.**

After writing the `.env`, run `zotkit doctor`. It validates the configuration, the API
access and the attachment storage, and states what to correct. Do not proceed until it
prints "all good". A "⚠ Zotero schema" line is a warning, not a failure; mention it to
the user.

Tag conventions are optional. Set them up from
[conventions.example.toml](conventions.example.toml) together with the user, and read
[docs/organizing-with-agents.md](docs/organizing-with-agents.md) first for the design
principles (shallow collections on a single axis, namespaced facet tags).

If the user asks you to clean up or reorganise their library, whatever its present
state, [docs/organizing-with-agents.md](docs/organizing-with-agents.md) gives the
complete procedure: the design principles, the sequence of backup, read-only proposals
and reviewed serial writes, and the audit checklist for later passes.

## 3. Operate

The commands and the instructions for each task are in
[skills/zotkit/SKILL.md](skills/zotkit/SKILL.md). If your harness supports skills,
install it (`cp -r skills/zotkit ~/.claude/skills/`); otherwise read it before you run
the first command. `zotkit --help` and `zotkit <command> --help` are authoritative for
the syntax.

## Safety rules (non-negotiable)

1. **Run `zotkit backup` before any bulk write.** Writes sync to zotero.org and to all
   of the user's devices.
2. `create` is a dry run by default; show the user its output before adding `--apply`.
3. Reuse the user's existing tags and collections (visible in the output of
   `zotkit find`) instead of creating new ones; if a `conventions.toml` exists, the code
   rejects violations.
4. If a source of a paper or of metadata is behind a paywall or an anti-bot page, stop
   and ask the user; never try to bypass it.
