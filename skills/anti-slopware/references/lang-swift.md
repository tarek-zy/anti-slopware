# Swift checks

Use with [languages.md](languages.md).

## Build and tools

| Tool | Command | Finds |
|---|---|---|
| Compiler | the project's build (`swift build --build-tests`, `xcodebuild build`) or `swiftc` | Syntax and type errors; warnings for an unused result or variable, an optional printed in a string, a `defer` that runs at once, code that is never reached |
| Concurrency checking | `swift build -Xswiftc -strict-concurrency=complete`, or the Swift 6 language mode | Values that are not `Sendable` crossing between tasks and actors, shared mutable globals |
| Thread Sanitizer | `swift test --sanitize=thread` | Data races on executed paths |
| Address Sanitizer | `swift test --sanitize=address` | Memory errors in code that uses unsafe pointers. On Linux it also lists memory that was never freed, which is how a retain cycle shows |
| SwiftLint | `swiftlint`, with the project's configuration | `try!` and `as!`, and `!` when that rule is switched on |
| Periphery | `periphery scan` | Unused declarations |
| Tests | `swift test` or `xcodebuild test` | Runtime behaviour |

SwiftFormat changes layout only. It finds no bugs. The compiler is not a check for unused code: it gives no warning for an unused import, private function or property, so search for those. A build that passes without an import does not prove the import unused: a file can call a module's extension methods, such as `trimmingCharacters(in:)` from Foundation, when only another file of the target imports that module. Read the file for what it uses.

## Frequent bugs

- **Forced unwrap**: `!` on a dictionary lookup, on `first` or on `Int(text)`; `try!` and `as!` on anything that came from outside; an implicitly unwrapped property (`var store: Store!`) read on a path that never set it; `self!` inside a `[weak self]` closure.
- **Calls that crash**: an index past the end, including an index into the result of `split`; `removeFirst()` on an empty array; a range such as `1...n` when `n` is below 1; `Dictionary(uniqueKeysWithValues:)` given the same key twice; `Int(x)` when the `Double` is NaN, infinite or too large. Integer overflow and an unsigned subtraction below zero stop the program. They do not wrap.
- **Swallowed errors**: `try?` drops the error and its reason; `(try? load()) ?? []` turns a damaged file into an empty one that the next save writes back; an empty `catch`; a `catch` that prints and carries on; a function that returns success after a failed write.
- **Absence hidden by a default**: `Int(text) ?? 0` turns bad input into a real-looking value; `delegate?.save()` does nothing when the delegate was never set; `String(describing:)` or `\( )` on an optional prints `Optional("...")`.
- **Value and reference types**: a struct taken out of a collection is a copy, so a change to it is lost unless it is written back (`for var line in lines`, `if var item = items[key]`, a mutating method called on a local). A class instance is shared: `let draft = template` gives a second name for the same object, and `let` does not stop its properties from changing.
- **Equality and hashing**: a hand-written `==` that leaves out a field, or that does not agree with `hash(into:)`, so two equal values land in different places in a `Set` or `Dictionary`; `===` where `==` was meant; a property used for hashing that changes while the value is a key.
- **Collections**: an `ArraySlice` keeps the indices of the array it came from, so `page[0]` crashes when the slice starts later; `0...items.count` includes the end; removing from an array inside a loop over its indices; `split` drops empty fields unless `omittingEmptySubsequences: false`, so the columns of a line shift; `split(separator: "\n")` does not split a file with Windows line ends, because `\r\n` is one `Character`; the order of a `Dictionary` or a `Set` is different on every run.
- **Retain cycles**: a closure stored on an object that captures `self` strongly; a delegate or parent property that is not `weak` when the other side owns this object; a `Timer`, observer or subscription that keeps its owner alive. The owner's `deinit` never runs and what it would release stays open.
- **Concurrency**: a `Task { }` whose error nobody reads or that nothing cancels; `Thread.sleep`, `sleep`, a `DispatchSemaphore.wait()` or blocking I/O in `async` code; an actor method that checks state, awaits, then acts on the old answer; a continuation that is resumed twice or that some path never resumes, so the caller waits forever; `try? await Task.sleep` in a loop, which spins once the task is cancelled, and a `catch` that swallows `CancellationError`; `@unchecked Sendable` or `nonisolated(unsafe)` on state that nothing guards; a `static var` or a plain class changed from several tasks or queues; `sync` on the queue the code is already running on.
- **Protocol extensions**: a method that is in a protocol extension and not in the protocol itself is chosen by the static type, so a type's own version is not called through the protocol. A default implementation also hides a type's method whose name, labels or types differ slightly from the requirement: the default runs and nothing warns.
- **Properties and initialisation**: `static var shared: Store { Store() }` makes a new object on every read where `static let` was meant; `didSet` and `willSet` do not run in `init`, so a value they keep in step starts wrong; `lazy var` is not safe to read first from two threads.
- **Control flow**: `defer` runs at the end of its own block, so inside an `if` it runs before the code that follows; `assert` is removed from release builds, so it cannot validate input; `precondition`, `fatalError` and `try!` on input stop the program; a `default` on the project's own enum takes every case added later.
- **Numbers**: integer division; `Int(x)` cutting a `Double`; money in `Double`, and `==` on `Double`; `Decimal(string:)` stops at the first character it cannot read, so `12abc` is 12 and `1,5` is 1.
- **Codable**: synthesised decoding throws on a missing key even when the property has a default value, so older data needs an optional property or a hand-written `init(from:)`; a `CodingKeys` enum that leaves a property out drops it from encoding and decoding with no warning; one unknown raw value of an enum fails the whole payload.
- **Dates**: `YYYY` (the year of the week) for `yyyy`, `hh` for `HH`; a fixed-format `DateFormatter` with no `en_US_POSIX` locale and no time zone; a day counted as 86 400 seconds where `Calendar.date(byAdding:)` was meant.
- **Resources**: a `FileHandle` not closed on every path; `lock()` with no `defer { unlock() }`, left held by an early `return` or a `throw`; `DispatchGroup.enter()` with no `leave()` on the error path; a `Process` waited for before its pipe is read, which hangs when the output fills the pipe; a `URLSession` task that is never resumed.
- **Unsafe pointers**: a pointer that leaves its `withUnsafeBytes` or `withUnsafeMutablePointer` closure; `allocate` with no `deallocate`; `unsafeBitCast`; an `Unmanaged` reference retained and not released.
- **Injection**: string interpolation in a shell command run through `sh -c`, in SQL or in `NSPredicate(format:)`; a file name from input appended to a folder path.
- **SwiftUI and UIKit**: `@ObservedObject` on an object the view creates itself; `@State` set from a parameter, which keeps the first value; state changed off the main actor; `ForEach` with ids that repeat or with indices of a list that changes; work started in `body`.

## Not slop in Swift

- Members that syntax or the compiler calls, so a search for the name finds no caller: operator functions, `subscript`, `callAsFunction`, `init(from:)`, `encode(to:)`, `CodingKeys`, `hash(into:)`, `description`, `makeIterator` and `next`, the initialisers of the `ExpressibleBy...Literal` protocols, `wrappedValue` and `projectedValue` of a property wrapper, the `build` methods of a result builder, and `@dynamicMemberLookup` subscripts.
- Members reached by name or by the Objective-C runtime: `@objc`, `@IBAction`, `@IBOutlet`, `@NSManaged` and `dynamic` members, `#selector` targets, and classes named in a storyboard, `Info.plist`, a Core Data model or a settings file read with `NSClassFromString`.
- Entry points: the `@main` type, `main.swift`, and every executable target and product in `Package.swift`. A second executable that a script or a scheduled job starts.
- `public` and `open` members of a library, `@inlinable` and `@usableFromInline` members, `internal` members used from tests through `@testable import`, and a member marked `@available(*, deprecated)` that is kept for callers.
- Test methods: XCTest finds `test...` methods by name, and older Linux projects also list them in `allTests`. `#Preview` and `PreviewProvider` types.
- Code inside `#if os(...)`, `#if canImport(...)` and `#if DEBUG`, and `import FoundationNetworking`. It is used on a platform or in a build that this machine may not make.
- `[weak self]`, `weak var`, `unowned` and `guard let self else { return }`. Removing one changes how long objects live.
- `@MainActor`, `nonisolated`, `@Sendable`, `@escaping`, `@discardableResult`, `mutating`, `final` and `indirect`, and `_ =` in front of a result that is dropped on purpose.
- An extension with an empty body that adds a conformance, an `enum` with no cases used as a namespace, and a `private init()` that stops other code from making a second instance.
- A `switch` that lists every case of an enum and has no `default`. The compiler then reports a new case. Do not fold the list into `default`. `@unknown default` on an enum from another module.
- `&+`, `&-` and `&*` in a hash or a checksum. Wrapping is what they are for.
- `!` on a value the code itself fixes, such as `URL(string:)` on a literal, and `precondition` or `assert` on a mistake only the programmer can make.
- `try?` on best-effort cleanup, such as removing a temporary file, and a `?? default` that the project documents.
- `@unchecked Sendable` on a class whose state is guarded by a lock or a queue.
- A `catch` of `CancellationError` that cleans up and throws it again.
- An unused parameter in a method that a protocol or a callback requires. `// swiftlint:disable` lines: they are instructions to tools. `// MARK:` lines, which the editor uses for navigation.
- Generated sources (SwiftGen, Sourcery, `*.pb.swift`, `*.generated.swift`), `Package.resolved`, `.build/` and `DerivedData/`.
