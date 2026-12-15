# C++ existential types

* Proposal: [SE-NNNN](NNNN-cxx-existential-types.md)
* Authors: [Adam Cmiel](https://github.com/AdamCmiel)
* Review Manager: TBD
* Status: **Awaiting review**
* Implementation: [swiftlang/swift#94975](https://github.com/swiftlang/swift/pull/94975),
  [swiftlang/swift#94966](https://github.com/swiftlang/swift/pull/94966),
  [swiftlang/swift#95017](https://github.com/swiftlang/swift/pull/95017),
  [swiftlang/swift#95018](https://github.com/swiftlang/swift/pull/95018),
  [swiftlang/swift#94999](https://github.com/swiftlang/swift/pull/94999),
  [swiftlang/swift#95011](https://github.com/swiftlang/swift/pull/95011),
  [swiftlang/swift#95086](https://github.com/swiftlang/swift/pull/95086),
  [swiftlang/swift#95091](https://github.com/swiftlang/swift/pull/95091)
* Experimental Feature Flag: `CxxExistentialInterop`
* Review: ([pitch](https://forums.swift.org/t/protocol-existential-wrappers-in-c-generated-header/88116))

## Motivation

Swift's C++ interoperability can import value types, classes, functions, and
generics, but any Swift API that traffics in existentials is unusable from
C++. A C++ renderer cannot take a `Drawable`, a C++ factory cannot return one,
and a Swift function that takes or returns `any P` cannot be called from C++:

```swift
public protocol Drawable {
  func draw() -> Int
}

// None of this is expressible in C++ today:
public func render(_ d: any Drawable) { ... }
public func makeDrawable() -> any Drawable { ... }
```

The compiler rejects these positions as not representable in C++, in both
directions: Swift declarations using existentials are omitted from the
generated header, and C++ declarations that would name an existential have no
Swift type to map back to. This proposal closes that gap for the common
shapes: single-protocol existentials, ad-hoc protocol compositions, and `Any`.

## Proposed solution

When the `CxxExistentialInterop` experimental feature is enabled, the compiler
emits a C++ wrapper class for each Swift protocol in the generated header.
The wrapper has the protocol's name in the module's C++ namespace, is usable
at C++17 and above, and shares the Swift existential container layout
exactly, so values cross the boundary by value with no bridging:

```cpp
// Generated for: public protocol Drawable { func draw() -> Int }
SwiftMod::Drawable d = SwiftMod::Circle::init(10);
d.draw(); // dispatches through the witness table
```

Function signatures map existentials to `const` references for parameters and
by-value returns. C++ functions declared this way import back into Swift with
existential types, so values round-trip: Swift to C++ to Swift. `swift::Any`
maps to Swift's `Any`, carrying struct, metatype, and error payloads.

## Detailed design

### Feature gate and language mode

Everything in this proposal is gated on the `CxxExistentialInterop`
experimental feature. With the feature on, the generated header defines the
`SWIFT_CXX_EXISTENTIAL_INTEROP` macro before including the
`_SwiftCxxInteroperability.h` shim, and the wrapper declarations are guarded
only on `__cplusplus >= 201703L`. A header compiled as C++14 still compiles;
the wrappers are simply gated out. With the feature off, neither the macro
nor the wrappers are emitted, and no existing generated code changes.

### Opaque single-protocol wrappers

For a non-`@objc` protocol `P`, the generated header declares a `final` class
named `P` in the module's C++ namespace, deriving from
`swift::_impl::SwiftExistentialType<P DNA tag>`. The class has the exact
layout of an opaque Swift existential: a three-word value buffer, a type
pointer, and one witness table pointer per protocol requirement set. The
class provides:

- boxing constructors from each known conforming type in the module,
- requirement methods that dispatch through the witness tables (with pointer
  authentication on arm64e),
- copy construction and assignment through the value witness table,
- consuming move construction and assignment: moves transfer the value with
  take semantics and null the source. Using a moved-from value traps;
  destroying one is benign. Consuming moves make the wrappers usable with
  non-copyable payloads.

The `_impl` namespace holds a per-protocol helper class with the
existential-to-C++ conversion functions used when passing arguments
(`getOpaquePointer`) and returning values (`returnNewValue`).

### Class-bound wrappers

For a class-bound protocol (`protocol P: AnyObject`), the wrapper derives
from `swift::_impl::SwiftClassExistentialType` and has the class-existential
layout: a value reference plus witness table pointers. The
same method dispatch and value semantics apply.

### Marker protocols

A marker protocol emits a tag struct plus an empty wrapper subclass of
`swift::Any` with zero witness tables. Marker wrappers cannot be constructed
in C++; they exist so marker constraints can name a type. A composition that
includes a marker protocol member stays unrepresentable (see below).

### Ad-hoc compositions

An opaque composition `any A & B` gets a named `final` wrapper,
`AnyAAndB`, with constituent protocol names sorted alphabetically. The class
carries one witness table pointer per member protocol, initialized together
by a multi-table `_fromExistential` conversion, and offers `asA()` / `asB()`
accessors that project back to the single-protocol wrappers. Only opaque
layouts are supported: compositions with a class bound, a superclass
constraint, or an error existential stay unrepresentable, as do members that
are `@objc` or marker protocols and compositions that would have fewer than
two witness-table protocols after filtering.

There are no implicit subset conversions today: an `AnyAAndB` does not
convert to an `A` except through the explicit `asA()` accessor.

### Protocols with primary associated types

A protocol with primary associated types emits a class template wrapper;
importing a specialization back into Swift produces the corresponding
parameterized existential. Complementary conformance records are emitted for
the standard library protocols `Equatable`, `Hashable`, and `Comparable`, so
wrapper equality and hashing resolve witness tables at runtime.

### Requirements mentioning other associated types

Requirements that name associated types other than primary ones are omitted
from the wrapper: the class is still emitted and remains usable for passing,
storing, and returning values, but those methods are not callable from C++.
Associated types expressible positionally are covered by the class template
wrappers above. This keeps the C++ boundary statically checked, with no
runtime type checking or per-call boxing at the boundary.

### `swift::Any`

The bare `swift::_impl::SwiftExistentialType<>` template (aliased as
`swift::Any`, 32 bytes) maps to Swift's `Any`. Struct values, metatypes, and
errors round-trip through it:

```cpp
inline swift::Any passThroughAny(const swift::Any &a) {
  auto copy = a;
  return copy;
}
```

```swift
let t: Any = Int.self
passThroughAny(t) // Int.self
```

C++ can receive, copy, move, and pass back `Any` values; it cannot construct
one from a C++ value.

### Function signatures in both directions

Swift functions that take or return representable existentials are exposed to
C++ with `const X&` parameters and by-value returns, and can be called from
C++. Conversely, C++ functions declared with these wrapper types import back
into Swift with existential parameter and result types, and calls lower to
direct by-value transfer: the SIL bridging layer passes the value straight
through and never ObjC-bridges it (which is what makes `Any` round-tripping
sound, since `Any` would otherwise bridge to `id`).

### Objective-C payloads

An Objective-C object can be the payload of a Swift-protocol or `Any`
wrapper today with no extra machinery: a class instance fits inline in the
value buffer, and the witness table for the Swift protocol conformance holds
thunks that message-send underneath. Calling a method from C++ on such a
wrapper dispatches through the witness table into `objc_msgSend`
transparently. What remains future work is the reverse: a wrapper *for* an
`@objc` protocol itself, whose method bodies would message-send directly
instead of going through Swift witness tables. Pure-ObjC existentials keep
their existing behavior through `id` regardless.

### Representability summary

| Swift type | C++ spelling | Notes |
|---|---|---|
| `any P` (opaque, non-`@objc`) | `const P&` / `P` | |
| `any P` (class-bound) | `const P&` / `P` | class layout |
| `any M` (marker) | `M` | tag only, not constructible |
| `any A & B` (opaque) | `const AnyAAndB&` / `AnyAAndB` | no implicit subset conversion |
| `any A & B` (class-bound, superclass, error) | — | unrepresentable |
| PAT specializations | template specialization | primary associated types only |
| `Any` | `const swift::Any&` / `swift::Any` | struct/metatype/error payloads |
| `any Error`, metatype types | — | values already travel as `Any` payloads |
| `any P` (`@objc` P) | — | wrappers are future work; `id` path unchanged |

## Source compatibility

This proposal is purely additive and confined behind an experimental feature
flag. With the flag off, generated headers are byte-identical to today.
With the flag on, headers gain new declarations; no existing declaration
changes spelling. No valid Swift or C++ code changes meaning.

## ABI compatibility

The Swift ABI is unchanged: no new runtime entry points, no layout changes.
All of the C++ surface is emitted into the generated header (plus the
existing shim header) as inline functions and templates, so there is no new
library ABI either. The one cross-language invariant is the container
layout, which is specified to match Swift's existential containers
(`TargetOpaqueExistentialContainer` for opaque, the class-existential shape
for class-bound) rather than snapshotted, so it tracks the Swift ABI by
construction.

## Implications on adoption

Using existentials from C++ requires a toolchain with the feature and C++
code compiled as C++17 or later. Headers shared with C++14 translation units
keep compiling because the wrappers are gated out there. Mixed-mode adoption
is incremental per protocol: only protocols actually named in signatures get
wrappers.

## Future directions

The following are planned follow-ups. The first group extends the machinery
in this proposal directly; the second group needs its design worked out
first, then fits the same emission plus round-trip pattern.

Direct extensions:

- Class-bound compositions: derive the `AnyAAndB` wrapper from the class
  base instead of the opaque base, on both the emission and import sides.
- Marker-member and single-survivor compositions: emit the surviving
  single-protocol wrapper plus tags instead of rejecting.
- Further standard library conformances, following the
  Equatable/Hashable/Comparable records.
- Subset conversions from composition wrappers to member wrappers,
  header-only; the remaining choice is implicit versus explicit conversion.
- Marker construction in C++: a factory API for the currently
  tag-only marker wrappers.

Pending design, then the same pattern:

- `any Error` as a static type with its special layout, plus `NSError`
  reverse bridging (error values already travel as `Any` payloads).
- Metatype types (`any P.Type`): a metatype-layout container plus a story
  for boxing type objects (metatype values already travel as payloads).
- Superclass compositions (`any C & P`): accounting for the superclass
  constraint on both sides.
- Constructing existentials from C++ values: a metadata-driven boxing API
  and a decision on how C++ names the Swift type.
- Wrappers for `@objc` protocols, with message dispatch in the method
  bodies (payloads already work, as above).

Explicitly out of scope: C++14 wrappers (the feature relies on C++17
templates by design; C++14 translation units keep compiling with the
wrappers gated out) and copies of non-copyable payloads (correctly
impossible; moves already transfer).

## Alternatives considered

Manual type erasure (`void*` plus hand-threaded witness tables) can approximate
this today but is unchecked, unsound across modules, and boilerplate-heavy;
the compiler-generated wrappers carry the protocol's requirements as
type-checked methods. Bridging through Objective-C `id` was rejected because
it changes value semantics, requires ObjC interop, and cannot carry
non-bridgable payloads uniformly across platforms. A concepts-and-template
wrapper design (implicit conversions between related wrappers) was deferred
in favor of named classes with stable names in diagnostics and the debugger;
conversions can be layered on later without changing the layout.
