# Issue Capturing

* Proposal: [ST-NNNN](NNNN-issue-capturing.md)
* Authors: [Rachel Brindle](https://github.com/younata)
* Review Manager: [Stuart Montgomery](https://github.com/stmontgomery)
* Status: **Awaiting Review**
* Bug: [swiftlang/swift-testing#155](https://github.com/swiftlang/swift-testing/issues/155)
* Implementation:
  [swiftlang/swift-testing#1939](https://github.com/swiftlang/swift-testing/pull/1939)
* Review: ([pitch](https://forums.swift.org/t/pitch-add-issue-capturing-test-utility-specific-module-to-swift-testing/90397))

## Introduction

Infrastructure written for tests also needs to be tested. A function that
records its own `Issue`s or makes use of the `#expect` or `#require` (the
Expectation DSL) should be tested to ensure that the expected issues are
correctly recorded. Additionally, it would be very useful to provide access to
the Expectation DSL for test utilities to make use of.

This proposal adds new APIs for capturing and inspecting recorded issues instead
of sending them to the rest of the testing library. These will make it much
easier for test utility authors to verify that their test utilities work, as
well as enable new ways to use the `#expect` and `#require` macros.

## Motivation

test authors can currently make use of the
[`withKnownIssue`](https://swiftpackageindex.com/swiftlang/swift-testing/main/documentation/testing/known-issues)
family of functions in order to verify that an issue was reported.
Unfortunately, the semantics of `withKnownIssue` are that any issue recorded
inside of `withKnownIssue` is something that needs to to be fixed. That is,
`withKnownIssue` is meant for tests that are not working correctly which the
test author has deprioritized fixing. There is no API for indicating that the
issues recorded inside are expected issues as part of the test or tool working
correctly.

For example, in [Nimble's](https://github.com/quick/Nimble) integration with
Swift Testing, the
[tests for the integration](https://github.com/Quick/Nimble/blob/main/Tests/NimbleTests/SwiftTestingSupportTest.swift)
utilize `withKnownIssue` in a semantically-incorrect way to validate that a
failing Nimble expectation is correctly reported to Swift Testing's issue
reporting system. In practice, this results in extraneous and unnecessary
console output and UI when Nimble's
`SwiftTestingSupportSuite.reportsAssertionFailuresToSwiftTesting` test runs,
which can be confusing to someone who doesn't already expect this.

Ideally, the maintainers of Nimble and other testing utilities who would wish to
write tests against their testing utilities would have an API that doesn't imply
that their correctly-behaving tool doesn't have an issue with it.

Furthermore, adding the ability to record reported issues and act on them opens
up an additional avenue for making use of the Testing DSL. For example, the
[Polling Confirmations](https://github.com/younata/swift-evolution/blob/younata/testing-polling-expectations/proposals/testing/NNNN-polling-confirmations.md)
pitch makes use of recording issues in order to indicate whether a polling
attempt has succeeded or failed.

## Proposed solution

This proposal introduces a new API to observe and capture issues before they are
reported to the rest of the testing library: `captureIssues(_:)`. Additionally,
this proposal introduces a new instance method on Issue which re-emits any
captured issues: `Issue.record()`.

## Detailed design

### New functions for capturing issues

We will introduce 2 functions for capturing issues:

```swift
/// Invoke a function, capture and return any issues recorded during its
/// execution. Issues captured will not be sent to the rest of the testing
/// library.
///
/// - Parameters:
///   - body: The function to invoke.
/// - Returns: The list of issues captured during execution of `body`.
///
/// Library authors use this function to capture and analyze any issues for
/// later analysis. This is particularly useful for verifying that test helpers
/// correctly record issues.
/// Test authors should consider using
/// <doc:known-issues>, which guarantees that known issues are still recorded in
/// the Testing library.
public func captureIssues(
  _ body: () throws -> Void
) -> [Issue]

/// Invoke a function, capture and return any issues recorded during its
/// execution. Issues captured will not be sent to the rest of the testing
/// library.
///
/// - Parameters:
///   - body: The function to invoke.
/// - Returns: The list of issues captured during execution of `body`.
///
/// Library authors use this function to capture and analyze any issues for
/// later analysis. This is particularly useful for verifying that test helpers
/// correctly record issues.
/// Test authors should consider using
/// <doc:known-issues>, which guarantees that known issues are still recorded in
/// the Testing library.
public nonisolated(nonsending) func captureIssues(
  _ body: nonisolated(nonsending) () async throws -> Void
) async -> [Issue]
```

`captureIssues` records all issues which pass through it, at the point in the
call stack where `captureIssues` is added. Additionally, `captureIssues` does
not pass issues along to the rest of the testing library.

### Public API for re-emitting recording issues

We will introduce a new instance method on `Issue` specifically for re-emitting
captured issues:

```swift
extension Issue {
  /// Record this issue to the testing Library.
  ///
  /// - Returns: The issue that was recorded (`self` or a modified copy of it.)
  @discardableResult
  public func record() -> Self
}
```

## Source compatibility

This is an additive change to the public API and should not affect source
compatibility of existing test code.

## Integration with supporting tools

This proposal will not have any effect on existing tools which make use of the 
ABI of the Testing Library.

## Future directions

### General modification and analysis of Issues before they are recorded

In addition to capturing and observing issues, we could also allow for more
general modification and analysis of issues prior to recording. This would allow
test utility authors to, for example, add, remove, or modify comments to all
issues recorded before they are sent to the rest of the testing library. There
are several ways we could handle this. This is excluded from this proposal in
the interest of avoiding scope creep and keeping the public API small.

### Local Traits

A potential other way to implement this behavior is to extend the trait system
to allow for temporary, or local, traits. Then, we could use a mechanism like
Issue Handling Traits to record and modify issues as they're recorded.

While local traits are a worthwhile area to investigate in the future, they were
considered to be beyond the scope of this proposal. The existing trait system
was not designed to work on units smaller than a `Test.Case`, and changing that
would invalidate several assumptions made about traits in the testing library.

In the future, Issue Capturing & Issue Observation could be implemented using
local traits. For the time being, they aren't. Even with a local trait system
in place, there is value in separate `captureIssues` APIs to wrap the Traits
which ultimately implement these, by returning the captured issues.

### Event Capturing

Issues are only one part of the Event subsystem of the Testing Library. In
addition to capturing Issues specifically, we could also add APIs to capture
Events generically. This is not included here because the Event type is not
currently a stable API. Additionally, capturing other events would be a large
expansion of scope, but even with that, capturing issues is useful enough that
it should have a dedicated API for specifically gathering issues.

### Improving comparability of `Issue` and `Issue.Kind`

It would be very useful to allow direct comparison of a recorded issue to an
expected issue, to allow for tests along the lines of:

```swift
#expect(captureIssues { ... } == [ /* an array of issues */ ])
```

There are several problems preventing this kind of expectation. For one, there
is no public `Issue.init`. For another, `Issue.Kind` has several cases with
associated existential `Error` values. Lastly, the `Expectation` type has not
been solidified yet, which would be necessary to ensure that an issue has been
recorded.

A future proposal would work to address these concerns to make it easier to
directly compare Issues.

### Functions using the expectation DSL

With the ability to capture and examine reported issues comes the ability to
improve how common assertions are written. For example, when validating if at
least one element in a sequence matches a value, it's common to write:

```swift
#expect(mySequence.contains { $0 == expectedValue })
```

or, if you only want to check parts of a value, test authors might write:

```swift
#expect(mySequence.contains { value in
  value.property1 == expectedProperty1 && value.property2 == expectedProperty2
})
```

These are fine, but hard to debug when something doesn't match. Additionally,
the more boolean logic used, the harder it is to determine which part of the
boolean logic failed.

A future proposal would specify something like `Sequence.expectContains` method,
which would use the expectation DSL itself to determine whether a sequence
contains a value:

```swift
mySequence.expectContains { value in
  #expect(value == expectedValue)
}

mySequence.expectContains { value in
  #expect(value.property1 == expectedProperty1)
  #expect(value.property2 == expectedProperty2)
}
```

This would significantly improve the readability and reliability of tests. These
will allow the test to have much finer data about what the test author expects,
and thus will allow the Testing Library to present much finer data when the
expectation fails, allowing the test author to more quickly determine why the
test failed.

These are not included here because while they definitely build upon this
proposal, they are much more separate from this proposal and should be
considered on their own merits.

## Alternatives considered

### Creating a separate module for testing utilities

One of the primary concerns with `captureIssues` is preventing abuse. This API
can be used to easily hide valid `Issue`s and allow for an otherwise failing test
to be reported as passing.

One of the proposed approaches for mitigating this is to create a separate
module within the Testing library to contain these kinds of
test-utility-author-only APIs. The thought was to make it at least a little more
obvious that you're doing something weird by requiring a little extra ceremony
in order to access the API.

Ultimately, we decided against this. For one, the extra ceremony won't really do
much to prevent abuse. For another, other APIs in the Testing Library already
enable test authors to allow for the silent capturing of issues and allow
failing tests to be reported as passing. Ultimately, we decided that because
`captureIssues` is not annotated as `@discardableResult`, it should be fairly
easy to detect abuse.

### Use a custom availability domain to gate access to `captureIssues`.

Another idea we discussed for preventing abuse is to create a custom
availability domain for `captureIssues`. This was not chosen because it would
do more harm than good: all APIs using `captureIssues` would be required to be
tagged with that custom availability domain, all to prevent potential abuse
which we had already sufficiently handled through other means.

### Include API for automatically re-emiting captured issues

An earlier revision of this proposal specified an `observeIssues` API which
automatically re-emited captured issues. Some members of the testing workgroup
had concerns that this observation API would not be used enough to justify the
ongoing maintenance burden of that API. Those concerns, combined with the fact
that `observeIssues` can be implemented by client authors by combining the
`captureIssues` API with the `Issue.record()` instance method, are why
`observeIssues` was removed from consideration.

```swift
func observeIssues(_ body: () throws -> Void) -> [Issue] {
  captureIssues(body).map { $0.record() }
}
```

There are instances for this `observeIssues` API, such as test helpers which
records additional issues providing context around why a series of issues were
recorded. As such, `observeIssues` may be considered in a future, separate
proposal.

## Acknowledgments

This proposal came out of a suggestion that
[Brandon Williams](https://github.com/mbrandonw) had for the
[polling confirmations](https://github.com/younata/swift-evolution/blob/younata/testing-polling-expectations/proposals/testing/NNNN-polling-confirmations.md)
feature to make use of the issue reporting DSL to determine whether or not a
polling attempt had failed. Thanks to him for that suggestion which led to my
second proposal for Swift Testing.

This API is inspired by Nimble's
[`gatherExpectations`](https://github.com/Quick/Nimble/blob/main/Sources/Nimble/Adapters/AssertionRecorder.swift#L96-L125)
API. Thanks to [Jeff Hui](https://github.com/jeffh) for writing the original
implementation of Nimble's `gatherExpectations` API.
