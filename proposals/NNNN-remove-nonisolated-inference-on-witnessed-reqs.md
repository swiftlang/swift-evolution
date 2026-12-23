# Remove `nonisolated` inference on witnesses from protocol requirements

- Proposal: [SE-NNNN](NNNN-remove-nonisolated-inference-on-witnessed-reqs.md)
- Authors: [Sima Nerush](https://github.com/simanerush),
  [Nick Teissler](https://github.com/nteissler),
  [Pavel Yaskevich](https://github.com/xedin)
- Review Manager: TBD
- Status: **Awaiting review**
- Vision:
  [Improving the approachability of data-race safety](https://github.com/swiftlang/swift-evolution/blob/main/visions/approachable-concurrency.md)
- Implementation: On **main** behind `NoExplicitNonIsolated`
- Review: ([pitch](https://forums.swift.org/t/pitch-remove-nonisolated-inference-on-witnesses-from-protocol-requirements/91943))

## Summary of changes

Today, an explicitly `nonisolated` protocol requirement causes witnesses of that
requirement to be inferred `nonisolated`. This is a surprising source of
inference, not least because explicitly writing `nonisolated` on a protocol
requirement is a stylistic choice from the point of view of the protocol author,
but affects the inferred isolation of conformers.

Under this proposal, the isolation of witnesses of `nonisolated` requirements is
derived the same as witnesses of unannotated requirements: inferred from the
enclosing context (type or extension), default isolation mode of the module, and
the requirement's explicit isolation, excluding `nonisolated`. To avoid
combinatorial reasoning about isolation rules and to patch an expressivity hole
discussed below, we propose enabling this behavior unconditionally.

## Motivation

> **Note:** Unless noted otherwise, code examples in this proposal assume the
> Swift 6 language mode with the default `nonisolated` actor isolation.

Today, a library author's stylistic choice of whether to write `nonisolated`
explicitly on a protocol can cause a meaningful semantic difference in client
code:

```swift
// Module A
public nonisolated protocol Purgeable {
  func purge()
}

public protocol Clearable {
  func clear()
}

// Client code
import A

@MainActor
final class ResponseCache: @MainActor Purgeable {
  var entries: [String] = []

  func purge() {
    entries.removeAll() // error: main actor-isolated property 'entries' can not be mutated from a nonisolated context
  }
}

@MainActor
final class SessionStore: @MainActor Clearable {
  var entries: [String] = []

  func clear() {
    entries.removeAll() // okay
  }
}
```

In the above code, the isolation of the requirements of both `Purgeable` and
`Clearable` is the same. One is explicitly `nonisolated`, and the other is
`nonisolated` by default. Since the protocols are both `nonisolated`, it is
possible to conform to them with a `@MainActor`-isolated conformance, which is
what a programmer would want most of the time when conforming a
`@MainActor`-isolated type.

However, the inference behavior when conforming an isolated type to these two
protocols is different. In the case of `Purgeable`, the witness is inferred
`nonisolated`, producing an error when attempting to access actor-isolated
state. By contrast, with `Clearable`, the witness infers the actor isolation
from the conforming type and compiles without errors. Programmers have
encountered this difference and found it
[confusing](https://forums.swift.org/t/effects-of-explicit-nonisolated-on-isolation-inference/82961).

## Proposed solution

We propose that an explicit `nonisolated` on a protocol requirement behave the
same way as an implicit `nonisolated` and have no impact on witness isolation.
Witnesses do not infer `nonisolated` from such requirements and instead default
to the isolation from their own context, the same way they already do for
unannotated requirements.

Under this proposal, `ResponseCache` and `SessionStore` from the
[Motivation](#motivation) section behave the same way. `purge()` and `clear()`
are both main actor-isolated, letting the programmer isolate the conformances:

```swift
@MainActor
final class ResponseCache: @MainActor Purgeable {
  var entries: [String] = []

  func purge() { // main actor-isolated
    entries.removeAll() // okay
  }
}

@MainActor
final class SessionStore: @MainActor Clearable {
  var entries: [String] = []

  func clear() { // main actor-isolated
    entries.removeAll() // okay
  }
}
```

## Detailed design

### Explicit `nonisolated` on protocol requirements

Under this proposal, a witness does not infer isolation from a requirement that
is explicitly `nonisolated`. It gets its isolation from its context, as it would
for an unannotated requirement:

```swift
class State { // non-Sendable
  var count = 0
}

protocol P {
  nonisolated func f()
}

protocol Q {
  func g()
}

@MainActor
struct S1: @MainActor P {
  let state = State()

  func f() { // main actor-isolated, previously inferred 'nonisolated'
    state.count += 1 // okay
  }
}

@MainActor
struct S2: @MainActor Q {
  let state = State()

  func g() { // main actor-isolated
    state.count += 1 // okay
  }
}
```

The inference applies both in the primary type declaration and in extensions:

```swift
@MainActor
struct S3 {
  let state = State()
}

extension S3: @MainActor P {
  func g() { // normal methods are main actor-isolated
    state.count += 1 // okay
  }

  func f() { // witness is main actor-isolated, previously inferred 'nonisolated'
    state.count += 1 // okay
    g() // okay
  }
}
```

### Inferring the isolation of the subclass onto the override

Notably, a similar inference behavior can be observed with subclasses. Consider
the following code:

```swift
@MainActor
class Base {
  var state = 0
  nonisolated func f() {}
}

class Sub: Base {
  override func f() {
    state += 1 // error: main actor-isolated property 'state' can not be mutated from a nonisolated context
  }
}
```

In the above code, the override of `f()` infers `nonisolated` from its
superclass declaration rather than `@MainActor` from `Sub`, preventing
main-actor state from being accessed. However, this is a more reasonable default
for classes than for protocols today: unlike isolated conformances, there is no
such feature as an
[isolated subclass](https://github.com/swiftlang/swift-evolution/blob/main/visions/approachable-concurrency.md#isolated-subclasses-and-overrides),
so not inferring `nonisolated` on an override in an isolated subclass would
always produce an invalid override.

Moreover, explicit and implicit `nonisolated` already behave consistently across
class hierarchies, since both infer `nonisolated` onto subclass overrides.
Changing class overrides to stop inferring `nonisolated` from superclass
declarations would force subclass authors to write `nonisolated` explicitly on
overrides, causing a non-trivial source break. Consider `NSObject.description`,
which is `nonisolated`: any `@MainActor` subclass of `NSObject` overriding
`description` would need to explicitly annotate its override `nonisolated`.

Were
[isolated subclasses](https://github.com/swiftlang/swift-evolution/blob/main/visions/approachable-concurrency.md#isolated-subclasses-and-overrides)
introduced in the future, aligning override isolation inference with protocol
witnesses could be reconsidered. We have not evaluated the full
source-compatibility implications of changing inference for class overrides and
propose leaving subclassing behavior unchanged as a future direction.

## Source compatibility

Under this proposal, the new behavior is enabled unconditionally. This is done
for a few reasons:

- Elsewhere in the language, implicit or explicit annotations do not have
  differences in behavior. For example, a type annotation behaves the same
  whether it was inferred or spelled out.
- Isolation rules can be hard to reason about today, and enabling this inference
  change under a feature flag would only complicate the rules further.
- Staging this feature under a feature flag would mean that the behavior of
  witness isolation differs across clients with different compilation settings.
  This would make it impossible for library authors to express intended
  isolation for a protocol requirement to account for clients with the flag
  enabled:

```swift
// Module Library
@MainActor
public protocol Logger {
  nonisolated var category: String { get }
}

// Client A (feature flag OFF)
import Library

@MainActor
final class FileLogger: Logger {
  var category: String { "file" } // okay: inferred 'nonisolated'
}

// Client B (feature flag ON)
import Library

@MainActor
final class FileLogger: Logger { // error: conformance of 'FileLogger' to protocol 'Logger' crosses into main actor-isolated code and can cause data races
  var category: String { "file" } // main actor-isolated
}
```

### Runtime behavior

Changing a witness's inferred isolation from `nonisolated` to a global actor can
change runtime behavior, even for code that continues to compile without
diagnostics:

```swift
protocol Loader {
  nonisolated func load() async -> Data
}

@MainActor
final class FeedLoader: Loader {
  func load() async -> Data {
    await parse(download())
  }
  // before: nonisolated
  // after:  @MainActor
}
```

Because `load()` is `async`, the conformance remains valid without needing to be
an isolated conformance. At runtime, however, `FeedLoader.load()` now hops to
and executes on `MainActor` instead of running off the main actor (on the
concurrent executor, or on the caller's executor under
`NonisolatedNonsendingByDefault`).

In the Swift 6 language mode (where dynamic actor isolation checking from
[SE-0423](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0423-dynamic-actor-isolation.md)
is enabled by default), newly isolated witnesses can also introduce runtime
executor checks that crash if executed off the actor. Because nonisolated
conformances with synchronous isolated witnesses fail to compile in Swift 6,
this only arises in a few narrow cases:

- **Closures inside an `async` witness** that now inherit the witness's global
  actor isolation and are passed to a Swift 5 module API invoked off the actor:

```swift
// Swift 5 module
public func runInBackground(_ body: @escaping () -> Void) { ... }

// Swift 6 module
protocol Fetcher {
  nonisolated func fetch() async
}

@MainActor
final class FeedFetcher: Fetcher {
  func fetch() async {
    runInBackground {
      // before: nonisolated
      // after:  @MainActor; crashes if invoked off the main actor
    }
  }
}
```

- **Synchronous witnesses on an already-isolated conformance** that cross into
  unchecked code off the actor—through an **`@objc` thunk**, as a **function
  value** passed to a Swift 5 module, or via a **closure** inside the witness
  passed to a Swift 5 module:

```swift
// Swift 5 module
public func schedule(_ callback: @escaping () -> Void) { ... }

// Swift 6 module
protocol SyncTask {
  func prepare()
  nonisolated func run()
}

@MainActor
final class IndexTask: @MainActor SyncTask {
  func prepare() { }
  func run() { } // before: nonisolated; after: @MainActor
}

@MainActor
func enqueue(_ task: IndexTask) {
  schedule(task.run) // after: crashes if invoked off the main actor
}
```

### Staging across language modes

To preserve source compatibility in the Swift 5 language mode, affected
witnesses infer their enclosing global actor isolation as `@preconcurrency` (for
example, `@preconcurrency @MainActor`). This downgrades diagnostics at
nonisolated conformances and synchronous nonisolated call sites to warnings in
Swift 5, allowing existing Swift 5 code to keep compiling while surfacing the
migration sites.

An exception is made for protocols inheriting from `SendableMetatype`. Because
isolated conformances to such protocols are prohibited, the only valid way to
satisfy the conformance is to explicitly mark the witness `nonisolated`. In this
case, `@preconcurrency` is not inferred on the witness in Swift 5, and
synchronous nonisolated calls to the witness become hard errors.

In the Swift 6 language mode, affected witnesses infer their enclosing global
actor isolation directly without `@preconcurrency`. As a result, existing Swift
6 code stops compiling when:

- The witness is called synchronously from outside its isolation domain, or
- The conformance is not isolated and crosses into actor-isolated code.

```swift
// Swift 6 language mode

protocol P {
  nonisolated func f()
}

@MainActor
struct S: P { // error: conformance of 'S' to protocol 'P' crosses into main actor-isolated code and can cause data races
  func f() { }
}

nonisolated func test(_ s: S) {
  s.f() // error: call to main actor-isolated instance method 'f()' in a synchronous nonisolated context
}
```

To resolve these diagnostics, the programmer has two options depending on the
intended isolation of the witness:

- **Keep the previous behavior** by marking the witness `nonisolated`. This
  preserves synchronous nonisolated access and satisfies nonisolated
  conformances in every language mode, and is required when the protocol
  inherits from `SendableMetatype`, which does not permit isolated conformances:

```swift
@MainActor
struct S: P {
  nonisolated func f() { } // okay
}

nonisolated func test(_ s: S) {
  s.f() // okay
}
```

- **Keep the witness isolated** by isolating the conformance (for example,
  `@MainActor P`, when the protocol does not inherit from `SendableMetatype`)
  and updating callers to access the witness from that isolation domain (or
  asynchronously with `await`):

```swift
@MainActor
struct S: @MainActor P {
  func f() { } // main actor-isolated
}

@MainActor
func test(_ s: S) {
  s.f() // okay
}
```

### Migration mode

To help existing Swift 5 and Swift 6 codebases audit and mechanically migrate
affected witnesses, this proposal supports a migration mode enabled via
`-enable-upcoming-feature NoExplicitNonIsolated:migrate` or
`swift package migrate --to-feature NoExplicitNonIsolated`.

In both Swift 5 and Swift 6, when `:migrate` is enabled, the compiler
temporarily behaves as if `NoExplicitNonIsolated` were disabled, preserving the
previous `nonisolated` witness inference with no new errors or runtime changes.
It emits a warning in the `NoExplicitNonIsolated` diagnostic group at every
witness whose inferred isolation changes:

```swift
// Swift 5 or Swift 6 with -enable-upcoming-feature NoExplicitNonIsolated:migrate

protocol P {
  nonisolated func f()
}

@MainActor
struct S: P {
  func f() { } // warning: instance method 'f()' will not infer 'nonisolated' from protocol requirement 'f()', and will be main actor-isolated [#NoExplicitNonIsolated]
               // note: mark 'f()' 'nonisolated' to keep its current behavior (fix-it: insert 'nonisolated ')
}

nonisolated func test(_ s: S) {
  s.f() // okay
}
```

The warning is resolved by spelling out the witness's isolation. Applying the
fix-it marks the witness `nonisolated`, which preserves its previous source,
ABI, and runtime behavior in every language mode:

```swift
@MainActor
struct S: P {
  nonisolated func f() { } // okay
}
```

Alternatively, the programmer can mark the witness with its enclosing global
actor (such as `@MainActor`) to preview the conformance and call-site
diagnostics, which will be warnings in Swift 5 (except synchronous nonisolated
calls for `SendableMetatype`-inheriting protocols) and errors in Swift 6.

## ABI compatibility

This proposal does not change the ABI of any declaration whose isolation is
unchanged. A `public` witness whose inferred isolation changes from
`nonisolated` to a global actor changes the API of its module, and library
authors can write `nonisolated` on such witnesses to keep their current
isolation.

## Alternatives considered

### Infer `nonisolated` from every `nonisolated` requirement

Instead of ignoring an explicit `nonisolated` on a requirement, the compiler
could make every `nonisolated` requirement, explicit or implicit, a source of
inference for its witnesses. This would also make the two spellings consistent,
but it would make every witness of a protocol without isolation `nonisolated`.
That would make isolated conformances unusable without explicitly isolating
every witness, and it would change the isolation of a large amount of existing
code.

### A dedicated spelling for pushing witnesses toward `nonisolated`

A protocol author could be given a new spelling that requests `nonisolated`
witnesses, keeping the current inference behind an explicit opt-in. As discussed
in
[SE-0466](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0466-control-default-actor-isolation.md#alternative-to-sendablemetatype-for-suppressing-main-actor-inference),
inheriting from `SendableMetatype` already expresses that conformances to a
protocol should be `nonisolated`, so this proposal does not introduce new
syntax.
