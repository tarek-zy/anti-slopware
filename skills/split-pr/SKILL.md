---
name: split-pr
description: Plans how to break one oversized branch or pull request into small ones a human can review - groups the changes by purpose, orders them, says what depends on what, and lists what should be dropped. Produces a plan; it does not rewrite the branch. Use when the user says a PR or branch is too big, asks how to split, break up or stack a change, or types /split-pr or /anti-slopware split.
license: MIT
metadata:
  version: "0.1.1"
---

# split-pr

A pull request with five purposes gets one tired approval. Five pull requests with one purpose each get five real reviews. AI agents produce the first kind easily, because doing everything in one go costs them nothing.

This skill writes the plan for the split. It does not create branches, move commits or push. Carrying out the plan is a separate step the user asks for.

## 1. Gather

The diff from the commit where the branch left the base branch (`git diff <base>...HEAD`), the list of changed files with line counts, and the commit messages. Work that landed on the base branch after that commit is not part of the branch and stays out of the plan. Read the whole diff.

Read each commit too. A commit often holds one purpose alone, and a file that one commit added and a later one deleted is in the history but not in the diff.

## 2. Find the purposes

Give every change exactly one purpose. Typical ones:

- **Mechanical**: a rename, a move, formatting. Large but quick to review when it is alone, and impossible to review when mixed with logic.
- **Groundwork**: settings, schema, a helper that later work needs.
- **Feature**: new behaviour.
- **Fix**: a bug fix.
- **Dependencies**: version bumps and their lock file.
- **Unexplained**: a change in behaviour or in data that no commit message mentions and nothing else in the branch needs.
- **Does not belong**: debug output, stray files, secrets.

Sort a change by what its diff shows, not by what its commit message says. A commit that calls itself a rename can hold a changed rule: the rename is mechanical, the changed rule is not.

An unexplained change gets a pull request of its own, with the question to ask as its review note. It is not dropped and not folded into another pull request.

A test belongs with the code it tests, never in a pull request of its own. A test that a change removed or weakened goes with that change, and the review note says so.

## 3. Build the plan

- One purpose per pull request.
- Every pull request must build and pass the tests by itself, once the ones it depends on are merged.
- Order: mechanical changes first, then groundwork, then the work that depends on it. Independent pieces can be reviewed in parallel: say so.
- State each dependency: "needs 1".
- Aim for under about 300 changed lines each, mechanical ones excepted.
- A file changed for more than one purpose is split. List it once, under "Split by hunk", and say which part goes to which pull request. Files split the same way share a line. A pull request that takes part of a split file ends its file list with `split files`.
- When two purposes changed the same line, the earlier pull request takes the line as it is with only its own change, and the later one changes it again. A commit that holds the earlier purpose alone shows that state: name it.
- "Cannot be split cleanly" is only for changes that cannot be separated this way. The file goes in the later pull request. If the earlier one does not build without it, the two become one pull request, and the entry says why.
- If the branch already has one purpose and a reasonable size, say it does not need splitting, and stop.

## 4. Rules

- Every changed file appears exactly once, by name or under a pattern that covers it: in one pull request, under "Split by hunk", in the drop list, or under "Cannot be split cleanly". None is left out.
- A leftover inside a file that belongs, such as a debug print, goes in the drop list with its file. The file keeps its place.
- Say only what the diff and the commits show.
- If a file looks like a secret, say where it is. Never print its value. Dropping it from the branch does not remove it from history: say that it must be rotated. A secret that one commit added and a later one deleted is still in the history: name the commit.
- 300 words at most, however large the branch. Files with the same mechanical change share one entry that gives the folders or the pattern and the number of files. Shorten the review notes first. Never leave out a file, a dependency or a drop to fit.
- Do not change the branch.

## 5. Output

```
Split plan: <n> files, <lines added plus lines deleted> lines -> <k> pull requests

1. <title> (<purpose>, about <lines> lines, needs: nothing)
   Files: <files>
   Review note: <one line on how to review it>
2. <title> (<purpose>, about <lines> lines, needs: 1)
   ...
Split by hunk:
  - <files>: <which part goes to which pull request>
Drop from the branch:
  - <file>: <why>
Cannot be split cleanly:
  - <file>: <why its changes cannot be separated, and where it goes>
Merge order: <1, then 2 and 3 in either order, then 4>
```
