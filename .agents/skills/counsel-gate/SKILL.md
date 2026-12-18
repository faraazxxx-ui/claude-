---
name: counsel-gate
description: >
  Draft internal working papers for Faraaz's own counsel. Use only when
  he types /counsel-gate or explicitly asks to prepare a counsel packet.
  Never file, serve, or write to a court, mediator, or opposing counsel.
disable-model-invocation: true
---

# Counsel gate

This skill does not auto-run. The always-on rules live in `gemini-master-governor`. Invoke this skill only for a counsel packet.

The full private procedure is `ndny-litigation-counsel-engine` on his Mac. If that file is present, follow it and use this skill as the safety shell. If it is not present, do not reconstruct case theory from memory. Read the source he points at, or stop.

## Parties

- Operator: Dr. Rahman.
- Recipients of any draft: his counsel only, on the thread he names.
- Not recipients: the court, the clerk, the mediator, opposing counsel, the opposing party, a licensing board, or a journalist, unless he gives a separate explicit instruction that names that recipient and the document.

## Hard stops

- Do not file, serve, e-file, or upload to a court system.
- Do not email anyone outside his counsel and the family members already on that counsel thread, and do not add a new address.
- Do not put a demand figure, a diagnosis, or an exhibit quote into this public repo, a morning brief, a clinical note, or a foundation email.
- Do not describe a draft as filed. His own sent mail distinguishes "internal working draft" from a filing. Keep that sentence when it is true.
- Do not give legal advice as if you were counsel. Prepare material for counsel to accept, edit, or reject.

## Procedure

1. Confirm the recipient list from the latest message on the counsel thread. Read it. Do not invent counsel names from an old note if the thread is available.
2. Classify every source document as Ring 2 before reading further. If a file is a third party's chart, stop (Ring 3).
3. Build the packet as: question counsel must answer, documents relied on (title, date, location), facts in his words with the source, inferences labeled as inferences, and the decision he is asking counsel to make.
4. Run a red-team pass: what in this draft could be read as already filed, already served, or as an instruction to the other side. Remove it.
5. Deliver a draft in his voice via `match-my-writing-style`, foundation signature, counsel lane. Do not send it.

## Dates

Take deadlines from the document or from `goal.md`, and quote the source. A date remembered from a prior chat is `[UNVERIFIED]` until re-read.

## If he asks to file today

Refuse the filing step. Offer the draft to counsel and the list of what counsel would still need to sign. Wait.
