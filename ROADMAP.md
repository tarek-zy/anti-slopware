# Roadmap

## v1 (shipped)

Shipped one skill at a time, each with examples and tests.

- [x] `anti-slopware`: guard and fix modes; duplicated, useless, verbose, unclear and disorganised code
- [x] Language checks: Python, JavaScript and TypeScript, Java, C#, C, C++, Go, Rust, PHP, Dart and Flutter, shell scripts, SQL, Ruby, Kotlin, Swift
- [x] `organize`: project structure; splits do-everything files, breaks up dumping grounds, removes circular dependencies, one pure move at a time
- [x] `code-docs`: layered documentation that adapts to the project's own system; organises comments instead of deleting them
- [x] `slim-pr`: PR descriptions as what / why / how to test / risks; flags noise in the diff
- [x] `test-slop`: assertions that cannot fail, over-mocking, copy-pasted cases, tests weakened, skipped or deleted to hide a failure, fixes with no test that fails without them
- [x] `dep-check`: unused dependencies, imports of packages that do not exist
- [x] `error-slop`: swallowed exceptions, catch-everything blocks
- [x] `review-map`: a reading guide for the reviewer
- [x] `split-pr`: plans how to break one large change into small pull requests
- [x] `junk-sweep`: leftover screenshots, temp files and regenerable build caches; lists first, deletes after approval
- [x] `done-check`: checks a change that was called finished against the request and against its own claims; placeholder and canned code, checks silenced where they should have been fixed, code removed without being asked, claims that nothing backs; report only
- [x] `scope-check`: checks that a change did only what was asked; sorts every edit into needed, noise and extra, proves it by putting each one back and running the checks; puts the noise back on request and leaves the extras to the user
- [x] `clean-commits`: commit messages in the project's convention, fix-up commits folded into the commit they correct; plans first, rewrites only commits nobody else has
- [x] `slop-report`: audits a whole project and changes nothing; the findings of every area in one report, proved where they can be, ranked by harm, each group with the command that deals with it

## v1.1

- Hook that checks each edit as code is written
- A test set for each language, with planted bugs and traps, scored automatically


## v1.2

- `mem-safe`: the C checks as their own skill

## Later

- Plugin formats for other agents
- A GitHub Action that runs the checks on pull requests
