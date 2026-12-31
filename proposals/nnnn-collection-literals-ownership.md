# Ownership for Collection Literals

* Proposal: [SE-NNNN](NNNN-collection-literals-ownership.md)
* Authors: [Doug Gregor](https://github.com/DougGregor)
* Review Manager: TBD
* Status: **Awaiting review**
* Implementation: [swiftlang/swift#95908](https://github.com/swiftlang/swift/pull/95908)
* Experimental Feature Flag: `CollectionLiteralsWithOwnership`
* Review: ([pitch](https://forums.swift.org/t/pitch-generalizing-array-dictionary-literals-to-work-with-ownership/92117))

## Summary of changes

This proposal introduces new collection-literal protocols alongside `ExpressibleByArrayLiteral` and `ExpressibleByDictionaryLiteral` that enable collection literals with non-copyable and non-escapable types.  It also extends standard library types such as `Span` and `UniqueArray` to conform to these new protocols, so they can be used with array and dictionary-literal syntax.

## Motivation

Array and dictionary literals are useful for constructing one-off values of various collection types, including arrays, sets, dictionaries, and option sets. The language syntax used for them is extensible: any type can conform to the [`ExpressibleByArrayLiteral`](https://docs.swift.org/latest/documentation/swift/expressiblebyarrayliteral) or [`ExpressibleByDictionaryLiteral`](https://docs.swift.org/latest/documentation/swift/expressiblebydictionaryliteral/) protocols to enable the corresponding syntax. For example,

```swift
extension MyByteArray: ExpressibleByArrayLiteral {
  init(arrayLiteral: UInt8...) { ... }
}

let bytes: MyByteArray = [0x17, 0x42]      // implicitly calls MyByteArray(arrayLiteral: 0x17, 0x42)
```

These protocols were designed long before the introduction of non-copyable and non-escapable types, and make some assumptions that don't work with newer types like `UniqueArray` (which can store non-copyable elements) or `Span` (which doesn't own its storage ) that we would like to use with collection-literal syntax. Additionally, the use of variadic parameters (`...`) means that an instance of `Array` will always be created to store the intermediate array literal. If it's not optimized away, that can mean additional copies and heap traffic, as well as prohibiting non-copyable element types.

## Proposed solution

This proposal introduces a new set of collection-literal protocols that make it possible for non-copyable and non-escapable types to work with collection literals. There are two new kinds of protocols:

* A *consuming* protocol where each of the elements in the literal are provided one-by-one to initialize the collection. No temporary storage is created for the collection literal itself. The new protocols `ExpressibleByConsumingArrayLiteral` and `ExpressibleByConsumingDictionaryLiteral` provide this ability, and standard library types like `UniqueArray`, `Set`, and `Dictionary` will conform to them.
* A *borrowing* protocol where the elements in the literal are placed into contiguous, temporary storage and the collection is initialized with a span referencing those elements. The new protocol `ExpressibleByBorrowingArrayLiteral` provides this ability, and the standard library types `Span` and `RawSpan` conform to it.

Once the protocols have been introduced and adopted in the standard library, it becomes possible to use collection literals in new places:

```swift
var a: UniqueArray = [1, 2, 3, 4, 5]
acceptsRawSpan([0x17, 0x42])
```

Additionally, some existing types that support collection literals may currently introduce an extraneous heap allocation of a temporary `Array`. For example, creating a `Set` from an array literal will first form an `Array`, then build a set out of it, copying the elements an extra time:  

```swift
var options: Set<Option> = [.a, .b, .c]
```

In such cases, the Swift compiler will prefer to use the consuming protocol (`ExpressibleByConsumingArrayLiteral`) to avoid the extra allocation.

The following standard library types will gain support for collection literals using this functionality:

* `Span<T>` will support initialization from an array literal whose elements are of type `T`.
* `RawSpan` will support initialization from an array literal whose elements are of type `UInt8`.
* `UniqueArray<T>` will support initialization from an array literal whose elements are of type `T`.

In addition, several standard library types will adopt the newer collection-literal protocols as a performance optimization, including `Set`, `Dictionary`, the `SIMD` types, and all option sets.

## Detailed design

### `ExpressibleBy*ArrayLiteral` protocol hierarchy

For array literals, the existing `ExpressibleByArrayLiteral` protocol is augmented with new consuming and borrowing protocols, as well as a common "base" protocol.

#### Base protocol

A new protocol, `ExpressibleByAnyArrayLiteral`, serves as a common base protocol for all of the `ExpressibleBy*ArrayLiteral` protocols. It defines only an associated type:

```swift
public protocol ExpressibleByAnyArrayLiteral: ~Escapable, ~Copyable {
  /// The type of the elements of an array literal.
  associatedtype ArrayLiteralElement: ~Copyable
}
```

This protocol is mostly of use to the compiler: it provides a common base protocol against which to type-check array literal expressions. Once the concrete type of the array literal is known, one of the more-specific protocols (`ExpressibleByConsumingArrayLiteral`, `ExpressibleByBorrowingArrayLiteral`, or the original `ExpressibleByArrayLiteral`) will be used to actually form the instance from the array literal. Attempting to form an array literal with a type that conforms to `ExpressibleByAnyArrayLiteral` but neither of those other three protocols, is an error.

#### Consuming protocol

A new protocol, `ExpressibleByConsumingArrayLiteral`, includes an initializer that will be fed each element of the array literal one-by-one:

```swift
public protocol ExpressibleByConsumingArrayLiteral: ExpressibleByAnyArrayLiteral, ~Copyable {
  /// Creates an instance formed by consuming the elements of an array literal
  /// one at a time.
  ///
  /// - Parameters:
  ///   - capacity: The number of elements in an array literal. The `append`
  ///   operation passed to the `initializer` will be this many times, unless
  ///   interrupted by a thrown error (of type `E`) while evaluating one of the
  ///   elements.
  ///   - initializer: An initializer function that will feed the array literal
  ///   elements into the provided `append` function one-by-one.
  init<E: Error>(
    arrayLiteralCapacity capacity: Int,
    initializingByAppendingWith initializer: @once (
      _ append: (consuming ArrayLiteralElement) -> Void
    ) throws(E) -> Void
  ) throws(E)
}

```

As the comment states, the `capacity` is the number of elements that will be provided. The `initializer` parameter is a function provided by the compiler that will feed the elements of the array literal into the `append` function one-by-one. As an example, here is how `UniqueArray` could conform to this protocol:

```swift
extension UniqueArray: ExpressibleByConsumingArrayLiteral where Element: ~Copyable {
  init<E: Error>(
    arrayLiteralCapacity capacity: Int,
    initializingByAppendingWith initializer: @once (
      _ append: (consuming Element) -> Void
    ) throws(E) -> Void
  ) throws(E) {
    self.init(capacity: capacity)
    try initializer { element in
      self.append(element)
    }
  }
}
```

When initializing a `UniqueArray` with an array literal `[f(), g()]`, this will effectively end up with the following series of calls:

```swift
self.init(capacity: 2)
self.append(f())
self.append(g())
```

The error type `E` is used to propagate errors from the evaluation of array literal elements (e.g., if `f()` or `g()` throws) out of the collection's initializer, unwinding any partial initialization. Without it, either array literals would not be able to throw errors (which would be a regression in behavior) or the elements of the array literal would have to be evaluated up-front and moved into temporary storage, causing extraneous copies.

#### Borrowing protocol

A new protocol, `ExpressibleByBorrowingArrayLiteral`, includes an initializer that will be provided with a span referencing storage containing the elements in the array literal:

```swift
public protocol ExpressibleByBorrowingArrayLiteral: ExpressibleByAnyArrayLiteral, ~Escapable, ~Copyable {
  /// Creates an instance initialized with the given elements.
  @_lifetime(copy elements)
  init(arrayLiteralElements elements: Span<ArrayLiteralElement>)
}
```

This protocol is mostly useful for making `Span` itself support array literals, e.g.,

```swift
let numbers: Span = [1, 1, 2, 3, 5, 8, 13]
```

The compiler will synthesize storage containing the elements from the array literal, and provide a span into it. It's conceptually equivalent to forming an `InlineArray` and taking a span into that:

```swift
let numbers: Span = [1, 1, 2, 3, 5, 8, 13]
// equivalent to
let numbers: Span = ([1, 1, 2, 3, 5, 8, 13] as InlineArray).span
```

#### Reparenting and generalizing `ExpressibleByArrayLiteral`

The existing `ExpressibleByArrayLiteral` protocol will now inherit from `ExpressibleByAnyArrayLiteral`:

```swift
public protocol ExpressibleByArrayLiteral: ExpressibleByAnyArrayLiteral & ~Copyable where Self.ArrayLiteralElement: Copyable {
  /// Creates an instance initialized with the given elements.
  init(arrayLiteral elements: ArrayLiteralElement...)
}
```

Additionally, `ExpressibleByArrayLiteral` will allow non-copyable `Self` types. No aspect of the existing protocol requires `Self` to be `Copyable`, so this is ABI- and source-compatible.

Note that the `ArrayLiteralElement` type must remain `Copyable`, because the variadic parameter (`ArrayLiteralElement...`) implies the formation of `Array<ArrayLiteralElement>`, and `Array` requires that it's element by `Copyable`.

### `ExpressibleBy*DictionaryLiteral` protocol hierarchy

#### Base protocol

A new protocol, `ExpressibleByAnyDictionaryLiteral`, serves as a common base protocol for all of the `ExpressibleBy*DictionaryLiteral` protocols. It defines only an associated type:

```swift
public protocol ExpressibleByAnyDictionaryLiteral: ~Escapable, ~Copyable {
  /// The key type of a dictionary literal.
  associatedtype Key: ~Copyable
  /// The value type of a dictionary literal.
  associatedtype Value: ~Copyable
}

```

This protocol is mostly of use to the compiler: it provides a common base protocol against which to type-check dictionary literal expressions. Once the concrete type of the dictionary literal is known, one of the more-specific protocols (`ExpressibleByConsumingDictionaryLiteral` or the original `ExpressibleByDictionaryLiteral`) will be used to actually form the instance from the dictionary literal. Attempting to form a dictionary literal with a type that conforms to `ExpressibleByAnydictionaryLiteral` but neither of those other protocols, is an error.

#### Consuming protocol

A new protocol, `ExpressibleByConsumingDictionaryLiteral`, includes an initializer that will be fed each key/value pair of the dictionary literal one-by-one:

```swift
public protocol ExpressibleByConsumingDictionaryLiteral:
    ExpressibleByAnyDictionaryLiteral, ~Copyable {
  /// Creates an instance formed by consuming the key-value pairs of a
  /// dictionary literal one at a time.
  ///
  /// - Parameters:
  ///   - capacity: The number of key-value pairs in a dictionary literal. The
  ///   `append` operation passed to the `initializer` will be called this many
  ///   times, unless interrupted by a thrown error (of type `E`) while
  ///   evaluating one of the keys or values.
  ///   - initializer: An initializer function that will feed the key-value
  ///   pairs of the dictionary literal into the provided `append` function
  ///   one-by-one.
  init<E: Error>(
    dictionaryLiteralCapacity capacity: Int,
    initializingByAppendingWith initializer: @once (
      _ append: (consuming Key, consuming Value) -> Void
    ) throws(E) -> Void
  ) throws(E)
}

```

This protocol follows the same design as its array counterpart, `ExpressibleByConsumingArrayLiteral`, albeit with the `append` operation consuming both a `Key` and a `Value`.

#### Reparenting and generalizing `ExpressibleByDictionaryLiteral`

The existing `ExpressibleByDictionaryLiteral` protocol will now inherit from `ExpressibleByAnyDictionaryLiteral`:

```swift
public protocol ExpressibleByDictionaryLiteral: ExpressibleByAnyDictionaryLiteral & ~Copyable where Self.Key: Copyable, Self.Value: Copyable {
  /// Creates an instance initialized with the given key-value pairs.
  init(dictionaryLiteral elements: (Key, Value)...)
}
```

Additionally, `ExpressibleByDictionaryLiteral` will allow non-copyable `Self` types. No aspect of the existing protocol requires `Self` to be `Copyable`, so this is ABI- and source-compatible.

Note that the `Key` and `Value` types must remain `Copyable`, because the variadic parameter (`(Key, Value)...`) implies the formation of `Array<(Key, Value)>`, and `Array` requires that it's element by `Copyable`.

### Selecting the appropriate conformance

A given type may conform to several of the collection literal protocols. When the type checker has determined that a collection literal will have a particular type (based on the fact that it conforms to the corresponding `ExpressiblyByAny*Literal` protocol), it will then try each of the protocols in the following order:

* The *consuming* version (`ExpressibleByConsuming(Array|Dictionary)Literal`).
* The *borrowing* version (`ExpressibleByBorrowingArrayLiteral`).
* The original version (`ExpressibleBy(Array|Dictionary)Literal`).

The consuming version of the operation is preferred when it is applicable because it is generally most efficient: there is no intermediate storage for the elements of the literal, so the data structure can be initialized in-place. The borrowing version is next: it avoids heap allocation (for the temporary array), but data structures that use it might have to copy the elements if they aren't going to borrow them. Finally, the original versions of the collection literal protocols will be chosen as a fallback to maintain source compatibility.

There are several reasons why a particular collection-literal protocol might not be applicable for a particular type:

* **Conformance**: the type might not conform to that particular protocol.

* **Availability**: the initializer that satisfies the protocol requirement (e.g., `init(arrayLiteralCapacity:initializingByAppendingWith:)`) might not be available where the collection literal is being used. For example, because it was introduced in a newer OS version than the deployment target of the code using it. Note that this depends on the availability of the initializer, not the conformance, which allows for much more extensive back-deployment.

* **Asynchronous code in the elements**: the consuming versions of the protocols (`ExpressibleByConsuming(Array|Dictionary)Literal`) move the computation of the literal elements into a synchronous closure. Therefore, those literal elements cannot involve any asynchronous operations, because the closure cannot `await` them. For example:

  ```swift
  struct FileHandle: ~Copyable {
    init(filename: String) async throws { ... }
  }
  
  let files: UniqueArray<FileHandle> = try await [ 
    FileHandle(filename: "a.txt"), FileHandle(filename: "b.txt")
  ] // error: cannot use consuming protocol with asynchronous elements
  ```

### Adoption in the standard library

There are a number of types in the standard library that will add conformances to the new collection-literal protocols. There are also a few existing protocols that will get implementations of the new protocol requirements so that types outside of the standard library can opt in to the new collection-literal initialization patterns just be adding a conformance to the appropriate type.

Except where noted, the availability of the newly-added initializers will match that of the type itself, while the conformances will have the same availability as the protocols introduced by this proposal. This means that the new initializers can also be used in back-deployed code for collection literal initialization, even though the conformances (in general) cannot be.

#### `UniqueArray`

The `UniqueArray` type will provide consuming initialization from array literals:

```swift
extension UniqueArray: ExpressibleByConsumingArrayLiteral where Element: ~Copyable {
  public init<E: Error>(
    arrayLiteralCapacity capacity: Int,
    initializingByAppendingWith initializer: @once (
      _ append: (consuming Element) -> Void
    ) throws(E) -> Void
  ) throws(E)
}
```

#### `Span` and `RawSpan`

The `Span` and `RawSpan` types will provide borrowing initialization from array literals:

```swift
extension Span: ExpressibleByBorrowingArrayLiteral where Element: ~Copyable {
  public typealias ArrayLiteralElement = Element
  
  @_lifetime(copy elements)
  public init(arrayLiteralElements elements: Span<Element>)
}

extension RawSpan: ExpressibleByBorrowingArrayLiteral {
  public typealias ArrayLiteralElement = UInt8

  @_lifetime(copy elements)
  public init(arrayLiteralElements elements: Span<UInt8>)
}
```

#### `InlineArray`

The `InlineArray` type already supports [array literal initialization](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0453-vector.md#literal-initialization) with specific logic. This proposal introduces a conformance to `ExpressibleByConsumingArrayLiteral` to implement that array literal initialization on top of the new protocols:

```swift
extension InlineArray: ExpressibleByConsumingArrayLiteral
  where Element: ~Copyable {}

extension InlineArray where Element: ~Copyable {
  /// Creates an inline array from the elements of an array literal.
  ///
  /// - Precondition: `capacity` must be the number of elements in the array
  ///   type, and `initializer` must call `append` exactly that many times.
  ///
  /// - Parameters:
  ///   - capacity: The number of elements in the array literal.
  ///   - initializer: A function that passes the elements of the array
  ///     literal, in order, to the provided `append` function.
  public init<E: Error>(
    arrayLiteralCapacity capacity: Int,
    initializingByAppendingWith initializer: @once (
      _ append: (consuming Element) -> Void
    ) throws(E) -> Void
  ) throws(E)
}
```

Note that the aforementioned array literal initialization is still used when there are asynchronous elements in the array literal, to maintain source compatibility.

#### `Set` and `Dictionary`

The `Set` and `Dictionary` types gain conformances to the consuming initialization form for their corresponding literal type. These conformances eliminate the need for constructing an intermediate array as part of initialization from a collection literal, which improves performance. There is no functionality change, however.

```swift
extension Set: ExpressibleByConsumingArrayLiteral {
  /// Creates a set containing the elements of an array literal, without
  /// creating an intermediate array.
  ///
  /// Do not call this initializer directly. It is used by the compiler when
  /// you use an array literal.
  ///
  /// - Note: If the array literal contains duplicate elements, only the
  ///   first occurrence is kept, and subsequent duplicates are ignored.
  ///
  /// - Parameters:
  ///   - capacity: The number of elements in the array literal. The new set
  ///     reserves space for this many elements.
  ///   - initializer: A function that passes the elements of the array
  ///     literal, in order, to the provided `append` function.
  public init<E: Error>(
    arrayLiteralCapacity capacity: Int,
    initializingByAppendingWith initializer: @once (
      _ append: (consuming Element) -> Void
    ) throws(E) -> Void
  ) throws(E)
}

extension Dictionary: ExpressibleByConsumingDictionaryLiteral {
  /// Creates a dictionary containing the key-value pairs of a dictionary
  /// literal, without creating an intermediate array.
  ///
  /// Do not call this initializer directly. It is used by the compiler when
  /// you use a dictionary literal.
  ///
  /// - Parameters:
  ///   - capacity: The number of key-value pairs in the dictionary literal.
  ///     The new dictionary reserves space for this many key-value pairs.
  ///   - initializer: A function that passes the keys and values of the
  ///     dictionary literal, in order, to the provided `append` function.
  ///     Each key must be unique.
  public init<E: Error>(
    dictionaryLiteralCapacity capacity: Int,
    initializingByAppendingWith initializer: @once (
      _ append: (consuming Key, consuming Value) -> Void
    ) throws(E) -> Void
  ) throws(E)
}
```

#### `SIMD` and `SIMDMask`

The `SIMD` protocol is reparented to also inherit from `ExpressibleByConsumingArrayLiteral` while retaining its `ExpressibleByArrayLiteral` conformance:

```swift
public protocol SIMD<Scalar>:
  SIMDStorage,
  Codable,
  Hashable,
  CustomStringConvertible,
  ExpressibleByArrayLiteral,
  ExpressibleByConsumingArrayLiteral
{
  /// The mask type resulting from pointwise comparisons of this vector type.
  associatedtype MaskStorage: SIMD
    where MaskStorage.Scalar: FixedWidthInteger & SignedInteger
}
```

An efficient default implementation of the `init(arrayLiteralCapacity:initializingByAppendingWith:)` initializer is provided that avoids the intermediate array.

```swift
extension SIMD where ArrayLiteralElement == Scalar {
  /// Creates a vector from the elements of an array literal, without creating
  /// an intermediate array.
  ///
  /// - Precondition: `capacity` must be the number of elements in the vector
  ///   type, and `initializer` must call `append` exactly that many times.
  ///
  /// - Parameters:
  ///   - capacity: The number of elements in the array literal.
  ///   - initializer: A function that passes the elements of the array
  ///     literal, in order, to the provided `append` function.
  public init<E: Error>(
    arrayLiteralCapacity capacity: Int,
    initializingByAppendingWith initializer: @once (
      _ append: (consuming Scalar) -> Void
    ) throws(E) -> Void
  ) throws(E)
}
```

The various SIMD types (e.g., `SIMDMask`, `SIMD2`, `SIMD3`, etc.) all implicitly gain conformances to `ExpressibleByConsumingArrayLiteral` so they are automatically opted in to the more-efficient implementation pattern.

Most every SIMD type will have its `ArrayLiteralElement` type be the same as the `Scalar` type. In retrospect, this probably should have been a requirement of the SIMD protocol from the beginning. However, that requirement can't be added to the protocol now, because it could cause source incompatibities. Therefore, we add a second default implementation that doesn't require these types to be equal:

```swift
extension ExpressibleByConsumingArrayLiteral where Self: SIMD {
  /// Creates a vector from the elements of an array literal by passing them
  /// to `init(arrayLiteral:)`.
  ///
  /// This is the ExpressibleByConsumingArrayLiteral initializer of SIMD types
  /// whose array literal elements aren't their scalars, and of types that
  /// conformed to SIMD before it refined ExpressibleByConsumingArrayLiteral.
  ///
  /// - Parameters:
  ///   - capacity: The number of elements in the array literal.
  ///   - initializer: A function that passes the elements of the array
  ///     literal, in order, to the provided `append` function.
  public init<E: Error>(
    arrayLiteralCapacity capacity: Int,
    initializingByAppendingWith initializer: @once (
      _ append: (consuming ArrayLiteralElement) -> Void
    ) throws(E) -> Void
  ) throws(E)
}
```

This default implementation is just a wrapper over `ExpressibleByArrayLiteral.init(arrayLiteral:)`, which offers no efficiency benefits. Because it is less specialized than the prior (more efficient) default implementation, it will only be used for SIMD types whose `Scalar` type doesn't match the `ArrayLiteralElement` type.

#### `SetAlgebra`

The `SetAlgebra` protocol inherits from `ExpressibleByArrayLiteral`, and provides a default implementation of `init(arrayLiteral:)`that inserts each of the elements from the array literal into the set. This proposal extents `SetAlgebra` by making it also conform to `ExpressibleByConsumingArrayLiteral`:

```swift
public protocol SetAlgebra<Element>:
    Equatable,
    ExpressibleByArrayLiteral,
    ExpressibleByConsumingArrayLiteral
{
  /// A type for which the conforming type provides a containment test.
  associatedtype Element

  // ...
}
```

As with the `SIMD` protocol, this proposal also adds a default implementation of `init(arrayLiteralCapacity:initializingByAppendingWith:)` that eliminates the intermediate array, but is only usable when the `Element` type is the same as `ArrayLiteralElement`:

```swift
extension SetAlgebra where Element == ArrayLiteralElement {
  /// Creates a new set formed from an array literal without creating an
  /// intermediate array.
  ///
  /// - Parameters:
  ///   - capacity: The number of elements in an array literal. This is unused.
  ///   - initializer: An initializer function that will feed the array literal
  ///   elements into the provided `append` function one-by-one, adding them to
  ///   the set.
  public init<E: Error>(
    arrayLiteralCapacity capacity: Int,
    initializingByAppendingWith initializer: (
      _ append: (consuming Element) -> Void
    ) throws(E) -> Void
  ) throws(E)
}
```

Also following `SIMD`, there is a less-specialized default implementation that forwards to `ExpressibleByArrayLiteral.init(arrayLiteral:)`:

```swift
extension ExpressibleByConsumingArrayLiteral where Self: SetAlgebra {
  /// Creates a new set from the elements of an array literal by passing them
  /// to `init(arrayLiteral:)`.
  ///
  /// This is the ExpressibleByConsumingArrayLiteral initializer of SetAlgebra
  /// types whose array literal elements aren't their elements, and of types
  /// that conformed to SetAlgebra before it refined
  /// ExpressibleByConsumingArrayLiteral.
  ///
  /// - Parameters:
  ///   - capacity: The number of elements in the array literal.
  ///   - initializer: A function that passes the elements of the array
  ///     literal, in order, to the provided `append` function.
  public init<E: Error>(
    arrayLiteralCapacity capacity: Int,
    initializingByAppendingWith initializer: @once (
      _ append: (consuming ArrayLiteralElement) -> Void
    ) throws(E) -> Void
  ) throws(E)
}
```

`SetAlgebra` is inherited by the `OptionSet` protocol, so all option sets implicitly get a conformance to `ExpressibleByConsumingArrayLiteral` and more efficient initialization from array literals.

## Source compatibility

The language changes in this proposal are carefully designed to avoid impacting source compatibility. The new collection-literal protocols are preferred when a collection literal is used, but will only be used when valid: otherwise, Swift will fall back to the existing `ExpressibleByArrayLiteral` or `ExpressibleByDictionaryLiteral` conformance.

The primary impact on source compatibility comes from the adoption of these new protocols in existing standard library types, which can affect overload resolution. Prior to this proposal, a call to the following function `f` would fail if given an array literal:

```swift
func f(_: consuming UniqueArray<Int>) { }
f([1, 2, 3]) // error prior to this proposal, accepted by this proposal
```

It is possible to construct cases where the call `f([1, 2, 3])` succeeded by invoking a different `f`, but that other `f` would be less-specific than the one that takes the `UniqueArray`.

There is one other source compatibility concern, which involves `SIMD` and `SetAlgebra`-conforming types. If these types have implemented a custom `init(arrayLiteral:)` that has different semantics from the default, using array literals with them will change behavior once compiled with a new compiler, because default implementation for `ExpressibleByConsumingArrayLiteral` will be used instead.

## ABI compatibility

This proposal is mainly additive, with several new protocols and APIs, which don't affect ABI. The reparenting of `ExpressibleByArrayLiteral` and `ExpressibleByDictionaryLiteral` use a special compiler feature to allow this normally-ill-formed operation to maintain ABI and back-deployment. There are no other ABI impacts.

## Implications on adoption

Types that conform to the existing `ExpressibleByArrayLiteral` or  `ExpressibleByDictionaryLiteral` protocols to enable the corresponding literal syntax should consider also conforming to the appropriate consuming or borrowing protocol introduced in this proposal. Doing so enables more efficient and possibly more general support for collection literals, without otherwise affecting clients of these types.

With this proposal, `ExpressibleByArrayLiteral` and `ExpressibleByDictionaryLiteral` remain for backward compatibility and (in rare circumstances) for cases where the provided array will be immediately stored. However, they would generally not be used for new types.

## Future directions

### Generalization to non-escapable types

When `Span` is able to reference non-escapable types, the collection-literal protocols could be generalized to also support non-escapable element types.

## Alternatives considered

### Adding a borrowing form for dictionary literals

The borrowing form for array literals is mostly only useful for the `Span` and `RawSpan` types. A borrowing form for dictionary literals would be straightforward to introduce, but there are no types in the standard library that would adopt it. It's also not clear whether the protocol would be useful without some additional customization: an unordered span of key/value pairs might be reasonable for some types, whereas others might prefer separate spans of keys and values.

If needed, a borrowing form for dictionary literals could be added at a later time.

### Alternatives for asynchronous elements with the consuming literal protocols

As noted earlier in the document, the consuming literal protocols are incompatible with asynchronous code in the elements of the collection literal. In such cases, Swift will fall back to a less-preferred literal protocol if available. For example:

```swift
struct MyStorage, ExpressibleByConsumingArrayLiteral, ExpressibleByArrayLiteral {
	typealias ArrayLiteralElement = String  
}

let storage: MyStorage = [ await fetchString(), await fetchString() ] 
  // can't use ExpressibleByConsumingArrayLiteral due to 'await', falls back to ExpressibleByArrayLiteral
```

This maintains source compatibility when a type that is already `ExpressibleByArrayLiteral` adds a conformance to `ExpressibleByConsumingArrayLiteral`, but it might come as a surprise that the `ExpressibleByArrayLiteral` initializer will be used here. There are several alternatives that were considered:

* **Make the `initializer` for the consuming protocols `async`**: this would make `ExpressibleByConsumingArrayLiteral` protocol work with asynchronous elements. However, it would force the initializer itself to be `async`. This would mean that the formation of the literal itself would need to be marked `await`, not just the elements, so this would still have source-compatibility impact. The `MyStorage` example above would need to be written as `await [ fetchString(), fetchString() ]` to cover the three asynchronous operations.
* **Make it an error to have asynchronous elements when using the consuming protocols**: instead of falling back to other protocols (e.g., `ExpressibleByBorrowingArrayLiteral`,`ExpressibleByArrayLiteral`), code like the initialization of `MyStorage` could produce an error. Then the user could capture the results of asynchronous operations in local variables so that the array literal construction itself remains synchronous. However, doing so would mean that adding an "consuming" collection-literal protocol conformance to a type that already conforms to one of the collection-literal protocols could break clients that use asynchronous operations.

