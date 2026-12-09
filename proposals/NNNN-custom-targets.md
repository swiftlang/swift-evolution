# Custom Targets with Build Tool Plugins

* Proposal: [SE-NNNN](NNNN-custom-targets.md)
* Authors: [Doug Schaefer](https://github.com/dschaefer2)
* Review Manager: TBD
* Status: **Draft**
* Implementation: [swiftlang/swift-package-manager#10789](https://github.com/swiftlang/swift-package-manager/pull/10888)

## Introduction

This proposal continues with the theme of expanding the capabilities of build tool plugins in support of language interoperability and in the pursuit of Swift Everywhere. It introduces the concept of custom targets, which are targets in Swift packages whose build is fully defined by the build tool plugin usages of the target. To ensure custom targets can produce a wide variety of build artifacts using reusable plugins, the package manifest is expanded to allow the specification of settings for plugins, and the package plugin API is expanded to allow plugins to contribute settings to the target. This feature will assist in the creation of an ecosystem of Swift packages distributing advanced plugins that greatly expand the capabilities of Swift package builds.

## Motivation

To illustrate the experience we’re hoping to achieve, we turn to the example introduced in https://forums.swift.org/t/pitch-swiftpm-plugin-support-for-multi-language-code-generation/90869. The objective of this example is to integrate the build for the collection of SDL C libraries to produce a cross-platform application. To achieve this, there are three build tool plugins:

1. A plugin that builds the SDL libraries using CMake and integrates the header files and libraries into the Swift package graph.
2. A plugin that improves the type safety of OpaquePointers that result from the Swift interface generation from the SDL header files by code generating wrapper types and API notes to ensure the interface to SDL uses those types.
3. A plugin that runs when the SDL application is built using the Android Swift SDK to gather the build artifacts for that application and produce an APK that can be installed onto an Android device.

These plugins open up three major capabilities for Swift packages.

- The ability for SwiftPM to call out to external build systems and have their build artifacts used in Swift package builds.
- The ability for plugins to know more about the Swift build settings and to contribute settings back to the package model.
- The ability for SwiftPM to produce almost any build artifact by integrating the tools that produce those artifacts into the Swift build.

The objective is to provide these capabilities by introducing a small set of additions to the package manifest and package plugin APIs.

## Proposed solution

Let’s dig into the details of the solution by looking at the proposed package manifest and plugin scripts for the swift-sdl example from the PR, [swiftlang/swift-package-manager#10789](https://github.com/swiftlang/swift-package-manager/pull/10888).

### The SDL custom target

The SDL library is represented using the proposed `custom` target. This is a new case in the `TargetType` enum.

```swift
    targets: [
        .custom(
            name: "SDL3",
            path: "SDL",
            linkerSettings: [
                .linkedLibrary("SDL3"),
                .linkedFramework("CoreMedia", .when(platforms: [.macOS, .iOS])),
                .linkedFramework("Cocoa", .when(platforms: [.macOS])),
                .linkedLibrary("OpenSLES", .when(platforms: [.android])),
                .linkedLibrary("gdi32", .when(platforms: [.windows])),
				... other linked library and framework settings required by the SDL3 library ...
            ],
            plugins: [
                .plugin(name: "CMakeBuilderPlugin", settings: [
                    ... covered next ...
                ])
            ]
```

The custom target type instructs SwiftPM not to try to find sources and resources for the target. All files needed to build the target come from the directory specified in the `path` setting. In this initial proposal, it is assumed that the directory is inside the package root, and is made available either as a git submodule or by being vendored into the package.

The build settings, in this case linker settings, on the target are treated as with the other targets. They can have a usage, which specifies how those settings are propagated to other targets in the graph. In this case we specify the resulting SDL3 library and any other libraries and frameworks that it depends on.

The build for this target is fully driven by the set of plugins listed in the `plugins` section, called plugin usages in SwiftPM. Since these plugins have complex behaviours themselves, it becomes even more important that they be easily configurable from the package manifest for each target on which they are used. In our example, there are three settings that the `CMakeBuilderPlugin` knows about. Each plugin setting specifies a name that is part of the plugin’s API. The values are one or more strings and can be made conditional similar to build settings on the target:

```swift
            plugins: [
                .plugin(name: "CMakeBuilderPlugin", settings: [
                    .setting(name: "cmakeArg", value: "-DSDL_TESTS=OFF"),
                    .setting(name: "cmakeArg", value: "-DSDL_TEST_LIBRARY=OFF"),
                    .setting(name: "cmakeArg", value: "-DSDL_EXAMPLES=OFF"),
                    .setting(name: "output", value: "libSDL3.dylib", .when(platforms: [.macOS])),
                    .setting(name: "output", value: "libSDL3.so", .when(platforms: [.android])),
                    .setting(name: "output", values: ["SDL3.lib", "SDL3.dll"], .when(platforms: [.windows])),
                    .setting(name: "output", value: "SDL3-3.4.18.jar", .when(platforms: [.android])),
                    .setting(name: "product", value: "lib/libSDL3.0.dylib", .when(platforms: [.macOS])),
                    .setting(name: "product", value: "lib/libSDL3.dylib", .when(platforms: [.macOS])),
                    .setting(name: "product", value: "lib/libSDL3.so", .when(platforms: [.android])),
                    .setting(name: "product", values: ["lib/SDL3.lib", "lib/SDL3.dll"], .when(platforms: [.windows])),
                    .setting(name: "product", value: "share/java/SDL3/SDL3-3.4.18.jar", .when(platforms: [.android])),
                ]),
            ]
```

The CMake build incorporates three phases: configure, build, and install. These settings configure each of the phases. `cmakeArg` specifies arguments to the cmake command that drives the configure phase. `output` specifies files that are produced as output of the build phase relative to the build output directory inside the plugin output directory. `product` does the same for output of the install phase relative to the install directory inside the plugin output directory.

Inside the `CMakeBuilderPlugin`, an override for the `createBuildCommands` function is introduced to give access to the settings.

```swift
struct CMakeBuilderPlugin: BuildToolPlugin {
    func createBuildCommands(
        context: PluginContext,
        target: Target,
        pluginSettings: [PluginSetting]
    ) async throws -> [Command] {
```

For example, the `cmakeArgs` settings can be gathered into a platform dictionary as follows:

```swift
        var cmakeArgs: [Platform?: [String]] = pluginSettings.filter({ $0.name == "cmakeArg" }).reduce(into: [:]) {
            if let platforms = $1.condition?.platforms, !platforms.isEmpty {
                for platform in platforms {
                    $0[platform, default: []].append(contentsOf: $1.value)
                }
            } else {
            	// platform not specified, i.e. all platforms
                $0[nil, default: []].append(contentsOf: $1.value)
            }
        }
```

Since the plugin script is run outside the context of the build, it needs to gather settings with knowledge of the platforms for which they apply.

For the swift-sdl example, we also want to integrate the SDL_image library used for loading image files into SDL textures. We integrate that library in the same way. However, when building the SDL_image library it needs to know the location of the install tree for the SDL library. To accomplish this, we add the ability for plugins to send information to each other by adding `targetSettings` to the `targetInfo`. These settings are similar to the plugin settings and are added to the Target type in the Plugin API. This allows us to send the path of the SDL install directory to the usage of the `CMakeBuilderPlugin` by the `SDL_image` target.

For the `SDL` target, the plugin produces:

```swift
		return [
            .targetInfo(
                targetSettings: [
                    .setting(name: "cmakePrefixPath", value: installDir.path)
                ],
            )
```

Then for the `SDL_image` target, it consumes this setting from it’s dependencies:

```swift
        let prefixPaths = target.dependencies.flatMap {
            switch $0 {
                case .target(let target):
                    return target.targetSettings.filter({ $0.name == "cmakePrefixPath" }).flatMap(\.value)
                case .product(let product):
                    return product.targets.flatMap {
                        $0.targetSettings.filter({ $0.name == "cmakePrefixPath" }).flatMap(\.value)
                    }
            }
        }
```

To allow downstream targets to find the SDL3 library, we add another clause to the `targetInfo` to specify `buildProducts`. These are files from the plugin output directory that are to be made available to targets that link with this target. For the CMakeBuilderPlugin, the list of products comes from the `product` plugin setting.

```swift
        return [
            .targetInfo(
                cSettings: [
                    .headerSearchPath(installDir.lastPathComponent + "/include", usage: .public),
                ],
                targetSettings: [
                    .setting(name: "cmakePrefixPath", value: installDir.path)
                ],
                buildProducts: pluginSettings.filter({ $0.name == "product" }).flatMap { buildProduct in
					buildProduct.value.map {
						.buildProduct(
							installDir.appending(path: $0),
							buildProduct.condition
						)
					}
				}
            ),
```

The build products carry forward the platform conditions from the plugin settings since the CMake build produces a different set of files depending on the platform. We also add the include directory in the install to the header search path of the target.

To support running different commands depending on the conditions on the build request, an argument is added to specify what build conditions must be met to run the command in the build.

```swift
		return [
            .buildCommand(
                displayName: "CMake Configure \(target.name)",
                executable: cmake,
                arguments: configureArgs + (cmakeArgs[.macOS] ?? []),
                environment: environment,
                outputFiles: [buildFile],
                .when(platforms: [.macOS])
            ),
```

Previously, plugins only allowed for the generation of source files that can be consumed by the Swift build. As we expand to allow for the generation of binary files such as libraries, plugins need to know more about the build. For example, the `CMakeBuilderPlugin` needs to know the triple. However, plugins are invoked outside the context of the build and the list of commands returned is reused for all builds.

To support passing build-specific arguments to the plugin tools that run the commands, we introduce the concept of build variables. For example, to pass in the triple to the toolchain file generators, the CMakeBuilderPlugin can add the following command:

```swift
            .buildCommand(
                displayName: "CMake Toolchain Generation \(target.name)",
                executable: toolchainGen.url,
                arguments: [
                    "--toolchain-file", toolchainFile.path,
                    "--triple", BuildVariable.triple,
                ],
                environment: environment,
                outputFiles: [toolchainFile],
                .when(platforms: [.android])
            ),
```

Build variables are implemented by a string fragment beginning with a dollar sign with the name of the variable in parentheses, `$(TRIPLE)`. These variables are replaced by the build system with the real values for the given build request. To help ensure type safety, a wrapper struct `BuildVariable` is provided with static variables that map to the strings, e.g. `BuildVariable.triple`.

Build variables can be used in the argument strings, as well as in the URLs for input and output files. For example the install directory used above is specified as:

```swift
        let installDir = context.pluginWorkDirectoryURL.appending(path: "install-\(BuildVariable.configuration)-\(BuildVariable.triple)")
```

The CMakeBuilderPlugin doesn’t track the source files that feed into the CMake build phase. It leaves that to the underlying build system such as Ninja. As such, this command always needs to run. A property `alwaysOutOfDate` is added to the build command to specify that it always needs to run. When Ninja is used with CMake, for example, it is very fast at calculating the incremental build so there is usually little cost to running it all the time.

```swift
            .buildCommand(
                displayName: "CMake Build \(target.name)",
                executable: cmake,
                arguments: buildArgs + (targetArgs[.macOS] ?? []),
                environment: environment,
                inputFiles: [buildFile],
                outputFiles: (buildOutputs[nil] ?? []) + (buildOutputs[.macOS] ?? []),
                alwaysOutOfDate: true,
                .when(platforms: [.macOS])
            ),
```

### Swift interface generator plugin

The Swift interface generator for C interop seeks to add type safety for C opaque type structs that the Swift C interop translates to `OpaquePointers`. There are a number of reasons for this but essentially, Swift doesn’t know the size of the struct, so it cannot generate safe code for it. However, a code generator can do a bit better by finding the use of `OpaquePointers` in function interfaces and mapping them to the C function interface that provides that type. We generate a wrapper Swift struct for the OpaquePointer and generate new versions of those function interfaces that wrap and unwrap the pointer. We use API notes to override the mapping of those function interfaces so that we can generate new versions of those using the wrapped types.

The generator parses the C headers for the library we’re binding to as well as running the Swift interface generator to see what it would generate. Both of those need to know more about the build, so they make use of a few more build variables. The complete list is in the detailed design section.

For the Swift generator to parse the C header files for the library, it needs to know the header path to find them. As the multi-language code generation feature added the ability for plugins to add to the header path of the target, access to those settings is given to the plugin by adding them to the `Target` API.

### APK builder plugin

The APK builder plugin calls the Android command line tools to package up all the components for an Android app into an apk file that can be deployed to an Android device. It leverages most of the features used by the other two plugins. In addition, since the plugin gathers the shared libraries generated by custom targets (as well as dynamic library products), it needs to know the build products produced by custom targets it depends on. To support that, `buildProducts` are also added to the Target definition in the plugin API.

## Detailed design

This section gathers all the additions mentioned above to describe the changes to the package manifest API as well as the package plugin API.

### Package manifest changes

Package manifest changes are made to add support for custom targets and plugin settings.

A new case is added to the `Target.TargetType` enum for `custom` representing the custom target.

```swift
public final class Target {
    public enum TargetType: String {
        case custom
```

A static function is added to handle the subset of Target parameters specific to the custom target. Of note, there is no sources list. The path field points at the root directory of the files needed by the plugins.

```swift
    static func custom(
        name: String,
        dependencies: [Dependency] = [],
        path: String? = nil,
        cSettings: [CSetting]? = nil,
        cxxSettings: [CXXSetting]? = nil,
        swiftSettings: [SwiftSetting]? = nil,
        linkerSettings: [LinkerSetting]? = nil,
        plugins: [PluginUsage]? = nil
    ) -> Target {
```

A struct is added to represent plugin settings. The settings have a name that is in the API of the plugin. The settings values are a string array. Build setting conditions can be applied to the plugin settings in the same way as build settings on the target.

```swift
    struct PluginSetting {
        var name: String
        var value: [String]
        var condition: BuildSettingCondition?

        static func setting(name: String, value: String, _ condition: BuildSettingCondition? = nil) -> Target.PluginSetting {
		static func setting(name: String, values: [String], _ condition: BuildSettingCondition? = nil) -> Target.PluginSetting {
    }
```

A case is added to the `PluginUsage` enum to cover the situation where settings are added to a plugin usage. This simplifies backwards compatibility by allowing the new case to be given an availability package description version.

```swift
    public enum PluginUsage {
        case plugin(name: String, package: String?)
        case pluginWithSettings(name: String, package: String?, settings: [PluginSetting]?)

        static func plugin(name: String, package: String? = nil, settings: [Target.PluginSetting]) -> Target.PluginUsage {
    }
```

### Plugin API changes

A struct is added to represent a build product. This is a file from the plugin output directory that is to be copied by the build system to the build products directory to be made available to consuming targets. The subdirectory specifies a relative path inside that directory. The build product can also be made conditional as with other build settings.

```swift
struct BuildProduct: Sendable {
    let url: URL
    let subDir: String?
    let condition: BuildSettingCondition?
    
    static func buildProduct(_ url: URL, subDir: String? = nil, _ condition: BuildSettingCondition? = nil) -> BuildProduct {
}
```

A struct is added for target settings. These are only available in the plugin API and currently do not add to the package manifest API. This allows plugins to add metadata to the target that can be consumed by other plugins.

```swift
struct TargetSetting: Sendable {
    var name: String
    var value: [String]
    var condition: BuildSettingCondition?

    static func setting(name: String, value: String, _ condition: BuildSettingCondition? = nil) -> TargetSetting {
    static func setting(name: String, values: [String], _ condition: BuildSettingCondition? = nil) -> TargetSetting {
}
```

Both build products and target settings are added to the `Target` description protocol and all implementations of it. They are available on the current target and all targets in the transitive target dependencies.

```swift
protocol Target {
	...
    var targetSettings: [TargetSetting] { get }
    var buildProducts: [BuildProduct] { get }
}
```

A new concrete implementation of the Target protocol is added for custom targets.

```swift
struct CustomTarget: Target {
    let id: ID
    let name: String
    let directory: Path
    let directoryURL: URL
    let dependencies: [TargetDependency]
    let targetSettings: [TargetSetting]
    let buildProducts: [BuildProduct]
}
```

A struct is added to represent a command condition to be applied to build commands. This currently only supports a list of platforms.

```swift
struct CommandCondition: Sendable {
    /// The applicable platforms for this build command.
    let platforms: [Platform]?

    static func when(platforms: [Platform]) -> CommandCondition {
```

The build command case of `Command` is extended to add the always out of date flag and command conditions:

```swift
extension Command {
    static func buildCommand(
        displayName: String?,
        executable: URL,
        arguments: [CustomStringConvertible],
        environment: [String: CustomStringConvertible] = [:],
        inputFiles: [URL] = [],
        outputFiles: [URL] = [],
        alwaysOutOfDate: Bool = false,
        _ condition: CommandCondition? = nil
    ) -> Command {
```

The target info command is extended to add in the target settings and build products produced by the plugin for the target.

```swift
extension Command {
    case targetInfo(
        cSettings: [CSetting] = [],
        cxxSettings: [CXXSetting] = [],
        targetSettings: [TargetSetting] = [],
        buildProducts: [BuildProduct] = []
    )
```

The `PluginSettings` struct from the package manifest is made available in the plugin API. These values are passed unchanged to the plugin invocation.

```swift
struct PluginSetting {
    var name: String
    var value: [String]
    var condition: BuildSettingCondition?

    static func setting(name: String, value: String, _ condition: BuildSettingCondition? = nil) -> Target.PluginSetting {
    static func setting(name: String, values: [String], _ condition: BuildSettingCondition? = nil) -> Target.PluginSetting {
}
```

A new function is added to the `BuildToolPlugin` protocol to provide access to the plugin settings for the usage of this plugin on the specified target.

```swift
public protocol BuildToolPlugin: Plugin {
    func createBuildCommands(
        context: PluginContext,
        target: Target,
        pluginSettings: [PluginSetting]
    ) async throws -> [Command]
```

The original `createBuildCommands` function remains for backwards compatibility and cases where the plugin has no settings.

### Build variables

Build variables are string fragments available in build command arguments and input and output files. They are denoted by a dollar sign followed by the name of the variable in parentheses, e.g. `”$(TRIPLE)”`. A collection of them is made available, and it is expected that, over time, others may be added in future proposals. They are resolved by the build system depending on the current build request.

- **CONFIGURATION**: The build configuration.
- **TRIPLE**: The compiler triple.
- **SDKROOT**: The directory where the SDK is located. This holds for both Apple SDKs and Swift SDKs.
- **SYSROOT**: The directory where the sysroot, i.e. the base platform include and library files, are located.
- **CLANG_RESOURCE_DIR**: The directory where compiler runtime files are located.
- **SWIFT_RESOURCE_DIR**: The directory where the Swift standard library is located.
- **PRODUCTS_DIR**: The directory where build products are placed.

If a variable is unrecognized, an error diagnostic is presented and the build fails. If a variable is recognized but has an empty value, that value is replaced by the word `none`. This ensures when passed as an argument to a command that the string is always guaranteed to be non-empty.

To help ensure the correct variable names are used in plugins, a struct `BuildVariable` is added to make them more type safe. In addition, static variables are added in extensions to `String` and `URL` to make them available using the dot notation, e.g. `.triple`.

```swift
public struct BuildVariable: CustomStringConvertible {
    public let description: String

    public static let configuration: BuildVariable = .init(description: "$(CONFIGURATION)")
    public static let triple: BuildVariable = .init(description: "$(TRIPLE)")
    public static let sdkroot: BuildVariable = .init(description: "$(SDKROOT)")
    public static let sysroot: BuildVariable = .init(description: "$(SYSROOT)")
    public static let clangResourceDir: BuildVariable = .init(description: "$(CLANG_RESOURCE_DIR)")
    public static let swiftResourceDir: BuildVariable = .init(description: "$(SWIFT_RESOURCE_DIR)")
    public static let buildProductsDir: BuildVariable = .init(description: "$(BUILD_PRODUCTS_DIR)")
}

extension String {
    public static let configuration: String = BuildVariable.configuration.description
    public static let triple: String = BuildVariable.triple.description
}

extension URL {
    public static let sdkroot = URL(string: "file:///\(BuildVariable.sdkroot)")!
    public static let sysroot = URL(string: "file:///\(BuildVariable.sysroot)")!
    public static let clangResourceDir = URL(string: "file:///\(BuildVariable.clangResourceDir)")!
    public static let swiftResourceDir = URL(string: "file:///\(BuildVariable.swiftResourceDir)")!
    public static let buildProductsDir = URL(string: "file:///\(BuildVariable.buildProductsDir)")!
}
```

### Behavior changes

With the addition of plugin-generated settings being added to the Target definition in plugins, it is now required that the plugins be invoked in topological order to ensure these settings are available. Previously the order was not specified.

## Security

Adding power to Swift build tool plugins does make securing these tools even more important. In particular, in sandboxed environments, build plugin tools continue to only allow writes to the plugin output directory. To support allowing plugins to add files to the build products directory, this proposal adds the `BuildProduct` feature which allows plugins to list files in its output directory to be copied over to the build products directory. However, SwiftPM is the subsystem that will do that copy after checks to ensure that these copies do not overwrite files that would be added by other targets and plugins.

## Impact on existing packages

The definitions added to the package manifest and package plugin APIs have availability annotations to ensure they only compile when using the supported version of the Swift toolchain.

## Alternatives considered

At one point we had considered modelling libraries such as SDL as an *external package*. This would allow a consuming package to specify what the package manifest for that package would be if someone had provided one directly in the source. That, however, added too much complexity to how that manifest was specified and how that package ended up being managed in Swift package resolution. It proved much cleaner to treat those libraries as custom targets.

## Future directions

Support url and checksum for custom targets and have SwiftPM download and verify a source distribution file for the target. If the path field of the target is set, it is used as the relative path in the package at which to extract the distribution file. That directory must not have any existing files in it before the extraction. If the target path is not set, the distribution file is extracted into the scratch directory and the path for the target is internally set to the resulting location.

The current plugin API for targets provides build settings for the current build. However, plugins need to be able to run independent of the build. That is why this proposal provides for setting conditions in plugins similar to the package manifest. Plugins should have full access to the build settings for targets they have access to. Currently this proposal limits that to just header search paths as needed by code parsers and generators. This should be expanded to all C, C++, Swift, and linker settings in a future proposal.

Plugin settings are simple name/value pairs along with a build setting condition. In the future, a method for plugins to add Swift definitions to make these more type safe is highly desirable. This would make them equivalent to the build settings on targets. It is not clear at the moment how such definitions could be added to the compile of package manifests since the manifests need to be compiled to find dependencies which would then offer up these definitions. It would require a two pass compilation of the manifest or breaking it up into multiple files.

Command conditions are currently only for platform conditions. This should be expanded to support build configurations as well to match up with build setting conditions.

It may be useful if plugins for custom targets could pull packages from alternative package systems, such as vcpkg, NuGet, maven, and allow custom targets to integrate artifacts from those packages into Swift package builds. This would require network access for plugins which is currently not allowed in sandboxed environments. It would greatly expand access to these ecosystems if we were to find a secure way to allow this access.