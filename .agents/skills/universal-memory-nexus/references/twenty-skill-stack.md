# Twenty-skill stack

Source: his Drive face sheet `hub.md` and the 7 Dec 2026 consolidation note, reconciled again in `hub.md` on 9 Dec 2026. Bodies live on the Mac at `~/.gemini/skills/` and `~/.gemini/config/skills/`. Staging name he used: `AntiGravity/gemini_skills/`.

Do not paste those bodies into this public repository. The rows below are the index so a new skill is not invented twice.

## Public-safe skills in this repo (load these here)

| Skill | Job |
| --- | --- |
| `gemini-master-governor` | Constitution. 3 beats, 4 rings, counsel gate |
| `who-faraaz-is` | Persona and how to work with him |
| `universal-memory-nexus` | Which store holds a fact |
| `match-my-writing-style` | Voice for anything he might send |
| `estate-router` | Which mailbox and which Drive |
| `counsel-gate` | Explicit only. Legal drafting procedure |
| `daily-operating-picture` | Morning picture: dates, waiting mail, confidence |

## Private stack (do not rewrite from memory)

| Skill | Ring | Job in one line |
| --- | --- | --- |
| `gemini-master-governor` | 0 | Same constitution, full private text on the Mac |
| `universal-memory-nexus` | 0 | Same map, plus OAuth and multi-account bridge rules |
| `anti-hallucination-guardrails` | 0 | Refuse a claim that lacks a source |
| `adversarial-prompt-red-team` | 0 | Break a draft before delivery |
| `get-more-perspectives` | 0 | A second frame when he asks for one |
| `match-my-writing-style` | 0 | Full voice card on the Mac |
| `credential-path` | 0 | Where a secret is stored. Never print the value |
| `gemini-wispr-remarkable-intake` | 0–1 | Fuse dictation and reMarkable brain-dump PDFs |
| `gemini-spatial-eisenhower-prayer-os` | 0–1 | 2D priority map plus the five daily prayers as time corridors |
| `gemini-miro-spatial-bridge` | 0–1 | Miro boards as the spatial picture |
| `gemini-fileclarity-argon-mapper` | 0–1 | File triage across Drive and NotebookLM |
| `gemini-concept-bridge-educator` | 0–1 | Teach a mechanism across clinical and technical language |
| `gemini-adobe-forensic-manuscript` | 0–1 | PDF, docx, signature, and OCR checks |
| `metacorpus` | 0–1 | Corpus-level questions |
| `xlsx` | 0–1 | Spreadsheet work |
| `shortcut-sync-architect` | 0–1 | Cross-tool shortcuts |
| `gemini-subscription-concierge-ops` | 1 | Recurring charges, utilities, concierge logistics |
| `gemini-wearable-pots-synthesizer` | 1 | Wearable and autonomic synthesis. Doses stay in the private body |
| `clinical-bundle-generator` | 1 | Clinical packet, read-only on the clean chart flag |
| `ndny-litigation-counsel-engine` | 2 | Full counsel engine. `disable-model-invocation: true` |

Plugins he marked as kept: `gdrive`, `gmail`, `gcalendar`, `chrome-devtools`, accessibility debugging. Robotics calibration was marked inapplicable.

## When to add a skill

Add one only if all of these are true:

- No row above covers the job.
- The procedure will be reused, not a one-off prompt.
- The public text contains no Ring 1–3 facts.
- The `name` matches the folder, the description says when to fire, and the body stays under 500 lines.

Antigravity loads `.agents/skills/<name>/SKILL.md` in the workspace, and `~/.gemini/config/skills/<name>/SKILL.md` globally. Frontmatter `name` and `description` are required. Set `disable-model-invocation: true` when the skill must run only from `/<name>`, which is required for the counsel engine.
