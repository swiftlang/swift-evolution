# Package Manager Build Tool Plugin Usage Conditionals

* Proposal: [SE-0542](0542-package-manager-conditional-plugin.md)
* Authors: [Clive Liu](https://github.com/clive819)
* Review Manager: [David Cummings](https://github.com/daveyc123)
* Status: **Returned for revision**
* Implementation: [swiftlang/swift-package-manager#10119](https://github.com/swiftlang/swift-package-manager/pull/10119), [swiftlang/swift-build#1439](https://github.com/swiftlang/swift-build/pull/1439)
* Previous Revision: [1](https://github.com/swiftlang/swift-evolution/blob/94df9724bc81d9b87b6c21c0f2076b4b930f24bf/proposals/0542-package-manager-conditional-plugin.md)
* Review: ([pitch](https://forums.swift.org/t/pitch-package-manager-conditional-plugin/86217)) ([first review](https://forums.swift.org/t/se-0542-package-manager-condition-plugins/88820)) ([revision announcement](https://forums.swift.org/t/returned-for-revision-se-0542-package-manager-condition-plugins/90667))

## Introduction

This proposal adds a `condition` parameter to plugin usages. A plugin usage is a `.plugin(...)` entry in the `plugins:` list of a target. The condition uses the existing `TargetDependencyCondition` type. This proposal adds a `hostPlatforms` filter to that type. A plugin usage can then depend on the host platform, the target platform, the build configuration, and the enabled traits.

This proposal does not change command plugins ([SE-0332](0332-swiftpm-command-plugins.md)).

## Motivation

A build tool plugin ([SE-0303](0303-swiftpm-extensible-build-tools.md)) is Swift code. SwiftPM calls the plugin to plan the build, and the plugin returns commands. Each command runs a tool, such as a linter, a formatter, or a code generator. A build command runs during the build. A prebuild command runs before the build starts.

A target can make its build settings ([SE-0238](0238-package-manager-build-settings.md)) and its dependencies ([SE-0273](0273-swiftpm-conditional-target-dependencies.md), [SE-0450](0450-swiftpm-package-traits.md), [SE-0560](0560-swiftpm-build-configuration-conditional-target-dependencies.md)) conditional. A target cannot make its plugin usages conditional.

This causes these problems:

1. **A build tool can fail on some hosts.** SwiftLint ships a prebuilt binary. On Amazon Linux 2, the binary needs a newer glibc, and the build stops before compilation:

   ```
   swiftlint: /lib64/libc.so.6: version `GLIBC_2.34' not found
   error: failed: PrebuildCommand(...)
   ```

   The linter does not change the product. But the package has no condition that skips the linter on Linux hosts.
2. **A generator can make code for only some target platforms.** For example, a Metal shader generator is useful only for Apple platforms.
3. **Some tools are only for development.** A package author can want to run a linter only when the user enables a `Lint` trait, or only in debug builds.

A common workaround is `#if` in `Package.swift`:

```swift
#if os(Linux)
let lintPlugins: [Target.PluginUsage] = []
#else
let lintPlugins: [Target.PluginUsage] = [
    .plugin(name: "SwiftLintBuildToolPlugin", package: "SwiftLintPlugins"),
]
#endif
```

This workaround has problems. SwiftPM compiles the manifest on the host, so `#if os(...)` cannot test the target platform. The workaround cannot test the build configuration or the traits. It also moves the plugin list away from the target.

## Proposed solution

Add a `condition` parameter to `.plugin(name:package:)`:

```swift
.target(
    name: "App",
    plugins: [
        // Run the linter only on macOS hosts, and only when the "Lint" trait is enabled.
        .plugin(
            name: "SwiftLintBuildToolPlugin",
            package: "SwiftLintPlugins",
            condition: .when(hostPlatforms: [.macOS], traits: ["Lint"])
        ),
        // Generate shaders only for Apple target platforms.
        .plugin(
            name: "MetalShaderGenerator",
            package: "MetalShaderGenerator",
            condition: .when(platforms: [.macOS, .iOS, .tvOS, .visionOS])
        ),
        // Generate test fixtures only in debug builds.
        .plugin(
            name: "FixtureGenerator",
            condition: .when(configuration: .debug)
        ),
    ]
)
```

Each label is a filter. The new `hostPlatforms` filter tests the host. The host is the machine that runs the build. The target platform is the platform that runs the product ([SE-0387](0387-cross-compilation-destinations.md)). The `platforms`, `configuration`, and `traits` labels have the same meaning as for target dependencies. All specified filters must match.

SwiftPM evaluates the filters at two different times:

| Filter | Tests | When SwiftPM evaluates it |
|---|---|---|
| `hostPlatforms` | The host platform | Before it calls the plugin |
| `traits` | The enabled traits | Before it calls the plugin |
| `platforms` | The target platform | For each build, on each build command |
| `configuration` | The build configuration | For each build, on each build command |

SwiftPM knows the host and the enabled traits when it loads the package. They are the same for all builds that use the package graph. But SwiftPM can build a target more than one time, for different target platforms and build configurations. Thus, SwiftPM applies the `platforms` and `configuration` filters to each build command, not to the plugin. When SwiftPM builds a target, it runs a build command only if the filters match the target platform and the configuration of that build.

## Detailed design

### New `PackageDescription` API

```swift
extension Target.PluginUsage {
    /// Creates a reference to a plugin with an optional condition.
    ///
    /// - Parameters:
    ///   - name: The name of the plugin target.
    ///   - package: The name of the package that provides the plugin, or nil
    ///     if the plugin is in the same package.
    ///   - condition: The condition for this plugin usage.
    @available(_PackageDescription, introduced: 999.0)
    public static func plugin(
        name: String,
        package: String? = nil,
        condition: TargetDependencyCondition? = nil
    ) -> PluginUsage
}

extension TargetDependencyCondition {
    /// Creates a condition for a target dependency or a plugin usage.
    ///
    /// All specified filters must match. A nil value does not add a filter.
    ///
    /// - Parameters:
    ///   - platforms: The applicable target platforms.
    ///   - hostPlatforms: The applicable host platforms.
    ///   - configuration: The applicable build configuration.
    ///   - traits: The applicable traits.
    @available(_PackageDescription, introduced: 999.0)
    public static func when(
        platforms: [Platform]? = nil,
        hostPlatforms: [Platform],
        configuration: BuildConfiguration? = nil,
        traits: Set<String>? = nil
    ) -> TargetDependencyCondition?
}
```

The `hostPlatforms` parameter is required. Thus, this overload does not conflict with the `when(platforms:configuration:traits:)` overload from [SE-0560](0560-swiftpm-build-configuration-conditional-target-dependencies.md).

### Host and trait filters

If the host or the traits do not match, SwiftPM does not call the plugin. The target gets no commands and no files from this plugin usage.

### Target platform and configuration filters

SwiftPM can call the plugin when these filters do not match the current build. As of the writing of this proposal, a plugin does not get the target platform or the configuration of a build, so it cannot return different commands for different builds.

For each build, SwiftPM tests the filters on the build commands from the plugin usage:

* If the filters match, SwiftPM runs the build commands. It adds their outputs to the target.
* If the filters do not match, SwiftPM does not run the build commands. It does not add their outputs to the target.

### Prebuild commands

A prebuild command runs before every build starts ([SE-0303](0303-swiftpm-extensible-build-tools.md)). SwiftPM uses the files that the command makes to plan the build. Some build systems make one plan for builds with different target platforms and configurations. These build systems run prebuild commands before they know the target platform and the configuration of a build. Thus, they cannot skip a prebuild command for only some builds. A large change to these build systems is necessary to support this.

SwiftPM could run the prebuild command for all builds and add its outputs only when the filters match. But then a prebuild command runs when its filters do not match, and a build command does not. This difference is confusing, and it is difficult to change after packages use it.

Thus, SwiftPM shows an error if a plugin usage has a `platforms` or `configuration` filter and the plugin returns a prebuild command. SwiftPM shows this error with all build systems, so that a package has the same behavior with each of them. The error has no effect on existing packages, because these filters are new. A future proposal can remove the error when the build systems support it.

The `hostPlatforms` and `traits` filters do not have this problem, because SwiftPM tests them before it calls the plugin. For example, the SwiftLint plugin returns a prebuild command, and `.when(hostPlatforms: [.macOS])` on its usage is valid.

### Host filters on target dependencies

Plugin usages and target dependencies use the same `TargetDependencyCondition` type. Thus, `target`, `product`, and `byName` dependencies can also use `hostPlatforms`. If the host does not match, SwiftPM does not build or link the dependency through that edge.

SwiftPM builds plugin targets, macro targets, and their dependencies for the host. For these dependencies, `hostPlatforms` and `platforms` test the same platform. On other targets, a host filter makes the product depend on the build machine. For example, a cross-compiled library links a dependency on a macOS host but not on a Linux host.

### Package resolution

The conditions in this proposal do not change package resolution. SwiftPM still resolves and fetches the packages of excluded plugin usages and dependencies. This is the same as [SE-0273](0273-swiftpm-conditional-target-dependencies.md).

## Security

This proposal has no effect on security, safety, or privacy. It only removes plugin usages, their commands, and dependency edges from a build.

## Impact on existing packages

This proposal adds new API. It does not change existing packages. A new tools version gates the new API.

## Alternatives considered

### A new `PluginUsageCondition` type

A separate type could have its own labels for the host and the target platform. But plugin usages and target dependencies are both build-time dependencies, and SwiftPM stores them together in the package graph. With one type, new filters apply to both. For example, the `configuration` filter from [SE-0560](0560-swiftpm-build-configuration-conditional-target-dependencies.md) applies to plugin usages with no additional API.

### Only command conditions from the plugin

A plugin author could put conditions on each command. But only the package that uses a plugin knows if it needs the plugin on a host, a target platform, a configuration, or with a trait. Also, a host filter must apply before SwiftPM calls the plugin. Command conditions are a good addition to this proposal. Refer to [Future directions](#future-directions).

## Future directions

### Command conditions

Recent pitches ([Extending Build Tool Plugins for Customizing Targets](https://forums.swift.org/t/pitch-extending-build-tool-plugins-for-customizing-targets/90061), [Swift Package Custom Targets with Build Tool Plugins](https://forums.swift.org/t/pitch-swift-package-custom-targets-with-build-tool-plugins/91543)) let a plugin put a condition on each command. With this change, one plugin can return a different command for each target platform. For example, a `ModelGeneratorPlugin` can return these commands:

```swift
return [
    .buildCommand(
        displayName: "Generate Apple models",
        executable: tool,
        arguments: ["--flavor", "apple", "--output", appleOutput.path],
        outputFiles: [appleOutput],
        .when(platforms: [.macOS, .iOS])
    ),
    .buildCommand(
        displayName: "Generate Linux models",
        executable: tool,
        arguments: ["--flavor", "linux", "--output", linuxOutput.path],
        outputFiles: [linuxOutput],
        .when(platforms: [.linux])
    ),
]
```

The target then always gets the files that it needs. The package does not need one plugin usage for each generator.

Command conditions and the conditions in this proposal complement each other. The plugin author writes a command condition, because the author knows which command each platform needs. The package that uses the plugin writes a plugin usage condition, because the package knows where it needs the plugin.

SwiftPM applies both conditions to each build command after it calls the plugin. A build command runs only if both conditions match. For example, a package uses `ModelGeneratorPlugin` only in debug builds for iOS and Linux:

```swift
.target(
    name: "SharedModels",
    plugins: [
        .plugin(
            name: "ModelGeneratorPlugin",
            condition: .when(platforms: [.iOS, .linux], configuration: .debug)
        ),
    ]
)
```

| Build | "Generate Apple models" | "Generate Linux models" |
|---|---|---|
| iOS, debug | Runs | Does not run: the command condition does not match |
| macOS, debug | Does not run: the plugin usage condition does not match | Does not run: neither condition matches |
| Linux, debug | Does not run: the command condition does not match | Runs |
| Linux, release | Does not run: neither condition matches | Does not run: the plugin usage condition does not match |

A host or trait filter on the plugin usage applies before SwiftPM calls the plugin. For example, with `.when(hostPlatforms: [.macOS])` on the plugin usage, no command from the plugin runs on a Linux host.

The two features do not conflict if a filter has the same meaning in both. For example, `platforms` tests the target platform of the build, and `configuration` tests the build configuration.

### Filters on prebuild commands

This proposal reports an error if a plugin usage has a `platforms` or `configuration` filter and the plugin returns a prebuild command. The error exists because some build systems run prebuild commands one time, before they know the target platform and the configuration of a build.

A future proposal can define how these filters apply to prebuild commands, and remove the error.

### More precise platforms

The current `Platform` enum cannot distinguish among Linux distributions, libc flavors, or architectures. `.when(hostPlatforms: [.macOS])` excludes all Linux hosts, which resolves the SwiftLint-on-Amazon-Linux-2 pattern above, but it cannot express "any Linux host with glibc ≥ 2.34." That requires `Platform` itself to become more expressive, which is the subject of [SE-0387](0387-cross-compilation-destinations.md)'s Future Directions and of the Platform Steering Group's ongoing work under [SP-0001](https://github.com/swiftlang/swift-evolution/blob/main/policies/0001-platform-support-tiers.md). Because `TargetDependencyCondition` consumes `Platform` directly, it will pick up any such granularity without an additional proposal.

## Revision history

These are the changes since the [first review](https://forums.swift.org/t/se-0542-package-manager-condition-plugins/88820):

* The title is now "Package Manager Build Tool Plugin Usage Conditionals".
* Plugin usages use `TargetDependencyCondition`. The separate `PluginUsageCondition` type is removed.
* The `targetPlatforms` label is removed. The existing `platforms` label tests the target platform.
* The `configuration` filter from [SE-0560](0560-swiftpm-build-configuration-conditional-target-dependencies.md) applies to plugin usages.
* The proposal defines when SwiftPM tests each filter. A `platforms` or `configuration` filter does not prevent the call to the plugin. It prevents the build commands from the plugin.
* SwiftPM shows an error if a plugin usage has a `platforms` or `configuration` filter and the plugin returns a prebuild command.
* Target dependencies can also use `hostPlatforms`, because they use the same condition type.
