# Kotlin checks

Use with [languages.md](languages.md).

## Build and tools

| Tool | Command | Finds |
|---|---|---|
| Compiler | the project's build (`./gradlew compileKotlin compileTestKotlin`, `mvn -q compile`) or `kotlinc` | Syntax and type errors; warnings for unchecked casts and deprecated use |
| detekt | the project's detekt task | Swallowed exceptions, `!!`, `GlobalScope`, unused private members |
| Android Lint | `./gradlew lint`, in an Android project | Leaks, calls on the wrong thread, missing permissions |
| Tests | `./gradlew test` or `mvn test` | Runtime behaviour |

ktlint checks formatting only. It finds no bugs. The compiler is not a check for unused code: Kotlin 2.0 gives no warning for an unused variable, import or private function, so search for those.

## Frequent bugs

- **Forced non-null**: `!!` on a map lookup, a nullable return value or parsed input; a `lateinit` property read on a path that never set it.
- **Platform types**: a value from Java code carries no nullness, and `System.getenv`, `Properties.getProperty`, `File.listFiles` or any Java getter can return `null`. Giving the result a non-null type, or calling a method on it, compiles and throws at run time.
- **Unsafe cast**: `as` on a value that came from outside; a cast to a generic type such as `as List<String>`, which checks nothing at run time.
- **Calls that throw on bad or empty input**: `toInt()`, `valueOf`, `first()`, `last()`, `single()`, `max()`, `reduce`, `getValue`, `substring`, and an index into the result of `split`, where the `OrNull` form and a decision were meant.
- **Equality**: `===` on strings or boxed numbers; `==` on arrays; an array property in a `data class`. A property declared in the body of a `data class` is left out of `equals`, `hashCode`, `toString` and `copy`. A `data class` used as a map key or in a set while one of its `var` properties changes. `copy()` is shallow, so a mutable list is shared by both copies.
- **Read-only is not immutable**: a `MutableList` returned as `List` still changes under the caller. Removing from or adding to a collection inside a loop over it.
- **Coroutines**: `GlobalScope`, or a scope that nothing cancels; `runBlocking` inside a suspend function; `Thread.sleep` or blocking I/O in a coroutine outside `Dispatchers.IO`; `catch (e: Exception)` or `runCatching` around a suspend call, which swallows `CancellationException`; an `async` that nobody awaits, or a `launch` whose failure nobody reads; state changed from several coroutines without a `Mutex` or an atomic type; a `Flow` that is built and never collected.
- **Swallowed errors**: `runCatching { }.getOrNull()` and `getOrDefault`, an empty `catch`, `catch (e: Throwable)`, a `try` expression that returns a default.
- **Scope functions**: `a?.let { ... } ?: b` also runs `b` when the block returns `null`. Inside nested `apply`, `with` or `run`, a name resolves to the innermost receiver, so `size = size` can assign a property to itself.
- **Lambda returns**: a bare `return` inside `forEach` or another inline lambda leaves the whole function. `return@forEach` skips one element and does not stop the loop.
- **Initialisation order**: a superclass constructor or `init` block that calls an `open` member reads subclass properties before they are set. `val x = now()` is computed once and `val x get() = now()` on every read; each is a bug where the other was meant.
- **`when`**: an `else` branch on an enum or a sealed type takes every case added later. A `when` statement on a string or a number with no `else` does nothing for an unknown value.
- **Ranges and templates**: `0..list.size` includes the end where `until` or `indices` was meant. `10..1` is empty without `downTo`. `"$user.name"` prints the whole object, then `.name`.
- **Numbers**: `Int` overflow is silent, and a `toLong()` after the multiplication comes too late; integer division; `toInt()` cutting a `Long` or a `Double`; money in `Double`; `BigDecimal(double)`; `==` on `BigDecimal` compares scale, so `1.0` is not `1.00`.
- **Resources and threads**: a stream, reader or connection not closed with `use`; a plain `HashMap` or `mutableListOf` in an `object` or companion that several threads use.
- **Injection**: a string template in SQL or in a shell command.
- **Android**: a `Context`, `Activity` or `View` kept in an `object`, a companion or a `ViewModel`; work on the main thread; a flow collected without `repeatOnLifecycle`; a `Fragment` binding kept after `onDestroyView`.

## Not slop in Kotlin

- Members reached by reflection, a framework or an annotation processor: Spring beans, JPA and Room entities, `@Serializable` classes, properties read by Jackson, Moshi or Gson, Hilt and Dagger modules, JUnit methods, Compose `@Preview` functions.
- Classes named outside the code: in `AndroidManifest.xml`, a layout file, a `META-INF/services` file, a settings file read with `Class.forName`, a ProGuard or R8 keep rule, a build script. A second `main` that a script or a scheduled job starts.
- `operator` functions and the methods a delegate needs: `invoke`, `get`, `set`, `plus`, `compareTo`, `contains`, `iterator`, `component1`, `getValue`, `setValue`. Syntax calls them, so a search for the name finds no caller.
- `@JvmStatic`, `@JvmOverloads`, `@JvmField`, `@JvmName` and `@Throws`, and the members that carry them. They exist for Java callers.
- Public and protected members of a library, `internal` members used from tests, `expect` and `actual` declarations, and a `@Deprecated` member kept for callers.
- `equals`, `hashCode` and `toString`, and a `data class` with no visible use of `copy` or destructuring.
- An empty `companion object` that extension functions attach to.
- An explicit type on a value that comes from Java, such as `val home: String? = System.getenv("HOME")`. It records the nullness that the compiler cannot see.
- A `when` that lists every case of an enum or a sealed type and has no `else`. The compiler then reports a new case. Do not fold the list into `else`.
- `require`, `check`, `requireNotNull` and `checkNotNull` with a message, and `toList()` or `toMutableList()` that hands out a copy.
- A `catch (e: CancellationException)` that cleans up and throws it again.
- An unused parameter in an override or in a lambda an API calls. `@Suppress` lines: they are instructions to tools.
- Generated sources, including KSP and kapt output.
