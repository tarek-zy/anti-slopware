---
name: clean-commits
description: Tidies the commits of a branch before it is reviewed or merged - rewrites messages that say nothing (wip, fix typo, more changes) so they say what the commit does in the project's own convention, folds fix-up commits into the commit they correct, and removes a commit together with the commit that reverts it. Changes history only - the files are identical afterwards. Plans by default; rewrites on request, and only commits nobody else has. Never pushes. Use when the user asks to clean up, tidy, squash, fix up or reword commits or commit messages, to prepare a branch's history for review, or types /clean-commits or /anti-slopware commits.
license: MIT
metadata:
  version: "0.1.0"
---

# clean-commits

A branch written in a hurry records how the work went: `wip`, `fix typo`, `oops`, an attempt and its revert. Whoever reads the history later, in a review, in `git blame` or in a bisect, needs to know what each commit changes and why. AI agents commit often and name commits carelessly, so their branches need this most.

This skill changes commits, never files: the branch holds exactly the same files before and after. Rewriting history cannot be taken back once someone else has the commits, so the default is to plan, and every rule below leans toward leaving a commit as it is.

## 1. Read the request

| Argument | Meaning | Default |
|---|---|---|
| `plan` | List what would change. Change nothing. | on |
| `apply` | Rewrite the commits, after showing the plan | off |
| `pushed` | With `apply`: also rewrite commits that are on the branch's own remote branch | off |
| a branch | Branch to tidy | the current branch |

## 2. Gather

- **The base branch**: the branch the work will be merged into. That is the one the user names, or the target of the branch's pull request, or the repository's default branch.
- **The range**: the commits that are on the branch and not on the base branch (`git log <base>..HEAD`). Commits on the base branch are never in scope. When the base branch was merged into the branch, the range holds that merge commit and the branch's commits on both sides of it. The branch stays on the commit it started from: do not move it onto a newer base.
- **Every commit in the range**: its message, author and diff (`git log -p`). The diff decides what a commit is. Its message is a hint and can be wrong.
- **The project's convention** for commit messages: the contributing guide, a commit template, a `commit-msg` hook or lint configuration, and the recent history of the base branch. The project's convention is the standard. If it has none, use a short subject in the imperative, a blank line, then a body that says why.
- **The state of the repository**: uncommitted changes, an operation in progress, the remote branch, and the other branches and tags that contain commits of the range (`git branch -a --contains`, `git tag --contains`).

## 3. Find the commits that stay as they are

A commit is **fixed** when any of these holds. A fixed commit is not rewritten and nothing is folded into it.

- It is on a remote branch. With `pushed`, the branch's own remote branch does not count, as long as a fetch shows that it holds no commit the local branch lacks.
- Another branch or a tag contains it.
- It is a merge commit, or it comes before a merge commit in the range. Replaying a merge can lose how its conflicts were resolved.
- It is signed and the signing key is not available. A rewritten commit loses its signature.

A stash does not make a commit fixed. It stays on the old commits and still applies. Leave it alone.

Rewriting one commit rewrites every commit after it. So the work starts after the last fixed commit, and every commit up to that point keeps its hash.

Plan only, even with `apply`, when tracked files have uncommitted changes, when a rebase, merge or cherry-pick is in progress, or when no branch is checked out. Do not stash or commit the user's work to get past this.

## 4. Sort the other commits

**Fold**: a fix-up, which goes into the commit it corrects.

- Marked: the subject starts with `fixup!`, `squash!` or `amend!` and names its target.
- Unmarked: a message such as `fix typo`, `oops`, `lint`, `forgot the file` or `address review`, on a diff that only corrects or completes what one earlier commit of the range added. Check which commit added the lines it changes (`git blame`, `git log -L`).

A fix-up is not folded, and stays a commit of its own, when:

- Its target is fixed or is not in the range.
- It corrects two or more earlier commits. A commit is never split.
- It changes code that was on the base branch before the branch started. That is a real fix, whatever its message says. The word "fix" in a message decides nothing.
- Its author is not the target's author. Folding would put one person's work under another's name.
- Moving it to its target causes a conflict.

**Cancel out**: a commit and a later commit that undoes it exactly, with nothing between them that needs it. Both are removed. If either message gives a reason the code does not show, such as why the attempt failed, quote it in the report so it is not lost. A revert of a commit that is on the base branch is a real change and stays.

**Reword**: the message does not say what the commit does, or breaks the convention.

- Write the subject from the diff, in the project's form.
- Keep everything in the old message that is information: the reason, issue references, and every trailer exactly as written (`Signed-off-by`, `Co-authored-by`, `Refs`, `Change-Id` and the like). An issue named only in a sentence also gets the trailer the convention asks for.
- Never invent a reason. If nothing states why, the message has no why.
- A message that says less than the diff is corrected: a commit called a docs update that also changes a setting names both, the change in behaviour first. The commit is not split. List it under "Needs you" as holding two purposes.
- An unmarked fix-up that could not be folded gets a message that says what it does. A marked one is left exactly as it is, so that git still finds its target if the user rewrites the fixed commits later.

**Leave**: a message that is clear and follows the convention is left exactly as it is. Do not reword to taste. Messages that git wrote for a revert or a merge are left alone unless the convention says otherwise.

If a commit adds something that looks like a secret, name the commit under "Needs you". Never print its value. Rewording or folding does not remove it from history.

## 5. Plan

```
clean-commits: <n> commits -> <k> commits (<branch>, since <base>)
Convention: <what it is and where it was read>

Reword:
  - <short hash> "<old subject>" -> "<new subject>"
Fold:
  - <short hash> "<subject>" into <short hash> "<subject>": <what it corrects>
Cancel out:
  - <short hash> and <short hash>: <what was tried> <the reason given, if any>
Not folded:
  - <short hash> "<subject>": <target is fixed | corrects two commits | other author | conflict>
Fixed, not rewritten:
  - <short hash or range>: <pushed | on branch <name> | tagged | merge | signed>
Left alone:
  - <short hash> "<subject>": <why it looks like a candidate and is not>
Needs you:
  - <short hash>: <the question>
```

Leave out a group that is empty. With `plan`, stop here.

## 6. Apply (only with `apply`, after the plan is shown)

1. Make a backup branch at the current tip, `backup/<branch>-<short hash>`. It is the undo. Leave it in place.
2. Rebase from the last fixed commit, or from the start of the range when none is fixed. An agent cannot use an editor: give the rebase its list of steps through `GIT_SEQUENCE_EDITOR` and each new message from a file (`git commit --amend -F <file>`). Keep those files outside the project.
3. Every commit keeps its author and its author date. A folded commit takes those of its target. The committer and the committer date of a rewritten commit become the user's and today's: that is expected. Signing follows the user's git configuration, as for any commit they make: do not turn it on or off.
4. Let the hooks run. Never pass `--no-verify`. If a hook rejects a message, fix the message.
5. On a conflict, abort the rebase (`git rebase --abort`), take the move that caused it out of the plan, and start again. Never resolve a conflict by editing a file.
6. Do not edit a file, push, change the git configuration, or touch another branch, a tag, a stash or the remote.

## 7. Verify

- `git diff <backup> HEAD` prints nothing. If it prints anything, put the branch back (`git reset --hard <backup>`) and report what happened.
- Every commit of the old range is accounted for: unchanged, reworded, folded into a named commit, or cancelled.
- Every fixed commit still has its hash.
- Every new message passes the project's hook or lint, when it has one.
- The tests give the same result at the tip as before. They were not run on each commit: say so under "Not verified" unless you ran them.

## 8. Report

```
clean-commits: <n> commits -> <k> commits. Files unchanged: `git diff <backup> HEAD` is empty.

Reworded: <n>
Folded: <n>
Not folded: <n>
Cancelled: <n> <the reason given, if any>
Left as they were: <n, the commits rewritten with the same message>
Fixed, not rewritten: <n>
Needs you:
  - <short hash>: <the question>
Undo: git reset --hard <backup>
Not pushed. <If pushed commits were rewritten: the branch now differs from its remote branch, and updating the remote needs a force push, which is yours to make.>
Not verified: <what no check covered>
```
