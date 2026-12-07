# Custom Targets with Build Tool Plugins

* Proposal: [SE-NNNN](NNNN-custom-targets.md)
* Authors: [Doug Schaefer](https://github.com/dschaefer2)
* Review Manager: TBD
* Status: **Draft**
* Implementation: [swiftlang/swift-package-manager#10789](https://github.com/swiftlang/swift-package-manager/pull/10888)

## Introduction

This proposal continues with the theme of expanding the capabilities of build tool plugins in support of language interoperability and the pursuit of Swift Everywhere. It introduces the concept of custom targets which are targets in Swift packages whose build is fully defined by the build tool plugins it declares in its plugin usages section. To ensure custom targets can produce a wide variety of build artifacts using reusable plugins, the configuration capabilities of plugins are expanded to allow the specification in the package manifest of settings for plugins, and to allow plugins to contribute settings to the target. With this feature, an exciting new era opens for Swift packages where `swift build` just works without having to wrap Swift builds in alternative build systems.

## Motivation

To illustrate the experience we’re hoping to achieve, we turn to the example introduced in https://forums.swift.org/t/pitch-swiftpm-plugin-support-for-multi-language-code-generation/90869. The objective of this example is to integrate the collection of SDL C libraries to produce a cross-platform application from source. To achieve this, we’d like to create three build tool plugins:

1. A plugin that builds the SDL libraries using CMake and integrates the header files and libraries into the Swift package graph.
2. A plugin that addresses OpaquePointers that result from the Swift interface generation from the SDL header files by code generating wrapper types and API notes to ensure the interface to SDL uses those types.
3. A plugin that runs when the SDL application is built using the Android Swift SDK to produce an APK that can be installed onto an Android device.

These plugins open up three major capabilities for Swift packages.

- The ability for SwiftPM to call out to external build systems and have their build artifacts used in Swift package builds.
- The ability for plugins to know more about the Swift build settings while maintaining independence from the build in the same manner as the package manifest.
- The ability for SwiftPM to produce almost any build artifact by integrating the tools that produce those artifacts into the Swift build.

The objective is to provide these capabilities by introduce a small set of additions to the package manifest and package plugin APIs.

## Proposed solution

Let’s dig into the details of the solution by looking at the proposed package manifest and plugins scripts for the swift-sdl example.

### The SDL custom target

The SDL library is represented using the proposed `custom` target.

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

The custom target type instructs SwiftPM not to try and find sources and resources. It is assumed everything the build for the target comes from the directory specified in the `path` setting. In this initial proposal, it is assume that the files needed to build the target are in that path inside the package root made available using a git submodule or vendor into the package.

The build settings, in this case linker settings, on the target are treated as with the other targets. They can have a usage which specified how those settings are propagated to other targets in the graph. In this case we specify the resulting SDL3 library and any other libraries and frameworks that it depends on.

The build for this target is fully driven by the set of plugins listed in the `plugins` section, called plugin usages in SwiftPM. Since these plugins have complex behaviours themselves, it becomes even more important that they be configurable. To provide the best ergonomics those plugins should be configurable from the package manifest itself as a clause in the plugin usage. In our example there are three settings that the `CMakeBuilderPlugin` knows about:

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

The CMake build incorporates three phases: configure, build, and install. These settings configure each of the phases. `cmakeArg` specifies arguments to the cmake command that drives the configure phase. `output` specifies files that are produced as output of the build phase relative to the build output directory inside the plugin output directory. `product` does the same for output of the install phase relative to the install directory inside the plugin output phase.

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

```swift
		return [
            .targetInfo(
                targetSettings: [
                    .setting(name: "cmakePrefixPath", value: installDir.path)
                ],
            )
```

```swift
        let prefixPaths = target.dependencies.flatMap {
            switch $0 {
                case .target(let target):
                    return target.targetSettings.filter({ $0.name == "cmakePrefixPath" }).flatMap(\.value)
                case .product(let product):
                    return product.targets.flatMap {
                        $0.targetSettings.filter({ $0.name == "cmakePrefixPath" }).flatMap(\.value)
                    }
                default:
                    return []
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

Previously, plugins only allowed for the generation of source files that can be consumed by the Swift build. As we expand to allow for the generation of binary files such as libraries, plugins need to know more about the build. For example, the `CMakeBuilderPlugin` needs to know the triple. However plugins are invoked outside the context of the build and the list of commands returned is reused for all builds.

To support passing build arguments other the plugin tools that run the commands, we introduce the concept of build variables. For example, to pass in the triple to the toolchain file generators, the CMakeBuilderPlugin can add the following command:

```swift
            .buildCommand(
                displayName: "CMake Toolchain Generation \(target.name)",
                executable: toolchainGen.url,
                arguments: [
                    "--toolchain-file", toolchainFile.path,
                    "--triple", "$(TRIPLE)",
                ],
                environment: environment,
                outputFiles: [toolchainFile],
                .when(platforms: [.android])
            ),
```

Build variables are denoted by the dollar sign with the name of the variable in parentheses, `$(TRIPLE)`. These variables are replaced by the build system to the real values for the given build request. Build variables can be used in the argument strings, as well as in the URLs for input and output files. For example the install directory used above is specified as:

```swift
        let installDir = context.pluginWorkDirectoryURL.appending(path: "install-$(CONFIGURATION)$(PLATFORM)")
```

The CMakeBuilderPlugin doesn’t track the source files that feed into the CMake build phase. It leaves that to the underlying build system such as Ninja. As such, this command always needs to run. A property `alwaysOutOfDate` is added to the build command to specify it always needs to run. Ninja in particular is very fast at calculating the incremental build.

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

The Swift interface generator for C interop seeks to add type safety for C opaque type structs that the Swift C interop translates to `OpaquePointers`. There are a number of reasons for this but essentially, Swift doesn’t know the size of the struct so can not generate safe code for it. However, a code generator can do a bit better by finding the use of `OpaquePointers` in function interfaces and mapping them to the C function interface that provides that type. We generate a wrapper Swift struct for the OpaquePointer and generate new versions of those function interfaces that wrap and unwrap the pointer. We use API notes to override the mapping of those function interfaces so that we can generate new versions of those using the wrapped types.

The generator parses the C headers for the library we’re binding to as well as running the Swift interface generator to see what it would generate. Both of those need to know more about the build so make use of a few more build variables. The complete list is in the detailed design section.

For the swift Generator to parse the C header files for the library, it needs to know the header path to find them. To assist with that and to give more access to the build settings for a target, the `cSettings`, `cxxSettings`, and `linkerSettings` are added to the Target definition in the Plugin API. To be consistent, those entries are also in the `targetInfo` command so plugins can both read and add to these settings. `swiftSettings` are left to future directions.

### APK builder plugin

The APK builder plugin calls the Android command line tools to package up all the components for an Android app into an apk file that can be deployed to an Android device. It leverages most of the features used by the other two plugins. In addition, since the plugin gathers the shared libraries generated by custom targets (as well as dynamic library products), it needs to know the build products produced by custom targets it depends on. To support that, `buildProducts` are also added to the Target definition in the plugin API.

## Detailed design

This section gathers all the additions mentioned above to describe the changes to the package manifest API as well as the package plugin API.

### Package manifest changes

Plugin manifest changes are made to add in support for custom targets and plugin settings.

Adds a new case to the `Target.TargetType` enum for `custom` representing the custom target.

Adds a static function to handle the subset of Target parameters specific to the custom target. Of note, there is no sources list. The path field points at the root directory of the files needed by the plugins.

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

Adds a struct to represent plugin settings. The settings have a name that is known to the plugin. The settings values are a string array. Build setting conditions can be applied to the plugin settings in the same way as build settings on the target.

```swift
    struct PluginSetting {
        var name: String
        var value: [String]
        var condition: BuildSettingCondition?

        static func setting(name: String, value: String, _ condition: BuildSettingCondition? = nil) -> Target.PluginSetting {
		static func setting(name: String, values: [String], _ condition: BuildSettingCondition? = nil) -> Target.PluginSetting {
    }
```

Adds a case to the PluginUsage enum to cover the case where settings are added to a plugin usage. This simplifies backwards compatibility allowing the new enum to be give an availability package description version.

```swift
    public enum PluginUsage {
        case plugin(name: String, package: String?)
        case pluginWithSettings(name: String, package: String?, settings: [PluginSetting]?)

        static func plugin(name: String, package: String? = nil, settings: [Target.PluginSetting]) -> Target.PluginUsage {
    }
```

### Plugin API changes

Adds a struct to represent a build product. This is a file from the plugin output directory that is to be copied by the build system to the build products directory to be made available to consuming targets. The subdirectory specifies a relative path inside that directory. The build product can also be made conditional as with other build settings.

```swift
struct BuildProduct: Sendable {
    let url: URL
    let subDir: String?
    let condition: BuildSettingCondition?
    
    static func buildProduct(_ url: URL, subDir: String? = nil, _ condition: BuildSettingCondition? = nil) -> BuildProduct {
}
```

Adds a struct for target settings. These are only available in the plugin API and currently do not add to the package manifest API.

```swift
struct TargetSetting: Sendable {
    var name: String
    var value: [String]
    var condition: BuildSettingCondition?

    static func setting(name: String, value: String, _ condition: BuildSettingCondition? = nil) -> TargetSetting {
    static func setting(name: String, values: [String], _ condition: BuildSettingCondition? = nil) -> TargetSetting {
}
```

Both build product and target settings are added to the Target description protocol and all implementations of it. They are available on the current target and all targets in the transitive target dependencies.

```swift
protocol Target {
	...
    var targetSettings: [TargetSetting] { get }
    var buildProducts: [BuildProduct] { get }
}
```

A new implementation of the Target protocol is added for custom targets.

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

Adds a struct to represent a command condition to be applied to build commands. This currently only supports a list of platforms.

```swift
struct CommandCondition: Sendable {
    /// The applicable platforms for this build command.
    let platforms: [Platform]?

    static func when(platforms: [Platform]) -> CommandCondition {
```

The build command Command case is extended to add the always out of date flag and command conditions:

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

The target info command is extended to add in the target settings and build products that are to be added for the target.

```swift
extension Command {
    case targetInfo(
        cSettings: [CSetting] = [],
        cxxSettings: [CXXSetting] = [],
        targetSettings: [TargetSetting] = [],
        buildProducts: [BuildProduct] = []
    )
```

The `PluginSettings` struct from the package manifest is made available in the plugin API.

```swift
struct PluginSetting {
    var name: String
    var value: [String]
    var condition: BuildSettingCondition?

    static func setting(name: String, value: String, _ condition: BuildSettingCondition? = nil) -> Target.PluginSetting {
    static func setting(name: String, values: [String], _ condition: BuildSettingCondition? = nil) -> Target.PluginSetting {
}
```

A new function is added to the `BuildToolPlugin` protocol to pass the plugin settings for this plugin usage to the plugin.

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

Built variables are string fragments available in build command arguments and input and output files. The are denoted by a dollar sign followed by the name of the variable in parentheses, e.g. `”$(TRIPLE)”`. A collection of them is made available and it is expected over time, others may be added in future proposals. They are resolved by the build system dependent on the current build request.

- **CONFIGURATION**: The build configuration.
- **PLATFORM**: The platform.
- **TRIPLE**: The compiler triple.
- **TOOLCHAIN_DIR**: The directory where the Swift toolchain is located.
- **SDKROOT**: The directory where the SDK is located. This holds for both Apple SDKs and Swift SDKs.
- **SYSROOT**: The directory where the sysroot, i.e. the base include and library files, is located.
- **CLANG_RESOURCE_DIR**: The directory where compiler runtime files are located.
- **SWIFT_RESOURCE_DIR**: The directory where the Swift standard library is located.
- **PRODUCTS_DIR**: The directory where build products are placed.

If a variable is unrecognized, a warning diagnostic is presented and the variable is replaced with an empty string.

### Behavior changes

With the addition of plugin generated settings being added to the Target definition in plugins, it is now required that the plugins be invoked in topological order to ensure these settings are available.

## Future directions

Support url and checksum for custom targets and have SwiftPM download and verify a source distribution file for the target. If the path field of the target is set, it is used as a relative path in the package where to extract the distribution file. That directory must not have any existing files in it before the extraction. If the target path is not set, the distribution file is extracted into the scratch directory and the path for the target is internally set to the resulting location.

Add linker and Swift settings to the target info and target definition in the plugin API. It would be more complete to add them now.

Deprecate the existing header and library fields on the plugin API Target structs. Proper setting of these require knowledge of the build requests which the plugin invocation will not have access to in the future.

Add static variable definitions for the strings and URLs referred to by the build variables to improve ergonomics. This may be added to this proposal once we’re firm on what build variables we need.
