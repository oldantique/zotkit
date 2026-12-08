# Organizing a Zotero library with zotkit + an AI agent

zotkit was developed while a real library of about 300 items was reorganized, with
Claude doing the work. This document describes the method that worked, in a general
form. It assumes an agentic CLI (Claude Code or similar) that can run `zotkit` and read
and write JSON files.

## Design principles (decide these before touching anything)

1. **Collections form a shallow hierarchy along a single axis.** Choose one axis
   (function or topic works well) and give every item exactly one primary collection.
   Deep trees and filing items in several collections become inconsistent quickly.
   Write an explicit **inclusion criterion per collection**, a line that states what
   belongs in it and what does not, plus rules for deciding ties. The rule that resolves
   most disagreements is: **file by the paper's primary contribution, not the method it
   uses** ("VQE computes a band structure" → simulation; "a better VQE" → algorithms).
   Without written criteria, every borderline paper is decided again from the
   beginning, by you or by the agent.
2. **Tags are namespaced facets that apply across collections**: `field:`, `topic:`,
   `type:`, `status:`, `prio:`, lowercase and hyphenated, in one language. Questions
   that span collections ("all superconducting-hardware papers across every
   collection") are answered by tag intersections, not by extra folders.
3. **A filter axis must be exhaustive or absent.** If you filter by `field:`, every item
   needs one; an axis applied to only part of the library gives incomplete results
   without any warning. Sparse tags (fine-grained `topic:` tags) may be applied to only
   some items. Delete any tag that is vague or that duplicates itemType.
4. Write the result into **`conventions.toml`** so that `zotkit create`/`zotkit tag`
   enforce the rules from then on, and neither an agent nor you can depart from them.

## The agent workflow

The division of work that proved safe and fast is **parallel read-only analysis,
serial reviewed writes.**

1. `zotkit backup`: a full JSON restore point.
2. **Export once, analyze offline.** Export a reduced per-item dataset (key, title,
   abstract, tags, collections) and run several read-only agent passes over it in
   parallel, e.g. "assign each item one collection from this list + tags from these
   vocabularies". Have each pass write a JSON **proposal file** instead of performing
   writes.
3. **Review the proposals** (spot-check about 10%, and check that the count per class
   is plausible).
4. **Apply serially** from the main session: batches of ≤ 50 and version-checked
   writes (zotkit does both), in runs that are idempotent, so that a timeout in the
   middle of a batch causes no harm.
5. Sync a desktop client and spot-check the result; keep the backup until you are
   sure.

## What it looked like on a real library

- About 285 accumulated tags were reduced to 73 namespaced ones (≈250 were tags added automatically
  by importers: remove these automatic tags first, and clear
  "Automatically tag items with keywords" in the desktop preferences so that they are
  not added again).
- 32 collections (mixed axes, platform + function) were reduced to 22 single-axis ones;
  about 270 items were moved to a new collection with no failed writes.
- One LLM pass classified 254 items against a closed hardware-platform vocabulary of
  5 values; about 10% legitimately had "no platform". An exhaustive axis still allows
  *absence*; it does not allow *inconsistency*.
- Duplicates: trust DOI matches and distrust title matches (two nearly identical titles
  were different PhysRev papers). Metadata backfill: CrossRef by title match, then a
  Semantic Scholar batch query by DOI.
- The second-pass audit some days later (see below) still moved 85 items and reduced
  the tags from 73 to 63: a first pass improves the library but does not complete the work.

## The second pass: auditing a library that is already organized

The first cleanup never gets everything right; what the taxonomy should have been
becomes clear only after it has been used for some time. Repeat this audit
occasionally (it found many problems in a library organized only days earlier). The
same safety rules apply: back up first, analyze read-only, write serially.

**Collection health.** Export the items of every collection (key, title, tags) and
look for four problems:

- **Oversized collection with a hidden subgroup**: one collection holds about 25% of
  the library, and half of its items answer a different question from the other half.
  Split it along that question. (Real case: a 68-item "Readout" collection contained a
  45-item parametric-amplifier group: "how do we amplify?" versus
  "how do we measure?".)
- **Catch-all accumulation**: a "Misc/Fundamentals" collection accumulates items that
  each belong to a specific collection. Keep only works that are truly cross-cutting
  there, and move the rest (a single-topic review or thesis is filed under its topic,
  not under "Reviews").
- **One theme split across collections**: the same reading interest is spread over
  several collections because the hierarchy followed a textbook's chapter list instead
  of the owner's actual interests. Merge them into one collection named for the theme.
- **Near-empty collections** (2–4 items): merge each into the most closely related
  collection.

**Tag health.** In addition to re-checking axis coverage (principle 3):

- **Near-synonyms** created over time (`rydberg-atom` + `rydberg-blockade`): merge them.
- **Tags that duplicate collection membership** (a `simulation` tag on items that all
  sit in the Simulation collection): delete them; the collection already carries that
  information.
- **Misnamed tags**: when a tag's items do not match its name, do not assume incorrect
  tagging; **ask the owner what they meant**. (Real case: `high-tc-qubit` appeared to
  be wrongly applied to 18 of 19 items; it actually marked a
  "hot/high-frequency qubit operation" reading theme and only needed to be renamed.)
- **Axes that never reached coverage**: an axis designed to be exhaustive that remains
  at 15% after months provides no benefit. Principle 3 requires that it be completed or
  deleted, and deleting an axis that you introduced yourself is acceptable.

**Invariants to verify after any bulk operation** (inexpensive, and they detect real
errors): every item has exactly one collection (list items with 0 or 2+ collections;
both lists should be empty or explainable), every required axis is at 100%, and no
tags exist outside the declared namespaces.

**Division of labor that worked:** the agent carries out every unambiguous move on its
own and **collects the genuinely ambiguous decisions into 2–3 explicit questions** for
the owner (confirming item by item is as tiring as doing the work manually; guessing
about the taxonomy without asking is worse). Decisions that the agent did make on its
own are listed in the final report for review.

## Why this beats letting an agent write freely

Every write that the agent can get wrong is either a dry run by default (`create`),
validated against your conventions (`tag`/`create`), or easily restorable (`backup`).
The costly decisions (taxonomy design, proposal review) remain with a person; the
large number of mechanical edits does not.
