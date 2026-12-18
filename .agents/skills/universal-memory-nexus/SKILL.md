---
name: universal-memory-nexus
description: >
  Memory map for Faraaz across Gmail, Google Drive, Notion, Granola, and
  the private spine. Use when recalling who he is, where a fact lives, or
  whether something was already decided. There is no single memory API.
  This skill says which store to read and which store must not be written.
---

# Universal memory nexus

There is no memory endpoint to call. Antigravity remembers by reading skills plus the private spine. ElevenLabs-style agent memory does not apply here. Do not pretend a fact was saved because it appeared in chat.

## Canon

| Store | Role | Write? |
| --- | --- | --- |
| Google Drive `2_WIKI/spine` | Face sheet and decisions. Start at `hub.md` | Only when he asks, and only inside the spine |
| `~/.gemini/config/skills/` and `~/.gemini/skills/` on his Mac | Full private skill bodies | Do not fork into this public repo |
| Notion portable-memory page | His own identity snapshot for migrating assistants | Read. Do not overwrite unless he asks |
| Granola | Meeting-derived work context | Read-only |
| Gmail, three live estates | What he said and what is waiting | Read-only unless he asks to send or label |
| This GitHub repo `.agents/skills/` | Public-safe procedure | Safe to commit only if the diff has no Ring 1–3 facts |

Folder id he recorded for the spine: `1LTUbzTAdxrd8ArA6Ct1ZwN_BT4-7_DOQ`. If a local `~/spine` appears, it is a fork. Do not treat it as canon.

Spine files, loaded on demand after `hub.md`:

- `goal.md`: one active outcome, done-when, round cap
- `progress.md`: append-only Did / Blocked / Decided / Next
- `verify.md`: discharge check
- `failure.md`: rules from things that broke
- `learnings.md`: preferences and financial invariants
- `telemetry.md`: one line per run

If `hub.md` grows past about 40 lines, prune pointers. Do not paste essays into the face sheet.

## Three mailboxes

Confirmed 17 Dec 2026 by account profile, not by guessing:

| Address | Messages (that day) | Use |
| --- | --- | --- |
| `dr.faraaz.rahman@gmail.com` | about 114,000 | Live personal operations, housing, vendor corrections, self-briefs. Foundation mail is sometimes sent from here with the foundation address on copy |
| `drrahman@therahmanfoundation.com` | about 108,000 | Counsel, foundation, professional |
| `faraazxxx@gmail.com` | about 98,000 | Older consumer, receipts, legacy study archive |

The iCloud-labeled connector resolved to `faraazxxx@gmail.com`. It is not a fourth estate. Say so if a tool list shows both.

Full-corpus reads are not possible in one pass (about 319,000 messages). Coverage rules are in `references/corpus-coverage.md`. Follow them instead of claiming the whole mailbox was read.

## Drive

The personal Drive on `dr.faraaz.rahman@gmail.com` is the live corpus: spine, counsel packets, health synthesis, apartment, Antigravity kits. Its root is not a taxonomy. Duplicate folders and loose scans sit beside privileged folders. Do not reorganize the root unless he asks.

The `faraazxxx` Drive is mostly an older academic and personal archive (exam notes, takeout, photos). Do not search it first for 2026 operations.

Privileged folder names and psychiatry imprints stay in Ring 2 or Ring 1. Do not index them into a general answer.

## What to write where

- A preference he states for "next time" in this relationship: the private spine `learnings.md`, or a private Antigravity skill. Not this public repo, unless the preference is itself a public-safe procedure.
- A decision with a date: `progress.md`.
- A new standing rule that survived a failure: `failure.md`, then a one-line pointer in `hub.md`.
- Identity facts: update the Notion portable snapshot only when he says to migrate memory.

## Skill index

The twenty skills he already consolidated, plus the public-safe skills in this repo, are listed in `references/twenty-skill-stack.md`. Read that index before inventing a new skill. Create a new skill only when no row covers the job.

## Conflict rule

Newer dated source wins. His message in the current conversation wins over all of them. When a Granola brief and a sent email disagree, the sent email is what he actually issued.
