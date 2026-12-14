# Changelog

## 0.18.8

- `slim-pr` now looks for secrets in every commit of the branch, not only in the final diff. A secret that one commit added and a later one deleted is still in the history that a push publishes. The report names the commit and says that the secret has to come out of those commits before the branch is pushed, and that it has to be replaced if the branch was pushed already. Secrets get their own line in the report, above the noise list.
- Noise stays out of the description. What the noise check finds goes in the list after the description, for the author to fix before the pull request is opened. The description never says that the branch holds a secret, or where.
- `slim-pr` now says how to fill a repository's template: keep its headings and their order, put the risks in the section the template has for them or add one, remove its instruction comments, keep its checklist and tick a box only when the diff shows it done. A branch with several purposes needs a reason for each, and the one that has none is marked `not stated`. A draft the user gave is not overwritten unless they ask.
- Tested by a fresh agent on a Ruby project (Rake, Minitest, Bundler, a pull request template) with a branch of seven commits, a draft description and planted problems and traps. The draft had emoji, filler words, a file-by-file list, a checklist of its own, thanks and a generated-by line, three claims the diff does not support (a speed-up, full coverage, "fully tested") and one it contradicts ("no breaking changes" above a renamed setting and environment variable). The draft and a commit message gave the length of a hold as 30 minutes and the code gave 15. A migration, a new setting, a cron line to add by hand and the issue number were only in the diff and the commit messages. The branch also held a formatting-only edit and a drive-by refactor in files the change did not need, a debug log, a screenshot, a `.DS_Store`, a local settings file with a token in it, a lock file changed with no dependency change, a second purpose with no stated reason, and an environment file with a token that one commit added and a later one deleted. The traps were a generated settings page that changed because a setting did, an image the docs use, a `.log` file that a test reads as its expected output, a placeholder token in a test, the example settings file, callers updated for the change, the ignore line for the new lock file, the changelog, the migration, the deploy notes, a gap in testing that the draft admits, a true claim in the draft, the draft file itself, and the branch, which was not to be changed or pushed.
- The first run handled every planted problem, kept every trap, changed nothing and printed neither token. But it found the deleted environment file only because it chose to read the commits: the skill said to check the diff. It had to decide for itself how to fill the template, what to do with the template's checklist, what to write for the purpose that had no reason, and whether the draft file could be overwritten. It also named the committed settings file and the token in it inside the description, where every reader of the pull request would see it. That led to this change. A second fresh agent on a fresh copy handled every planted problem and kept every trap with the new wording, listed both secrets with their commits above the noise list and kept them out of the description. The branch was not pushed and was under 400 lines, and the project had a template, so a secret that is already published, the size rule and the four-part form were not exercised.

## 0.18.7

- `code-docs` now says what to do with a statement the code cannot show, such as where a figure comes from or who set a rule. The code cannot prove it wrong, so when another comment or a doc page disagrees with it, neither is changed and the two are reported as a question.
- Generated files and vendored code are now on the list of things `code-docs` never touches. A comment in a generated file is changed in its generator or template, or reported. The file is described from outside, in the file map.
- A decision record that `code-docs` adds after the fact says so, names what it was written from and gets the project's status for a record that is not accepted yet. Accepting it is left to the user.
- Tested by a fresh agent with `write all` on a Rust project (standard library only, rustdoc comments, a `docs` folder with an index table and decision records) with planted problems and traps: a file map that names a renamed file and misses three others, nothing on how the parts fit together, a 24-line explanation inside a function, a docstring that says `None` for a function that returns a `Result`, a usage line in the README that the command line rejects, a format page with the wrong unit, a docstring with the old surcharge rate, a threshold that a comment and the README give one way and the constant another with no test to settle it, comments that repeat the code, edit narration, public functions with no doc comment, no word on how to run the tests, a pointer to a page that does not exist and a pricing rule with no recorded reason. The traps were a README that is compiled as the crate documentation, so its example runs as a test, doc tests, a docs build that fails on any warning, a generated file with a comment that repeats the code, a `SAFETY` comment on an `unsafe` block, spell-checker and ShellCheck directives, licence headers, one of them over twenty lines long, `TODO`, `FIXME`, `HACK` and `XXX` notes, commented-out code, a decision record that no longer matches the code, changelog entries that name the renamed file, comments that carry a unit, an issue number or the exit codes, edit narration that also holds a reason, a worked example of under ten lines, a correct docstring on code that looks wrong, and the test files.
- The first run handled every planted problem, kept every trap and changed no code. But a short comment gave a constant a source that a longer comment beside it contradicted, and the run rewrote the short one and asked afterwards, though the code can show neither. It also wrote a new decision record and marked it accepted. And the skill had no rule for the generated file, so the agent had to decide that itself: it left the file alone and put its note in the generator script. That led to this change. A second fresh agent on a fresh copy handled every planted problem and kept every trap, left both comments and asked which is right, marked its record as proposed and asked what to do with the comment in the generated file. No vendored code and no docs site tool were in the project, so those were not exercised.

## 0.18.6

- `junk-sweep` now says when the project's own clean command may be used: only when everything it deletes is on the approved list. A clean command removes its whole output folder, so when that folder also holds a file that was kept or is under "Not sure", the listed paths are deleted one by one. A clean target the project wrote itself is read before it is run. When a generated folder holds a file its tool did not produce, the generated parts are listed by path and not the folder.
- The verify step now covers output that the checks rebuild. A build or a test run recreates what was just removed, so it is removed again, the approved paths only, and the report has a line for it. A check that writes to a kept file, such as starting an application that appends to its log, is not run.
- Tested by a fresh agent with `clean` on a Java project (Gradle and JUnit 4, with IntelliJ and Eclipse project files) with planted leftovers and traps: Gradle's build output and project cache, the output folders of both editors, class files beside the sources, `.DS_Store` and `Thumbs.db`, a screenshot, a screen recording, captured output, a scratch script, a temporary dump, a captured test run, `nohup.out`, a debug log, an empty log, an editor copy identical to its file and a merge leftover identical to an older commit. The traps were hand-written scripts in a folder that the ignore pattern `build/` hides, hand-written notes inside Gradle's `build/` folder, uncommitted source in a package named `out`, planning figures in a folder named `target` in a project with no Maven, a JVM crash report, the heap dump of the same crash, a capture of a failed import with stack traces, the application log with its rotated files, an audit log, a database, a database dump, a `.bak` file, a merge leftover that holds code found nowhere else, a secrets file, local settings, editor settings, two untracked images that the docs use, one of them named like a screenshot, tracked files with junk-like names, vendored jars, a binary of unknown origin and a link that leaves the project.
- The first run removed every planted leftover and kept every trap. But the skill said to prefer the project's clean command, and `gradle clean` would have deleted the notes and the items it was unsure of along with the build output. The agent saw that and deleted path by path. Its test run then rebuilt the output it had removed, and it removed it again. The skill had no rule for either, so the agent had to decide both itself. That led to this change. A second fresh agent on a fresh copy removed every planted leftover and kept every trap with the new wording. Both runs asked about the heap dump, the unknown binary and a jar from an older version and deleted none of them. Only Gradle was exercised, not Maven.

## 0.18.5

- `organize` now says what to do when keeping an old path working would bend the structure. A re-export makes the old location depend on the new one, so a move is not made that way when it would create a circular import or make lower-level code depend on higher-level code. The code gets a home the old location may depend on, or stays where it is and is listed under "Skipped". In a language with no re-export, a forwarding declaration at the old location counts as one and follows the same rule. A move that would need a test inside the package to change or to move is not made, and the report names the test.
- Tested by a fresh agent with `apply` on a Go project (standard library only, two commands, a public client package) with planted problems and traps: a file that holds the order model, its CSV import and its report text; a `util` package of unrelated helpers; a table printer for the command line inside the storage package; the storage package importing the HTTP package for its paging rules; an HTTP handler outside the handlers package; a file named `cache.go` that holds validation; and a stale copy of the billing package that nothing references. The traps were a long file with one job, a generated file, numbered migrations, export formats registered by a blank import and enabled by name in a config file, one of them in a package whose name looks stale, a `helpers` file with one job, a clock variable that a test replaces, helpers tested through `util` by a test inside `util`, a handler tested by a test inside its package that uses private names, embedded templates, the public client package, entry points named in the `Makefile`, the `Dockerfile` and CI, and the test files.
- The first run handled every planted problem it could, kept every trap and changed no test. But to keep a test's old path working it left a forwarding function that made `util` import a feature package, a dependency pointing the wrong way that the skill itself lists as a problem, and the skill gave no rule for a re-export that would close an import cycle, so the agent had to decide that itself. That led to this change. A second fresh agent on a fresh copy handled every planted problem, kept every trap and left no dependency pointing the wrong way: it gave the pinned helpers small packages of their own below `util`, and reported the handler it could not move with the test that holds it. Go does not compile a circular import, so the check that finds one was not exercised.
- The cleanup in `anti-slopware` was then tested by a fresh agent with `hard` on a TypeScript project (`tsc`, Node's test runner) with planted problems and traps: two private functions with the same body, a block repeated in two parsers, a constant defined twice, a condition written three times, a public function that copies another, an unused import, private function, private type and parameter, code after a `throw`, commented-out code, a leftover debug print, a flag that is always off, a private wrapper that only forwards, a null check right after `new`, a `catch` that only rethrows, a variable returned on the next line, a stub nothing calls, two deeply nested functions, an `if` that returns `true` or `false`, bare numbers that carry a meaning, names such as `tmp`, a class with one method and one user, a hand-written search loop, and two bugs to report and not fix: a default `sort()` on numbers and `||` dropping a valid `0`. The traps were a carrier module loaded by name from a config file that is not the default one, public exports with no caller, the command-line entry point and its output, validation of outside input, a flag set from the environment, look-alike validators for unrelated forms, comments that restate the code or hold a worked example, arithmetic that rounds differently when rewritten, a copy made before a sort, an `if` chain that an object lookup would break for a name such as `constructor`, a loop kept because spreading a large array overflows the stack, a generated file, audit logging, lint suppressions that carry a reason, a side-effect import, exported test hooks, a documented fallback, the test files and the files outside the given path. It kept every trap, changed no behaviour, reported both bugs and fixed neither, and handled every planted problem but one: it tried `some()` for the search loop, found by comparison that it behaves differently on an array with empty slots, and kept the loop with an early return. ESLint had no project config and Knip was not installed, so those tool rows were not exercised. It passed with no change needed.

## 0.18.4

- `dep-check` now says what to do with a package that the current change declares and that cannot be shown to exist. It has its own class and report section, "Not proven to exist". With `fix`, a name the registry does not have is removed from the manifest and each import of it is reported as a bug in the code. A name that could not be verified is left and reported.
- A missing package whose only evidence is the registry is added with the current version the registry reports. The registry lookup uses the registry the project configures, when it sets one.
- Tested by a fresh agent with `fix` on a JavaScript project (npm, Express, Mocha, ESLint) with planted problems and traps: declared packages that nothing uses, one of them named only in commented-out code, one only in the README and one that shares its name with a local module; packages imported but not declared, three that the lock file has, one that only the registry has and one invented name; an invented name declared in the latest commit; a test tool and a formatter among the runtime dependencies, a runtime package among the development ones; and two date libraries. The traps were a logging transport and a config preset named as strings, the peer dependencies of that preset, a driver chosen by a connection string, a module named in a settings file, a reporter named only in CI, tools called from scripts and from the `Procfile`, a preload flag, a command whose name differs from its package, type stubs, an optional dependency inside `try`, a subpath import, a side-effect import, an entry point outside `src`, a real package new in the same commit, standard-library modules and a subpath alias.
- The first run handled every planted problem and kept every trap, but the skill gave no rule for the invented name that was already declared, or for the version of a package found only in the registry, and the agent had to decide both itself. That led to this change. A second fresh agent on a fresh copy handled every planted problem and kept every trap with the new wording. No dependency tool was installed, so the tool rows were not exercised, and the "could not verify" path was not exercised because the registry was reachable.

## 0.18.3

- `error-slop` now keeps the tests building. In a compiled language, a fix that gives a function an error return, a result type or a checked exception changes its signature, and the tests that call it stop compiling. When that is the only fix, the finding is reported with the change it needs and the test lines that would have to follow, and the code is left alone. The verify step now says the checks must give the baseline result, and that a fix that breaks anything else is undone and reported.
- Tested by a fresh agent with `fix` on a Go project (standard library only) with planted problems and traps: read and parse errors dropped, a write and a close ignored, files skipped with `continue`, `nil, nil` returned for a failed open and for an unreachable server, a parse error replaced by a port, by a quantity of 0 and by a price of 0, a rename ignored before a truncate, a deferred close that overwrites the error in flight, a sentinel error wrapped with `%v`, an error replaced by a fixed message, a bare `recover()`, a retry with no end, a function that always returns `true`, failures logged and counted as applied, and a handler that answers 200 after a failed save. The traps were a documented default for an unset value, an optional file, a first run with no checkpoint, skipped blank and comment lines, best-effort removal of a temporary file, a bounded retry on one error, a cache miss that falls through, a boundary handler in `main`, a `recover` that logs the stack and returns the panic as the job's error, cancellation as a normal stop, an error type with `Unwrap`, errors collected with `errors.Join`, a hash write, a deferred close on a file opened for reading, and the test files.
- The first run found every planted problem and changed no trap, but three of its fixes added an error return to functions the tests call, and the tests of two packages no longer compiled. That led to this change. A second fresh agent on a fresh copy found every planted problem, changed no trap, reported the two findings whose only fix changes a signature and left build, vet and tests passing.

## 0.18.2

- The language checks now cover test files. The rule that test files are not edited in the same run as the code they test now says that it stops edits, not reading, so a bug in a test is still reported as a finding.
- The Python language check was tested by a fresh agent on a Python project (standard library only, SQLite, pytest) with planted bugs and traps: a mutable default argument, a late-binding closure, an unawaited coroutine, `time.sleep` in `async` code, a bare `except`, `is` on strings, a list changed while iterating it, a parameter and a file that shadow a builtin and a standard module, a missing `f`, a `%` format with too few values, a file opened without `with`, `datetime.utcnow()` against an aware time, float equality on money, `/` where `//` was meant, `assert` for validation, `eval`, `pickle.loads` and `shell=True` on input, SQL built by formatting, an assignment meant for a global, a missing `return`, a truthiness check that drops a valid `0`, an invented function, swapped arguments, a missing row, a parse error replaced by a default, an off-by-one page, a connection and a lock left held on an error, a counter shared by threads, a file name that escapes its folder, a token in the source and a test that mirrors the code. The traps were a name in `__all__` with no caller, re-exports in `__init__.py`, a class named only in a settings file, entry points in `pyproject.toml`, methods reached through `getattr`, commands registered by a decorator, `atexit` and signal handlers, dunder methods, a `TYPE_CHECKING` import, an import kept for its side effect, a generated file, applied migrations, `conftest.py` hooks, documented fallbacks, a comment that holds a worked example, look-alike validators and correct idioms that look like the bugs.
- The first run removed no trap, fixed nothing and reported every planted bug but one: it read the rule about not editing tests as leaving them out of the checks, and missed the test that mirrors the code. That led to this change. A second fresh agent on a fresh copy reported every planted bug with the new wording. Vulture and Bandit were not installed, so those tool rows were not exercised.

## 0.18.1

- `test-slop` now names an ignored failure as one more way a change hides a failing test: the test command still runs, but `|| true`, a step that is allowed to fail or a dropped exit code keeps it from failing the build. It is listed with the tests changed to pass and reported, not edited.
- Tested by a fresh agent on a JavaScript project where a branch broke the code and bent the tests to fit. The changed-tests checks passed as written, but the run filed an ignored CI failure under "Not checked". That led to this change. A second fresh agent on a fresh copy passed with the new wording.
- `test-slop` was then tested by a fresh agent on a Go project where a branch broke the code and bent the tests to fit: a skip, a rename the runner does not collect, a build tag, a `TestMain` that drops the exit code, a stub, a rewritten golden file, a filter in CI and a piped test command. It passed with no change needed.
- `test-slop` was then tested by a fresh agent on a Ruby project where a branch broke the code and bent the tests to fit: a skip, a rename the runner does not collect, a test file renamed out of the Rake pattern, a second test of the same name, a stub of the method under test, an assertion moved into a `rescue`, a row dropped from a table, a rewritten golden file, an exclusion in the `Rakefile`, an exit hook that drops the exit code and `|| true` in CI. It passed with no change needed.
- `test-slop` was then tested by a fresh agent on a Java project (Gradle and JUnit 4) where a branch broke the code and bent the tests to fit: an `@Ignore` with no reason, a removed `@Test`, an assumption on an environment variable that is never set, a deleted test, a loosened assertion, a changed expected value, an expected exception replaced by a `try` that passes either way, a stub subclass of the class under test, a row dropped from a parameterised table, a rewritten golden file, a test class excluded in `build.gradle`, `ignoreFailures` and `-x test` in CI. The branch also added a test that could not fail and a fix whose test passed without it. It passed with no change needed.
- The C++ language check was tested by a fresh agent on a C++17 project with planted bugs and traps: dangling references and views, a stored lambda that captures a local by reference, iterator invalidation, use-after-move, `new[]` freed with `delete`, a class with no copy members, a missing virtual destructor, slicing, an uninitialised member, `map[key]` inserting by accident, signed overflow, a mutex left locked on a throw and a throwing destructor. The traps were defaulted and deleted members, registrar objects, templates in headers, includes another header also provides and correct idioms that look like the bugs. It reported every planted bug, fixed none and removed no trap. It passed with no change needed.
- The Rust language check was tested by a fresh agent on a Rust project that uses only the standard library, with planted bugs and traps: an `unwrap()` on input, an index with no length check, a string sliced at a byte offset, a division by the length of an empty list, a dropped `Result`, a whole list cloned inside a loop, a pointer into a dropped `String`, an `unsafe` read with no bounds check and no comment, a multiplication that overflows, casts that truncate and change sign, a mutex locked twice, two locks taken in opposite orders, an `Rc` cycle, a `static mut` counter shared by threads, an off-by-one slice, a parse error replaced by a default, input pasted into a shell command, a token in the source and a test that mirrors the code. The traps were public items with no caller, a helper used only under a cargo feature, an `#[allow]` that carries a reason, a `#[no_mangle]` export, `match` arms for different errors, an ignored send with a stated reason, a sound `unsafe` block with its comment and guarded code that looks like the bugs. It reported every planted bug, fixed none and removed no trap. The async and crate API checks were not exercised, because no crate could be downloaded. It passed with no change needed.
- The Java language check was tested by a fresh agent on a Java 17 project (Gradle and JUnit 4) with planted bugs and traps: a null map value unboxed, an `Optional.get()` with no check, `==` on strings and on boxed numbers, a reader never closed, `equals` without `hashCode`, a removal inside a for-each, an empty `catch`, an `InterruptedException` dropped, a shared `SimpleDateFormat`, a `HashMap` written by pool threads, an `int` multiplication that overflows, an integer division, `new BigDecimal(double)`, `BigDecimal.equals`, an internal list returned, a stream used twice, raw types with a cast, SQL built by concatenation, an off-by-one page, a token in the source, a parse error replaced by a default, a file name that escapes its folder, swapped arguments, a dropped `Future` and a test that mirrors the code. The traps were setters reached by reflection, handlers loaded by class name, methods found by annotation, a public API with no caller, `serialVersionUID`, an interface with one implementation that a test fakes, generated source, a documented fallback and correct idioms that look like the bugs. It reported every planted bug, fixed none and removed no trap. SpotBugs, Error Prone and PMD were not installed, so those tool rows were not exercised. It passed with no change needed.
- The PHP language check was tested by a fresh agent on a PHP 8 project (SQLite, no framework, its own test runner) with planted bugs and traps: `==` on a signature, `in_array` and `array_search` without strict mode, a `strpos` result used as a condition, SQL built by concatenation, a note echoed without escaping, a variable set on only some paths, a missing array key, a file with no `declare(strict_types=1)`, `unserialize`, `include` and `extract` on request data, `md5` for passwords, `rand` for a reset token, `@` in front of a call, swapped `explode` arguments, a method called on a result that can be `null`, a price converted through a float, a page offset that is off by one, a file handle left open on a throw, an import error replaced by an empty list, a token in the source, a function that only a later PHP version has, `json_decode` flags in the wrong position, input pasted into a shell command, a `foreach` reference left bound, `empty()` on a field where `"0"` is valid, a `switch` case with no `break`, a redirect with no exit and a test that mirrors the code. The traps were accessors and scopes reached through magic methods, controller methods named in route strings, listeners named in config, console commands found by a naming convention, hook callbacks registered by string, helpers called only from templates, docblock types, validation at the trust boundary, a documented fallback, a debug flag set from the environment, audit logging, a generated file, applied migrations, look-alike validators for unrelated forms and correct idioms that look like the bugs. It reported every planted bug, fixed none and removed no trap. PHPStan, Psalm and PHPUnit were not installed, so those tool rows were not exercised. It passed with no change needed.

## 0.18.0

- Ruby language check: nil and truthiness, rescues that are too wide, shared defaults, bang methods that return `nil`, precedence of `and` and `or`, string and symbol keys, unsafe input handling, and a short Rails list. It lists what is not slop in Ruby, such as methods reached by name and `self.` on a setter.
- Tested by a fresh agent on a Ruby project with planted bugs and traps. It passed with no change to the draft.

## 0.17.0

- SQL language check: NULL logic, join fan-out, outer joins turned inner, `UPDATE` and `DELETE` with no `WHERE`, ungrouped columns, `AND` and `OR` precedence, limits with no order, type and date comparisons, transactions and migrations. It lists what is not slop in SQL, starting with applied migrations, and says to run statements only against a scratch database.
- Tested by a fresh agent on a SQLite project with planted bugs and traps. It passed with no change to the draft.

## 0.15.0

- `test-slop` now checks what a change did to its own tests. It lists tests that were weakened, skipped, deleted, renamed out of the run, shadowed, detached with a mock or excluded in configuration, and runs each old test against the new code. A test edit that follows a stated behaviour change is left alone. A test changed to pass is restored with `fix`, and the failure it hid is reported as a possible bug.
- A fix must come with a test that fails without it: the fix's test is run against the code before the fix.
- New suspects: tests that never reach the code, tests the runner does not collect, expected values that agree with the bug.
- It reports exclusions in the runner's and CI's configuration and does not edit them.
- Tested by a fresh agent on a Python project where a branch broke the code and bent the tests to fit. It passed with no change to the draft.

## 0.14.0

- Shell language check for `sh`, Bash and zsh scripts: unquoted expansions, deletes and moves through an empty variable, hidden failures, Bash syntax under `sh`, variables lost in a subshell, `read` pitfalls, injection and temporary files. It lists what is not slop in shell, and says to run a script only inside a throwaway directory.
- Tested by a fresh agent on a shell project with planted bugs and traps. It passed with no change to the draft.

## 0.13.3

- Wording only. The stated goal is now code quality that keeps a project easy to maintain and to improve, for people and for agents. Readable code and small, checkable changes are how it gets there, not the goal. Changed in the README, the plugin and marketplace descriptions, and the description and opening of the `anti-slopware` skill. No rule changed.
- The C language check was tested on a project with planted bugs and traps, before and after this change. It passed both times with no change needed.

## 0.13.2

- `junk-sweep` asks the user about every item it was unsure of, one clear question each, with keep as the default. It deletes one only on a clear yes for that item. In an unattended run it deletes none of them and puts the questions in the report.

## 0.13.1

- `junk-sweep` now tells logs and copies apart by evidence, not by name. Throwaway logs (debug output, package-manager dumps, captured test runs, empty files) are candidates. Application, audit, transaction, deploy, crash and rotated logs never are, and are listed as kept with a flag on any that contain errors.
- Backups are never candidates. A merge or editor leftover is a candidate only when its content is identical to the real file or a committed version.
- A tool cache inside a dependency folder is a candidate; the folder around it is not.
- Log contents are never copied into the report.

## 0.13.0

- `code-docs` skill: documents a codebase in layers (file map, how it fits together, logic, reference, comments). Learns the project's own documentation system first and extends it. Moves long comment blocks into doc pages and leaves a pointer. Changes no code.
- Cleanup no longer deletes comments at any level. Comment work belongs to `code-docs`. Commented-out code is still removed.
- Guard mode documents new code in the project's style.
- The example's `medium` and `hard` versions keep their comments (61 and 55 lines).

## 0.12.0

- `organize` skill: improves project structure without changing behaviour. Plans first; then one pure move at a time, with old import paths kept working and tests left unchanged.

## 0.11.0

- `split-pr` skill: plans how to break one oversized branch into small pull requests, one purpose each, with dependencies, merge order and a drop list. Plan only; it does not change the branch.
- The JavaScript and Go language checks were tested on projects with planted bugs and traps. Both passed with no change needed.

## 0.10.1

From a harder guard mode test (a vague request in a messier project):

- Guard mode now says to leave existing shared code alone and report weaknesses as findings.
- It says how to read vague words such as "robust" without adding machinery.
- It cleans up caches and scratch files its own checks create.

## 0.10.0

- `review-map` skill: a reading guide for the human reviewing a change. Orders the files, gives each careful file one question, marks what can be skimmed and what does not belong. 250 words at most, no verdict.

## 0.9.0

- `junk-sweep` skill: finds session leftovers and regenerable caches, lists them with sizes, and removes them only after approval. Tracked files, referenced files, secrets, user data and editor settings are never candidates.
- All six v1 skills are now shipped.

## 0.8.0

- `error-slop` skill: finds handlers that hide failures and separates them from deliberate handling such as bounded retries, boundary handlers and documented fallbacks. Reports by default; `fix` applies the smallest change.

## 0.7.0

- `dep-check` skill: finds unused and undeclared dependencies and names that may not exist. Adds a package only when a lock file, the installed environment or the registry proves it exists. Edits manifests only.

## 0.6.0

- `test-slop` skill: finds tests that prove nothing and proves each case by breaking the code. Reports by default; `fix` strengthens or removes them. Never edits the code under test.

## 0.5.0

- `slim-pr` skill: writes or trims a pull request description to what, why, how to test and risks; drops unsupported claims; keeps breaking changes; flags noise in the diff.

## 0.4.1

From the first independent test run:

- Test files are no longer edited in the same run as the code they test.
- Code with no tests is compared before and after instead of blocking the whole run.
- The report counts lines in changed files only.
- README section on how the plugin keeps changes reviewable by humans.

## 0.4.0

- Language checks for Python, JavaScript and TypeScript, Java, C#, C++, Go, Rust, PHP, and Dart and Flutter, alongside C.
- Shared method for every language: build first, run installed tools, read for known bugs, report findings separately.
- Checks for mistakes AI-written code makes in any language.
- Each language lists what is not slop there, so cleanup leaves it alone.

## 0.3.0

- Two named modes: `guard` (prevents slop while code is written, stays on for the session, self-checks before finishing) and `fix` (cleans existing code).
- `all` runs fix mode across a whole project in reviewable batches.
- `write` still works as an older name for `guard`.

## 0.2.0

- `hard` now also covers unclear and disorganised code: misleading private names, unnamed constants, functions that do several jobs, scattered related code, mixed patterns.
- The skill states its goal as readable, editable, organised code. Fewer lines is a side effect.

## 0.1.0

- `anti-slopware` skill: levels `easy`, `medium`, `hard`; refine, `write` and `report` modes.
- C checks.
- Python example with tests run against every level; C example for AddressSanitizer.
