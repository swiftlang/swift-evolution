# Colocated Tests

- Proposal: [ST-NNNN](NNNN-colocted-tests.md)
- Authors: [Jerry Chen](https://github.com/jerryjrchen)
- Review Manager: TBD
- Status: **Awaiting implementation**
- Implementation: [swiftlang/swift-testing#NNNNN](https://github.com/swiftlang/swift-testing/pull/NNNNN)
- Review: ([pitch](https://forums.swift.org/...))

## Introduction

<!-- TODO don't plagiarise the nation's founding document -->

When in the course of human events it becomes necessary to put tests in the same
file as implementation, hence, colocated tests. You want to write tests, but you
don't like having so many files and targets? Wham bam colocated tests. I'll
write a real introduction once this is further along

## Motivation

Effective unit tests often focus on evaluating a single struct, class, or
function. Colocated tests allows you to put these unit tests in a convenient and
easily discoverable place, right alongside the implementation under test.

Test targets are also limited to testing the public and internal (with
`@testable import`) interface of your module. Swift's access control prevents
code outside a module, including your own tests, from accessing `private` and
`fileprivate`.

If you want to test private interfaces, colocated tests will let you do so.

```swift
// MyColocatedTestLibrary.swift

struct Duplex {
  fileprivate var address: String
  private var residents: Int
}

let duplex = Duplex(...)

// MARK: Colocated Tests
import Testing

extension Duplex {
  @Test func `Check private resident count`() {
    #expect(duplex.residents == 5)
  }
}

struct DuplexTests {
  @Test func `Check fileprivate address`() {
    #expect(duplex.address == "123 Main Street")
  }
}
```

### Terminology

```swift
let package = Package(
    name: "swift-sandbox",
    targets: [
      // Status quo: library target and test target
      .target(name: "MyLibrary"),
      .testTarget(name: "MyLibraryTests", dependencies: ["MyLibrary"]),

      // New in this proposal: colocated test target and test helper library
      .target(name: "MyColocatedTestLibrary", colocatedTests: .colocatedTestTarget),
      .target(name: "MyTestHelperLibrary", colocatedTests: .helperLibrary)
    ]
```

- **Test target**: a target defined with `.testTarget` in the package manifest.
  This only contains test source code.

- **Test helper library**: a target defined with `.target` that contains code
  intended to only be called from test code. For example, a test helper library
  could wrap calls to the `Issue.record` API from Swift Testing.

New in this proposal:

- **Colocated test target**: a target defined with `.target` and, newly added by
  this proposal, opted-in to colocated tests in the package manifest. This
  contains **both** library and test source code.

- **Colocated test**: a Swift Testing test belonging to a colocated test target.

## Proposed solution

To deliver colocated tests for library targets, we will meet these requirements:

- SwiftPM has to find and run colocated tests.

- When distributing a colocated test target, don't include colocated tests, test
  symbols, test helper functions, or any other assets intended only for
  development use.

  Distribution includes `swift build --release` and usage of the package as a
  dependency.

- As an exception to the requirements above, test helper libraries can
  distribute test symbols.

Test symbols are annotated with the testing custom availability domain which
controls what content is built.

Test targets are unaffected, and will be able to freely import. Library targets
which do not opt-in to colocated tests are unaffected as well.

## Detailed design

### Availability Domain

[availability domain]: https://forums.swift.org/t/pitch-extensible-availability-checking/79308#p-363874-what-is-an-availability-domain-2

We propose defining a Testing availability domain to group together test cases,
helpers, and other test content. When the domain is enabled or disabled, the
compiler validates that the domain has been applied consistently:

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

- **✅ Enabled**: testing symbols are compiled, and the compiler checks for compliance
  to the domain rules.
- **❌ Disabled**: testing symbols are not compiled, but the compiler will still check
  for compliance.
- **☑️ Always enabled**: testing symbols code is compiled and compiler does not
  check the domain rules. The domain in essence has no effect on what gets
  compiled and what gets checked.

Swift Testing symbols will be annotated with this domain, so any code
that interacts with those symbols must be annotated with the domain as well.
Test functions get this automatically, but user-defined test helper functions
need to be manually annotated.

```swift
@available(Testing) <test content record>

@available(Testing) func myCustomTestHelper() {
  Issue.record("My message")
}

// Don't need to write `@available` since the test macro will add it for you
@Test func `My test function`() {
  myCustomTestHelper()
}
```

### SwiftPM and Swift Build

You can opt-in your library targets in `Package.swift` to one of the following:

- **Colocated test target**: contains **both** library and test source code. It
  intends to only distribute the library code. Most libraries fall into this
  category.

- **Test helper library**: contains code intended only for use from test code.
  For example, a test helper library could wrap calls to the `Issue.record` API
  from Swift Testing.

```swift
// Default: no colocated tests and cannot use Testing symbols
.target("MyLibrary", colocatedTests: .none)

// Can use Testing symbols when testing. Test code isn't distributed.
.target("MyLibrary", colocatedTests: .colocatedTestTarget)

// Used by other test targets, either colocated or not. Testing domain is always enabled so that test code can be distributed.
.target("MyLibrary", colocatedTests: .helperLibrary)
```

`swift build` includes these relevant build settings:

- `--configuration [debug|release]` controls the build configuration. It
  defaults to debug if unspecified. Release will be treated as a "distribution"
  mode where test content is _typically_ not included.

- `--build-tests`, if present, causes SwiftPM to build test content. It's
  automatically set for `swift test`. It will always build tests in colocated
  test targets, even for the release configuration.

These build settings control the state of the Testing domain when building all
targets. This, in turn, controls whether test content is present in the built
product.

Here's the full matrix of how build settings set the availability. The
sections below explain each category in depth.

| Target Type / Build Configuration                           | Debug       | Release     | Debug + Tests     | Release + Tests   |
| ----------------------------------------------------------- | ----------- | ----------- | ----------------- | ----------------- |
| `.testTarget()`                                             | not built   | not built   | ☑️ always enabled | ☑️ always enabled |
| `.target(/* colocatedTests: .none */)`                      | ❌ disabled | ❌ disabled | ❌ disabled       | ❌ disabled       |
| `.target(colocatedTests: .colocatedTestTarget)`             | ✅ enabled  | ❌ disabled | ✅ enabled        | ✅ enabled        |
| Dependency: `.target(colocatedTests: .colocatedTestTarget)` | ❌ disabled | ❌ disabled | ❌ disabled       | ❌ disabled       |
| `.target(colocatedTests: .helperLibrary)`                   | ✅ enabled  | ✅ enabled  | ✅ enabled        | ✅ enabled        |
| Dependency: `.target(colocatedTests: .helperLibrary)`       | ✅ enabled  | ✅ enabled  | ✅ enabled        | ✅ enabled        |

#### Standard library and test targets

| Target Type / Build Configuration      | Debug       | Release     | Debug + Tests     | Release + Tests   |
| -------------------------------------- | ----------- | ----------- | ----------------- | ----------------- |
| `.testTarget()`                        | not built   | not built   | ☑️ always enabled | ☑️ always enabled |
| `.target(/* colocatedTests: .none */)` | ❌ disabled | ❌ disabled | ❌ disabled       | ❌ disabled       |

Test targets remain unchanged, and will only be built if `--build-tests` is set.
As a reminder the "always enabled" mode for the Testing domain disables any
validation, so test targets are free to import and use any code they want.

Library targets will always build with the Testing domain disabled. You won't be
able to include any tests.

#### Colocated Test Target

| Target Type / Build Configuration                           | Debug       | Release     | Debug + Tests | Release + Tests |
| ----------------------------------------------------------- | ----------- | ----------- | ------------- | --------------- |
| `.target(colocatedTests: .colocatedTestTarget)`             | ✅ enabled  | ❌ disabled | ✅ enabled    | ✅ enabled      |
| Dependency: `.target(colocatedTests: .colocatedTestTarget)` | ❌ disabled | ❌ disabled | ❌ disabled   | ❌ disabled     |

A colocated test target is built with the domain enabled when `--build-tests` is
set. Crucially, the domain is also enabled for the debug configuration, which
prevents extra builds when switching between the two build styles. You might
encounter, for example, if you frequently switch between `swift run` and `swift
test` at desk.

As a **dependency**, a colocated test target behaves like a library target and
always disables the domain. This prevents `swift test` from unexpectedly running
tests that belong to a colocated test target dependency. You also can't use any
test helper code from this dependency.

#### Test Helper Libraries

| Target Type / Build Configuration                     | Debug      | Release    | Debug + Tests | Release + Tests |
| ----------------------------------------------------- | ---------- | ---------- | ------------- | --------------- |
| `.target(colocatedTests: .helperLibrary)`             | ✅ enabled | ✅ enabled | ✅ enabled    | ✅ enabled      |
| Dependency: `.target(colocatedTests: .helperLibrary)` | ✅ enabled | ✅ enabled | ✅ enabled    | ✅ enabled      |

Test helper libraries pose a unique challenge because they wrap testing symbols
that they want to export when used as a dependency. Therefore, these libraries
always build with the domain enabled.

This does mean that test helper libraries should avoid writing colocated tests,
as your dependents will end up building and running them as well. Put another
way, your test helper library can `import Testing` but should avoid usage of
`@Test`. Write tests for your test helper library using a separate test target
instead.
<!-- TODO: not ideal, can we somehow let test helper libraries safely write colocated tests? -->

#### New Project Template

The new project template for `swift package init --type library` will include
colocated tests as the default:

```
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
            colocatedTests: .colocatedTestTarget
        ),
    ],
    swiftLanguageModes: [.v6]
)

// Directory listing, no Tests/ folder.
.
├── Package.swift
└── Sources/
    └── SampleLibrary/
        └── SampleLibrary.swift

// SampleLibrary.swift

// The Swift Programming Language
// https://docs.swift.org/swift-book
public func hello() -> String {
    print("Hello, world!")
    return "Hello, world!"
}

import Testing

@Test func `Check expected greeting`() {
  #expect(hello() == "Hello, world!")
}
```

[build-configuration]: https://docs.swift.org/latest/documentation/packagemanagerdocs/usingbuildconfigurations/

### Sourcekit-LSP: Test Discovery and Indexing

It should work

[playgrounds-proposal]: TODO fill in link

### Playgrounds

Not the same as Testing, but similar goals of colocating code with
implementation. It currently relies on dead code stripping to remove
`#Playgrounds` wrapped code, but the custom availability domain Testing uses can
also be used by Playgrounds to reliably exclude playgrounds code from being
built for release.

## Source compatibility

When colocated tests are available in toolchain version 6.X, existing projects
will be unaffected until they bump their tools version >= 6.X. All targets will
be built with the Testing domain as "always enabled", meaning the compiler won't
validate the domain.

### swift-tools-version >= 6.X

Test targets are totally unaffected. You can continue to write whatever test
helper code you want, with or without `@available(Testing)` annotations, and the
result will be the same. The same applies to any test helper libraries you use
-- it doesn't matter if they have Testing domain annotations or not.

Library targets will be unaffected if they don't use any symbols from the
Testing library (i.e. not test helper libraries). Libraries that use these
symbols must opt-in to the test helper library option and add
`@available(Testing)` annotations.

Conversely, if you write a colocated test and want to import a test helper
library, that library needs to have Testing domain annotations.

## Integration with supporting tools

Tools which invoke SwiftPM commands directly like `swift run` and `swift test`
can continue to do so to run targets with colocated tests.

For test indexing and discovery, tools which use Sourcekit-LSP will be able to
discover colocated tests.

## Future directions

- Support additional target types

- Prevent import Testing library for "non-test-aligned" targets

- Hide certain imports when testing, maybe like `@available(Testing) import
SomeLibrary` to make things more explicit?

## Alternatives considered

**Compilation guards:** in your implementation, you could add tests surrounded
with `#if DEBUG ... #endif` to ensure it doesn't build when. We could propose a
testing-specific condition, like `#if TESTING` understood by the build system to
refine this further. This solution is simple, and compilation conditions are a
familiar concept to the Swift community.

However, we believe this is clunkier than the proposed approach. For starters,
your source files would unavoidably get cluttered with more `#if` and `#endif`
pairs, You'd also have to manually add the compilation guard whenever you first
introduce colocated tests to a file. If you accidentally use a test symbol
outside of a guard, the compiler isn't able to guide you towards a fix. It's
also easier to forget to wrap a test helper function and accidentally include it
in a release build.

**Enable colocated tests by default for all library targets:** after updating
tools version in the manifest, all library targets would be considered as
potential colocated test targets. This makes

This default necessitates extra checks in the build system to avoid building
unnecessary test runners for library targets without any colocated tests.
Ultimately, creating a new target is something you might not . We think we can
still get most of the potential benefits of default enablement by updated

**Import controls for test helper libraries:** the package that imports a
library gets to make a decision on how the targets within are built. Could
remove the requirement to have a specific testing helper library target type,
since you can just put the responsibility on your dependents to import you
"correctly".

**Dead code stripping:** if test symbols aren't used in the built product, we
can rely on dead code stripping in the compiler to automatically remove them.
This takes advantage of an existing compiler feature to remove test symbols.

In truth we will still rely upon this to some degree. E.g. if you have a test
helper function with no testing symbols, the compiler can't guide you to add
availability there. However, it should get dead code stripped when building for
release as none of your implementation uses it.

Overall though this isn't enough functionality for a library. Consider if you
use a library with a colocated test target as a dependency. If you rely just on
dead code stripping and build your own colocated test target then you end up
getting the dependency's tests! Basically, it doesn't allow us to exclude test
content in certain scenarios.

**Maintain a separate test target in the new project template:** some libraries
may prefer to have a separate test target, e.g. for integration tests.

We think that colocated tests will be the main need for most libraries?

## Acknowledgments

If significant changes or improvements suggested by members of the community
were incorporated into the proposal as it developed, take a moment here to thank
them for their contributions. This is a collaborative process, and everyone's
input should receive recognition!

Generally, you should not acknowledge anyone who is listed as a co-author or as
the review manager.
