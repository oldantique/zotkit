# Development context (for agent sessions in this repo)

This file is for AI-assisted *development* sessions on zotkit itself. If you are an
agent helping a user *use* zotkit on their library, read [README.md](README.md)
(installation and configuration) and [skills/zotkit/SKILL.md](skills/zotkit/SKILL.md)
(commands and safety rules) instead.

## Scope

This repository contains the Python package only: a headless command-line tool and
library for the Zotero Web API and WebDAV. The Zotero Reader plugin that was once here
moved to its own repository in 2026-07 and is not maintained; it is out of scope, and the
decision records about it are in the git history.
The data conventions (version of record, abstract-source stamp) are documented in the
README. Keep the documentation and the code consistent with it.

## Maintenance

One session maintains this repository. It works from the owner's private library
repository and verifies every change on a real library. A session started anywhere else
reports defects and requests to the maintaining session. It may commit a crash fix here
directly when the fix preserves behaviour and is tested, and it then informs the
maintaining session at once. Changes to commands, flags or conventions are made by the
maintaining session only.

Public text (commit messages, release notes, issues, comments) never names another
session's private project; "a downstream session" is sufficient.

## Releasing

1. Set the new version in both `pyproject.toml` and `zotkit/__init__.py`; the two are
   always equal.
2. Update the README's "Limits & roadmap" section and any feature description that the
   release changes.
3. Commit and push to `main`. CI must pass.
4. Create the GitHub release through the REST API (`gh release create` has returned a
   spurious scope error here):
   `gh api repos/oldantique/zotkit/releases -X POST -f tag_name=vX.Y.Z -f name=vX.Y.Z -F body=@notes.md`
   Draft the body in a file and check it for private information first; a release body
   is public. Tags have the form `vX.Y.Z`.
5. `.github/workflows/publish.yml` then publishes to PyPI through Trusted Publishing; no
   token is stored anywhere.
6. When the publish run has succeeded, verify:
   `pipx run --spec zotkit==X.Y.Z --no-cache --pip-args="--no-cache-dir" zotkit --version`
   Without `--no-cache-dir`, pip can use a stale index and report "no matching
   distribution" for a version that PyPI already serves. If the publish fails (v0.9.0:
   a test that failed only on Windows), do not move the tag. Fix the cause, release the
   next patch version, and state in the failed release's body that it is not on PyPI.
7. Close the GitHub issues that the release resolves, each with a comment naming the
   version.

`SCHEMA_BASELINE` (`zotkit/core.py`) is the version of Zotero's global schema against
which the writes were last verified; `doctor` warns when the schema is newer. After such
a warning, verify `create`, `enrich` and `attach` on a temporary item against the new
schema, then raise the constant in a release.

## Tests

- `tests/` is the offline pytest suite. A test file is named after the module or command
  it tests, never after a release, and its docstring states what it covers. Run the suite
  with `pip install -e ".[dev]" && pytest`. pytest is a development extra only; the
  runtime dependencies remain exactly pyzotero and httpx.
- Tests stay offline: no network, no `.env`, no credentials, no live library. Anything
  that needs those is a manual step: a read-only `zotkit audit` against a real library,
  and a `create` and `abstract` round trip on a temporary item that is deleted afterwards
  (confirm that it returns 404).
- `test_export.py` includes a real BibTeX run with apsrev4-2. It is skipped where TeX is
  not installed, as in CI, so run it locally after a change to `--revtex`.
- CI (`.github/workflows/ci.yml`) runs the suite on every push and pull request, on
  Ubuntu and Windows with Python 3.11 and 3.13. Windows is required: a v0.1.x release
  failed because of a UTF-8 error that occurs only there. `publish.yml` runs the same
  test job before the build, so a failing suite blocks the PyPI publish.
- Not yet covered: the Zotero Storage attachment branch has no automated test and no
  test against a real library; it is verified by hand (see *Hard constraints*).

## Hard constraints

- **Text I/O on Windows:** every `open()` for text passes `encoding="utf-8"`. A v0.1.x
  release failed on Windows for this reason.
- **Never claim that zotkit is the only WebDAV-write implementation.** zotero-mcp
  released the same `K.zip`/`K.prop` upload in its v0.4–v0.5. What distinguishes zotkit:
  every feature works headless, a purpose-built command-line interface, conventions
  enforced in code, `doctor`, and the published format document.
- **Attachment storage has two branches.** The WebDAV branch is regression-tested
  against a real server. The Zotero Storage branch goes through pyzotero and has not
  been tested against a real storage library; any change there must be flagged for
  manual verification.
- **Credentials:** never print, cat, echo or commit a `.env` file, an API key or a
  WebDAV password, including a developer's local one.

## Where things are

- `docs/webdav-format.md`: the WebDAV attachment format, derived by observation. It is
  one of the repository's main features; update it whenever the upload or download code
  changes.
- `docs/adr/`: the two design decisions that the code refers to, ADR-0004 (listing
  cache) and ADR-0005 (journal abbreviations). An ADR is a record: when it is
  superseded, only its `Status:` line changes. Write a new one only for a decision that
  the code must cite.
- `zotkit/metadata.py`: fetchers that turn an identifier into item JSON (arXiv,
  CrossRef, DataCite) and the open-access lookup and download (Unpaywall). All request
  pacing is in its `_get` (one interval per host); never add delays or retry logic in
  callers. It also holds the readers of the Extra lines that the fetchers write
  (`arXiv:`, `abstract-source:`, `issue-date:`), which every other module uses.
- `zotkit/enrich.py`: completion of existing items in place. The main invariant is that
  the item key never changes. The merge policy (fill only empty fields, the creator
  prefix rule, append-only Extra, the abstract-source stamp) is documented in the module
  docstring and in README, "Enriching existing items". A second invariant: the `status`
  values of `plan_enrich` feed the summary counts of `--all` and `--missing`, and
  everything downstream reads them. A finding that is only reported (for example "the
  source has no abstract either") is therefore a note, never a new status, bucket or exit
  code.
- `zotkit/cache.py`: local cache of whole-library listings, reconciled with the server's
  `format=versions` map on every call (ADR-0004). Anything that needs every top-level
  item, attachment or collection goes through `Zot.listing(kind)`, never through
  `z.everything(z.top())` directly. Invariant: a cached answer is as complete as a fresh
  one (a `find` with zero hits is trusted), so there is no expiry time and no stale data
  is served after an error.
- `zotkit/journals.py`: the single ISO 4 journal-abbreviation normaliser (ADR-0005),
  used by `create`, `enrich`, `audit` and `cite`. Invariant: only a registered form (the
  shipped `zotkit/data/journal_abbreviations.tsv`, or a user's `ZOTKIT_JOURNALS`) may
  replace a stored value or count as verified; output of the LTWA rules is a candidate
  that fills only empty fields. The LTWA itself is never committed or shipped (ISSN
  database rights): the tests use a hand-written fixture, and the table holds registered
  forms only. New rows are inserted in place; the table is not re-sorted.
- `zotkit/export.py`: BibTeX export. Cite keys are always rewritten to the Zotero item
  key, which is the purpose of the command. Entries are fetched unparsed over the Web
  API on purpose; do not replace this with pyzotero's `format='bibtex'`, which parses
  and reformats entries through bibtexparser. `--revtex` edits fields in place (it drops
  some, replaces `journal`, takes `year` and `month` from an `issue-date:` Extra line,
  appends the eprint) and leaves the text of every other field as Zotero wrote it.
- Tag conventions are data and code, not prose. Users supply `conventions.toml` (see
  `conventions.example.toml`); `zotkit.core.lint_tags` enforces it in `create` and
  `tag`. Do not add a convention rule that exists only in documentation.
- `skills/zotkit/SKILL.md`: the agent skill for end users. It lists exact invocations,
  so update it whenever a command or flag changes, together with `README.md`.
