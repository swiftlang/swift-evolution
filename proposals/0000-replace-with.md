# Rename `Disconnected.exchange(newValue:)` to `replace(with:)`

* Proposal: [SE-NNNN](NNNN-replace-with.md)
* Authors: [John McCall](https://github.com/rjmccall)
* Review Manager: TBD
* Status: **Awaiting implementation**
* Implementation: TBD
* Review: ([pitch](https://forums.swift.org/...))

## Summary of changes

Renames the `exchange(newValue:)` method on `Disconnected` to `replace(with:)`.
The signature and constraints are otherwise the same.

## Motivation

[SE-0538][] introduced the `Disconnected` type along with various methods.
One of those methods is `exchange(newValue:)`:

```swift
/// Replaces the wrapped value with a new value and returns the previous
/// one.
///
/// `newValue` is required to be in a disconnected region. The previously
/// stored value is returned and is in a disconnected region:
@discardableResult
public mutating func exchange(
    newValue: consuming sending Value
) -> sending Value
```

The name may have been inspired by a similar method in [SE-0410][]'s `Atomic` type:

```swift
/// Atomically sets the current value to `desired` and returns the original
/// value, applying the specified memory ordering.
public borrowing func exchange(
  _ desired: consuming Value, 
  ordering: AtomicUpdateOrdering
) -> Value
```

However, even ignoring the memory ordering parameter, these names differ by the argument label: `exchange(newValue:)` vs. `exchange(_:)`.

During the review of [SE-0556][]'s `MutableCell`, it was noted that it offered a similar method with yet another name:

```swift
/// Replaces the value in the cell to the given new value and returns the old
/// value.
@discardableResult
public func replace(with newValue: consuming Value) -> Value
```

Swift should not have three different names for this operation.

The atomic method is clearly different from the others.
"Exchange" is a term of art in atomic APIs and correctly reflects the atomicity of the low-level operation.
This method is also unique in not being `@discardableResult`, since clients that don't want the result should generally just call `store` rather than `exchange`.
We do not propose changing this API.

For the others, `replace(with:)` seems like the better name.
It reads more naturally in English, especially when the result is ignored, which is likely for both of these types because there is no corresponding store-only operation.
`newValue:` also doesn't really satisfy Swift's standard rules for argument labels.

`Disconnected` hasn't yet been released, so it's not too late to change this method name.

## Proposed solution

Rename `Disconnected`'s `exchange(newValue:)` method to `replace(with:)`.

## Source compatibility

This is a change to an unreleased API, so it's still additive with respect to the latest release.
As a result, there shouldn't be any existing users of `exchange(newValue:)` to break.
However, it might be polite to explicitly declare it as unavailable, in case someone is just reading [SE-0538][] as written.
We can make sure that it includes a note that it's been renamed to `replace(with:)`.

## ABI compatibility

There are no ABI compatibility concerns because the function is not yet released and is implemented as `@export(implementation)` anyway.

## Acknowledgments

Thanks to Keith Bauer for pointing out the inconsistency in the [SE-0556 review](https://forums.swift.org/t/se-0556-cell-constcell-and-volatile/89988/66).

[SE-0538]: https://github.com/swiftlang/swift-evolution/blob/main/proposals/0538-disconnected.md
[SE-0410]: https://github.com/swiftlang/swift-evolution/blob/main/proposals/0410-atomics.md
[SE-0556]: https://github.com/swiftlang/swift-evolution/blob/main/proposals/0556-cell.md
