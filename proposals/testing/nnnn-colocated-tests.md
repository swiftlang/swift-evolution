# Colocated Tests

- Proposal: [ST-NNNN](NNNN-colocated-tests.md)
- Authors: [Jerry Chen](https://github.com/jerryjrchen)
- Review Manager: TBD
- Status: **Awaiting implementation**
- Implementation:
  [swiftlang/swift-testing#NNNNN](https://github.com/swiftlang/swift-testing/pull/NNNNN)
- Review: ([pitch](https://forums.swift.org/...))

## Introduction

Since time immemorial, Swift projects have required tests for a library to be
written in a separate test target. This adds an extra step whenever you want to
add new tests or find relevant tests. A separate target also can't access
private interfaces for testing purposes.

To address these limitations, we propose allowing library targets to include
tests alongside implementation code.

## Motivation

Effective unit tests often focus on evaluating a single struct, class, or
function. Test targets require tests to be in a separate file and target from
the code under test. This arrangement adds friction to writing and locating
tests, and current workarounds don't fully resolve it.

- **Binding implementation and tests together**: for projects with many source
  files, a separate test file adds friction when searching for relevant tests
  for some part of the implementation. The same friction applies when deciding
  where to put new tests. You or a tool (coding agent, IDE, etc.) must figure
  out where to locate that test file.

  You can work around this by "linking" tests with their implementation based on
  file names: e.g. `MyStruct.swift` and `MyStructTests.swift`. However, you have
  to remember to keep the file names in sync. You also still need to jump
  between two files to see the implementation and add relevant tests.

- **Test private interfaces**: test targets are limited to testing the public,
  package, and internal (with `@testable import`) interfaces of your module.
  Swift's access control prevents code outside a module, including your own test
  target, from accessing `private` and `fileprivate` interfaces.

  Testing against private interfaces isn't always the right choice for unit
  tests, since that dependency can lead to brittle or overly verbose tests. But,
  if you decide to do so, you would have to relax `private`/`fileprivate` to
  `internal`.

  As a consequence, you have to pick between testability and hiding
  implementation details. Ideally, you'd like to have both: keep an interface
  private to the rest of your implementation and open it up only for tests.

### Terminology

- **[Library target][swiftpm-target]**: a target defined with `.target` in the
  package manifest that builds into a module.

- **[Test target][swiftpm-test-target]**: a target defined with `.testTarget` in
  the package manifest. This only contains test source code.

- **[Test helper library][swiftpm-test-library-target]**: a target defined with
  `.target` that contains code intended to only be called from test code. For
  example, a test helper library could wrap calls to the `Issue.record` API from
  Swift Testing.

New in this proposal:

- **Colocated test target**: a target defined with `.target` and, newly added by
  this proposal, opted in to colocated tests in the package manifest. This
  contains **both** library and test source code.

- **Colocated test**: a Swift Testing test belonging to a colocated test target.

[swiftpm-target]: https://docs.swift.org/main/documentation/packagedescription/target#Creating-a-Regular-Target
[swiftpm-test-target]: https://docs.swift.org/main/documentation/packagedescription/target#Creating-a-Test-Target
[swiftpm-test-library-target]: https://docs.swift.org/main/documentation/packagedescription/target#Test-Libraries-Targets

## Proposed solution

Colocated tests let you write unit tests in the same target and file as the
implementation you want to test. Not only will it be easier to place and
discover relevant tests, Swift's access control will also let you test private
interfaces.

To deliver colocated tests for library targets, we will meet these requirements:

- SwiftPM has to find and run colocated tests.

- When distributing a colocated test target, don't include test content or
  assets intended only for development use. From an implementation perspective,
  this is a big benefit of having a separate test target which the build system
  can exclude wholesale when building for distribution. We seek to provide the
  same functionality with colocated tests.

  Distribution includes the `swift build --configuration release` [build
  configuration][] and usage of the package as a dependency, even when the
  dependency is built for debug (not release).

- As an exception to the requirements above, test helper libraries can
  distribute test symbols.

We propose a new setting for library targets in the package manifest used to opt
in to colocated tests or test helper library functionality.

To address test content in distribution, we propose a [custom availability
domain][availability domain] for test content. All test symbols will be
annotated with this domain using `@available(Testing)`.

When SwiftPM builds a colocated test target for distribution, it disables the
testing domain which removes the test content. Otherwise, the target builds with
test content included. SwiftPM doesn't disable the testing domain for test
helper libraries, so they can distribute test symbols.

### Example Package

This package demonstrates a library with colocated tests (`ColocatedTestTarget`)
and a test helper library (`TestHelperLibrary`). The helper library provides a
function that's used only by tests within `ColocatedTestTarget`.

```
// Layout
.
├── Package.swift
└── Sources
    ├── ColocatedTestTarget
    │   └── ColocatedTestTarget.swift
    └── TestHelperLibrary
        └── TestHelperLibrary.swift
```

```swift
// Package.swift

let package = Package(
    name: "ColocatedTestExample",
    targets: [
      // New in this proposal: colocated test target and test helper library
      .target(name: "ColocatedTestTarget", testOptions: .includesTests),
      .target(name: "TestHelperLibrary", testOptions: .testHelper)
    ]
)
```

```swift
// TestHelperLibrary.swift

import Testing

// Testing availability domain restricts test helper use to test code.
@available(Testing)
public func validate(address: String) {
  if !address.starts(with: /[0-9]+/) {
    Issue.record("Missing house number: \(address)")
  }
}
```

```swift
// ColocatedTestTarget.swift

import TestHelperLibrary
import Testing

struct Duplex {
  fileprivate var address: String
  private var residents: Int

  init(address: String = "123 Any Street", residents: Int = 4) {
    self.address = address
    self.residents = residents
  }
}

// MARK: Colocated Tests
// Everything below here is not included when building the library for
// distribution.

@available(Testing)
let duplex = Duplex()

extension Duplex {
  @Test func `Check private field resident count in an extension`() {
    #expect(duplex.residents == 4)
  }
}

struct DuplexTests {
  @Test func `Check fileprivate field address using a test helper library`() {
    TestHelperLibrary.validate(address: duplex.address)
  }
}
```

#### Maintaining separate test files

This proposal also supports tests written in a separate file, but placed in the
same target as implementation code. You could use this arrangement to aid in
your migration to colocated tests; move test files from your test target into
the colocated test target, and you can keep running them without any tweaks. You
may also prefer separate files for tests as a matter of personal preference,
especially if the volume of your tests significantly outweighs your
implementation code.

Although you'll benefit from simplifying your project structure into fewer
targets, remember that Swift prevents tests from accessing private interfaces
written in a separate file.

This package demonstrates a colocated test in the same target but a separate
file. No changes are needed to `Package.swift` to enable this.

```
// Layout
.
├── Package.swift
└── Sources
    └── ColocatedTestTarget
        ├── Duplex.swift
        └── DuplexTests.swift
```

```swift
// Duplex.swift

struct Duplex {
  fileprivate var address: String
  private var residents: Int

  init(address: String = "123 Any Street", residents: Int = 4) {
    self.address = address
    self.residents = residents
  }

  internal var isOccupied: Bool {
    residents > 0
  }
}
```

```swift
// DuplexTests.swift

import Testing

extension Duplex {
  @Test func `Can't test private interfaces`() {
    let duplex = Duplex()
    // Ok
    #expect(duplex.isOccupied)

    // ❌ private/fileprivate remain inaccessible
    // #expect(duplex.address == "123 Any Street")
    // #expect(duplex.residents == 4)
  }
}
```

## Detailed design

### Availability Domain

We propose defining a Testing [availability domain][] to group together test
cases, helpers, and other test content. When the domain is enabled or disabled,
the compiler validates that the domain has been applied consistently:

```swift
// In the Testing library
@available(Testing) struct Issue {}

// In your library
func myHelperMissingAvailability() {
  Issue.record() // ❌ Issue is only available in Testing
}

@available(Testing)
func myHelperCorrected() {
  Issue.record()
}
```

The domain has three states:

- **✅ Enabled**: testing symbols are compiled, and the compiler checks for
  compliance to the domain rules.
- **❌ Disabled**: testing symbols are not compiled, but the compiler will still
  check for compliance.
- **☑️ Always enabled**: testing symbols are compiled and the compiler does not
  check the domain rules. The domain in essence has no effect on what gets
  compiled and what gets checked.

[availability domain]: https://forums.swift.org/t/pitch-extensible-availability-checking/79308#p-363874-what-is-an-availability-domain-2

### Swift Testing

All Swift Testing symbols will be annotated with this domain, so any code that
interacts with those symbols must be annotated with the domain as well. Test
functions declared with `@Test` and suites declared explicitly with `@Suite`
will get this automatically, but user-defined test helper functions need to be
manually annotated.

```swift
// Test Content record
@available(Testing)
@section("__DATA_CONST,__swift5_tests")
@used
private nonisolated static let $s10...: Testing.__TestContentRecord = (...)

// User-defined helper: add domain manually
@available(Testing) func myCustomTestHelper() {
  Issue.record("My message")
}

// Don't need to write `@available` since the test macro will add it for you
@Test func `My test function`() {
  myCustomTestHelper()
}
```

As a convenience, you can apply the testing availability domain to all test
helpers grouped in the same file with a [file-level
default][file-level-defaults] `default @available(Testing)`.

```swift
// MyTestHelpers.swift
// ColocatedTestTarget

import Testing

default @available(Testing)

func validate(address: String) {
  if !address.starts(with: /[0-9]+/) {
    Issue.record("Missing house number: \(address)")
  }
}

func makeDuplexes(count: Int) -> [Duplex] {
  (1...count).map { Duplex(address: "\($0) Any Street") }
}
```

[file-level-defaults]: https://github.com/swiftlang/swift-evolution/blob/main/proposals/0478-default-isolation-typealias.md

### SwiftPM and Swift Build

You can opt in your library targets in `Package.swift` to the following:

- **Colocated test target**: contains **both** library and test source code. It
  intends to only distribute the library code. Most libraries fall into this
  category.

- **Test helper library**: contains code intended only for use from test code.
  For example, a test helper library could wrap calls to the `Issue.record` API
  from Swift Testing.

The test options are specified by the following option set when defining a
target in the package manifest.

```swift
/// Options describing the test content within a library target.
public struct TestOption: OptionSet, RawRepresentable {
  public var rawValue: UInt
  public init(rawValue: UInt) {
    self.rawValue = rawValue
  }

  /// This target contains runnable tests.
  public static var includesTests: Self { .init(rawValue: 1 << 0) }

  /// This target exports content only usable by tests.
  public static var testHelper: Self { .init(rawValue: 1 << 1) }
}
```

```swift
// Default: no colocated tests and cannot use Testing symbols
.target(name: "MyLibrary", testOptions: [])

// Can use Testing symbols when testing. Test code isn't distributed.
.target(name: "MyLibrary", testOptions: .includesTests)

// Used by other test targets, either colocated or not. Testing domain is always
// enabled so that test code can be distributed.
.target(name: "MyLibrary", testOptions: .testHelper)
```

[build configuration]: https://docs.swift.org/latest/documentation/packagemanagerdocs/usingbuildconfigurations/

`swift build` includes these relevant build settings:

- `--configuration [debug|release]` controls the [build configuration][]. It
  defaults to debug if unspecified. Release will be treated as a "distribution"
  mode where test content is _typically_ not included.

- `--build-tests`, if present, causes SwiftPM to build test content. It's
  automatically set for `swift test`. It will always build tests in colocated
  test targets, even for the release configuration.

These build settings control the state of the Testing domain when building all
targets. This, in turn, controls whether test content is present in the built
product.

Here's the full matrix of how build settings set the availability. The sections
below explain each category in depth.

| Target Type / Build Configuration                  | Debug       | Release     | Debug + Tests     | Release + Tests   |
| -------------------------------------------------- | ----------- | ----------- | ----------------- | ----------------- |
| `.testTarget()`                                    | not built   | not built   | ☑️ always enabled | ☑️ always enabled |
| `.target(/* testOptions: [] */)`                   | ❌ disabled | ❌ disabled | ❌ disabled       | ❌ disabled       |
| `.target(testOptions: .includesTests)`             | ✅ enabled  | ❌ disabled | ✅ enabled        | ✅ enabled        |
| Dependency: `.target(testOptions: .includesTests)` | ❌ disabled | ❌ disabled | ❌ disabled       | ❌ disabled       |
| `.target(testOptions: .testHelper)`                | ✅ enabled  | ✅ enabled  | ✅ enabled        | ✅ enabled        |
| Dependency: `.target(testOptions: .testHelper)`    | ✅ enabled  | ✅ enabled  | ✅ enabled        | ✅ enabled        |

#### Library and test targets

| Target Type / Build Configuration | Debug       | Release     | Debug + Tests     | Release + Tests   |
| --------------------------------- | ----------- | ----------- | ----------------- | ----------------- |
| `.testTarget()`                   | not built   | not built   | ☑️ always enabled | ☑️ always enabled |
| `.target(/* testOptions: [] */)`  | ❌ disabled | ❌ disabled | ❌ disabled       | ❌ disabled       |

Test targets remain unchanged, and will only be built if `--build-tests` is set.
As a reminder the "always enabled" mode for the Testing domain disables any
validation, so test targets are free to import and use any code they want.

Library targets will always build with the Testing domain disabled. You won't be
able to include any tests.

#### Colocated Test Target

| Target Type / Build Configuration                  | Debug       | Release     | Debug + Tests | Release + Tests |
| -------------------------------------------------- | ----------- | ----------- | ------------- | --------------- |
| `.target(testOptions: .includesTests)`             | ✅ enabled  | ❌ disabled | ✅ enabled    | ✅ enabled      |
| Dependency: `.target(testOptions: .includesTests)` | ❌ disabled | ❌ disabled | ❌ disabled   | ❌ disabled     |

A colocated test target is built with the domain enabled when `--build-tests` is
set. Crucially, the domain is also enabled for the debug configuration, which
prevents extra builds when switching between the two build styles, as you might
otherwise encounter if you frequently switch between `swift run` and
`swift test`.

As a **dependency**, a colocated test target behaves like a library target and
always disables the domain. This prevents `swift test` from unexpectedly running
tests that belong to a colocated test target dependency. You also can't use any
test helper code from this dependency.

#### Test Helper Libraries

| Target Type / Build Configuration               | Debug      | Release    | Debug + Tests | Release + Tests |
| ----------------------------------------------- | ---------- | ---------- | ------------- | --------------- |
| `.target(testOptions: .testHelper)`             | ✅ enabled | ✅ enabled | ✅ enabled    | ✅ enabled      |
| Dependency: `.target(testOptions: .testHelper)` | ✅ enabled | ✅ enabled | ✅ enabled    | ✅ enabled      |

Test helper libraries pose a unique challenge because they wrap testing symbols
that they want to export when used as a dependency. Therefore, these libraries
always build with the domain enabled.

<!-- TODO: not ideal, can we somehow let test helper libraries safely write
colocated tests? Note the option set allows for this support once we figure it
out-->

SwiftPM rejects `[.includesTests, .testHelper]` because the tests would be
exported, and your dependents would end up building and running them as well.
Put another way, your test helper library can `import Testing` but should avoid
usage of `@Test`. Write tests for your test helper library using a separate test
target instead. However, we want to leave open the possibility of supporting
this configuration in the future.

#### New Project Template

The new project template for `swift package init --type library` will enable
colocated tests for the default target. It'll also no longer include a separate
test target.

```swift
// Package.swift

import PackageDescription

let package = Package(
    name: "SampleLibrary",
    products: [
        .library(
            name: "SampleLibrary",
            targets: ["SampleLibrary"]
        ),
    ],
    targets: [
        .target(
            name: "SampleLibrary",
            testOptions: .includesTests
        ),
    ],
    swiftLanguageModes: [.v6]
)
```

The default library template will include an example of a colocated test
(`SampleLibrary.swift` below):

```swift
// The Swift Programming Language
// https://docs.swift.org/swift-book

import Testing

public func hello() {
    print("Hello, world!")
}

@Test func example() async throws {
    // Write your test here and use APIs like `#expect(...)` to check expected conditions.
    // Swift Testing Documentation
    // https://swiftpackageindex.com/swiftlang/swift-testing/documentation
}
```

### SourceKit-LSP: Test Discovery and Indexing

<!-- TODO, figure out SourceKit-LSP integration specifics -->

Requires tagging colocated test targets as test targets or updating
SourceKit-LSP to understand colocated test targets.

Tools such as the VSCode Swift plugin that depend on the LSP for locating tests
will be able to find colocated tests, potentially after some tweaks to
SourceKit-LSP itself.

### Swift Play

[Swift Play][swift-play-proposal] is a proposed capability for SwiftPM which
includes a macro to embed executable code snippets in a package:

```swift
#Playground("Fibonacci") {
  for n in 0..<10 {
    print("fibonacci(\(n)) = \(fibonacci(n))")
  }
}
```

The proposal relies on dead code stripping to remove `#Playground` wrapped code,
but we believe that it could use the Testing availability domain instead to
reliably exclude such code.

[swift-play-proposal]: https://github.com/swiftlang/swift-evolution/pull/3044

## Source compatibility

When colocated tests are available in toolchain version 6.X, existing projects
will be unaffected until they bump their tools version >= 6.X.

When using tools version < 6.X, all targets will be built with the Testing
domain as "always enabled", meaning the compiler won't validate the domain. For
library targets, `swift test` won't run any tests, and test content isn't
excluded from distribution builds, which matches the current behavior.

### swift-tools-version >= 6.X

Test targets are totally unaffected. You can continue to write whatever test
helper code you want, with or without `@available(Testing)` annotations, and the
result will be the same. The same applies to any test helper libraries you use
-- it doesn't matter if they have Testing domain annotations or not.

Library targets will be unaffected if they don't use any symbols from the
Testing library (i.e. not test helper libraries). Libraries that use these
symbols must opt in to the test helper library option and add
`@available(Testing)` annotations.

Conversely, if you write a colocated test and want to import a test helper
library, that library needs to have Testing domain annotations.

## Integration with supporting tools

Tools which invoke SwiftPM commands directly like `swift run` and `swift test`
can continue to do so to run targets with colocated tests.

For test indexing and discovery, tools which use SourceKit-LSP will be able to
discover colocated tests.

## Future directions

### Additional target types

A natural next candidate for colocated tests is for executable targets. The new
project template for an executable project would be quite small:

```swift
// Package.swift
let package = Package(
    name: "SamplePackage",
    targets: [
        .executableTarget(
            name: "SamplePackage",
            testOptions: .includesTests
        ),
    ],
)
```

### Test-only resources/Development assets

This proposal uses the Testing availability domain as a tool to exclude test
code in library targets; there is no such equivalent for test resources yet.
Therefore, test resources and their dependent tests must remain in test targets
for the time being.

Restricting certain assets from distribution would not only expand the reach of
colocated tests, it would also benefit use cases such as [preview assets][]
which run into the same challenge.

A sample solution might look something like this:

```swift
// Package.swift
let package = Package(
    name: "SamplePackage",
    targets: [
        .target(
            name: "SamplePackage",
            testOptions: .includesTests,
            excludeDevelopmentResources: ["SamplePacket.json", "TestImage.jpg"]
        ),
    ],
)
```

[preview assets]: https://forums.swift.org/t/preview-assets-in-swift-package/63716

### Prevent unexpected Testing library imports

In a future change, we could consider restricting search paths for library
targets which don't have any test content (colocated tests or test helper
library). This would prevent a library that doesn't need any test content from
accidentally introducing a dependency on the testing library.

<!-- TODO -->
<!-- - Hide certain imports when testing, maybe like -->
<!--   `@available(Testing) import SomeLibrary` to make things more explicit? -->

## Alternatives considered

### Compilation guards: `#if TESTING`

You could add tests surrounded with `#if DEBUG ... #endif` to ensure it doesn't
build outside of the debug configuration. We could propose a testing-specific
condition, like `#if TESTING` understood by the build system to refine this
further. This solution is simple, and compilation conditions are familiar to the
Swift community.

However, we believe this ends up clunkier in practice than the proposed
approach. For starters, your source files would unavoidably get cluttered with
more `#if` and `#endif` pairs. You'd also have to manually add the compilation
guard whenever you first introduce colocated tests to a file. If you
accidentally use a test symbol outside of a guard, the compiler isn't able to
guide you towards a fix. It's also easier to forget to wrap a test helper
function and accidentally include it in a release build.

### Enable colocated tests by default, rather than opt-in

After updating the tools version in the manifest, all library targets could be
considered as potential colocated test targets. This lowers the friction of
adopting colocated tests even further.

This default necessitates extra checks in the build system to avoid building
unnecessary test runners for library targets without any colocated tests. For
example, the build system could check the built target for Swift Testing test
records using `llvm-objdump` to decide if a test runner is necessary.

On balance, the costs seem to outweigh the potential benefits; we can get most
of the upside of default enablement with updated project templates.

<!-- **Import controls for test helper libraries:** the package that imports a -->
<!-- library gets to make a decision on how the targets within are built. Could -->
<!-- remove the requirement to have a specific testing helper library target type, -->
<!-- since you can just put the responsibility on your dependents to import you -->
<!-- "correctly". -->

### Rely on dead code stripping to remove test symbols

If test symbols aren't used in the built product, we can rely on dead code
stripping in the compiler to automatically remove them. This takes advantage of
an existing compiler feature to remove test symbols.

In truth, we will still rely upon this to some degree. For example, if you have
a test helper function with no testing symbols, the compiler can't guide you to
add availability there. However, it should get dead code stripped when building
for release if your non-test implementation never calls it.

We cannot rely solely on dead code stripping to achieve our project goals.
Consider if you use a library with a colocated test target as a dependency. If
you rely just on dead code stripping and build your own colocated test target,
you would end up running your dependency's tests! In contrast, the
availability-based approach gives us the ability to exclude tests from dependent
packages.

### Maintain a separate test target in the new project template

Some libraries may prefer to have a separate test target, e.g. for integration
tests.

We think that the majority of library targets will be able to meet their testing
needs via colocated tests. Continuing to provide a `.testTarget` in the template
would lead to some bloat.

## Acknowledgments

Thanks to Stuart Montgomery for feedback on the proposal.
