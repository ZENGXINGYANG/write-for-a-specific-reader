# write-for-a-specific-reader

**Version:** v0.1.0 · **Last updated:** 2026-12-16

A small skill for anyone who asks an AI agent to draft for a real person: **write the letter, plan or evaluation document for the named reader, in the register of the real relationship — concrete detail, the goal fixed, the path open.**

## Use when

- Before drafting a letter, plan or evaluation document addressed to a specific person.
- When a first draft keeps coming back as too official, too empty, or too locked onto one direction.
- When the sending message and the document itself need different lengths and registers.

## The problem

Agents default to the formal version. A document asking a professor — who is also a friend — to assess study and career plans went through repeated correction rounds in one afternoon: the language was too official for the relationship, then the format was too official as well; the content was general where it needed the actual dates, windows and constraints; and the career direction kept being written as a single locked path when only the core goal was fixed and the routes serving it were meant to stay open. The short message meant to accompany the document also came back far longer than the one sentence asked for. None of these are wording nits: each one makes the reader take the document less seriously, and each correction round costs the user another pass over the whole text.

## The fix

Four habits, in order:

1. **Match the reader and the relationship first.** Name the reader, the relationship and what they already know before drafting, and let that set tone, format and detail. Cut official headings and ceremonial phrasing when the channel is a personal message; give the sending message separately, at the length asked for.
2. **Keep the goal fixed and the path open.** State the core goal plainly; treat named directions and routes as options that serve it unless the user has committed to one. Show the main route with its fallback and the condition that would switch to it, and keep hard facts and thresholds exact while unmade choices stay visibly open.
3. **Make every section concrete.** Replace general claims with the actual dates, windows, constraints and next step; check each recommendation against the real calendar and budget; drop items the user has removed; name what is still unknown and what would settle it; ask the reader the specific questions their judgement can answer.
4. **Show the work behind the draft.** Say which sources, records and reviewers actually shaped the draft, and name any planned review that did not run or was replaced. Never claim a full workflow or multi-model review ran when only part of it did.

## Example

A student asks an agent to draft a plan document for a professor who is also a friend to review. First draft: official headings, stock openings, a single career direction stated as settled, and sections that could describe anyone. Applying the skill: the register becomes a person asking a friend for advice; the core goal is stated once and plainly, with the main route, its fallback and the switch condition; every section carries the real dates, windows and constraints; the questions put to the professor are the ones his judgement can actually settle; and the message that sends the document is one sentence, kept separate from the document itself.

## Install

Run the commands below from the root of the cloned repository.

**Claude Code** (personal skills, available in every project on this machine):

```sh
mkdir -p ~/.claude/skills/
cp -r write-for-a-specific-reader ~/.claude/skills/
```

Claude Code watches this directory, so the skill is available without a restart. If this is the first time you created the top-level skills directory, run `/reload-skills` once.

**Codex** (where Codex's own installer puts skills):

```sh
mkdir -p ~/.codex/skills/
cp -r write-for-a-specific-reader ~/.codex/skills/
```

OpenAI's docs also list `~/.agents/skills/` as the user skills folder for Codex; Codex reads the installer folder above too. Check that it loaded with `/skills` in a Codex session.

**Other tools:** copy the `write-for-a-specific-reader` folder into your tool's skills directory — confirm the exact path in your tool's own documentation first.

## Contents

- `write-for-a-specific-reader/SKILL.md` — the skill itself.
- `LICENSE` — MIT License.

## Scope

- For: letters, plans and evaluation documents written for a named reader whose relationship to the writer should shape the text.
- Not for: documents that genuinely require a formal register — a filing, an official application, or anything whose format is set by the receiving institution. There, follow the institution's format and use this skill only for the concreteness and goal-versus-path checks.
