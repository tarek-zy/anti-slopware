# C# checks

Use with [languages.md](languages.md).

## Build and tools

| Tool | Command | Finds |
|---|---|---|
| Compiler | `dotnet build --no-incremental` | Syntax and type errors, nullable warnings, the analyzer rules that are on by default |
| More analyzer rules | `dotnet build --no-incremental -p:AnalysisLevel=latest-all` | Objects not disposed (CA2000), a query enumerated several times (CA1851), catch-everything blocks (CA1031) |
| Unused private code | `dotnet format style --verify-no-changes --severity info --diagnostics IDE0051 IDE0052` | Private members that nothing calls or reads |
| Format | `dotnet format --verify-no-changes` | Style and analyzer violations |
| Tests | `dotnet test`, or the project's own test command | Runtime behaviour |

A build that compiles nothing repeats no warnings: a second `dotnet build` prints `0 Warning(s)`. Build with `--no-incremental` before reading them. The property on the command line changes no file. It also turns on many style rules, so read the rules that name a bug and leave the rest. The compiler is not a check for unused code: it gives no warning for a private method that nothing calls, or for an unused `using` line. No command above reports an unused `using` line, and `dotnet format` with IDE0005 stays silent: find it by reading, and prove it by removing it and building.

`dotnet format --verify-no-changes` also fails on a compiler or analyzer warning that was there before, with no style problem at all. Compare what it prints before and after, not its exit code.

## Frequent bugs

- **Null reference**: values used without a check; the null-forgiving `!` hiding a real warning; nullable reference types switched off.
- **Async misuse**: `async void` outside event handlers; `.Result`, `.Wait()` or `.GetAwaiter().GetResult()` blocking and deadlocking; a task not awaited.
- **Not disposed**: `IDisposable` and `IAsyncDisposable` objects without `using`; a new `HttpClient` per request.
- **LINQ deferred execution**: a query enumerated several times, or enumerated after its source changed or was disposed.
- **Closure capture**: a lambda in a loop capturing a variable that changes afterwards.
- **Equality**: `==` on reference types where `Equals` was meant; `Equals` overridden without `GetHashCode`.
- **Struct copies**: changing a struct held in a collection or property changes a copy.
- **Swallowed exceptions**: `catch (Exception)` with nothing done; `throw ex;` losing the stack trace instead of `throw;`.
- **Dates**: `DateTime.Now` where UTC was meant; `DateTime` kinds mixed.
- **Event handler leaks**: subscribing without unsubscribing.
- **Collections changed while enumerated**.
- **SQL built with string interpolation** instead of parameters.
- **Numbers**: `Math.Round` rounds a half to the even digit unless it is given `MidpointRounding.AwayFromZero`; integer division; `int` overflow is silent, and a wider type on the left of the assignment comes too late.

## Not slop in C#

- Members used by reflection, dependency injection, serialisation or data binding: controllers, DTO properties, XAML-bound members, EF Core entities and migrations.
- Anything carrying an attribute a framework reads.
- An `internal` class that CA1812 calls never instantiated, when reflection, dependency injection or a type name in a config file creates it.
- `partial` classes and generated files (`*.g.cs`, `*.Designer.cs`).
- Public members of a library.
- `ConfigureAwait(false)` in library code.
- A loop that adds `int` values where LINQ `Sum` looks like the idiom. `Sum` throws on overflow and the loop wraps, so the rewrite changes behaviour.
- Empty constructors that serialisers or frameworks need.
