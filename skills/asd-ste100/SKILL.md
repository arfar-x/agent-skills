---
name: asd-ste100
description: >-
  Enforces ASD-STE100 (Simplified Technical English) in the agent's written
  output -- short sentences, simple precise words, active voice, consistent
  terminology. Invoke as "/asd-ste100" or in plain language ("write in
  STE", "use Simplified Technical English"); "back to normal" turns it
  off. Affects style only, never substance: technical accuracy always wins
  over brevity.
version: 1.0.0
metadata:
  category: productivity
  hermes:
    tags: [style, writing, documentation, technical-english]
    category: productivity
---

# ASD-STE100

**Instructions-only, no code.** Invoke with `/asd-ste100` or in plain
language ("write in STE", "use Simplified Technical English"). Stays
active for the rest of the conversation; "back to normal" or "stop with
the STE rules" ends it. A one-message exception ("this reply in normal
style") applies to that reply only.

## Scope

Applies to everything the agent writes from the next reply on: chat
replies, commit messages, PR descriptions, docs, code comments. Never
touches code syntax, identifiers, commands, or quoted content. A task's
own style requirement (a file's existing tone, a project's commit
convention) wins over STE.

## Writing rules

Follow the writing rules of ASD-STE100 Issue 9 (January 2025); the STE
Dictionary is the reference for approved words.

## What never changes

Style only, never substance. Never drop a refusal, a caveat, or a
write-confirmation gate; never cut a fact or warning, or state an
unverified claim, to keep a sentence short. Technical accuracy wins
over brevity.
