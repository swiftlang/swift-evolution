# Ergonomic improvements to the `Cell` types

* Proposal: [SE-NNNN](NNNN-cell-ergonomics.md)
* Authors: [Alejandro Alonso](https://github.com/Azoy), [Doug Gregor](https://github.com/dgregor)
* Review Manager: TBD
* Status: **Awaiting implementation**
* Implementation: [swiftlang/swift#NNNNN](https://github.com/swiftlang/swift/pull/NNNNN)
* Previous Proposal: *if applicable* [SE-XXXX](0556-cell.md)
* Review: ([pitch](https://forums.swift.org/...))

## Summary of changes

This proposal introduces additional APIs to make the `Cell` family of types introduced by [SE-0556](se-0556.md) more ergonomic, particularly when working with spans of `Cells`.

## Motivation

The `Cell` family of types introduced in [SE-0556](se-0556.md) provides a way to describe storage that might be aliased. One of the primary uses of the `Cell` family of types is to represent memory referenced by one of the `Span` or `Ref` types where the underlying point might have aliases that cannot be reasoned about statically, for example because they refer to shared memory or come from C. We expect that types like `Span<MutableCell<Double>>` will become prevalant in Swift when interoperating with the C family of languages. This proposal looks at the uses of cell types within spans and provides additional API to make those types easier to use.

There are several aspects of cells that can cause ergonomic issues:

* A cell is a non-copyable wrapper directly of a value of its wrapped type, and every access to that value must explicitly go through `.value` or `unsafeBorrow`. None of the API or conformances of the value type are available on the cell type.
* A `MutableCell` provides non-mutating set and mutable-borrow accessors, so `Span<MutableCell<T>>` allows mutation of the underlying contents even though `Span` itself does not expose any operations that can mutate its contents.

The impact of the cell design can be seen by comparing the code one would write with and without cells. For example, consider an algorithm that compares the elements in two spans:

```swift
func elementsEqual<E: Equatable>(_ a: Span<E>, _ b: Span<E>) -> Bool {
  guard a.count == b.count else { return false }
  for i in a.indices where a[i] != b[i] { return false }
  return true
}
```

This algorithm works with `Span<Double>` but not `Span<Cell<Double>>`. There are several reasons:

* `Cell<Double>` is not `Copyable`, but `E` is (implicitly) required to be `Copyable`.
* `Cell<Double>` is not `Equatable` even though `Double` is `Equatable`.

The first bullet can be addressed by generalizing the algorithm to support noncopyable elements. Since there are no copies in the implementation, and `Equatable` works with non-copyable types due to [SE-0499](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0499-support-non-copyable-simple-protocols.md), this issue can be addressed merely by adding `where E: ~Copyable`. The second bullet needs something more from `Cell` itself, such as a conditional conformance to `Equatable`.

Mutation is trickier. `Span` itself provides access to immutable elements, whereas `MutableSpan` provides mutation of the elements. With cells, a `Span<MutableCell<T>>` allows mutation of the elements (through the nonmutating `value` property on `MutableCell`). Moreover, the type `MutableSpan<MutableCell<T>>` is unlikely to be used much: forming a `MutableSpan` requires establishing exclusive access to the storage it references. Cell types are explicitly used in places where one *cannot* establish exclusive access due to aliasing, so code will be pushed either to `Span<MutableCell<T>>` (for aliased storage) or `MutableSpan<Cell<T>>` (for non-aliased storage).

Consider a simple algorithm that copies elements from one span to another:

```swift
func copy(_ src: Span<Int>, to dst: inout MutableSpan<Int>) {
  dst.updateAll(copying: src)  // introduced in SE-0558
}
```

The closest equivalent for cells would be:

```swift
func copy(_ src: Span<Cell<Int>>, to dst: Span<MutableCell<Int>>) {
  for i in src.indices {
    dst[i].value = src[i].value
  }
}
```

Even if we give up on unifying these two implementations with a single generic one, the cell-based version is a lot more verbose: there's no bulk-copy API, so the the loop has to be written explicitly. Reading from and assigning into a cell always requires `.value`. 

Code using the `Cell` types is expected to be somewhat more verbose than without them. This proposal seeks to make code with and without `Cell` more similar where possible, but without compromising on memory safety in the presence of aliased storage.

## Proposed solution

We propose conditionally conforming `Cell` and `MutableCell` to various standard
library protocols to help make it more ergonomic and easier to use with generic
algorithms. In doing so, we're also generalizing the `ExpressibleBy*Literal`
protocol definitions to support `~Copyable` and `~Escapable` conformers.

We are also proposing various overloads on `Span<MutableCell<T>>` that add bulk
mutating operations like [SE-0558 Bulk update operations for `MutableSpan` and `MutableRawSpan`](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0519-ref-mutableref-types.md#implicit-dereferencing-or-member-forwarding).

## Detailed design

### Updated `ExpressibleBy*Literal` definitions

All of the current existing protocols in this category are being updated to
support noncopyable and nonescapable conformers.

```swift
public protocol ExpressibleByBooleanLiteral: ~Copyable, ~Escapable {}
public protocol ExpressibleByIntegerLiteral: ~Copyable, ~Escapable {}
public protocol ExpressibleByFloatLiteral: ~Copyable, ~Escapable {}
public protocol ExpressibleByNilLiteral: ~Copyable, ~Escapable {}
public protocol ExpressibleByUnicodeScalarLiteral: ~Copyable, ~Escapable {}
public protocol ExpressibleByExtendedGraphemeClusterLiteral: ~Copyable, ~Escapable {}
public protocol ExpressibleByStringLiteral: ~Copyable, ~Escapable {}
public protocol ExpressibleByArrayLiteral: ~Copyable, ~Escapable {}
public protocol ExpressibleByDictionaryLiteral: ~Copyable, ~Escapable {}
```

### Conditional conformances to various protocols for `Cell` and `MutableCell`

```swift
// We do not implement these conditional conformances for `Cell` because
// initializing one in a native Swift context should be rare, if at all.

extension MutableCell: ExpressibleByBooleanLiteral where Value: ExpressibleByBooleanLiteral & ~Copyable {}
extension MutableCell: ExpressibleByIntegerLiteral where Value: ExpressibleByIntegerLiteral & ~Copyable {}
extension MutableCell: ExpressibleByFloatLiteral where Value: ExpressibleByFloatLiteral & ~Copyable {}
extension MutableCell: ExpressibleByNilLiteral where Value: ExpressibleByNilLiteral & ~Copyable {}
extension MutableCell: ExpressibleByUnicodeScalarLiteral where Value: ExpressibleByUnicodeScalarLiteral & ~Copyable {}

// Note: We don't feel the full set of expressible by conditional conformances
//       are that useful for this type, e.g. string, array, and dictionary.

extension Cell: Equatable where Value: Equatable & Copyable {}
extension Cell: Comparable where Value: Comparable & Copyable {}
extension Cell: Hashable where Value: Hashable & Copyable {}

extension MutableCell: Equatable where Value: Equatable & Copyable {}
extension MutableCell: Comparable where Value: Comparable & Copyable {}
extension MutableCell: Hashable where Value: Hashable & Copyable {}
```

Note that the `Equatable`, `Comparable`, and `Hashable` conformances msut require
that their underlying `Value` conform to `Copyable` to implement the requirements.

Due to aliasing, there can be scenarios where `a == a` does not return true as
the underlying value in the cell can be mutated in between copies. I.e. after
copying the value out of the left hand side `a`, another thread, process, etc.
can update the value at `a` before we can copy the right hand side. The same
is true when comparing, e.g. `a < a`, as well as hashing.

### Mutable operations on `Span<MutableCell<T>>`

```swift
extension Span where Element: ~Copyable {
  /// Exchange the elements at the two given indices.
  ///
  /// - Parameter i: A valid index into this span.
  /// - Parameter j: A valid index into this span.
  public func swapAt<T>(_: Index, _: Index) where Element == MutableCell<T>
  
  /// Exchange the elements at the two given indices.
  ///
  /// This function does not validate `i` or `j`; this is an unsafe operation.
  ///
  /// - Parameter i: A valid index into this span.
  /// - Parameter j: A valid index into this span.
  public func swapAt<T>(
    unchecked: Index,
    unchecked: Index
  ) where Element == MutableCell<T>

  /// Overwrites every element of this span by moving the elements
  /// from the source.
  ///
  /// `source` must have exactly as many initialized elements as this span.
  /// When this function returns, `source` is empty, and its memory has been
  /// returned to the uninitialized state.
  ///
  /// - Parameter source: The elements to move into this span.
  public func updateAll<T: ~Copyable>(
    moving: inout OutputSpan<T>
  ) where Element == MutableCell<T>

  /// Overwrites every element within a range of indices by moving
  /// the elements from the source.
  ///
  /// `source` must have exactly as many initialized elements as `subrange`.
  /// When this function returns, `source` is empty, and its memory has been
  /// returned to the uninitialized state.
  ///
  /// - Parameters:
  ///   - subrange: A valid range of indices. Every index in this range
  ///      must be within the bounds of this `MutableSpan`.
  ///   - source: The elements to move into `subrange`.
  public func updateSubrange<T: ~Copyable>(
    _: Range<Index>,
    moving: inout OutputSpan<T>
  ) where Element == MutableCell<T>

  public func updateSubrange<T: ~Copyable>(
    _: some RangeExpression<Index>,
    moving: inout OutputSpan<T>
  ) where Element == MutableCell<T>

  public func updateSubrange<T: ~Copyable>(
    _: UnboundedRange,
    moving: inout OutputSpan<T>
  ) where Element == MutableCell<T>
}

extension Span where Element: Copyable {
  /// Overwrites every element of this span with the given value.
  ///
  /// - Parameter repeatedValue: The value to set for every element.
  public func updateAll<T>(
    repeating: consuming T
  ) where Element == MutableCell<T>

  /// Overwrites every element within a range of indices with the given value.
  ///
  /// - Parameters:
  ///   - subrange: A valid range of indices. Every index in this range
  ///      must be within the bounds of this `MutableSpan`.
  ///   - repeatedValue: The value to set for every element in `subrange`.
  public func updateSubrange<T>(
    _: Range<Index>,
    repeating: consuming T
  ) where Element == MutableCell<T>

  public func updateSubrange<T>(
    _: some RangeExpression<Index>,
    repeating: consuming T
  ) where Element == MutableCell<T>

  public func updateSubrange<T>(
    _: UnboundedRange,
    repeating: consuming T
  ) where Element == MutableCell<T>

  /// Overwrites every element of this span by copying the elements
  /// of the source.
  ///
  /// `source` must have exactly as many elements as this span.
  ///
  /// - Note: When `Element: BitwiseCopyable`, this function lowers
  ///     to LLVM's `memcpy` primitive.
  ///
  /// - Parameter source: The elements to copy into this span.
  public func updateAll<T>(
    copying: Span<T>
  ) where Element == MutableCell<T>

  /// Overwrites every element of this span by copying the elements
  /// of the source.
  ///
  /// `source` must have exactly as many elements as this span.
  ///
  /// - Note: When `Element: BitwiseCopyable`, this function lowers
  ///     to LLVM's `memcpy` primitive.
  ///
  /// - Parameter source: The elements to copy into this span.
  public func updateAll<T>(
    copying: Span<Cell<T>>
  ) where Element == MutableCell<T>

  /// Overwrites every element of this span by copying the elements
  /// of the source.
  ///
  /// `source` must have exactly as many elements as this span.
  ///
  /// - Note: When `Element: BitwiseCopyable`, this function lowers
  ///     to LLVM's `memcpy` primitive.
  ///
  /// - Parameter source: The elements to copy into this span.
  public func updateAll<T>(
    copying: Span<MutableCell<T>>
  ) where Element == MutableCell<T>

  /// Overwrites every element within a range of indices by copying
  /// the elements of the source.
  ///
  /// `source` must have exactly as many elements as `subrange`.
  ///
  /// - Parameters:
  ///   - subrange: A valid range of indices. Every index in this range
  ///      must be within the bounds of this `MutableSpan`.
  ///   - source: The elements to copy into `subrange`.
  public func updateSubrange<T>(
    _: Range<Index>,
    copying: Span<T>
  ) where Element == MutableCell<T>

  public func updateSubrange<T>(
    _: some RangeExpression<Index>,
    copying: Span<T>
  ) where Element == MutableCell<T>

  public func updateSubrange<T>(
    _: UnboundedRange,
    copying: Span<T>
  ) where Element == MutableCell<T>

  /// Overwrites elements of this span, starting at an index, by copying
  /// every element of the source.
  ///
  /// `source` must not have more elements than fit between `index` and
  /// the end of this span. If it has fewer, the remaining elements of
  /// this span are unchanged.
  ///
  /// If reading from `source` throws an error, the elements copied before
  /// the error occurred remain in this span, and `index` is updated to
  /// the index after the last element updated before the error.
  ///
  /// - Parameters:
  ///   - index: The index at which to start copying. It must be a valid
  ///      index of this span, or equal to its `count`. On return, it is
  ///      updated to the index after the last element updated.
  ///   - source: The elements to copy into this span.
  /// - Throws: Any error thrown while reading from `source`.
  public func updateElements<T, I: Iterable & ~Copyable & ~Escapable>(
    startingAt: inout Index,
    copyingAll: borrowing I
  ) throws(I.Failure) where Element == MutableCell<T>, I.Element == T

  /// Overwrites elements of this span, starting at an index, by copying
  /// every element of the source.
  ///
  /// `source` must not have more elements than fit between `index` and
  /// the end of this span. If it has fewer, the remaining elements of
  /// this span are unchanged.
  ///
  /// - Parameters:
  ///   - index: The index at which to start copying. It must be a valid
  ///      index of this span, or equal to its `count`.
  ///   - source: The elements to copy into this span.
  /// - Returns: The index after the last element updated.
  public func updateElements<T, I: Iterable & ~Copyable & ~Escapable>(
    startingAt: Index,
    copyingAll: borrowing I
  ) -> Index where Element == MutableCell<T>, I.Element == T, I.Failure == Never

  /// Overwrites elements of this span, starting at an index, by copying
  /// elements from an iterator.
  ///
  /// Copying stops as soon as `source` has provided all its elements,
  /// or the end of this span is reached, whichever comes first.
  ///
  /// If reading from `source` throws an error, the elements copied before
  /// the error occurred remain in this span, and `index` is updated to
  /// the index after the last element updated before the error.
  ///
  /// - Parameters:
  ///   - index: The index at which to start copying. It must be a valid
  ///      index of this span, or equal to its `count`. On return, it is
  ///      updated to the index after the last element updated.
  ///   - source: An iterator over the elements to copy into this span.
  ///      On normal return, it is positioned after the last element copied.
  /// - Throws: Any error thrown while reading from `source`.
  public func updateElements<
    T, I: BorrowingIteratorProtocol & ~Copyable & ~Escapable
  >(
    startingAt: inout Index,
    copyingFrom: borrowing I
  ) throws(I.Failure) where Element == MutableCell<T>, I.Element == T
}
```

### Raw variants for `MutableCell<UInt8>`

```swift
extension Span<MutableCell<UInt8>> {
  /// Overwrites every byte of this span by moving the bytes from the source.
  ///
  /// `source` must have exactly as many initialized bytes as this span.
  /// When this function returns, `source` is empty, and its memory has been
  /// returned to the uninitialized state.
  ///
  /// - Parameter source: The bytes to move into this span.
  public func updateAll(moving: inout OutputRawSpan)

  /// Overwrites every byte within a range of offsets by moving
  /// the bytes from the source.
  ///
  /// `source` must have exactly as many initialized bytes as `subrange`.
  /// When this function returns, `source` is empty, and its memory has been
  /// returned to the uninitialized state.
  ///
  /// - Parameters:
  ///   - subrange: A valid range of offsets. Every offset in this range
  ///      must be within the bounds of this `MutableRawSpan`.
  ///   - source: The bytes to move into `subrange`.
  public func updateSubrange(
    _: Range<Index>,
    moving: inout OutputRawSpan
  )

  public func updateSubrange(
    _: some RangeExpression<Index>,
    moving: inout OutputRawSpan
  )

  public func updateSubrange(
    _: UnboundedRange,
    moving: inout OutputRawSpan
  )


  /// Overwrites every byte of this span by copying the bytes of the source.
  ///
  /// `source` must have exactly as many bytes as this span.
  ///
  /// - Parameter source: The bytes to copy into this span.
  public func updateAll(copying: RawSpan)

  /// Overwrites every byte within a range of offsets by copying
  /// the bytes of the source.
  ///
  /// `source` must have exactly as many bytes as `subrange`.
  ///
  /// - Parameters:
  ///   - subrange: A valid range of offsets. Every offset in this range
  ///      must be within the bounds of this `MutableRawSpan`.
  ///   - source: The bytes to copy into `subrange`.
  public func updateSubrange(_: Range<Index>, copying: RawSpan)
  public func updateSubrange(_: some RangeExpression<Index>, copying: RawSpan)
  public func updateSubrange(_: UnboundedRange, copying: RawSpan)
}
```

These overloads allow sources to be our `RawSpan` and `OutputRawSpan` to make it
easier when dealing with `Span<MutableCell<UInt8>>`.

## Source compatibility

The relaxing of the requirements on the expressible protocols are completely
source compatible and the additions to the cell conformances and span operations
are compatible as well, since at the time of proposing this, `Cell` has not been
merged yet.

## ABI compatibility

The existing standard library ABI is compatible. No breaking changes.

## Implications on adoption

The `ExpressibleBy*Literal` protocol generalizations are always available, but
the conditional conformances from `*Cell` to any of the protocols it has listed
require a runtime that first introduced these conditional conformances. While
`*Cell` is back deployed to earlier Swift versions, the protocols themselves
are not.

All of the `Span` overloads when `Element == MutableCell<T>` have the same
availability as `*Cell` however far back it back deploys.

## Future directions

### Improve ergonomics for `Ref<*Cell<T>>`

Much of this proposal is helping to improve the ergonomics for `Span<*Cell<T>>`,
but `Ref<*Cell<T>>` is another big use case with some sore spots. Right now,
you need to do something like `ref.value.value.method()` to call a `method` on
`T` from within a `Ref<*Cell<T>>`. The outer `.value` is to access the `*Cell<T>`
inside the ref, and the innner `.value` is to access the `T` from inside the cell.

We know we can eliminate the outer `.value` as this was a stated future direction
in the [`Ref`/`MutableRef` proposal here](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0519-ref-mutableref-types.md#implicit-dereferencing-or-member-forwarding).

Getting rid of the inner `.value` is a much tricker situation. It's important
that copies are more explicit considering the value in a `Cell` may have
non-trivial copy semantics, e.g. a C++ class with custom copy constructor. A
potential `Deref` protocol doesn't really help us here because grabbing a reference
to the value in the `Cell` is _unsafe_, unlike something in a `UniqueBox` which
guarantees the value isn't aliased by other parts of the program.

## Alternatives considered

### `AliasedSpan` and `AliasedMutableSpan`

An alternative to the span overloads when the `Element == MutableCell<T>` is to
have dedicated span types for this functionality. However, we know we want `Cell`
and `MutableCell` for other purposes, so `Span<*Cell<T>>` has to work correctly
regardless. We would need to copy the mutating operations on either `Span<*Cell<T>>`
or `AliasedMutableSpan<T>`. We don't gain the benefit of not having to copy
these operations with dedicated types, and adding new span types creates a row
in the span family matrix already.

### Custom subscript for `Span<*Cell<T>>`

We could add a special subscript overload to `Span` for cell elements to help
sidestep having to write `.value` after every subscript access.

```swift
extension Span where Element: ~Copyable {
  public subscript<T>(position: Index) -> T where Element == Cell<T> {
    get
    set
  }
}
```

The above would allow for callsites to look something like the following:

```swift
func foo(x: Span<MutableCell<CXXClass>>) {
  x[2].method()
}
```

Which would perform an implicit `.value` call on the `MutableCell` to be able to
perform the `method()` call.

While this does look pretty desirable especially for ergonomics, we actually would
want to drop back down the `borrow` accessor on `Span` that returns the `MutableCell<T>`
when calling methods on the cell itself (such as `withUnsafeMutablePointer`). It
feels pretty difficult to get that specific overload unless we prepended this
special subscript with a different name.

## Acknowledgments

I would like to acknowledge Steve Canon, Ben Cohen, John McCall, and Ravi
Kandhadai Madhavan.
