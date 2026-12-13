---
name: docs-style
description: >
  Write, edit or review a documentation page so a reader can act on it
  without misreading it. Steps, prerequisites and fixes follow ASD-STE100
  Simplified Technical English. Explanation reads as plain prose. Every idea
  has one term. The repository's .dev/docs-style.md adds what its pages
  keep, their shapes, heading case, its terms and its own checks. Use
  when writing or editing a docs page, reviewing docs prose for clarity, or
  asked to tighten a page, make it plain or apply STE100 to it. Needs Python 3
  and asd-ste100 beside it for the linter.
---

# Docs style

A docs page serves someone who runs the product or writes code against it.
Give them enough to act. Add detail when a reader asks for it.

`SK` is this skill's directory. Read `.dev/docs-style.md` at the repository
root first, when it exists. It holds what this skill can't know. That is
which pages are public, what each kind keeps and cuts, page shapes and
lengths, heading case, the terms table, and the repository's own checks. Where it and this
skill disagree, the repository wins. Without it, the sentence rules below
still apply.

## Two registers

Pick the register by the job of the text, not by the page.

**Procedure register.** Steps, prerequisites, troubleshooting and "what
clients see" lists, a fix column, and table notes. A misread here costs the
reader a failed step or an outage, so these follow ASD-STE100 (the Strict
mode of `asd-ste100`):

- One instruction per sentence, in the imperative.
- 20 words or fewer per sentence.
- Name the actor: "the server refuses the publish". Use the passive only
  when the actor is unknown.
- Single-word verbs: start, stop, remove, connect. "Spin up", "go away" and
  "set up" become one of these.
- Three or more steps or conditions form a list.

**Prose register.** Explanation, page intros and "things to know" bullets.
It reads like an engineer explaining the product to a colleague (the
STE-flavored mode of `asd-ste100`):

- One topic per paragraph, six sentences at most.
- Sentences aim for 25 words. A longer one carries a single idea.
- The passive and common idioms are fine where the actor doesn't matter.

Both registers:

- Split a sentence where a semicolon would go.
- One term per idea, from the terms table.
- Present tense, describing the version the page documents.
- A claim stands bare: "seamless", "robust", "simply" and stacked hedges go.
- Keep each hedge at its strength. "May disconnect" stays "may".
- State only behavior the code or a run shows.

## Editing existing text

A rewrite changes the form, never the content. Keep every fact, number,
default, condition, link and hedge. Leave data as it is: tables of values,
code and command output, logs, config, file and test names, and quoted spec
or tool text. Don't add a cause, frequency or mechanism the source didn't
state. Check it against the code or leave it out.

Splitting a sentence must not change what governs what. A condition stays on
every instruction it covers: "If you ran Docker, skip to Step 3", not "If you
ran Docker, it's running. Skip to Step 3." A step that names where to run it
keeps that for every command it covers.

Keep a present perfect that says something is still true: "the server hasn't
stored your messages" is not "didn't". Keep contractions where the repository
asks for them.

Changing a heading's words changes its anchor. Fix every link to it.

Internal pages, where the repository has them, keep what public pages cut,
but their sentences follow the registers too.

## Terms

The terms table in `.dev/docs-style.md` names one word for each idea and the
words it replaces. Use it on every page. When a page needs a term the table
lacks, add a row and use it everywhere. A repository without a table still
picks one word per idea within a page.

## The linter

`asd-ste100` ships a deterministic linter for the structural rules. Find it
as a sibling of this skill's real directory, symlinks followed:

```bash
STE="$(cd -P "$SK" && cd .. && pwd)/asd-ste100"
python3 "$STE/scripts/ste-lint.py" <page>
```

If `$STE/scripts/ste-lint.py` is missing, say so, name the path you looked
in, and finish without it. Its findings on procedure text are defects. On
prose, its long-sentence and passive findings are advisory. `--disable`
silences a rule and `--baseline N` tolerates N findings. Use them only for a
rule the repository's `.dev/docs-style.md` turns off.

## Before you finish

Done means every item holds for each page you touched:

- Every rule above applies to every sentence.
- The page is within the length `.dev/docs-style.md` sets for its shape.
- Every flag, key, default and subject on the page matches the code.
- The linter passes on the procedure register.
- The checks `.dev/docs-style.md` lists pass.

## `.dev/docs-style.md`

Optional, prose, at the repository root. Sections it may hold, each
replacing the default above:

- **What a page keeps.** What public pages keep and cut, and where cut
  material goes.
- **Page shapes.** A table of page kinds, the shape of each and its length.
- **Headings.** The H1 rule and heading case.
- **Terms.** A `Use | For | Instead of` table.
- **Checks.** Commands that must pass or print nothing before a page is done,
  and any linter rule the repository turns off, with the reason.
