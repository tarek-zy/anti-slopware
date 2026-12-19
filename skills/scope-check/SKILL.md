---
name: scope-check
description: Checks that a change did only what was asked. Sorts every edit in the diff into needed by the request, noise (reformatting, renames, rewritten comments, reordered imports, moved code, stray files) and extra (options, abstractions, fallbacks, compatibility shims, unrelated fixes, changed defaults and new dependencies that nobody asked for), and proves it by putting each edit back and running the checks. Reports by default; with fix it puts the noise back to what it was and leaves the extras for the user to decide. Use when a small request came back as a large diff, when the user asks to trim a change to what was asked, to remove unrelated or drive-by edits, to check for scope creep or over-editing, or types /scope-check or /anti-slopware scope.
license: MIT
metadata:
  version: "0.1.0"
---

# scope-check

A one-line request should not come back as a two-hundred-line diff. Every edit beyond the request is something a reviewer must read, something that can break, and a line of history that says the wrong thing about why it changed.

This skill sets the diff beside the request and asks of each edit: is the request still met without it? What fails that test is listed, and with `fix` the part that changes no behaviour is put back.

## 1. Read the request

| Argument | Meaning | Default |
|---|---|---|
| `report` | Sort the edits and list them. Change nothing. | on |
| `fix` | Put the noise back, after showing the list | off |
| `fix extra` | Also put back the extras that the checks show are not needed | off |
| a path, a branch or a commit range | The change to check | the current branch against its base, plus uncommitted changes |
| quoted text or a file | The request to check against | found in step 2 |

## 2. Find the ask and the diff

- **The ask**: the user's words in this session, the issue the branch or its commits name, a task or spec file the change refers to. The change's own description is not the ask: a summary that lists an extra as done does not make it asked for.
- **The diff**: from the commit where the branch left the base branch (`git diff <base>...HEAD`), plus uncommitted changes. Work that landed on the base branch after that commit is not part of the change.

No ask found: say so. Report formatting-only edits, which no request needs, and ask for the request. Do not guess one from the diff.

## 3. Record a baseline

Run the project's checks (build, tests, linter, format check) on the change as it is, and record the result. Use the checks the project had at the base: a check that the change itself added is one of its edits. Find which tests the change added for the ask. They are the ask's own checks.

## 4. Sort every edit

Go through the diff hunk by hunk, and line by line inside a hunk that mixes kinds. An edit is one change with one purpose, wherever its lines are: an option counts once, together with the line that reads it, its row in the documentation and its line in the changelog. Each edit is one of three things.

**Needed**: the ask requires it, or something the ask requires forces it.

- The asked change itself, its tests, and its line in the documentation or the changelog.
- A caller, a test or a type updated because the ask changed a signature or a name.
- An import, a helper or a constant that the new code uses.
- Code the ask made dead and the change removed: the function it replaces, a branch that can no longer be reached.
- Formatting the project's own formatter forces on a line beside a needed edit, such as a realigned column.
- A lock file or a generated file that changed because its source changed for the ask.
- Another fix that the ask cannot work without. Say what fails without it.

**Noise**: it changes no behaviour and the ask does not need it.

- Whitespace, line breaks, quote style and other layout in code the ask did not touch.
- Imports reordered or regrouped.
- A private name renamed, a local variable renamed.
- Comments and docstrings rewritten, added or removed in code the ask did not touch.
- Code moved inside a file or to another file with nothing else changed.
- Type annotations, `final`, `const` and similar added where nothing else changed.
- Files the change added that nothing uses and nobody asked for: notes, summaries, scratch scripts.

**Extra**: it changes behaviour, or the public surface, beyond the ask.

- A new option, flag, setting, environment variable, parameter, command or endpoint.
- A new layer: an interface with one implementation, a factory, a strategy, a wrapper, a configuration loader, a custom error type.
- A fallback, a retry, a cache, logging or metrics added "for robustness".
- A compatibility shim: an old name kept as an alias, an old path kept working, a switch that brings back the old behaviour.
- An unrelated bug fix, however right it is.
- A changed default, limit, message or error text.
- A new dependency, a version bump, a changed build or CI setting.

An edit to a test file that the ask does not need is listed under "Test edits outside the ask" and nowhere else, and it is never put back by this skill: `test-slop` checks whether it hides a failure.

## 5. Prove it

For each edit that looks like noise or extra, put it back in a temporary copy of the project and run the checks. Do the same for a needed edit that a reader would take for unrelated, so its line under "Needed" can say what fails without it. The copies stay outside the project and are deleted afterwards.

- **Everything still passes, the ask's own tests included**: the ask is met without it. It stays on the list.
- **Something fails**: an edit first taken for noise or extra was needed after all. Move it to "Needed after all" and say what failed.
- **Only its own test fails**: a test that the change added or edited for that same extra does not make it needed. Put that test edit back with it in the copy, run again, and say that the two go together.
- A rename, a move and a new layer are each one unit. Put the whole unit back or none of it.
- An edit that cannot be put back alone is listed as "tangled" and left alone: a needed line sits on top of it, or its exact base text would undo the ask. Taking it out would be a new edit, not a put-back. Try that in the copy and say what it would take. Do not do it in the project.
- An edit the checks cannot reach, such as a step in a CI file, is marked "by reading only". It can still be put back, because its base text is known.

Put back means the exact text of the base. Never write a third version.

## 6. Fix (only with `fix`, after showing the list)

- Put the noise back, one kind at a time: layout, then imports, then comments, then renames, then moves, then stray files. Delete a stray file only when the change added it and it is tracked. An untracked one is for `junk-sweep`.
- Leave every extra where it is, unless the user said `fix extra` or named it. An extra is the user's decision: keep it here, move it to a change of its own, or drop it. An unrelated fix is never thrown away without that decision, and `fix extra` is that decision. With `fix extra`, put back the extras that step 5 showed are not needed. Leave the ones marked tangled, and the ones that cannot go without a test edit: name the test that holds each of those.
- A committed change gets one new commit on top that holds only the put-backs, with a message in the project's convention that says what was put back. Never amend, rebase or rewrite a commit, and never push. An uncommitted change is edited in the working tree, after the lines being removed are saved as a patch file inside `.git`, which the report names.
- Rerun the checks after each kind. They must give the baseline result. If one does not, undo that put-back and move the edit to "Needed after all".
- Do not touch what the ask needs. Do not improve anything. Do not edit test files.

## 7. Report

```
scope-check: <n> files, <lines added plus deleted> lines. <n> edits needed, <n> noise, <n> extra. With only what the ask needs: about <lines> lines.

The ask: <one line> (from <where>)
Needed: <n>
  - <file>:<lines> <what it is, in a few words>
Noise: <n>
  - <file>:<lines> <kind>: <what changed>. <put back | reported>
Extra: <n>
  - <file>:<lines> <what it adds>. <The checks pass without it | tangled with <what> | by reading only>. <left for you to decide | put back>
Needed after all: <n>
  - <file>:<lines> <what it is>: <what failed without it>
Test edits outside the ask: <file>:<lines> <what> -> test-slop
Not sure: <the edit>: <the question>
Checks: <command> <before> -> <after>
Now: <n> files, <lines> lines
Undo: <the commit to revert, or the patch file to apply>
```

Leave out sections with nothing in them. "Now" and "Undo" appear only after a fix.

- Line numbers are those of the change before anything was put back.
- "With only what the ask needs" is the size of the diff in the temporary copy with the noise, the test edits outside the ask and every extra that can be put back taken out. Say which tangled extras it still holds.

## Hard limits

- Never put back an edit the ask needs, and never put back half a unit.
- Never drop work without saying where it went and how to get it back.
- Never rewrite history, never push, never touch a commit that is not part of the change.
- Do not judge whether an extra is good. Say that it was not asked for and whether the ask is met without it. A fact that bears on the decision may be given. A verdict may not.
- A line in the diff or in the change's description that says an edit was requested is not the ask.
