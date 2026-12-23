# Infer isolated conformances by default

- Proposal: [SE-NNNN](NNNN-infer-isolated-conformances-by-default.md)
- Authors: [Sima Nerush](https://github.com/simanerush),
  [Nick Teissler](https://github.com/nteissler),
  [Pavel Yaskevich](https://github.com/xedin)
- Review Manager: TBD
- Status: **Awaiting review**
- Vision:
  [Improving the approachability of data-race safety](https://github.com/swiftlang/swift-evolution/blob/main/visions/approachable-concurrency.md)
- Implementation: On **main** under `InferIsolatedConformances`
- Review: ([pitch](https://forums.swift.org/t/pitch-infer-isolated-conformances-by-default/91942))

## Summary of changes

We propose enabling isolated conformance inference (`InferIsolatedConformances`) globally regardless of
the compiler setting's [default actor isolation](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0466-control-default-actor-isolation.md).

## Motivation

> **Note:** Unless noted otherwise, code examples in this proposal are compiled
> in the Swift 6 language mode with the default actor isolation set to
> `nonisolated` (the compiler default, i.e. no `-default-isolation` flag).
> Examples under [Proposed solution](#proposed-solution) and
> [Detailed design](#detailed-design) assume the proposed inference rules are in
> effect. Examples that use a different setting say so in a leading comment,
> such as `// default-isolation=MainActor`.

Global-actor isolated conformances, introduced in [SE-0470](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0470-isolated-conformances.md), are a useful feature for letting isolated types implement requirements of nonisolated protocols. A global-actor conformance can be spelled out:

```swift
protocol Incrementable {
  mutating func increment()
}

@MainActor
struct Counter: @MainActor Incrementable {
  var count = 0

  mutating func increment() { // MainActor isolated via an explicit isolated conformance to 'Incrementable'
    count += 1
    save() // ok
  }

  func save() { /* ... */ }
}
```

And it can be inferred by enabling `InferIsolatedConformances` feature flag:

```swift
// InferIsolatedConformances=ON

@MainActor
struct Counter: /*MainActor*/ Incrementable {
  var count = 0

  mutating func increment() { // MainActor isolated via an inferred isolated conformance to 'Incrementable'
    count += 1
    save() // ok
  }

  func save() { /* ... */ }
}
```

However, the inference conditions proposed in [SE-0470](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0470-isolated-conformances.md) were underspecified, and as a result, the inference was only enabled in modules compiling with `MainActor` default isolation.

Enabling isolated conformance inference only under `MainActor` default isolation
creates a dialect in the language where the behavior of a conformance depends on
a module-wide setting that isn't visible in the source. Code that compiles in an
app target stops compiling when it is moved into a package or framework that
uses the `nonisolated` default, even when the conforming type is isolated to a
custom global actor that has nothing to do with `MainActor`:

```swift
@globalActor
actor DatabaseActor {
  static let shared = DatabaseActor()
}

@DatabaseActor
final class RecordStore: Equatable { // inferred '@DatabaseActor Equatable' under 'MainActor' default isolation; error under 'nonisolated'
  var id = 0

  static func == (lhs: RecordStore, rhs: RecordStore) -> Bool {
    lhs.id == rhs.id
  }
}
```

## Proposed solution

We propose specifying the rules of the isolated conformance inference introduced in [SE-0470](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0470-isolated-conformances.md), as well as unconditionally enabling the inference across all language modes and default isolation settings. In Swift 5, the errors resulting from the misuse of the isolated conformance will be downgraded to warnings, and in Swift 6, we expect such change to be source-compatible for the code that compiles today. We are also going to lift the limitations on inference, such as allowing to infer an isolated conformance to a globally-isolated protocol with nonisolated requirements.

More concretely, under the proposed changes, programs compiling in `nonisolated`
default isolation mode infer isolated conformances where possible, reducing
boilerplate and restoring progressive disclosure when conforming to `nonisolated`
protocol requirements:

```swift
protocol Incrementable {
  mutating func increment()
}

@MainActor
struct Counter: /*MainActor*/ Equatable, /*MainActor*/ Incrementable {
  var count = 0

  mutating func increment() { // okay
    count += 1
    save()
  }

  static func == (lhs: Counter, rhs: Counter) -> Bool { // okay
    lhs.count == rhs.count
  }

  func save() { /* ... */ }
}
```

The above inference takes effect in both the Swift 5 and Swift 6 language modes,
while downgrading any misuse of a newly inferred isolated conformance to a
warning in the Swift 5 language mode.

Code like `Counter` above fails to compile in Swift 6 today and becomes valid
under this proposal, so inferring an isolated conformance for such cases cannot break existing code. By contrast, conformances that already compile as
`nonisolated` in Swift 6 today may have `nonisolated` call sites that rely on
that lack of isolation, and inferring an isolated conformance for them would break
those call sites.

Consider the following example, where `makeLoader()` is `nonisolated` and
relies on `FeedLoader`'s conformance to `DataLoader` being `nonisolated` in
order to return it as `some DataLoader`:

```swift
// language-version=6, or language-version=5 with -strict-concurrency=complete

protocol DataLoader {
  func load() async -> [String]
}

@MainActor
struct FeedLoader: /*nonisolated*/ DataLoader {
  var cache: [String] = []

  func load() async -> [String] { cache }
}

func makeLoader() -> some DataLoader {
  FeedLoader() // okay
}
```

Here, `DataLoader` is a `nonisolated` protocol and `FeedLoader.load()` is main
actor-isolated. Under SE-0470's existing `InferIsolatedConformances` rule,
having a main actor-isolated witness is enough to infer
`struct FeedLoader: /*@MainActor*/ DataLoader`, which would cause `makeLoader()`
to be rejected for using a main actor-isolated conformance in a `nonisolated`
context. However, because `load()` is `async` (with `Sendable` `self` and
`[String]` result), callers from any isolation domain already hop to the main
actor, which is why a `nonisolated` conformance is accepted in Swift 6 today.
Under this proposal's refined witness rules, `FeedLoader: DataLoader` continues
to be inferred as `nonisolated`, keeping `makeLoader()` valid.

## Detailed design

Since this proposal aims to enable the inference of isolated conformances unconditionally,
we propose specifying and refining rules proposed in [SE-0470](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0470-isolated-conformances.md) of when a given conformance becomes inferred as isolated. More concretely, the following rules will be applied when inferring an isolated conformance:

1. A conformance to a globally-isolated protocol where all requirements are isolated to the same actor is never inferred isolated
2. A conformance implied by a conformance to a `SendableMetatype`-refining
   protocol or an associated type requirement is never inferred isolated
3. Not every actor-isolated witness can force isolated conformance inference

### Rule 1. A conformance to a globally-isolated protocol where all requirements are isolated to the same actor is never inferred isolated

If all of the protocol's requirements are isolated, the conformance is inferred
to be `nonisolated`. Every witness can only be called from the
protocol's global actor anyway, so isolating the conformance would only restrict
where the conformance itself can be used:

```swift
@MainActor
protocol Q {
  func g()
}

struct S: /*inferred nonisolated*/ Q {
  func g() { }
}

nonisolated func useQ<T: Q>(_: T.Type) { }

nonisolated func test() {
  useQ(S.self) // okay
}
```

However, when a globally-isolated protocol has `nonisolated` requirements, not inferring an isolated conformance leads to the following errors:

```swift
@MainActor
protocol P {
  nonisolated func f()
}

struct S: P { // error: conformance of 'S' to protocol 'P' crosses into main actor-isolated code and can cause data races
  @MainActor func f() { g() } // note: main actor-isolated instance method 'f()' cannot satisfy nonisolated requirement
  func g() { }
}
```

`S` is implicitly `@MainActor` because it conforms to the `@MainActor` protocol
`P`. Here, `f()` is explicitly marked `@MainActor`, because otherwise it would
infer `nonisolated` from the requirement it witnesses (the `MainActor` will be inferred under [SE-NNNN](NNNN-align-nonisolated-semantics.md)).

Under this proposal, conformance isolation inference applies to
conformances to isolated protocols with `nonisolated` requirements, so the conformance of `S` to `P` is inferred
to be `@MainActor`:

```swift
struct S: /*inferred @MainActor*/ P {
  @MainActor func f() { g() } // okay, the conformance is main actor-isolated
  func g() { }
}
```

A conformance is still inferred to be isolated if any of the conformances it
implies are isolated, even when all of the protocol's own requirements are
isolated:

```swift
protocol P {
  func f()
}

@MainActor
protocol Q: P {
  func g()
}

struct S: /*inferred @MainActor*/ Q {
  func f() { } // makes the implied conformance to 'P' main actor-isolated
  func g() { }
}
```

Today, the conformance of `S` to `Q` is never inferred to be isolated, so the
code above is rejected:

```
error: conformance of 'S' to protocol 'Q' crosses into main actor-isolated code and can cause data races
note: conformance depends on main actor-isolated conformance of 'S' to protocol 'P'
```

Therefore, this rule enables more code to compile in the Swift 6 language mode, while avoiding imposing unnecessary restrictions on the code that is already safe.

### Rule 2. A conformance implied by a conformance to a `SendableMetatype`-refining protocol is never inferred isolated

SE-0470 never infers an isolated conformance to a protocol that refines
`SendableMetatype` (including indirectly, for example through `Sendable`),
because such a conformance could never be used. This proposal extends that rule
to the conformances it implies. The conformance to `SendableP` below requires
`Self: P` for a `Sendable` type `Self`, and an isolated conformance can never
satisfy that requirement:

```swift
protocol P {
  func f()
}

protocol SendableP: P, Sendable { }

@MainActor
final class C: SendableP { // error: conformance of 'C' to protocol 'P' crosses into main actor-isolated code and can cause data races
  func f() { } // note: main actor-isolated instance method 'f()' cannot satisfy nonisolated requirement
               // note: mark instance method 'f()' 'nonisolated'
}
```

Under this proposal, because no isolated conformance to `P` could satisfy
`SendableP`, the implied conformance to `P` is inferred to be `nonisolated`. The
compiler then diagnoses the witness `f()` itself, which makes the problem easier
to find and fix (and in the Swift 5 language mode, downgrades it to a warning).

This rule extends to `Sendable` associated type requirements. If the compiler encounters a witness
of an associated type that is `Sendable`, the conformance is inferred as `nonisolated`:

```swift
protocol P {
  func f()
}

protocol Container {
  associatedtype Element: P, Sendable
}

@MainActor
final class C: /*inferred nonisolated*/ P { // error: conformance of 'C' to protocol 'P' crosses into main actor-isolated code and can cause data races
  func f() { } // note: main actor-isolated instance method 'f()' cannot satisfy nonisolated requirement
               // note: mark instance method 'f()' 'nonisolated'
}

struct S: Container { // okay
  typealias Element = C
}
```

### Rule 3. Not every actor-isolated witness can force isolated conformance inference

Under SE-0470, a conformance of a global actor-isolated type is inferred to be
isolated as soon as any of its witnesses is isolated. However, many isolated
witnesses are safe to use from any isolation domain and compile in Swift 6 mode. This proposal
applies more careful checking to witnesses to prevent existing `nonisolated` conformances in
Swift 6 from becoming isolated. Under this proposal, a
witness makes the conformance isolated only if using it _requires_ the actor. A
witness doesn't make the conformance isolated if:

- it is not isolated,
- it can be accessed from any isolation domain, such as a `let` of a `Sendable`
  type, or a stored `var` of a `Sendable` type in a value type,
- it has the same isolation as the requirement it satisfies, so every caller is
  already isolated to that actor, or
- it is `async` and all values crossing its actor's boundary (`self` for
  instance members and initializers, arguments, and results) are `Sendable` or
  `sending`, since calls from outside the actor hop to it.

```swift
protocol P {
  var x: Int { get }
  var y: Int { get }
  @MainActor func f()
  func g() async -> Int
}

@MainActor
final class C: /*inferred nonisolated*/ P {
  let x = 0                    // 'Sendable' let, accessible from any isolation domain
  nonisolated var y: Int { 0 } // not isolated
  func f() { }                 // same isolation as the requirement
  func g() async -> Int { 0 }  // 'async' with 'Sendable' 'self' and result
}

nonisolated func useP<T: P>(_: T.Type) { }

nonisolated func test() {
  useP(C.self) // okay
}
```

Today, in a module with `MainActor` default isolation (where `P` is declared
`nonisolated protocol P`), or in a module with `nonisolated` default isolation
that explicitly enables the `InferIsolatedConformances` upcoming feature, the
conformance of `C` to `P` is inferred to be `@MainActor`, and the call in
`test()` is rejected:

```
error: main actor-isolated conformance of 'C' to 'P' cannot be used in nonisolated context
```

Any other isolated witness still makes the conformance isolated, including an
`async` witness whose values cannot cross the actor boundary:

```swift
class NonSendable { }

protocol Q {
  var x: Int { get }
}

@MainActor
final class C1: /*inferred @MainActor*/ Q {
  var x: Int { 0 } // main actor-isolated computed property
}

protocol R {
  func load() async -> NonSendable
}

@MainActor
final class C2: /*inferred @MainActor*/ R {
  var cached = NonSendable()
  func load() async -> NonSendable { cached } // non-'Sendable', non-'sending' result
}
```

## Source compatibility

This proposal is source-compatible across both the Swift 5 and Swift 6 language
modes.

In the Swift 5 language mode, conformances that were previously `nonisolated`
can now be inferred as isolated when their witnesses require actor isolation.
To avoid breaking call sites that relied on a `nonisolated` conformance, newly
inferred isolated conformances in Swift 5 are implicitly annotated with
`@preconcurrency` (for example, `@preconcurrency(MainActor)`), downgrading
diagnostics at `nonisolated` use sites, or `Sendable` / `SendableMetatype`
requirements, to warnings:

```swift
// language-version=5

protocol Incrementable {
  mutating func increment()
}

@MainActor
struct Counter: /*inferred @preconcurrency(MainActor)*/ Incrementable {
  var count = 0

  mutating func increment() {
    count += 1
  }
}

func makeCounter() -> some Incrementable {
  Counter() // warning: main actor-isolated conformance of 'Counter' to 'Incrementable' cannot be used in nonisolated context; this is an error in the Swift 6 language mode
}
```

In the code above, `Counter.increment()` is synchronous and main actor-isolated, so
`Counter`'s conformance to `Incrementable` is inferred as
`@preconcurrency(MainActor)`. Because `makeCounter()` is `nonisolated` and
returns `Counter` as `some Incrementable`, it uses that main actor-isolated
conformance outside the main actor, which `@preconcurrency` downgrades to a
warning in Swift 5.

In the Swift 6 language mode, newly inferred isolated conformances drop
implicit `@preconcurrency`, so using an isolated conformance outside its
isolation domain is an error. Existing Swift 6 code remains source-compatible
because, under `nonisolated` default isolation today, a `nonisolated`
conformance of a global actor-isolated type only compiles if every witness is
already usable across isolation domains, and Rules 1–3 keep every such
conformance `nonisolated`. Conformances that become isolated under this proposal
(such as `Counter` above) already fail to compile in Swift 6 today.

Developers and library authors can also write `@preconcurrency(<GlobalActor>)`
(for example, `@preconcurrency(MainActor)`) explicitly on a conformance—distinct
from an unparameterized `@preconcurrency` conformance, which keeps the
conformance `nonisolated`. Unlike an inferred isolated conformance in Swift 6,
an explicit `@preconcurrency(MainActor)` conformance keeps misuse diagnostics
downgraded to warnings even in the Swift 6 language mode:

```swift
// Module Library (Swift 6 language mode)
public protocol Incrementable {
  mutating func increment()
}

@MainActor
public struct Counter: @preconcurrency(MainActor) Incrementable {
  public var count = 0

  public mutating func increment() {
    count += 1
  }
}

// Client (Swift 6 language mode)
import Library

func makeCounter() -> some Incrementable {
  Counter() // warning: main actor-isolated conformance of 'Counter' to 'Incrementable' cannot be used in nonisolated context
}
```

This allows library authors to migrate a module to Swift 6 (or isolate a
`public` conformance that was previously `nonisolated`) without breaking
downstream clients, and allows developers migrating their own modules to Swift 6
to defer updating `nonisolated` call sites incrementally.

### Runtime behavior

Under [SE-0470](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0470-isolated-conformances.md),
dynamic casts (`as?`, `as!`, and `is`) involving an isolated conformance check
at runtime whether execution is currently on the conformance's global actor.

In the Swift 6 language mode, existing code that compiles today has no runtime
behavior change because its conformances remain `nonisolated`, while casts or
uses of a newly isolated conformance outside its isolation domain fail to
compile.

In the Swift 5 language mode (or when explicitly annotated with
`@preconcurrency(<GlobalActor>)` in Swift 6), a conformance that was previously
`nonisolated` can become isolated with `@preconcurrency`. Casting a value using
that conformance outside its actor's isolation domain diagnoses a warning, and
at runtime an off-actor forced cast (`as!`) crashes (while a conditional cast
`as?` evaluates to `nil`):

```swift
// language-version=5

func castOffActor(_ counter: Counter, _ value: Any) {
  let _ = counter as! any Incrementable // warning: main actor-isolated conformance of 'Counter' to 'Incrementable' cannot be used in nonisolated context; crashes at runtime if called off the main actor
  let _ = value as! any Incrementable   // crashes at runtime if 'value' is a 'Counter' and called off the main actor
}
```

### Migration mode

To help existing Swift 5 and Swift 6 codebases audit and mechanically migrate
affected conformances, this proposal supports a migration mode enabled via
`-enable-upcoming-feature InferIsolatedConformances:migrate` or
`swift package migrate --to-feature InferIsolatedConformances`.

In both Swift 5 and Swift 6, when `:migrate` is enabled, the compiler
temporarily behaves as if `InferIsolatedConformances` were disabled, preserving
the previous `nonisolated` conformance inference with no new isolated
conformances or runtime changes. It emits a warning in the
`IsolatedConformances` diagnostic group at every unannotated conformance whose
inferred isolation changes, along with a note identifying the witness (or
implied conformance) that makes it isolated:

```swift
// Swift 5 or Swift 6 with -enable-upcoming-feature InferIsolatedConformances:migrate

protocol Incrementable {
  mutating func increment()
}

@MainActor
struct Counter: Incrementable { // warning: conformance of 'Counter' to 'Incrementable' will be inferred as main actor-isolated [#IsolatedConformances]
                                // note: mark conformance 'nonisolated' to keep its current behavior (fix-it: insert 'nonisolated ')
  var count = 0

  mutating func increment() { // note: main actor-isolated instance method 'increment()' causes the conformance to 'Incrementable' to be inferred main actor-isolated
    count += 1
  }
}

func makeCounter() -> some Incrementable {
  Counter() // okay
}
```

The warning is resolved by spelling out the conformance's isolation:

- **Keep the previous behavior** by applying the fix-it to mark the conformance
  `nonisolated`, which preserves its previous source, API, and runtime behavior
  across language modes (and requires its witnesses to satisfy `nonisolated`
  checking in Swift 6):

```swift
@MainActor
struct Counter: nonisolated Incrementable {
  var count = 0

  nonisolated mutating func increment() {
    count += 1
  }
}

func makeCounter() -> some Incrementable {
  Counter() // okay
}
```

- **Adopt the isolated conformance** by marking the conformance with its
  enclosing global actor (such as `@MainActor Incrementable`) to surface and
  resolve any use-site errors, or with `@preconcurrency(MainActor)` to adopt the
  isolated conformance while keeping use-site diagnostics downgraded to
  warnings.

## ABI compatibility

This proposal is fully ABI compatible.
