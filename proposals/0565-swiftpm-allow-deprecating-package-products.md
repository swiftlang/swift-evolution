# Allow Deprecating Package Products

* Proposal: [SE-0565](0565-swiftpm-allow-deprecating-package-products.md)
* Authors: Sam Khouri ([GitHub](https://github.com/bkhouri), [Swift Forums](https://forums.swift.org/u/bkhouri/summary))
* Review Manager: [Tim Condon](https://github.com/0xTim)
* Status: **Active review (November 11...November 25, 2026)**
* Implementation:
  * Foudndation: [swiftlang/swift-package-manager#10972](https://github.com/swiftlang/swift-package-manager/pull/10972) (was ~[swiftlang/swift-package-manager#10437](https://github.com/swiftlang/swift-package-manager/pull/10437)~)
  * Add `swift package report` command: [swiftlang/swift-package-manager#10973](https://github.com/swiftlang/swift-package-manager/pull/10973) (was ~[swiftlang/swift-package-manager#10438](https://github.com/swiftlang/swift-package-manager/pull/10438)~)
* Review: ([pitch](https://forums.swift.org/t/pitch-deprecating-package-products-in-the-package-manifest/88468)) ([review](https://forums.swift.org/t/se-0565-allow-deprecating-package-products/90664))

> **Note on version numbers.** References to Swift tools version `6.5` and `_PackageDescription` availability `6.5` throughout this proposal are illustrative placeholders. The actual version in which the API becomes available depends on when this proposal is accepted and when the implementation lands in a released Swift toolchain. The final version will be substituted before this document is merged and again at implementation time.

> **Revision note.** The manifest-facing API below was revised from the version posted for the first review (November 11–25, 2026) in response to [review feedback](https://forums.swift.org/t/se-0565-allow-deprecating-package-products/90664). In summary:
>
> - The `deprecated:` parameter is renamed to `availability:` and now takes a non-optional `Product.Availability` (default `.available`) instead of an optional `Product.Deprecation?`.
> - The single deprecation factory is renamed from `.unsupported(message:replacement:)` to `.deprecated(reason:replacement:)`, dropping the overlapping "unsupported" terminology.
> - `Replacement.renamed(_:package:)`'s bare package-name string is replaced by `Replacement.renamed(_:in:)`, taking a `PackageLocator` (`.url(_:)` / `.registry(id:)`) so a replacement package can be identified unambiguously even when it isn't already a declared dependency.
> - The `swift package report --allow-deprecations` flag is removed in favor of a stable, documented exit code (see [`--allow-deprecations` opt-out flag](#allow-deprecations-opt-out-flag)).
> - `PackageModel.ProductDeprecation.Replacement` and `PackageModel.ProductDeprecation.PackageLocator` are now marked `@nonexhaustive` (per [SE-0487 Extensible Enums](0487-extensible-enums.md)), so new cases can be added later without breaking exhaustive switches. This was chosen over an earlier suggestion to add a catch-all `case other(reason: String)`.
> - The build-time diagnostic wording now names the consuming target (`target 'App' depends on product 'PaperLegacy' from package 'paper' which is deprecated: ...`), and the [Diagnostic behavior at build time](#diagnostic-behavior-at-build-time) section is explicit about every point at which SwiftPM loads the package graph and therefore emits the warning.
>
> These changes are reflected throughout the document; the [Alternatives considered](#alternatives-considered) section records the rationale for each.

## Introduction

Package authors currently have no first-class way to signal that a product vended from a Swift package is on a path to removal. Swift Package Manager (SwiftPM) supports rich deprecation semantics for Swift source APIs through `@available(*, deprecated, ...)`, but a `Package.swift` manifest cannot express that same intent for a `.library`, `.executable`, or `.plugin` product.

This proposal introduces a way to mark products as deprecated directly in the `Package.swift` manifest. Package authors describe a product's state through a non-optional `availability:` parameter that defaults to `.available`; marking a product deprecated uses a single factory, `.deprecated(reason:replacement:)`, where the optional `replacement:` locator points at another product — in the same package, or in a different package identified unambiguously by its URL or registry identity — that consumers should adopt instead. When a consumer package depends on a deprecated product, SwiftPM emits a warning at build time that surfaces the deprecation reason and any replacement information declared by the producing package. A companion `swift package report` command lists every deprecated product in a package graph on demand, with a documented, stable exit code that lets CI treat findings as failures.

## Motivation

Deprecation is a common part of the software lifecycle: package authors need to  evolve their APIs, rename products, split libraries into smaller pieces, or retire executables that have been superseded. Today, the manifest offers no mechanism to communicate any of that to package consumers.

The current workarounds are all lossy:

- Source-level `@available(*, deprecated, ...)` annotations apply to Swift declarations, not to products. If a package vends a library product whose entire purpose is superseded, source-level deprecations must be sprinkled across every public symbol in the module, which is noisy and easy to miss. They also don't apply to executable or plugin products at all.
- README notes, CHANGELOG entries, or GitHub release notes rely on consumers reading external documentation. They provide no build-time signal, so downstream packages continue using the product silently until a future major version removes it.
- Renaming or deleting the product outright is a hard break. It forces every consumer to react immediately, even when the producer intends to provide a grace period.
- Emitting warnings via a custom build tool plugin is possible only for packages that already ship a plugin and does not integrate with SwiftPM's diagnostic pipeline.

Package authors need a lightweight, declarative way to communicate that a product should no longer be used and, when applicable, to point consumers at a replacement. SwiftPM is already the natural place for this signal because it is what resolves and links the product, and it is where the consumer's `Package.swift` declares the dependency.

## Proposed solution

Add an `availability:` parameter to the `.library(...)`, `.executable(...)`, and `.plugin(...)` factory methods on `Product`. The parameter accepts a `Product.Availability` value and defaults to `.available`. Marking a product deprecated uses a single factory, `.deprecated(reason:replacement:)`, where the optional `replacement:` parameter points at the product a consumer should adopt instead. A replacement is described by a single `.renamed(_:in:)` factory — pass the replacement product's name, and optionally a `PackageLocator` identifying a different package that vends it, by URL or by registry identity.

```swift
// swift-tools-version: 6.5
import PackageDescription

let package = Package(
    name: "Paper",
    products: [
        .library(name: "Paper", targets: ["Paper"]),

        // Replaced by another product in the same package.
        .library(
            name: "PaperLegacy",
            targets: ["PaperLegacy"],
            availability: .deprecated(
                reason: "PaperLegacy is superseded by Paper.",
                replacement: .renamed("Paper")
            )
        ),

        // Retired with no replacement.
        .library(
            name: "PaperExperimental",
            targets: ["PaperExperimental"],
            availability: .deprecated(
                reason: "PaperExperimental is going away with no replacement."
            )
        ),

        // Superseded by a product in another package.
        .executable(
            name: "paper-tool-old",
            targets: ["paper-tool-old"],
            availability: .deprecated(
                reason: "Migrate to the standalone paper-tools package.",
                replacement: .renamed("paper-tool", in: .registry(id: "example.paper-tools"))
            )
        ),
    ],
    targets: [
        .target(name: "Paper"),
        .target(name: "PaperLegacy", dependencies: ["Paper"]),
        .target(name: "PaperExperimental"),
        .executableTarget(name: "paper-tool-old"),
    ]
)
```

When any consumer package (or another product within the same package) depends on a deprecated product, SwiftPM emits a warning that includes the product name, the producing package's identity, the author-supplied reason, and any replacement information declared by the producer. In addition, this proposal introduces a `swift package report` subcommand that lists every deprecated product reachable from the current package graph so authors and consumers can survey their migration surface without having to trigger a full build.

Existing manifests are unaffected: the `availability:` parameter defaults to `.available`.

## Detailed design

### `PackageDescription` API

A new nested type, `Product.Availability`, models the availability state of a product. The type is an **opaque** struct: it exposes only static factories for construction and vends no public properties. The `Package.swift` manifest is a write-only DSL from the author's perspective — nothing needs to read an `Availability` back — so keeping the type opaque minimizes the public API surface of `PackageDescription` and preserves maximum implementation freedom.

Every product has an availability state. The default, `.available`, needs no further detail. Producers who want to deprecate a product use `.deprecated(reason:replacement:)`, optionally attaching a human-readable `reason:` and a `replacement:` locator that points consumers at the product they should adopt instead. The manifest-loading pipeline translates each constructed `Product.Availability` into the model-layer representation described in [Manifest and model changes](#manifest-and-model-changes), which is where SwiftPM's diagnostics, `swift package report`, and `swift package dump-package` inspect the value.

A replacement product may live in a different package than the one declaring the deprecation. Rather than naming that package with a bare string — which earlier drafts of this proposal did, and which review feedback flagged as ambiguous and as implicitly assuming the replacement package is already a declared dependency — `Replacement.renamed(_:in:)` takes an optional `PackageLocator`. `PackageLocator` mirrors the vocabulary `Package.Dependency` already uses to identify packages (`.url(_:)` for source control, `.registry(id:)` for the package registry), so a replacement can be identified unambiguously regardless of whether the current package already depends on it.

```swift
extension Product {
    /// Describes the availability state of a product.
    ///
    /// Values of this type are constructed exclusively through the
    /// static factories below. The type intentionally exposes no public
    /// properties so that new availability states (for example, an
    /// "unmaintained" or "obsoleted" state) can be added in future
    /// evolution without a source or ABI break.
    public struct Availability: Sendable, Equatable {
        /// The default state: the product is available and not deprecated.
        public static var available: Availability

        /// Marks a product as deprecated.
        ///
        /// - Parameters:
        ///   - reason: A human-readable explanation of the deprecation.
        ///   - replacement: An optional locator identifying the product
        ///     consumers should adopt instead. When `nil`, the product is
        ///     retired with no advertised replacement.
        public static func deprecated(
            reason: String? = nil,
            replacement: Replacement? = nil
        ) -> Availability

        /// Identifies the product a consumer should adopt in place of a
        /// deprecated product.
        ///
        /// Values of this type are constructed exclusively through the
        /// static factory below.
        public struct Replacement: Sendable, Equatable {
            /// The replacement product a consumer should adopt.
            ///
            /// - Parameters:
            ///   - product: The name of the replacement product.
            ///   - package: A locator identifying the package that vends
            ///     the replacement. Omit (or pass `nil`) when the
            ///     replacement lives in the same package as the deprecated
            ///     product.
            public static func renamed(
                _ product: String,
                in package: PackageLocator? = nil
            ) -> Replacement
        }
    }

    /// Identifies a package by the same vocabulary `Package.Dependency`
    /// uses, independent of whether the current package already depends
    /// on it.
    ///
    /// Values of this type are constructed exclusively through the
    /// static factories below.
    public struct PackageLocator: Sendable, Equatable {
        /// A package identified by source-control URL.
        public static func url(_ url: String) -> PackageLocator

        /// A package identified by registry identity (`scope.name`).
        public static func registry(id: String) -> PackageLocator
    }
}
```

The existing factory methods gain a new trailing parameter:

```swift
extension Product {
    @available(_PackageDescription, introduced: 6.5)
    public static func library(
        name: String,
        type: Library.LibraryType? = nil,
        targets: [String],
        availability: Availability = .available
    ) -> Product

    @available(_PackageDescription, introduced: 6.5)
    public static func executable(
        name: String,
        targets: [String],
        availability: Availability = .available
    ) -> Product

    @available(_PackageDescription, introduced: 6.5)
    public static func plugin(
        name: String,
        targets: [String],
        availability: Availability = .available
    ) -> Product
}
```

The existing overloads without `availability:` remain available so that manifests targeting older tools versions continue to compile unchanged.

### Manifest and model changes

`ProductDescription` in `PackageModel` gains a new field:

```swift
public struct ProductDescription: Hashable, Codable, Sendable {
    public let name: String
    public let targets: [String]
    public let type: ProductType
    public let settings: [ProductSetting]
    /// The deprecation declared for the product, if any. `nil` means the
    /// product is available (not deprecated).
    public let deprecation: ProductDeprecation?
}

public struct ProductDeprecation: Hashable, Codable, Sendable {
    /// The product a consumer should adopt in place of a deprecated product.
    ///
    /// The manifest loader constructs one of these cases from the opaque
    /// `Product.Availability.Replacement` value declared in the manifest.
    /// SwiftPM's diagnostics, `swift package report`, and
    /// `swift package dump-package` inspect this enum to render the
    /// replacement.
    ///
    /// This enum is non-frozen: new cases may be added in future evolution.
    /// Consumers that switch over `Replacement` must include an
    /// `@unknown default` clause.
    @nonexhaustive
    public enum Replacement: Hashable, Codable, Sendable {
        /// The replacement product. When `package` is nil the replacement
        /// lives in the same package as the deprecated product; otherwise
        /// `package` locates it.
        case renamed(_ product: String, package: PackageLocator? = nil)
    }

    /// Identifies a package by URL or registry identity. Mirrors
    /// `Product.Availability.PackageLocator` from `PackageDescription`.
    ///
    /// This enum is non-frozen: new location kinds may be added in future
    /// evolution.
    @nonexhaustive
    public enum PackageLocator: Hashable, Codable, Sendable {
        case url(String)
        case registry(id: String)
    }

    public let reason: String?
    public let replacement: Replacement?
}
```

The manifest loader serializes and deserializes the new field. Because `ProductDescription` is `Codable`, the field is added as an optional to keep existing serialized manifests compatible — `nil` is the encoding for `.available`, so there is no wire-format change for the common case. `ProductDeprecation.Replacement` and `PackageLocator` are each encoded using a discriminated representation (a `kind` string plus per-case fields) so future cases can be added without breaking existing consumers.

### Diagnostic behavior at build time

When SwiftPM resolves a package graph, for every product dependency it inspects the resolved `ProductDescription` for a non-`nil` `deprecation` value. For each such use, SwiftPM emits a warning through its existing `ObservabilityScope`. The wording matches the `.deprecated` factory used to declare the state:

```
warning: target 'App' depends on product 'PaperLegacy' from package 'paper' which is deprecated: <trailing reason>
```

The trailing sentence is composed from the deprecation's `reason` (if any) followed by a sentence derived from the `replacement`:

- `nil` replacement — no replacement sentence beyond the author-supplied `reason`. The product is retired with no advertised replacement.
- `.renamed(N)` (same-package) — `Use 'N' instead.`
- `.renamed(N, in: .registry(id: P))` (cross-package, registry) — `Use 'N' from package 'P' instead.`
- `.renamed(N, in: .url(U))` (cross-package, source control) — `Use 'N' from the package at 'U' instead.`

The warning is emitted:

1. At most once per consumer target that references the deprecated product, so consumers are not flooded with duplicate messages.
2. Only when the *consumer* package's manifest sees the dependency. A package that vends a deprecated product but does not consume it does not receive a diagnostic about its own product.
3. Independently of whether the product is a library, executable, or plugin.
4. Whenever SwiftPM loads the package graph — which includes `swift build` and `swift test`, but also a plain `swift package resolve`, since resolving the graph is exactly the point at which a newly-deprecated dependency becomes visible. (`swift package report` suppresses this ambient warning in favor of its own structured output; see [`swift package report` subcommand](#swift-package-report-subcommand).)

SwiftPM does not verify that a replacement product named by `.renamed(_:in:)` actually exists in the referenced package; unresolved names are surfaced as-is in the diagnostic, mirroring the behavior of `@available(..., renamed:)` in Swift. This holds whether or not the referenced package is already a dependency of the consumer — the locator is informational, not resolved against the graph.

The warning is emitted by SwiftPM itself rather than by the Swift compiler, so it applies uniformly to executable and plugin products for which the compiler has no notion of "product."

The diagnostic honors existing warning-as-error controls. When the consumer target declares `.treatAllWarnings(as: .error)` in its Swift build settings, or when the build invocation passes `-Xswiftc -warnings-as-errors`, the deprecation diagnostic is escalated from a warning to an error, matching how Swift's own compiler-emitted deprecation warnings behave.

### `swift package report` subcommand

Warnings surface deprecations only for products a package currently consumes. Package authors often want a broader view — for example, "which of my direct or transitive dependencies vend a deprecated product?" — without waiting for each warning to appear during a build. This proposal adds a new subcommand:

```
swift package report [--format <text|json>] [--include-transitive[=<reachable|all|non-reachable>]]
```

Behavior:

- Loads the current package graph without triggering a build.
- Classifies every deprecated product in the resolved graph using a three-value `transitive` field:
  - **`"direct"`** — at least one root-package target declares a `.product(name:package:)` dependency on the product.
  - **`"transitiveReachable"`** — no root-package target names the product directly, but a root target reaches it via another consumed product's internal target chain (e.g. `MyApp → PaperLegacy → Paper → OldFoo` makes `OldFoo` transitively reachable from the consumer's perspective).
  - **`"transitiveUnreachable"`** — the deprecated product exists in the resolved package graph (i.e. a package the consumer transitively depends on vends it) but no root-target dependency chain touches it.
- The report always includes `"direct"` entries. Whether `"transitiveReachable"` and/or `"transitiveUnreachable"` entries are included is controlled by `--include-transitive` (see below).
- Each included entry other than `"transitiveUnreachable"` carries a `breadcrumb` field: an array of paths, one per distinct route from a root-package target down to the deprecated product. Consumers use these breadcrumbs to understand *why* a product ended up in the report. `"transitiveUnreachable"` entries omit `breadcrumb` — no reaching path exists.
- Groups the text output by producing package under up to three sections — "Directly consumed", "Transitively reachable", and "Transitively unreachable" — each present only when non-empty.
- **Exit status**:
  - `0` — the command completed successfully and no deprecated products were reported.
  - `200` — the command completed successfully and one or more deprecated products were reported. This value is stable and documented, so CI and shell scripts can distinguish "ran fine, found deprecations" from a load failure without parsing the report's output.
  - `1` — the command failed to load the package graph (for example, a manifest error).

This matches the convention established by tools such as `npm audit` and `cargo audit` of failing on findings, while giving scripts a way to tell *why* the command didn't exit `0`. See [`--allow-deprecations` opt-out flag](#allow-deprecations-opt-out-flag) for why this proposal assigns distinct codes instead of offering a flag that collapses them.

Flags:

- `--include-transitive[=<mode>]` — controls which transitive violations are included in the report. Accepts an optional value:
  - Omitted from the command line — only `"direct"` entries are included.
  - Passed with no value (bare `--include-transitive`) — equivalent to `--include-transitive=reachable`.
  - `--include-transitive=reachable` — include `"direct"` + `"transitiveReachable"`.
  - `--include-transitive=all` — include all three (`"direct"` + `"transitiveReachable"` + `"transitiveUnreachable"`).
  - `--include-transitive=non-reachable` — include `"direct"` + `"transitiveUnreachable"` (skip `"transitiveReachable"`, useful for producers surveying which deprecated products in their transitive dependency graph aren't yet being pulled in by a consumer target chain).
- `--format <value>` (default: `text`) — selects the output format. Accepted values:
  - `text` (default) — a human-readable listing grouped by producing package, split into "Directly consumed", "Transitively reachable", and "Transitively unreachable" sections.
  - `json` — machine-readable JSON with the schema below.

  Passing any value other than `text` or `json` is an error.

  Each entry carries the invariant fields (`package`, `product`, `transitive`, `type`, `usedBy`) plus optional `reason`, `replacement`, and `breadcrumb` fields. `replacement` is a discriminated union on `kind`, and its `package` field (present only for cross-package replacements) is itself a discriminated union on `kind` (`url` or `registry`). `breadcrumb` is required whenever `transitive` is `"direct"` or `"transitiveReachable"`, and omitted when `transitive` is `"transitiveUnreachable"`.

  Object keys in the output are emitted in **alphabetical order** at every nesting level (matching `JSONSerialization.WritingOptions.sortedKeys` / `JSONEncoder.OutputFormatting.sortedKeys`). This makes the output byte-stable across runs, so it is safe to diff, hash, or check into version control.

  Here is a sample `json` output, from reporting on a `consumer-transitive` package (which depends on `consumer`, which in turn depends on `producer`) with `--include-transitive`. `consumer-transitive`'s `MyTransitiveApp` target consumes `MyLib` from `consumer`, and `MyLib` internally consumes `PaperExperimental` (deprecated) from `producer`:

  ```json
  {
    "deprecated": {
      "products": [
        {
          "breadcrumb": [
            [
              { "package": "consumer-transitive", "target": "MyTransitiveApp" },
              { "package": "consumer", "product": "MyLib" },
              { "package": "producer", "product": "PaperExperimental" }
            ]
          ],
          "package": "producer",
          "product": "PaperExperimental",
          "reason": "PaperExperimental is going away with no replacement.",
          "transitive": "transitiveReachable",
          "type": "library",
          "usedBy": ["MyTransitiveApp"]
        }
      ]
    }
  }
  ```

  And a `"direct"` example, from reporting on `consumer` (whose targets consume `producer`'s deprecated products directly):

  ```json
  {
    "deprecated": {
      "products": [
        {
          "breadcrumb": [
            [
              { "package": "consumer", "target": "MyApp" },
              { "package": "producer", "product": "PaperLegacy" }
            ]
          ],
          "package": "producer",
          "product": "PaperLegacy",
          "reason": "PaperLegacy is superseded by Paper.",
          "replacement": {
            "kind": "renamed",
            "product": "Paper"
          },
          "transitive": "direct",
          "type": "library",
          "usedBy": ["MyApp"]
        },
        {
          "breadcrumb": [
            [
              { "package": "consumer", "target": "MyLib" },
              { "package": "producer", "product": "PaperExperimental" }
            ]
          ],
          "package": "producer",
          "product": "PaperExperimental",
          "reason": "PaperExperimental is going away with no replacement.",
          "transitive": "direct",
          "type": "library",
          "usedBy": ["MyLib"]
        }
      ]
    }
  }
  ```

  And a `"transitiveUnreachable"` example. Reporting on `consumer` with `--include-transitive=all` surfaces `paper-tool-old` (deprecated in `producer`, in the resolved graph, but no target reaches it), whose replacement was declared with `.renamed("paper-tool", in: .registry(id: "example.paper-tools"))`:

  ```json
  {
    "deprecated": {
      "products": [
        {
          "package": "producer",
          "product": "paper-tool-old",
          "reason": "Migrate to the standalone paper-tools package.",
          "replacement": {
            "kind": "renamed",
            "package": {
              "id": "example.paper-tools",
              "kind": "registry"
            },
            "product": "paper-tool"
          },
          "transitive": "transitiveUnreachable",
          "type": "executable",
          "usedBy": []
        }
      ]
    }
  }
  ```

  Note the absence of `breadcrumb` on the `transitiveUnreachable` entry, and the empty `usedBy` list (no root target reaches it). Note also that the replacement's `package` is a nested locator object rather than a bare string — SwiftPM cannot assume the referenced package is part of the resolved graph, so it reports the locator exactly as the producer declared it.

  The output conforms to the following JSON Schema (draft 2020-12). Each `breadcrumb` element is a path — an array of "hop" objects, where each hop identifies a package-scoped entity: either a target (`{"package": ..., "target": ...}`) or a product (`{"package": ..., "product": ...}`). The `replacement` object always has `kind: "renamed"`; its `package` field, present iff the replacement lives in a package other than the one that vends the deprecated product, is itself a discriminated locator (`kind: "url"` or `kind: "registry"`).

  ```json
  {
    "$id": "https://swift.org/schemas/swiftpm/report-v1.json",
    "$schema": "https://json-schema.org/draft/2020-12/schema",
    "$defs": {
      "deprecatedProduct": {
        "additionalProperties": false,
        "properties": {
          "breadcrumb": {
            "description": "One or more paths that reach this deprecated product. Each path starts at a root-package entity and ends at the deprecated product itself. Required whenever `transitive` is `\"direct\"` or `\"transitiveReachable\"`; must be omitted when `transitive` is `\"transitiveUnreachable\"`.",
            "items": {
              "items": { "$ref": "#/$defs/breadcrumbHop" },
              "minItems": 1,
              "type": "array"
            },
            "minItems": 1,
            "type": "array"
          },
          "reason": {
            "description": "Author-supplied human-readable explanation.",
            "type": "string"
          },
          "package": {
            "description": "Identity of the producing package.",
            "type": "string"
          },
          "product": {
            "description": "Name of the deprecated product.",
            "type": "string"
          },
          "replacement": {
            "description": "The product a consumer should adopt in place of the deprecated product. Omitted when the deprecation has no replacement.",
            "$ref": "#/$defs/replacement"
          },
          "transitive": {
            "description": "Classification of how this deprecated product is reached from the root package graph. `\"direct\"`: at least one root-package target has a `.product(name:package:)` dependency on it. `\"transitiveReachable\"`: reached only via another consumed product's internal target chain. `\"transitiveUnreachable\"`: exists in the resolved graph but no root-target dependency chain touches it. Which values are included in the report is controlled by the `--include-transitive` flag.",
            "enum": ["direct", "transitiveReachable", "transitiveUnreachable"],
            "type": "string"
          },
          "type": {
            "description": "SwiftPM product type.",
            "enum": ["executable", "library", "plugin"],
            "type": "string"
          },
          "usedBy": {
            "description": "Root-package targets whose dependency chain reaches this product. Non-empty for `\"direct\"` and `\"transitiveReachable\"` entries; empty for `\"transitiveUnreachable\"` entries.",
            "items": { "type": "string" },
            "type": "array"
          }
        },
        "required": ["package", "product", "transitive", "type", "usedBy"],
        "allOf": [
          {
            "if": {
              "properties": { "transitive": { "const": "transitiveUnreachable" } },
              "required": ["transitive"]
            },
            "then": {
              "not": { "required": ["breadcrumb"] }
            },
            "else": {
              "required": ["breadcrumb"]
            }
          }
        ],
        "type": "object"
      },
      "breadcrumbHop": {
        "description": "One step in a breadcrumb path. Identifies either a root-package target or a consumed product by (package, entity name).",
        "oneOf": [
          { "$ref": "#/$defs/breadcrumbHopTarget" },
          { "$ref": "#/$defs/breadcrumbHopProduct" }
        ]
      },
      "breadcrumbHopTarget": {
        "additionalProperties": false,
        "properties": {
          "package": {
            "description": "Identity of the package containing the target.",
            "type": "string"
          },
          "target": {
            "description": "Name of the target.",
            "type": "string"
          }
        },
        "required": ["package", "target"],
        "type": "object"
      },
      "breadcrumbHopProduct": {
        "additionalProperties": false,
        "properties": {
          "package": {
            "description": "Identity of the package containing the product.",
            "type": "string"
          },
          "product": {
            "description": "Name of the product.",
            "type": "string"
          }
        },
        "required": ["package", "product"],
        "type": "object"
      },
      "replacement": {
        "description": "The replacement product a consumer should adopt. `package` is present only when the replacement lives in a package other than the one that vends the deprecated product.",
        "additionalProperties": false,
        "properties": {
          "kind": { "const": "renamed" },
          "product": {
            "description": "Name of the replacement product.",
            "type": "string"
          },
          "package": {
            "description": "Locator of the package that vends the replacement, when it lives in a package other than the one that vends the deprecated product. Omitted for same-package replacements.",
            "$ref": "#/$defs/packageLocator"
          }
        },
        "required": ["kind", "product"],
        "type": "object"
      },
      "packageLocator": {
        "description": "Identifies a package by source-control URL or registry identity, exactly as the producer declared it. SwiftPM does not require this package to already be part of the resolved graph.",
        "oneOf": [
          { "$ref": "#/$defs/packageLocatorURL" },
          { "$ref": "#/$defs/packageLocatorRegistry" }
        ]
      },
      "packageLocatorURL": {
        "additionalProperties": false,
        "properties": {
          "kind": { "const": "url" },
          "url": {
            "description": "Source-control URL of the package.",
            "type": "string"
          }
        },
        "required": ["kind", "url"],
        "type": "object"
      },
      "packageLocatorRegistry": {
        "additionalProperties": false,
        "properties": {
          "kind": { "const": "registry" },
          "id": {
            "description": "Registry identity of the package (`scope.name`).",
            "type": "string"
          }
        },
        "required": ["kind", "id"],
        "type": "object"
      }
    },
    "additionalProperties": false,
    "properties": {
      "deprecated": {
        "additionalProperties": false,
        "properties": {
          "products": {
            "items": { "$ref": "#/$defs/deprecatedProduct" },
            "type": "array"
          }
        },
        "required": ["products"],
        "type": "object"
      }
    },
    "required": ["deprecated"],
    "title": "swift package report output",
    "type": "object"
  }
  ```

  The schema is versioned via `$id` (`report-v1.json`). Additive changes — new optional fields, new `replacement` or `packageLocator` variants — remain compatible with `v1`; any breaking change would increment to `report-v2.json` and be introduced through a subsequent evolution proposal.

The subcommand is purely a reporting tool. It does not modify any files, does not fail the build, and does not require network access beyond what a normal package graph load already performs. It also suppresses the graph-load-time deprecation warnings described in [Diagnostic behavior at build time](#diagnostic-behavior-at-build-time) so that the structured report is not duplicated on stderr and so that a consumer target's own warnings-as-errors escalation does not prevent the report from completing.

### Interaction with existing features

- `swift package dump-package`: The dumped JSON gains an optional `deprecation` object on each product containing `reason` and, when present, a `replacement` object with a `kind` discriminator, a `product` name, and (for cross-package replacements) a nested `package` locator object discriminated by `kind` (`url` or `registry`) — the same shapes used by `swift package report`. Tools that already consume `dump-package` output are unaffected because the field is additive and optional.
- Package traits (SE-0450): Deprecation applies to the product itself, independent of which traits enable it. If a product is only available under a particular trait, its deprecation is reported when that trait is enabled and the product is consumed.
- Registry and source-control dependencies: The deprecation information travels with the manifest, so the mechanism works uniformly for packages fetched from a registry (SE-0292) or from source control.
- Tools-version gating: Manifests that use the new `availability:` parameter must declare `swift-tools-version:6.5` or later. Older tools versions parse the manifest without recognizing the parameter, matching existing behavior for other version-gated API.

### Command-line surface

Beyond the new `swift package report` subcommand described above, no other command-line flags are introduced. Consumers who wish to silence a specific deprecation warning can already suppress diagnostics through SwiftPM's existing mechanisms; a dedicated opt-out for product deprecation warnings is deliberately out of scope for this proposal.

## Security

This proposal introduces no new trust boundaries, network behavior, or privileged operations. Deprecation information is metadata that already lives in the producing package's manifest and is treated with the same trust as any other manifest content.

If anything, this feature *improves* supply-chain hygiene by giving package authors a formal way to warn consumers about products they should stop using (for example, a library product that is a thin wrapper around a soon-to-be-retired transitive dependency).

## Impact on existing packages

- Existing `Package.swift` manifests are unchanged: the `availability:` parameter defaults to `.available`, and the previous overloads remain available.
- Existing consumers of packages that adopt product deprecation will begin to see new warnings when they depend on a deprecated product. Warnings are non-fatal and can be addressed at the consumer's pace.
- The change is gated on the producing package declaring `swift-tools-version:6.5` or later. Producers who need to support older toolchains can continue to use README/CHANGELOG-based communication until they raise their tools version.
- The wire format of `dump-package` gains an optional field. Consumers that parse this output with strict schemas may need to update, but the field is optional and additive.
- The new `swift package report` subcommand is additive and does not change the behavior of any existing subcommand. Its default non-zero exit on findings is a new signal for CI systems, but the command itself is opt-in — existing CI pipelines are unaffected until they choose to run `swift package report`.

## Alternatives considered

### Do nothing; rely on source-level `@available`

Source-level deprecations are already available for library APIs, but they:

- Do not cover executable or plugin products.
- Force package authors to annotate potentially hundreds of public declarations to communicate a single "stop using this library" signal.
- Cannot express the intent "this whole product is deprecated, use that product instead" cleanly.

A product-level marker is a better fit for the semantic being communicated.

### Piggy-back on `deprecated`-style version annotations

We considered modeling deprecation with a version at which the product is deprecated and (optionally) obsoleted, similar to `@available(_, introduced:, deprecated:, obsoleted:)`. Embedding a *deprecation* version in the manifest creates opportunities for the manifest and the actual package version to drift out of sync, because a package's version is external to the manifest (it comes from git tags or registry metadata) and the *state* of being deprecated does not depend on it — marking a product `.deprecated` at all is sufficient to communicate "this product should no longer be used." Extending the model with a future *obsolescence* version is discussed in [Future directions](#future-directions).

### State-specific factories per deprecation kind

An alternative design exposes five state-specific factories — `.deprecated`, `.renamed`, `.supersededBy`, `.supersededByMajorVersion`, and `.retired` — each with its own signature. This design carries more API surface than the semantic distinctions warrant:

- An earlier draft of this proposal nested the chosen factory under a `deprecated:` parameter, where `.deprecated(message:)` read redundantly at the call site (`deprecated: .deprecated(...)`). Review feedback on that `deprecated:` parameter name led to the `availability:` rename described in the [revision note](#allow-deprecating-package-products) above, which removes the redundancy: `availability: .deprecated(reason:...)` reads naturally, so a dedicated `.deprecated` case is no longer in tension with the enclosing parameter's name.
- `.renamed` and `.supersededBy(package:product:)` differ only in whether the replacement is in the same package, which is a locator concern, not a state concern — `Replacement.renamed(_:in:)`'s optional `PackageLocator` already captures this.
- `.supersededByMajorVersion` couples the replacement to a version that the current manifest cannot itself verify, and the same intent can be conveyed via `reason:` until a stronger versioned mechanism (see [Future directions](#future-directions)) exists.
- `.retired` is `deprecated with no replacement`.

The `.deprecated(reason:replacement:)` shape adopted by this proposal collapses these five factories into a single deprecated state with an optional replacement locator. The intent that state-specific factories would make explicit at the call site — "renamed", "superseded by another package", "retired" — is expressed by the presence, kind, and contents of the `replacement` argument. This preserves the fidelity of the state-specific design (SwiftPM can still tailor diagnostic wording per replacement kind) while keeping the surface small.

### Single generic factory with a `renamed:` string

An even smaller shape would expose `.deprecated(reason:renamed:)` with `renamed:` as a bare product name string. This is smaller still but loses fidelity:

- It cannot distinguish "renamed within this package" from "superseded by another package's product," which are meaningfully different for consumers and for the diagnostic wording SwiftPM emits.
- A bare string also cannot identify *which* package vends the replacement without ambiguity. Review feedback on the first posting of this proposal raised exactly this concern about the (then) `package: String?` parameter on `Replacement.renamed`, and it generalizes here too: a package name alone conflates a locally-declared dependency name with a package's actual identity, and silently assumes the replacement is already a dependency of the deprecating package. `PackageLocator` (`.url(_:)` / `.registry(id:)`) resolves this by reusing the same unambiguous vocabulary `Package.Dependency` already uses.
- It has no natural extension point for future replacement kinds (a same-package major-version pointer, for example, discussed in [Future directions](#future-directions)).

The `Replacement` type used by this proposal keeps the top-level factory surface small (one `.deprecated` factory) while letting each replacement locator carry the fields it actually needs.

### Enum-based `Availability` type

We considered exposing `Availability` as a public enum. Modeling `Availability` as an opaque struct with static factories keeps the construction API self-documenting at the call site (`.deprecated(replacement: .renamed("Paper"))` reads better than `.init(replacement: .renamed("Paper"))`) without committing `PackageDescription` to a specific layout. Because manifests are a write-only DSL — nothing on the `PackageDescription` side needs to read an `Availability` back — the struct exposes no public properties, and the replacement variant is inspected only in the model layer (`PackageModel.ProductDeprecation.Replacement`), where SwiftPM's diagnostics, `report`, and `dump-package` consume it. This split keeps the manifest-facing surface small and lets future evolution add metadata — or entirely new availability states, such as "unmaintained" — without a source or ABI break on `PackageDescription`.

We also considered exposing a public `Replacement`-shaped enum on `Product.Availability` alongside the factories, mirroring the model-layer type so tooling that inspects live manifest values could switch on it. We rejected that direction: `PackageDescription` values are consumed by the manifest loader, not by third-party tooling in general, and doubling the surface (public enum on both `PackageDescription` and `PackageModel`) locks in a case-for-case correspondence that constrains later evolution without a clear payoff. The same reasoning applies to `PackageLocator`: it is an opaque struct with static factories at the `PackageDescription` layer, matching how `Package.Dependency` itself is shaped, and a separate non-frozen enum at the model layer.

### Chainable modifier on `Product`

An alternative shape is a `Product.deprecated(_:replacement:)` instance method:

```swift
.library(name: "PaperLegacy", targets: ["PaperLegacy"])
    .deprecated("PaperLegacy is superseded by Paper.", replacement: .renamed("Paper"))
```

This reads well but complicates `Product`, which is currently a simple class hierarchy with no mutation. Adding a parameter to the factory functions is consistent with how other product configuration (`type:`, `targets:`) is expressed.

### Boolean-only availability

An `availability: Bool = false` parameter is simpler but strictly less useful: it cannot convey a reason, a replacement product, or an obsolescence version, all of which are the primary value of the feature. A struct-based API gives us a place to grow as evolution demands more metadata.

### Emit an error instead of a warning

Making deprecation an error would break consumer builds the moment a producer marks a product as deprecated, which is the opposite of the "gentle migration" behavior the mechanism is meant to enable. A warning matches existing Swift deprecation semantics and lets consumers opt into stricter handling via their own warning-as-error policies. A future evolution could add a declarative way for producers to signal that a deprecation has become fatal (see [Future directions](#future-directions)).

### `swift package report` exits zero regardless of findings

A quieter design for `swift package report` would exit `0` on any successful run, reserving non-zero exits for load failures. That framing treats the command as a pure reporting tool and lets CI decide, by parsing the output, whether to fail the build.

The exit-code design chosen for this proposal instead defaults to a non-zero exit when any deprecated product is found, matching the convention established by tools such as `npm audit` and `cargo audit`. This lets CI systems fail builds directly on the process exit status without having to parse JSON.

### `--allow-deprecations` opt-out flag

The version of this proposal posted for its first review additionally offered `--allow-deprecations`, a flag that forced `swift package report` to exit `0` on any successful run regardless of findings, intended for humans running the command interactively who did not want a failing shell prompt.

Review feedback on that draft was unconvinced: collapsing "deprecations found" and "nothing found" into the same exit code behind an opt-in flag trades away the one thing a stable exit code is for, in exchange for a convenience (a non-red prompt) a human can get more directly by learning to recognize a specific, documented code. This proposal instead assigns `0`, `200`, and `1` to three *distinct* outcomes (see [Exit status](#swift-package-report-subcommand) above) and drops the flag entirely. Scripts and humans alike can rely on `200` meaning, unambiguously, "ran successfully, found deprecations" — with no opt-in step required to get that signal, and no opt-out step that silently discards it.

### Warnings only at explicit `swift package resolve`

An even quieter design would emit deprecation notices only when a consumer explicitly runs `swift package resolve` by hand — never as a side effect of `swift build` or `swift test` — relying on the `report` command for anything more proactive. This would let deprecations sit undiscovered indefinitely for a consumer who never runs `resolve` manually and whose resolved graph is already cached. This proposal instead emits the diagnostic automatically whenever SwiftPM loads the package graph — which covers `swift build`, `swift test`, *and* `swift package resolve` uniformly — with `report` as an on-demand supplement for surveying the full graph rather than as the sole trigger. This mirrors how Swift's own source-level deprecations are surfaced: automatically, at the point of use, without a special invocation.

## Future directions

### Reporting available-but-unresolved newer package versions

Pitch feedback observed that SwiftPM does not currently inform users when a newer version of a resolved package exists but was not selected — for example, because a version constraint pins the graph to an older range or the consumer is stuck on an outdated major. Being able to surface these "you're behind" signals alongside deprecation reports would give consumers a more complete picture of their dependency health.

This is a distinct feature that touches the resolver and registry client rather than product metadata, and is out of scope for this proposal. A future evolution could extend `swift package report` (or introduce a companion subcommand) to combine deprecation reporting with newer-version reporting, giving users a single command to survey the health of their dependency graph.

### Same-package major-version replacement locator

A producer preparing a breaking release may want to point consumers at a product in a *future major version of the same package* — for example, "this v2.x product is superseded by a v3.x product of the same package." The `Replacement` type in this proposal deliberately omits such a locator: a v2.x manifest cannot verify the existence or name of a v3.x product, and consumers resolving v2.x cannot resolve v3.x, so the locator would serve only as documentation. Producers who want to communicate this today can do so via `reason:` (for example, `"Adopt Paper from 3.x."`).

A future evolution could add a `.inMajorVersion(_ major: Int, product: String? = nil)` case to `Replacement`, most naturally in combination with the "obsolete on" mechanic below so the locator can be validated against the resolved producing-package version. The shape of that case, and whether it should be validated during graph resolution, are left to that proposal.

### Escalating deprecations to errors via an "obsolete on" version

The warnings introduced by this proposal give consumers time to migrate, but they rely on the consumer eventually paying attention. Package authors often want a stronger commitment: "you may keep using this product through version *X*, but starting in version *X+1* it is a hard error." Today, there is no declarative way for a producer to express that deadline in the manifest — the alternatives are either continuing to warn indefinitely (which invites indefinite delay) or removing the product outright (which forces every consumer to react in a single release).

A follow-up evolution could let producers attach an "obsolete on" version to a deprecation. Before that version, the deprecation stays a warning; once a consumer resolves the producing package at or beyond that version, the same deprecation escalates to an error. This gives producers a declarative, forward-dated cutoff without forcing consumers to opt in to a stricter policy.

The design has several attractive properties:

- No manifest/version drift: The deadline is compared against the *resolved* producing package's version at consumer build time, so the manifest never needs to know its own version. Producers who want to shift the deadline simply move it in a subsequent release.
- Producer-controlled deadline: The consumer does not need to opt in with a flag or a warnings-as-errors policy; the escalation is a property of the deprecation itself. Producers who want to give consumers a longer runway can pick a later cutoff; those who want to force migration on the next major bump can point at that version.
- Grace period on both sides: Consumers see a warning for as long as they resolve a version older than the cutoff. Once they choose to upgrade past that line, the diagnostic becomes a hard error — but they still control *when* to cross it by pinning their dependency range.

The specific API shape, type used to express the version, and diagnostic-emission mechanics are left to that future proposal.



### Deprecating executable targets directly

An `executableTarget` in `Package.swift` is (implicitly or explicitly) exposed as an executable product, so it is conceptually reasonable to place an `availability:` parameter on `.executableTarget(...)` as a shortcut for deprecating the executable that target exposes:

```swift
.executableTarget(
    name: "paper-tool-old",
    availability: .deprecated(
        reason: "Migrate to the standalone paper-tools package.",
        replacement: .renamed("paper-tool", in: .registry(id: "paper-tools"))
    )
)
```

This is currently outside the scope of this pitch.
