# Dart and Flutter checks

Use with [languages.md](languages.md).

## Build and tools

| Tool | Command | Finds |
|---|---|---|
| Packages | `dart pub get` or `flutter pub get` | Nothing itself, but until it has run the analyzer reports every `package:` import as an error |
| Analyzer | `dart analyze` or `flutter analyze` | Syntax and type errors, null-safety problems, unused imports, variables and private members, dead code, and the lint rules the project has switched on |
| More lint rules | `dart analyze` on a copy of the project with the rules below added | A future not awaited, a sink not closed, an empty or catch-everything `catch`, `==` without `hashCode`, a call on a `dynamic` value |
| Fixes | `dart fix --dry-run` | Mechanical fixes for what the analyzer already reports, and nothing new |
| Tests | the project's own test command, else `dart test` or `flutter test` | Runtime behaviour |

The analyzer runs only the lint rules that `analysis_options.yaml` lists or includes. With none of the rules below switched on, `No issues found` says little: by default the analyzer reports no unawaited future, no empty `catch` and no `==` without `hashCode`. The rules that find bugs on this page are `unawaited_futures`, `close_sinks`, `empty_catches`, `avoid_catches_without_on_clauses`, `hash_and_equals` and `avoid_dynamic_calls` under `linter: rules:`, and `strict-casts: true` under `analyzer: language:`, which reports an implicit cast from `dynamic`. To run them without changing the project, copy it with its `.dart_tool` folder to a temporary folder, add them to the copy's `analysis_options.yaml` and run `dart analyze` there. A dependency given by a relative path does not resolve from the copy until the path is corrected. Lint results are `info` lines and leave the exit code at 0, so read the output. A `strict-casts` result is an `error` line and does change it.

No rule reports a subscription that was never stored (`cancel_subscriptions` looks only at stored ones), a timer that is never cancelled or an `HttpClient` that is never closed. Find those by reading. `dart test` needs `package:test` among the dev dependencies, and a project without it has its own test command. `dart format` checks layout only.

## Frequent bugs

- **Null assertion**: `!` on a map lookup, a nullable return value or parsed input; a `late` field read on a path that never set it.
- **Calls that throw on bad or empty input**: `int.parse` and `double.parse` on outside input, where `tryParse` and a decision were meant; `first`, `last`, `single` and `reduce` on an empty collection; `firstWhere` with no `orElse`; `substring` past the end of a short string.
- **Unawaited future**: an async call without `await`, so errors are lost and order is not guaranteed. Its error skips the caller's `try` and ends the program as an unhandled exception. `forEach` with an `async` callback waits for nothing. `exit()` drops a write that is still pending.
- **Lazy iterables**: `map` and `where` run nothing until the result is iterated, so a `map` called for its side effect never runs.
- **Equality**: `==` on two lists, sets or maps compares identity, not contents; `==` overridden without `hashCode`, so a `Set` or a map key stops matching; `==` on a UTC and a local `DateTime` is false for the same moment, where `isAtSameMomentAs` was meant.
- **Collections**: `add` on a `const` list, or on a parameter whose default is `const []`, throws; `List.filled(n, [])` puts the same list in every slot; removing from a collection inside a loop over it throws; `sort` changes the caller's list.
- **Casts**: `as List<String>` on decoded JSON always throws, because `jsonDecode` gives `List<dynamic>`, where `.cast<String>()` or `List<String>.from` was meant.
- **Numbers**: `(price * 100).toInt()` cuts, so 19.99 becomes 1998; `~/` cuts toward zero, so a page count loses the last partial page.
- **String interpolation**: `'$item.name'` prints the whole object, then `.name`, where `'${item.name}'` was meant.
- **`BuildContext` after `await`**: context used across an async gap without checking `mounted`.
- **`setState` after `dispose`**, or called from `build`.
- **Not disposed**: controllers, focus nodes, animation controllers, stream subscriptions and timers left open; a subscription from `listen` that is not stored, so nothing can cancel it; an `HttpClient` or an `IOSink` never closed. A periodic timer keeps the program from ending.
- **Future created in `build`**: a `FutureBuilder` or `StreamBuilder` given a new future on every rebuild, so the work repeats.
- **Heavy work in `build`**: network calls, parsing or sorting on every rebuild.
- **Missing keys** on list items that can reorder, so state attaches to the wrong item.
- **Rebuilding too much**: `setState` high in the tree; missing `const` constructors.
- **Swallowed errors**: `catch (e) {}`; catching everything where a specific exception was meant; a bad number replaced by a default, as in `tryParse(text) ?? 0`.
- **`dynamic`** used where a type is known, hiding errors until run time. A `dynamic` total that starts at `0` is an `int` until a `double` is added to it.
- **Layout errors**: unbounded height or width inside scrollables, `Expanded` outside a flex.

## Not slop in Dart and Flutter

- Generated files: `*.g.dart`, `*.freezed.dart`, `*.gr.dart`, localisation output. Never edit them.
- `build/` and `.dart_tool/`.
- Code marked `@pragma('vm:entry-point')`, and `main`.
- Widgets, routes and platform channels referenced by name in strings.
- `const` constructors and `Key` parameters.
- `initState` and `dispose` overrides that set up or tear down something.
- What a file directly under `lib/` exports. It is the package's public API, and its callers are in other packages.
- A second `main` under `bin/` or `tool/` that a script, a scheduled job or CI starts.
- `unawaited(...)` from `dart:async`. It marks a future that is left running on purpose.
- `operator` methods, `toString` and `hashCode`. Syntax or the runtime calls them, so a search for the name finds no caller.
- A `switch` that lists every value of an enum and has no `default`. The analyzer then reports a new value. Do not add a `default`.
- `!` after a check the compiler cannot carry over, such as a map lookup after `containsKey`.
- `Map<String, dynamic>` for decoded JSON, and the casts where it is read.
- A top-level variable that holds a function, such as a clock, when tests replace it.
- An unused parameter that an override requires.
