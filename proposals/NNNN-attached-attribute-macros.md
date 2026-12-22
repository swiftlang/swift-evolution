# Attached `attribute` Macros

* Proposal: [SE-NNNN](NNNN-attached-attribute-macros.md)
* Authors: [Nick Teissler](https://github.com/nteissler)
* Review Manager: TBD
* Status: **Awaiting review**
* Review: ([pitch](https://forums.swift.org/t/pitch-attached-attribute-macros/91894))

## Introduction

I'd like to revive the idea of attached `attribute` macros, an idea previously pitched as [Attribute macros and macro delegation](https://forums.swift.org/t/pitch-attribute-macros-and-macro-delegation/84756).

Macro authors can hit ergonomic and expressivity ceilings when they need to compose attached macros and attributes. Adding the new `attribute` attached macro role would remove the limitation. This allows macros to attach attributes to the same declaration they are on.

## Motivation

Attached attribute macros have a wide impact and most applications reduce boilerplate or cognitive load when applying other macros.

### Application 1: Grouping Diagnostics
Source-level control over compiler warnings ([SE-0522](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0522-source-warning-control.md)) allows incremental adoption of the safest programming defaults. An author may want to start annotating new code for maximal memory safety and concurrency safety.

```swift
@diagnose(StrictMemorySafety, as: error)
@diagnose(DynamicExclusivity, as: error)
@diagnose(RegionIsolation, as: error)
@diagnose(SendableClosureCaptures, as: error)
@diagnose(ExplicitSendable, as: error)
struct PaymentProcessor { }
```
This group of attributes becomes noisy and cumbersome when applied across a codebase. With attached attribute macros, this code could be more organized and expressive:

```swift
@BuckleUpForStrictMemorySafety
@BuckleUpForStrictConcurrency
struct PaymentProcessor { }
```

Grouping diagnostics behind a single attribute makes adoption more intentional and organized. 

### Application 2: Expanding to availabilities
swift-testing uses `@Test` and `@Suite` to set off test code. The recent [Colocated tests pitch](https://forums.swift.org/t/pitch-colocated-tests/91282)[^1] enables writing test and target code in the same file. Test and production code in the same file are easily distinguishable, and the boundary is enforced at compile time.

```swift
// Residence.swift - a file in an executable target

protocol Residence { ... }

struct HouseBoat: Residence { ... }

@Suite
@available(Testing)
struct ResidenceTests {
  private let testResidence: any Residence = ...

  @Test
  // inherits @available(Testing) from enclosing scope
  func testResidenceCapacity() {
    // assert on testResidence
  }
}


@Test
@available(Testing)
func testHouseBoatFloats() { ... }
```

Depending on scope, declarations with `@Test` attached must also have `@available(Testing)` applied manually. The `@Test` macro could inhabit the new `attribute` role, declare `@available` as an attribute it may add, and the explicit availability lines above could be removed. This removes the burden of figuring which declarations require `@available(Testing)` and makes the test code more portable.

> hbaker also used availability as a motivation in their [original pitch for this feature](https://forums.swift.org/t/pitch-attribute-macros-and-macro-delegation/84756).

## Proposed solution

Introduce the `AttributeMacro` role, an attached macro role that allows adding attributes to the declaration the macro is attached to.

## Detailed design

```swift
public import SwiftSyntax

/// A macro that can add attributes to the declaration it's attached to.
public protocol AttributeMacro: AttachedMacro {
  /// Expand an attached attribute macro to produce an attribute list for
  /// the declaration it's attached to.
  ///
  /// - Parameters:
  ///   - node: The custom attribute describing the attached macro.
  ///   - declaration: The declaration the macro attribute is attached to.
  ///   - context: The context in which to perform the macro expansion.
  ///
  /// - Returns: The set of attributes to apply to the declaration.
  static func expansion(
    of node: AttributeSyntax,
    providingAttributesFor declaration: some DeclSyntaxProtocol & WithAttributesSyntax,
    in context: some MacroExpansionContext
  ) throws -> [AttributeSyntax]
}
```

Macro declarations would declare the attributes they may, but are not obligated to, add:

```swift
@attached(attribute, attributes: @diagnose)
public macro BuckleUpForStrictConcurrency() = #externalMacro(module: "SafetyMacros", type: "BuckleUpForStrictConcurrency")
```

The implementation of `BuckleUpForStrictConcurrency` is straightforward:

```swift
import SwiftSyntax
import SwiftSyntaxMacros

public struct BuckleUpForStrictConcurrency: AttributeMacro {
  public static func expansion(
    of node: AttributeSyntax,
    providingAttributesFor declaration: some DeclSyntaxProtocol & WithAttributesSyntax,
    in context: some MacroExpansionContext
  ) throws -> [AttributeSyntax] {
    return [
      "@diagnose(RegionIsolation, as: error)",
      "@diagnose(SendableClosureCaptures, as: error)",
      "@diagnose(ExplicitSendable, as: error)",
    ]
  }
}
```

### Recursive Expansion
Attribute macros can expand to some other macros and attributes. An attribute macro could expand to a different attribute to allow for cases like [composing macros](https://forums.swift.org/t/applying-a-macro-with-another-macro/66767/3). Allowing for this while still limiting which attributes can be attached might be tricky. But it seems desirable to be consistent with the existing macro model: the closest precedent for macros that expand to other macros being `memberAttribute` macros.

### Cycles
A detail of this feature important to handle is the potential for cycles in type-checking and resolution. It's likely that seemingly simple compositions of macros end up cyclical. To prevent this, attached macros inhabiting the `attribute` role must specify the attributes they can attach. Attached peer macros prohibit arbitrary names at the global scope[^2] to prevent cycles during type resolution. For the same reason, attached `attribute` macros should likely prohibit arbitrary attributes on a declaration. 
Even so, cycles may be possible, for example, when type-checking a macro's arguments:

```swift
struct S {
  @A(S().bar())
  func foo() {}
}
```

To expand `@A` you need to type-check `S().bar()`. This requests a name lookup that needs to also expand `@A` since it could introduce a peer macro attribute.

### Can arbitrary attributes be added?
The likely answer here is no. Different attributes are read at different times and this will impose restrictions on which attributes can be supported out of the box and which will require additional work. We will likely follow precedent set by proposals such as [File-level defaults (SE-0478)](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0478-default-isolation-typealias.md#detailed-design), which proposed an allowed-list of attributes that can be used with `default` and a process/criteria for adding more.


## Source compatibility

## ABI compatibility

## Implications on adoption

## Future directions

- **Applicability to non-declaration `WithAttributesSyntax` nodes:** Extend `@attached(attribute)` beyond declarations to other attributable syntax nodes such as function parameters (`FunctionParameterSyntax`), closure signatures (`ClosureSignatureSyntax`), and attributed types (`AttributedTypeSyntax`). This could be done either by removing the `DeclSyntaxProtocol` constraint from the `declaration` parameter, or by adding an overload to `AttributeMacro` (similar to `BodyMacro`'s `ClosureExprSyntax` overload).

## Alternatives considered
Attributes are restricted along two dimensions in this proposal: which attributes can be attached (a subset of all attributes in the language) and which attributes a specific attached macro may add, which must be specified in its declaration. Either of these could be relaxed:
- **Support attaching arbitrary attributes:** We could not restrict which attributes can be attached. This is rejected because there are a lot of attributes (>100) both experimental and non-experimental. Allowing all at once would open up a large surface area of possible bugs that might make this feature feel very broken. Opting them in over time as needed seems a better choice.
- **Not require declaring which attributes are added:** We could add a maximally capable attached macro that adds allowed attributes without having to declare them upfront. Since a macro is only declared once, and adding arbitrary attributes I speculate is uncommon, the one-time cost of statically declaring what a macro might add seems the better trade-off. Perhaps more important, if an attached macro emitted another attached macro (like a `peer` or `member`) on the same declaration, name lookup has to know whether the attached macro might transitively introduce members.

## Acknowledgments


[^1]: That implementation depends on the experimental feature [custom availability domains](https://forums.swift.org/t/pitch-extensible-availability-checking/79308).

[^2]: [Update Restrictions on Arbitrary Names at Global Scope in SE-0389 and SE-0397](https://forums.swift.org/t/update-restrictions-on-arbitrary-names-at-global-scope-in-se-0389-and-se-0397/66289)
