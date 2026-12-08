# zotkit

[![PyPI](https://img.shields.io/pypi/v/zotkit)](https://pypi.org/project/zotkit/)
[![Python](https://img.shields.io/pypi/pyversions/zotkit)](https://pypi.org/project/zotkit/)
[![License: MIT](https://img.shields.io/badge/license-MIT-green)](LICENSE)

**Headless Zotero library management without the desktop app. zotkit is built for AI
agents and scripts and ships with an [agent skill](skills/zotkit/SKILL.md).**

"Headless" means that zotkit never needs the Zotero app, or any window, to be open. It
is a Python library and CLI that communicates directly with the
[Zotero Web API](https://www.zotero.org/support/dev/web_api/v3/start), so you can
search, create, tag, and organize items from any terminal on macOS, Windows, or Linux,
on your laptop or on a remote server. If your attachments sync to a **personal WebDAV
server**, zotkit can **upload and download the files themselves**, because it
implements Zotero's WebDAV storage format directly. The Web API itself does not
provide this capability. The format is documented in [docs/webdav-format.md](docs/webdav-format.md).

zotkit is designed for servers, scripts, and **LLM agents**. Bulk writes are dry runs by
default, are batched, and are version-checked. You can define a tag taxonomy that is
*enforced in code*, so that neither an agent nor a person can add inconsistent tags to
your library.

## Why zotkit

| | Desktop app | Other CLI/MCP tools | zotkit |
|---|---|---|---|
| Works headless (server, SSH, CI) | ❌ | ✅ read-mostly | ✅ |
| Write items/tags/collections | ✅ | ⚠️ usually needs the desktop app running | ✅ |
| Attachment files (Zotero Storage) | ✅ | ⚠️ some | ✅ upload + download |
| Attachment files on **WebDAV** | ✅ | ⚠️ download at best | ✅ **upload + download** |
| Tag conventions enforced in code | ❌ | ❌ | ✅ optional `conventions.toml` |

## Install

zotkit is pure Python (3.11+) and has no platform-specific parts. The same package
works on macOS, Windows, and Linux:

```bash
pipx install zotkit        # or: uv tool install zotkit / pip install zotkit
uvx zotkit --help          # …or try it without installing anything
```

## Configure

Copy [`.env.example`](.env.example) to `./.env`, `~/.config/zotkit/env`, or any path in
`$ZOTKIT_ENV`, and fill in the following values:

- **Zotero Web API**: create a key with write access at
  <https://www.zotero.org/settings/keys>. The same page shows your numeric
  `ZOTERO_LIBRARY_ID`.
- **WebDAV** (only for `attach`/`fetch`): copy the exact values from the Zotero desktop
  app on any of your machines (**Settings → Sync → File Syncing**) and append
  `/zotero/` to the URL. The desktop app appends it implicitly.
- **Zotero Storage instead of WebDAV**: leave out the `WEBDAV_*` lines.
  `attach`/`fetch` then use Zotero Storage through the Web API's upload and download
  endpoints. zotkit detects the storage mode from your `.env`; no further setting is
  needed.

After filling in the file, run **`zotkit doctor`**. It validates the configuration file,
API access, and attachment storage, and states what to fix if a check fails. It also
prints a warning, without failing, when Zotero's global schema (item types, fields,
creator types) is newer than the version against which this zotkit release was
verified.

Optionally, copy [`conventions.example.toml`](conventions.example.toml) to
`conventions.toml` next to your `.env` to define a namespaced tag taxonomy
(`field:physics`, `status:to-read`, …). When this file is present, `zotkit create` / `zotkit tag`
**reject** violations; without it, tags are unrestricted. zotkit searches for the file
in this order: `$ZOTKIT_CONVENTIONS` (a full path to the file), then the directory of
the `.env` in use, then `~/.config/zotkit/conventions.toml`.

## Quickstart

```bash
zotkit find --title "boson sampling"        # search by title/tag/collection
zotkit find --tag status:to-read
zotkit find --any vaswani                   # metadata-wide: title, abstract,
                                            #   creators, tags, extra ("All
                                            #   Fields & Tags"); --abstract
                                            #   for the abstract field only
zotkit find --id 2401.12345 10.1038/nature14539   # already in the library? one line
                                            #   per id: KEY or "absent" (local, fast)
zotkit show AB12CD34 EF56GH78               # one line per key (read-only); --json for
                                            #   the full item data; --attachments adds
                                            #   each attachment's md5 (no download)
zotkit cite AB12CD34 EF56GH78               # short citations: "Laughlin, Phys. Rev.
                                            #   Lett. 50, 1395 (1983)"

zotkit create --arxiv 2401.12345            # fetch arXiv metadata, dry-run preview
zotkit create --arxiv 2401.12345 --apply --tags field:ai   # create + download & attach the PDF
zotkit create --arxiv 2401.12345 1706.03762 math/0211159 --apply   # batch: one metadata
                                            #   request, PDFs politely spaced ≥3 s apart
zotkit create --doi 10.1038/nature14539     # fetch CrossRef/DataCite metadata (no PDF —
                                            #   usually paywalled; attach manually after)
zotkit create --doi 10.21468/SciPostPhys.2.1.003 --oa-pdf --apply   # …and attach the
                                            #   legal open-access PDF, if there is one

zotkit create --file papers.json            # batch from JSON: dry-run preview —
                                            #   flags items already in the library
zotkit create --file papers.json --apply    # create (dedups by DOI/title)
zotkit attach --from papers.created.json --all   # upload the PDFs (WebDAV or Zotero
                                                 #   Storage — auto-detected from .env)

zotkit enrich --key AB12CD34 EF56GH78       # fill missing fields on existing items
                                            #   in place (dry-run; --apply to write)
zotkit enrich --missing abstract --apply    # …or batch: every item missing an
                                            #   abstract (also --missing doi, --all)
zotkit audit                                # read-only health report: what's missing
                                            #   where, stamp hygiene (--json for agents)
zotkit abstract --key AB12CD34 --source cnki --file abs.txt   # paste an abstract
                                            #   with provenance (owner's tool)

zotkit attach --key AB12CD34 --file paper.pdf    # single attach (any file type; --pdf
                                                 #   is an alias); --title names it,
                                                 #   --verify downloads it back to check
zotkit fetch --key AB12CD34 --out downloads      # download attachments (same auto-detection)

zotkit export --key AB12CD34 EF56GH78 -o refs.bib   # BibTeX; cite key = item key
                                                    #   (--revtex: arXiv eprint, abbreviated journal, no note)

zotkit tag AB12CD34 topic:qaoa prio:high    # validated against conventions.toml
zotkit status AB12CD34 read                 # replaces the status: tag
zotkit move AB12CD34 "Algorithms"           # or "Parent :: Child"; --add keeps old home

zotkit backup                               # full JSON snapshot -> backups/
zotkit lint field:physics topic:new-idea    # offline tag check
```

`--arxiv` takes ids or abs/pdf URLs (several, separated by spaces or commas) and maps
the full record (all authors, abstract, date, DOI). `--doi` maps CrossRef records
(journal articles, conference papers, books, chapters, …) and does not guess on
CrossRef types it does not know. A DOI for which CrossRef has no record is looked up
at DataCite (theses, datasets, software, repository records) under the same rule:
only types with a faithful Zotero equivalent are accepted, and any other type produces
an error that refers to `--file`. For a DOI in neither registry (e.g. one registered
with CNKI), zotkit reports this. arXiv's own DOIs (`10.48550/arXiv.*`) are refused
with a reference to `--arxiv`, which builds the better record. Both options accept
`--collection` and `--tags`, and `--no-pdf` skips the arXiv PDFs. Rate limiting is
built into the request layer: a batch uses one arXiv metadata request and spaces PDF
downloads according to arXiv's terms of use, so callers (people or agents) never pace
their own requests. An invalid id fails on its own and does not fail the batch; the
exit code is non-zero only if something failed. Fetching metadata from arbitrary web
pages is out of scope, because zotkit remains a CLI that runs no daemon (no
translation-server). CrossRef and Unpaywall requests identify themselves with a
contact address. That address should be reachable, so if you distribute a tool built
on zotkit, set your own address via `ZOTKIT_MAILTO`.

**Open-access PDFs** (`create --doi … --oa-pdf`, opt-in): zotkit asks
[Unpaywall](https://unpaywall.org) for the DOI's best open-access location. Only when
that location has a direct PDF link does zotkit download the PDF and attach it as
"Full Text PDF". The parent item receives an append-only Extra line that records the
source: `oa-pdf: <license> · <host type> · <version> · <url>`. The dry run queries
Unpaywall only and shows what it would download and from where; it downloads no
PDF. No other route is ever tried: no subscription route, proxy or login, no other
OA location, and no scraping of a landing page. A refused download (a 403, a rate
limit, an anti-bot page or a login page instead of a PDF) is reported and not
retried, and zotkit makes no further download attempts at that host in the same run;
downloads from other hosts continue. The items are still created, and the exit code
is 1. "No open-access copy" is reported and is not an error.

**Duplicates**: when you have arXiv ids or DOIs, the existence check is
`zotkit find --id <id…>` (or the ids on stdin, one per line). It answers locally,
with no arXiv/CrossRef lookup, and prints exactly one line per input, in input
order: `<id> · <KEY> · <itemType>` or `<id> · absent` (plus `· also <KEY>` when
the library holds duplicates). arXiv ids match with the version removed, via
archiveID, an Extra `arXiv:` line, the arxiv.org url, or arXiv's own
`10.48550/arXiv.*` DOI. DOIs match case-insensitively, including a `DOI:` line in
Extra. Absent is an answer, not an error: the exit code is 1 only for an input
that is neither an arXiv id nor a DOI. `create --arxiv/--doi` checks again before
writing. Its dry run and `--apply` check the whole batch by exact DOI and then by
normalized title, and print
`!! already in library as <KEY> — --apply will skip it (use --no-dedup to force)`
for each item already in the library. The title match also detects a copy that was
filed without its identifier, which `find --id` cannot detect. `--no-dedup` turns
that check off and creates the item regardless. Without an identifier (a local PDF,
hand-built `--file` JSON), or to answer "do we have anything by X?", use
`zotkit find --any <first-author-lastname>`. This is one call across title,
abstract, creators, tags, and extra, and it is more reliable than guessing the title
wording: title-substring searches routinely take several attempts before a zero-hit
result can be trusted.

**Version of record**: when arXiv reports a *journal* DOI (the paper was formally
published), `--arxiv` builds the journal record from CrossRef instead of a
`preprint`, with the correct item
type, venue, volume/pages, and formal date. The arXiv identity is kept: `arXiv: <id>`
is written to Extra, the `url` remains the open-access abs page (the journal link is
in the DOI field), the arXiv abstract is used when CrossRef has none, and the PDF
still comes from arXiv. If the CrossRef lookup fails, the item falls back to the
preprint record with a warning instead of failing. A *repository* DOI is never
taken for a journal DOI. DOIs under the preprint servers' own prefixes
(arXiv `10.48550`, SSRN `10.2139`, bioRxiv/medRxiv `10.1101`, Research Square,
OSF, ChemRxiv, TechRxiv, Preprints.org) do not trigger the upgrade. Neither does a
CrossRef record that is in fact a repository posting (SSRN registers working papers
as articles in a fictitious "SSRN Electronic Journal"), nor a DOI that identifies a
dataset or software deposit. Those items remain preprints, and the reason is stated.
The same test decides whether `enrich --rebuild-record` proceeds. Items whose abstract
zotkit wrote also carry an `abstract-source: arxiv|crossref|datacite` line in Extra,
which names the actual source of the abstract.

**Journal abbreviations**: `journalAbbreviation` is stored as dotted ISO 4
("Phys. Rev. Lett."). Periods can be removed when rendering but cannot be reliably
added back, and desktop citation styles, word-processor plugins and scripts read
the stored value. CrossRef's own short title is unreliable: it is undotted for some
publishers, and the full title or empty for others. zotkit therefore uses one
normaliser for `create`, `enrich`, `audit` and `cite`, with three sources in order of
authority:

1. **Registered**: the abbreviation registered by the ISSN network (the
   "abbreviated key-title"), from a table shipped with zotkit. You can add rows
   you have verified yourself in a local file of the same format
   (`title<TAB>abbreviation`, one per line) named by `ZOTKIT_JOURNALS`; your rows
   take precedence. Only a registered form may replace a stored value.
2. **Title**: a journal title that is visibly abbreviated already ("Appl. Phys.
   Lett.") is taken as written.
3. **Rule-derived**: ISO 4 word rules over the LTWA (List of Title Word
   Abbreviations). zotkit does **not** ship the LTWA. The ISSN International
   Centre maintains it and reserves its database rights. To enable this source,
   download the list yourself from the [LTWA
   page](https://www.issn.org/services/online-services/access-to-the-ltwa/) on
   issn.org and point `ZOTKIT_LTWA` at the file. A rule-derived value is a
   **candidate**, not a registered form. Word-by-word output sometimes differs
   from the registered abbreviation ("Physica A" is registered, the rules give
   "Phys. A: Stat. Mech. Appl."). Only LTWA entries tagged English or "Multiple
   languages" apply. Without that restriction, the French `financ-` would
   abbreviate "Finance". A word with no such entry stays whole and is reported,
   so titles in other languages ("Comptes Rendus. Physique") need the registered
   table.

Title and rule-derived values are both candidates. A candidate only fills an
empty field, never replaces a stored value, and `create` prints a
`candidate (rule-derived)` note when it stores one. A non-Latin-script title
gets no abbreviation.

**Issue year**: `date` often holds the online-first date, which can precede the
volume's year (online December 2022, January 2023 issue). When CrossRef's print
issue date has a different year, `create` and `enrich` append
`issue-date: YYYY[-MM[-DD]]` to Extra, on journal articles and conference papers
only, never preprints. `cite` uses that year. The key is deliberately not a CSL
variable (`issued:` would change how the desktop client cites the item).

### Looking items up: `find`, `show` and `export`

`zotkit find --any TEXT` matches a case-insensitive substring across title,
abstract, creator names, tags, and extra (the Zotero client's "All Fields &
Tags" mode) and combines by AND with `--title`/`--tag`/`--collection`.
`--abstract TEXT` performs the same match on the abstract only, for cases where
`--any` returns too many hits through creators or extra. When the match is not
visible in the one-line result (abstract, extra, or a creator name), an indented
`hit: <field> "..."` line names the field, with about ±60 characters of context for
abstract and extra. It is therefore never necessary to run `show --json` on a result
only to learn why it matched. Two features are deliberately excluded. There is no
PDF full-text search: once you need the full text, you have already identified the
paper, so fetch it instead of searching it. There is no server-side `q=` search:
its index coverage is unreliable (measured on the author's library, it returned 26 hits
where 37 abstract-level matches exist), and a zero-hit `find` answer is used to
conclude that a paper is not in the library, so completeness is required. `find`
therefore remains a local filter over the full library. One limitation applies: a
zero hit on a *concept* term does not mean that the library lacks a paper on that
concept. Abstract matching depends on the stored abstract, and some items carry
short publisher or CrossRef abstracts that omit the paper's key terms. The author's
last name remains the reliable key for an existence check.

`zotkit show K [K …]` is the read-only lookup by item key. It prints one line per key,
`KEY · itemType · FirstAuthor Year · Title · DOI-or-arXiv-id`, or, with `--json`, the
full item data. With `--attachments`, one indented line per attachment follows
each item:

```
  attachment ATTKEY01 · paper.pdf · application/pdf · md5 9e107d9d372bb6826bd81d3542a419d6 · stored
```

The md5 is that of the attachment item itself, so whether a local file is already
in the library is answered by a comparison with `md5sum`, without a download. The
last field states whether the file is on the server (`stored` / `missing`), `linked`
for linked files and URLs, or `unknown (…)` when the check could not determine it.
The check costs one WebDAV `HEAD` per attachment or, on Zotero Storage, one request
that stops at the download redirect. For this reason it is opt-in: plain `show`
remains at one request per key for whole reference lists. Given an attachment's own
key, `show --attachments` also prints that attachment's line. With `--json`, the same
information appears as an `attachments` list on each item.
An unknown key is reported on stderr as a single sanitized line
(`error: KEY: not found (404)`, without the request URL, so that no private
information appears in CI logs; `--verbose` restores the full API exception), and the
exit code is 1, while the remaining keys are still printed. This design deliberately
replaces requests for a `find --key` flag and a `verify --manifest` subcommand:
verifying a manifest is a loop over `show` in the project, and parsing a manifest
file is too specific to individual projects to belong in zotkit.

`zotkit cite K [K …]` prints one short citation per key, e.g.
`Laughlin, Phys. Rev. Lett. 50, 1395 (1983)`. It shows the first author's surname
(`A & B` for two authors, `A et al.` for more), the registered ISO 4 abbreviation of
the journal (otherwise the stored abbreviation, otherwise the full title), volume, first page or article
number, and the issue year when an `issue-date:` line records one. Preprints are cited
as `Author, arXiv:<id> (year)`. Keys can also be given on stdin. The command is
read-only and local: it uses the cached listing and makes no CrossRef request. An
unknown key produces an error on stderr and exit code 1, while the other keys are
still printed.

`zotkit export --key K [K …]` writes BibTeX for those items to stdout or, with `-o
refs.bib`, to a file. Keys are also accepted on stdin, one per line, so the command
can read the output of another tool. Every entry's cite key is **always** rewritten to
the Zotero item key. This is the purpose of the command: item keys are the identity
in the manifest model, and author-year cite keys cannot be matched against them. An
unknown key produces an error on stderr (exit 1) and does not stop the other entries
from being exported. The output starts with a fixed provenance comment
(`% Generated by zotkit <version>
-- do not hand-edit. …`) so that a regenerated file is never taken for a
hand-maintained one. Entries are taken unchanged from the Zotero Web API, with
Zotero's field order, tab indentation, and `month = jan` abbreviations. The first
textual diff against a file that was processed by bibtexparser (or any other tool
that reformats entries) is therefore large even when the entries are semantically
identical. This is expected and is not a bug.

`--revtex` cleans the entries for a printed bibliography (checked against
RevTeX's apsrev4-2). An item with an arXiv id (an `arXiv:` Extra line, archiveID,
an arxiv.org url, or a `10.48550/arXiv.*` DOI) receives `eprint` and
`archivePrefix = {arXiv}`, journal articles included, so the style prints
"arXiv:<id>". `journal` becomes the registered ISO 4 abbreviation, otherwise the
stored journalAbbreviation, otherwise it remains the full title. When an
`issue-date:` line records the issue date, `year` and `month` are taken from it, so
that the year agrees with `cite`. `note`,
`abstract`, `keywords`, `language`, `copyright`, `urldate` and `file` are dropped.
`note` is dropped entirely because Zotero builds it from Extra, which holds stamps
and working notes that apsrev would print. `language` makes apsrev emit
`\selectlanguage`, which stops the compilation of a RevTeX document that does not
load babel. Accented letters in author and editor names are written as TeX accents
(`É` → `{\'E}`): classic BibTeX operates on bytes, and apsrev's initials would
otherwise keep only part of the letter's bytes and stop pdfLaTeX. Every other field
remains as Zotero wrote it. `primaryClass` is not added, because items do not store
the arXiv category.

`zotkit fetch` still defaults to `./downloads` and prints the absolute path of every
file it saves. If you omit `--out` while the current directory is inside a git
repository, it prints a warning on stderr and suggests an explicit destination. Loose
PDF copies committed into a repository break a library-of-record setup, in which the
library is the only place where a file is kept.

`--key` takes an item key or an attachment's own key (as shown in WebDAV filenames,
`attach` output, or Zotero links). Given an attachment key, `fetch` downloads that
one file and reports its parent on stderr. When nothing is saved, it states the
reason and exits with code 1: the item has no stored file attachments, the downloads
failed, or the key does not exist. Scripts can rely on the exit code.

`attach --key K --file F` uploads any file type (`--pdf` is kept as an alias). The
attachment's title defaults to the filename; `--title "Talk slides"` sets it
instead. `--verify` downloads each upload again and compares its md5 with the local
file. On a mismatch or a failed download, it names the attachment key on stderr,
exits with code 1, and deletes nothing; you then delete the attachment or retry. On
Zotero Storage, `--title` and `--verify` have not yet been tested against a real
storage library.

### Enriching existing items

`zotkit enrich --key K [K …]` completes incomplete items (missing abstracts,
DOIs, truncated author lists) from the same arXiv/CrossRef/DataCite sources, **in
place**. The item key never changes, because keys are the stable identifiers that
downstream tools reference; deleting and re-creating an item is not an option. Writes
carry the item version, so a concurrent edit makes the write for that item fail with
an error instead of overwriting the other edit.

The merge is deliberately conservative. Only empty fields are filled. Creators are
extended only when the current list is a prefix, in the same order, of the
authoritative one (the common case of a truncated list); any other difference is
reported and left unchanged. Tags, collections, relations, and attachments are never
modified. Extra only gains lines. Abstracts that zotkit writes are stamped
`abstract-source: …` in Extra. A stamp without an abstract means that someone
removed the abstract deliberately, and enrich will not add it again (it reports NEEDS
OWNER). Items with no DOI or arXiv id are reported as needs-identifier. When an
item still has no abstract only because the upstream source has none, enrich
reports this with a `NOTE abstract still missing: <source> has none …` line.
"Missing, but this source had nothing to fill it with" is a different answer from
"nothing missing", and only the note distinguishes them. The item stays
`up-to-date`, since nothing could be written, and `audit` continues to list it.

`--rebuild-record` additionally upgrades a preprint whose paper has since been
published (a journal DOI is present) to the journal record **in the same item**:
itemType, published title/date/venue/volume/pages. `arXiv: <id>` is appended
to Extra, and attachments are not changed. When arXiv does not name the journal DOI,
supply it: `zotkit enrich --key K --doi <DOI> --rebuild-record` (one key; a dry run by
default). A DOI supplied by hand is not confirmed in the way the item's own arXiv
record would confirm it, so it must pass a same-paper check: the titles agree up to
small edits (or the journal version adds a subtitle) and carry the same numbering
("Part II" is a different paper), and the first authors' surnames are equal.
Otherwise enrich refuses with a NEEDS OWNER line and writes nothing. There is no
override, because a wrong DOI would rewrite the record in place. enrich also refuses
a repository DOI, an item that is not a preprint, and an item that already carries a
different journal DOI.

`journalAbbreviation` is the only field that enrich may correct instead of only
filling it. It replaces a stored value only with a registered form (see "Journal
abbreviations" above). A candidate fills an empty field only when CrossRef has
nothing for it. This part needs no DOI or arXiv id, since it reads the journal
title. Enrich also appends a missing `issue-date:` line.

Instead of `--key`, `--all` processes every top-level scholarly item, and
`--missing abstract` / `--missing doi` / `--missing abbreviation` (repeatable)
process only the items with those gaps. Batching and arXiv/CrossRef rate limiting
are handled internally, so the caller does not pace requests or split batches.
**`zotkit audit`** is the read-only companion command. It reports counts and key
lists for missing abstracts, missing identifiers, missing PDF attachments,
`abstract-source` stamp hygiene, and journal abbreviations (`--json` for agents).
Only paper types are checked (journal articles, conference papers, preprints, books
and chapters, theses, reports, manuscripts, patents, standards). Webpages, blog
posts, documents, presentations and other types are listed once, under
"non-paper items", instead of remaining permanently in the
missing-abstract/identifier/PDF lists, and `enrich --all` skips them. An identifier
is whatever fits the type: a DOI, an arXiv id, an ISBN, or a patent number. An item
whose only PDFs are supplementary material (Supplementary Information, a Peer Review
File, Nature's `…_MOESM1_ESM`, Science's `…_sm.pdf`) is listed separately as
"only supplementary PDFs", since its article PDF is still missing. The check reads
the attachment's title, or its filename when the title is only the filename. If the
check misclassifies an article PDF, give that attachment a plain title such as
"Full Text PDF". The journal check has two parts:

- **To fix:** what enrich would change, each labelled `registered` or
  `candidate (rule-derived)`.
- **Unverified:** every journal without a registered form, whatever value is stored.
  This holds even when the stored value equals the rule-derived candidate,
  because agreement with a guess proves nothing. That list is the work list for
  checking abbreviations on the ISSN Portal (then add them to `ZOTKIT_JOURNALS`).
  Items saved by the desktop client or the browser connector bypass zotkit, so a
  periodic `audit` is the way to detect them.

For text that enrich *cannot* fetch (CNKI, publisher pages, your own summary),
**`zotkit abstract --key K --source <slug>`** stores a pasted abstract
(from stdin or `--file`) with its provenance. The text is cleaned (hidden tags,
`&nbsp;`, soft hyphens, hard-wrapped lines), and an `abstract-source: <slug>`
line records its origin (`cnki`, `ssrn`, `publisher`, `manual` = your
own words; any lowercase slug). It is the owner's tool, so unlike enrich it
may *replace* an existing abstract, but only with `--force`, which also
rewrites the stamp line in place; all other Extra lines remain unchanged.

Item JSON for `zotkit create --file` (a list with one object per reference):

```json
[{"itemType": "journalArticle", "title": "…",
  "creators": [{"creatorType": "author", "firstName": "A", "lastName": "B"}],
  "date": "2024", "publicationTitle": "…", "DOI": "10.x/y",
  "tags": ["field:physics", "status:to-read"],
  "collection": "Algorithms", "file_path": "/abs/path/paper.pdf"}]
```

## From Python

```python
from zotkit import Zot

z = Zot()                                   # reads .env automatically
z.find(tag="status:to-read")
z.create_items([...])                       # dedup + convention checks
z.attach("AB12CD34", "paper.pdf")           # PDF -> WebDAV / Zotero Storage
z.fetch("AB12CD34", "downloads")
z.set_status("AB12CD34", "read")
z.backup()
```

`z.z` is the underlying [pyzotero](https://github.com/urschrei/pyzotero) client for
anything not wrapped.

## Using zotkit with AI agents

zotkit is designed to be operated by coding agents (Claude Code and similar). It has
dry-run defaults, tag conventions enforced in code, and a ready-made **Claude Code
skill** in [`skills/zotkit/`](skills/zotkit/SKILL.md). Copy the skill to
`~/.claude/skills/zotkit/`, and any Claude session can search, file, and attach papers
for you while respecting your taxonomy.

For reorganizing a disordered library, as opposed to maintaining one, a method that has
been tested in practice (taxonomy design, parallel read-only analysis, serial reviewed
writes) is described in
[`docs/organizing-with-agents.md`](docs/organizing-with-agents.md).

```bash
mkdir -p ~/.claude/skills && cp -r skills/zotkit ~/.claude/skills/
```

## Safety model

- `create` is **dry-run by default**; `--apply` executes the change.
- Writes follow fetch→modify→update in batches of ≤ 50. Each write carries the item
  version, so a concurrent edit makes the write fail with 412 instead of overwriting
  the other edit.
- `zotkit backup` saves every item, collection, tag, and membership to one JSON
  file. Run it before bulk operations.
- Writes propagate to zotero.org and to **all your synced devices**.

## How WebDAV attachments work

(With Zotero Storage, zotkit uses the Web API's official file endpoints; this
section describes the WebDAV mode.) Zotero's WebDAV storage format is undocumented but
simple: each attachment item `K` is stored as `K.zip` (the file, zipped) plus `K.prop`
(its md5 and mtime). zotkit creates the attachment item through the Web API and uploads
both objects directly with PUT. After that, every desktop client downloads the file
through its normal sync. Details are in [`docs/webdav-format.md`](docs/webdav-format.md).

The format was determined by interoperability inspection of the author's own library.
This project is not affiliated with or endorsed by Zotero.

## Limits & roadmap

- `find` filters the whole library on the client side, for the reasons given in
  "Looking items up" above. The listing is cached locally and reconciled against the
  server's version map on every call
  ([ADR-0004](docs/adr/0004-version-map-listing-cache.md)), so only changed items are
  downloaded. A cached answer is as complete as a fresh one. The first call downloads
  everything, about 0.5 MB of item JSON per 100 items, which can take 10–20 s for a few
  hundred items on a slow connection. After that, a call on an unchanged library takes
  a couple of seconds. The same cache serves `audit` and the duplicate check of `create`. It
  is stored in `~/.cache/zotkit` (`%LOCALAPPDATA%\zotkit` on Windows; `$XDG_CACHE_HOME`
  is respected) and holds your items' metadata, abstracts included. Set
  `ZOTKIT_CACHE=0` to turn it off.
- Group libraries should work for item operations (untested); WebDAV file sync is
  available for personal libraries only (a Zotero limitation).
- `--doi`/`--arxiv` import covers arXiv, CrossRef and DataCite; DOIs from other
  registration agencies (CNKI, mEDRA, …) need `--file`.
- Not planned: scraping of arbitrary URLs (the task of translation-server), SSRN/CNKI
  scraping, and an overwrite mode for `enrich`, which is defined to fill only empty
  fields.
- Planned work is tracked as [GitHub issues](https://github.com/oldantique/zotkit/issues).

## License

[MIT](LICENSE). If you build on the WebDAV implementation, a link to this repository is
appreciated.
