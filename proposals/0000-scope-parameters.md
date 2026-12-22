# Scope parameters for functions and non-escapable types

* Proposal: [SE-NNNN](NNNN-filename.md)
* Authors: [Aviva Ruben](https://github.com/a-viv-a), [John McCall](https://github.com/rjmccall)
* Review Manager: TBD
* Status: **Awaiting implementation**
* Roadmap: TBD
* Experimental Feature Flag: `ScopeRestrictions`
* Review: ([pitch](https://forums.swift.org/...))

## Summary of changes

Allows functions and non-escapable types to more precisely describe their lifetime restrictions using explicit scope parameters.

This document attempts to comprehensively describe the new feature that we propose to add to Swift.
There are far too many pieces here to reasonably consider it as a single proposal, and it will need to be split up before going through evolution review.

## Motivation

[SE-0446][] allows types to declare that their values carry lifetime dependencies and cannot be permitted to escape from certain local scopes.
This capability is core to the [`Span`][SE-0447] and [`Ref`][SE-0519] families of types, which allow safe and highly efficient abstraction over local allocations and accesses to memory.
These are powerful tools for optimizing the low-level performance of a Swift program.

But the basic feature defined by SE-0446 has significant limits.
Most importantly, it cannot describe the relationships between different non-escapable values.
Over the last few years, Swift has been exploring various extensions to this feature, most notably with the [experimental lifetime dependencies feature][lifetime-dependencies].
This has been highly successful in enabling wider adoption of spans and other non-escapable types in performance-sensitive Swift code.
Still, we haven't been able to extend SE-0446's language model in some important directions.
In particular, we've struggled to find ways to allow abstraction over non-escapable types, like storing them in arrays and dictionaries.
We believe that doing this successfully demands a more precise accounting of [scope restrictions][scope-restrictions], specifically by carrying them in the types of non-escapable values.

Programmers will often not need to think about scope restrictions at all in order to benefit from them.
Part of the power of scope restrictions is that they enable the creation of safe, highly-performant tools that can then be used in the implementation of higher-level abstractions, or even automatically by the compiler, in ways that need not expose any especially sophisticated information.

## Proposed solution

Types can now declare scope parameters in their generic parameter lists:

```swift
struct Span<scope data, Element> {
  // The identifier `data` is usable as a scope name within
  // this lexical scope.
}

```

Types with scope parameters are unconditionally `~Escapable`, other than the impact of the [`immortal` scope](#immortal-scope).

Functions can also declare scope parameters:

```swift
func firstHalf<scope data, T>(_ s: Span<data, T>) -> Span<data, T> {
  ...
}
```

Note the use of the scope *parameter* as a scope *argument* in the parameter and result types of the function.

This specific function can be written more concisely using the `scope` operator on a parameter reference:

```swift
func firstHalf<T>(_ s: Span<T>) -> Span<scope s, T> {
  ...
}
```

Or, even more concisely, by relying on the rules for inferring scope relationships between parameters and results:

```swift
func firstHalf<T>(_ s: Span<T>) -> Span<T> {
  ...
}
```

Let's see this in action.

```swift
// A type which allows us to more efficiently search for a particular
// byte sequence (the "key") within a larger byte array, using the
// Knuth-Morris-Pratt algorithm. Creating the matcher allocates
// an array proportional to the size of the key (O(k)), but it makes
// later searches linear (O(n)) in the size of the searched array,
// even for long and highly self-similar keys. The naive algorithm
// is O(k * n).
struct ByteMatcher<scope s> {
  // The key we're matching against.
  public let key: RawSpan<s>

  // The KMP prefix function; see the presentation in Cormen et al.
  private let prefixLengths: [Int]

  // This proposal allows us to directly tie the scope restriction of
  // this matcher to the scope restriction on this span.
  // In this case, the restriction can be inferred.
  public init(key: RawSpan) {
    self.key = key
    self.prefixLengths = .init(capacity: key.byteCount) { prefixLengths in
      prefixLengths.append(0)
      var curPrefixLength = 0
      for i in 1..<key.byteCount {
        while curPrefixLength > 0 && key[curPrefixLength] != key[i] {
          curPrefixLength = prefixLengths[curPrefixLength - 1]
        }
        if key[curPrefixLength] == key[i] {
          curPrefixLength += 1
        }
        prefixLengths.append(curPrefixLength)
      }
    }
  }

  // This proposal allows us to directly tie the scope restriction of
  // the span passed to the callback to the scope restriction on the
  // data argument.
  // It is not restricted by either the function call or by the key
  // span stored in span.
  public func search(in data: RawSpan,
                     operation: (RawSpan<scope data>) -> Void) {
    guard data.byteCount >= key.byteCount else { return }

    var curMatchLength = 0
    for i in 0..<data.byteCount {
      while curMatchLength > 0 && key[curMatchLength] != data[i] {
        curMatchLength = prefixLengths[curMatchLength - 1]
      }
      if key[curMatchLength] == data[i] {
        curMatchLength += 1
      }
      if curMatchLength == key.byteCount {
        operation(data.extracting((i - curMatchLength + 1)...i))
        curMatchLength = prefixLengths[curMatchLength - 1]
      }
    }
  }

  // We can also return all of the matches in a single array if we'd
  // like. Again, this proposal allows us to directly tie the scope
  // restrictions of the elements to that of the data argument.
  public func allMatches(in data: RawSpan) -> [RawSpan<scope data>] {
    // Note that this quietly relies on flow-sensitive scope argument
    // inference.
    var matches = [RawSpan]()
    search(in: data) { matches.append($0) }
    return matches
  }
}
```

This implementation uses a heap-allocated array to store the prefix lengths.
If we wanted to instead use a temporary array from the current stack, we could easily do so, and the matcher would just need a second scope parameter for the scope of that allocation.
Clients asking for the key data would still be able to get it back with its original scope.

While library types like `Array` and `Span` do not currently support `~Escapable` elements, this proposal should partially unblock that adoption.
Some types may require additional work to fully unblock; see the section on [library adoption](#library-adoption).

## Detailed design

### Erasure semantics

As a quick note up front, everything in this proposal is designed to be *erased*.
Scope parameters and arguments have no runtime representation, either on functions or on types.
As a result, there should be zero dynamic overhead to anything in this proposal.
Everything is checked and eliminated during compilation.

This does mean that language features that would rely on runtime information, like dynamically checking whether a value would be valid for a longer scope, are permanently unimplementable.

### Scope parameters

Scope parameters can appear in generic parameter lists, introduced by the new context-sensitive keyword `scope`:

```text
generic-parameter ::= scope-parameter
scope-parameter ::= scope-parameter-modifier? 'scope' identifier
```

```swift
struct Span<scope data, Element> { ... }
```

The name and lookup rules for scope parameters generally match those of generic parameters.
For example, scope parameters cannot have the same name as a generic or scope parameter from the same list, they cannot shadow scope or generic parameters from enclosing contexts, and they are in scope within the parameterized declaration and any later extensions of it.
As an additional restriction, scope parameters must be a prefix of the generic parameter list; they cannot be introduced after any generic parameters.

A function, initializer, or subscript may have additional anonymous scope parameters inferred from its signature.
See the section on [scope argument inference](#scope-argument-inference).

A scope parameter of a function, initializer, or subscript must be referenced in the signature of the declaration.
(As with generic parameters, Swift does not provide a way to directly specify scope arguments on uses of these; they are always inferred from the value arguments and type context.)

An unconditionally `~Escapable` type has an implicit scope parameter if one is not declared.
See the section on [scope parameters and escapability](#scope-parameters-and-escapability).

### Scope constraints

A `where` clause may declare restrictions on scope parameters:

```text
requirement ::= scope-requirement
scope-requirement ::= scope-argument '<=' scope-argument
scope-requirement ::= scope-argument '>=' scope-argument
```

A `<=` constraint states that the scope on the right cannot end before the scope on the left.
A `>=` constraint states that the scope on the left cannot end before the scope on the right; it is exactly equivalent to a `<=` constraint with the operands reversed.

A scope constraint may not be written explicitly in terms of the `immortal` scope.
(Every scope is outlived by the `immortal` scope, and a scope that must outlive the `immortal` scope must be the `immortal` scope itself.)

A declaration may have additional scope constraints inferred from its signature.
See [scope constraint inference](#scope-constraint-inference).

### Scope signatures

The *scope signature* of a declaration is its list of scope parameters (including those inferred by scope argument inference) and its set of scope constraints (including those inferred by scope constraint inference).

A declaration's scope signature is largely independent of its generic signature.
They are written in the same list for syntax reasons, not because they are inherently tied together.
A declaration with only scope parameters is not considered "generic" for the purposes of most existing language rules, such as the rule that forbids generic types from having `static` stored properties.

### Scope arguments

Scope arguments may appear in a generic argument list.

```text
generic-argument ::= scope-argument
scope-argument ::= primary-scope-argument
scope-argument ::= primary-scope-argument '^' scope-argument
primary-scope-argument ::= identifier
primary-scope-argument ::= 'scope' scope-operator-operand
primary-scope-argument ::= 'scope' '(' scope-operator-operand ')'
scope-operator-operand ::= identifier
scope-operator-operand ::= '&' identifier
scope-operator-operand ::= 'yield'
scope-operator-operand ::= '_'
```

Essentially, there are several base forms of scope reference, and then those base ways can be combined with the `^` intersection operator.

In the first form (`x`), the `identifier` must resolve to a scope parameter.
The scope argument refers to the scope to which this scope parameter is bound.

All the other forms require the use of the `scope` operator.
The `scope` operator may be used with or without parentheses.

In the second form (`scope x`), the `identifier` must resolve to a value parameter or local variable.
The type of the variable (after [scope argument inference](#scope-argument-inference)) must depend on a unique non-`immortal` scope.
The scope argument refers to this scope.
The scope must not be [flow-sensitive](#flow-sensitive-scope-arguments).
The variable may not have non-`@escaping` function type; this is a future-proofing restriction to allow changes to how such types are modeled in the future.

In the third form (`scope &x`), the `identifier` must resolve to a value parameter that is either `borrowing` or `inout`.
This includes `self` in `nonmutating` or `mutating` methods, as well as parameters that are implicitly `borrowing`.
The scope argument refers to the [access scope](#parameter-access-scopes) of this parameter.

The fourth form (`scope yield`) is permitted only in the yield clause of a [coroutine function with yields][single-yield].
The scope argument refers to the scope of the yield, which begins when the coroutine yields to its caller and ends when the caller resumes the coroutine.

In the fifth form (`scope _`), the scope argument is a placeholder.
The scope argument is [inferred from context](#scope-argument-inference) exactly as if nothing were written.

An intersection of scopes identifies a notional scope that is outlasted by all of the intersected scopes.

Any scope arguments in a generic argument list must be a prefix of the overall list.
If a generic argument list contains any scope arguments, the type to which the arguments are applied must be declared with a generic parameter list with an equal number of scope parameters.

<a name="parameter-access-scopes"/>
<a name="yield-access-scopes"/>

### Parameter and yield access scopes

Scope arguments may be applied to a `borrowing` or `inout` parameter or yield modifier:

```text
parameter-modifier ::= 'borrowing' '<' scope-argument '>'
parameter-modifier ::= 'inout' '<' scope-argument '>'
```

Every `borrowing` or `inout` parameter or yield has an access scope.
If one is not written explicitly, it is [inferred](#scope-argument-inference) as if it were written with a placeholder (`scope _`).
Parameter and yield access scopes rarely need to be written explicitly.

`consuming` parameters do not have access scopes.
The consumption operation never outlasts the call.

### Immortal scope

The special identifier `immortal` identifies a scope that never ends within the observation of the program.

`immortal` is not a special case in the grammar.
It is resolved by name lookup like a declaration in the top level of the `Swift` module and therefore can be shadowed both by other modules and lexical scopes, although code is encouraged not to do so.

An arbitrary scope `s` always satisfies `s <= immortal`.
The reverse, `s >= immortal`, is true only when `s` is the immortal scope.

`immortal` scope arguments have a special interaction with the `Escapable` protocol.
See the section on [scope parameters and escapability](#scope-parameters-and-escapability).

### Saturated and unsaturated types

A reference to a type with scope parameters that does not provide corresponding scope arguments is considered *unsaturated*.
This can either arise from a bare type name (e.g. `Span`) or from the use of a `generic-argument-clause` that does not contain any scope arguments (e.g. `Span<Int>`).

An unsaturated type can be used as:
- a generic argument corresponding to a [scope-generic type parameter](#scope-generic-type-parameters);
- a scope-generic associated type; or
- the underlying type of a `typealias`.

If the underlying type of a `typealias` is an unsaturated type, the `typealias` implicitly gains the same scope signature as the referenced type.
Such a `typealias` may have generic parameters, but it must not have its own scope parameters.

In any other context than these, unsaturated types are implicitly saturated as if their scope arguments were all provided as placeholders (`scope _`).
The actual scope arguments must then be determined by [scope argument inference](#scope-argument-inference).

If a generic argument clause provides placeholder scope arguments for its scope parameters, the resulting type is not considered unsaturated.
Such a type cannot be used where a scope-generic type is required.

### Scope argument inference

In many contexts, scope arguments do not need to be written explicitly.
This significantly cuts down what would otherwise be an onerous annotation burden.

In all cases, types are first saturated with placeholder scope arguments:
- `borrowing` and `inout` parameter modifiers are given the access scope `scope _` if they do not already have one.
  For example, `(borrowing String) -> Bool` becomes `(borrowing<scope _> String) -> Bool`.
- References to types with scope parameters which do not already have scope arguments are given a scope argument `scope _` for each scope parameter.
  For example, `Span<UInt8>` becomes `Span<scope _, UInt8>`.
  This is skipped if an unsaturated type is allowed in the position where the reference appears.

We can now think of inference purely in terms of deducing a real scope argument for all the placeholder scope arguments in a type.
It proceeds according to where the placeholder appears, considering the following rules in order.
If no rule applies, then inference fails, and the programmer must specify the scope explicitly.

#### Parameter scope creation

If the placeholder is in the parameter clause of the innermost function type that it is part of, then a new, anonymous scope parameter is added to that function type, and the placeholder is replaced with a reference to this scope parameter.

```swift
// Before placeholder saturation.
func containsZero(data: Span<UInt8>) -> Bool

// After placeholder saturation.
// The 'borrowing' modifier is not really meaningful for a parameter of
// type Span, but it is included here to demonstrate the general pattern.
func containsZero(data: borrowing<scope _> Span<scope _, UInt8>) -> Bool

// After parameter scope creation.
// Note that the new scope parameters are actually anonymous,
// in the sense that source code cannot name them directly.
func containsZero<scope a, scope b>(data: borrowing<a> Span<b, UInt8>) -> Bool
```

The order in which new parameters are added to the function type is unimportant.
This is because Swift does not provide any way for function calls to directly specify the scope arguments of the function.
Instead, scope arguments are always inferred from the use site, just like the type arguments of generic functions.

Note that parameter scope creation can add scope arguments to a function *type*, not just a function declaration.
See the section on [scope-generic function types](#scope-generic-function-types).

#### Yield scope inference

If the placeholder is in the [yield clause][single-yield] of the innermost function type that it is part of, it is replaced with `scope yield`.

#### Result scope inference

If the placeholder is in the result clause of the innermost function type that it is part of, then inference attempts to select a single scope from the scope parameters of that function.
This is permitted only when there is exactly one such placeholder in the result type; if there are multiple, inference fails and the programmer must specify the scope explicitly.

The set of candidate scope arguments `C` is defined as follows:

- `C` is the set of non-`immortal` scope arguments in the types of the parameters, including the `self` parameter of methods; or if that is empty, then

- `C` is the set of access scopes of any `borrowing` or `inout`
  parameters, including the `self` parameter of non-`static` methods.

If all the scope arguments in `C` resolve to a unique scope `s`, then the placeholder is replaced with `s`.
Otherwise, inference fails, and the programmer must specify the scope explicitly.

For example:

```swift
// There are no scope arguments in the parameter types, so C is the
// set {scope &values}. Since this is a unique scope, inference
// deduces that the placeholder is `scope &values`.
func max<T: ~Copyable & Comparable>(
    of values: [T]
  ) -> Ref<scope _, T>?

// C is the set {elements}, which is a unique scope, and so inference
// deduces that the placeholder is `elements`.
func max<scope elements, T: ~Copyable & Comparable>(
    of values: Span<elements, T>
  ) -> Ref<scope _, T>?

// C is the set {elements, refs}, which is not a unique scope, and so
// scope inference fails.
func max<scope elements, scope refs, T: ~Copyable & Comparable>(
    of refs: Span<elements, Ref<refs, T>>
  ) -> Ref<scope _, T>?
```

#### Scope inference from variable initializers

If the placeholder is in the type of a `let` constant with an initializer, or of a non-local variable with an initializer, then inference attempts to match the placeholder with the scope argument in the corresponding position in the type of the initializer.
For example:

```swift
// Suppose that makeSpan() returns a Span<a, Int>.
// Then the placeholder is inferred to be `a`.
let span: Span<scope _, Int> = makeSpan()
```

If an exact match is not possible for some reason, inference fails, and the programmer must specify the scope explicitly.
An exact match may fail due to the use of `typealias`es:

```swift
typealias IntSpanPair<scope s> = (Span<s, Int>, Span<s, Int>)

// Suppose that `foo()` returns a (Span<a, Int>, Span<b, Int>) where
// `a` and `b` are unrelated scopes. Then there is no unique scope that
// the placeholder can be bound to, so the match must fail.
let pair: IntSpanPair<scope _> = foo()
```

#### Flow-sensitive scope arguments

If a placeholder scope argument is in the type of a local `var`, then inference replaces the placeholder with a new flow-sensitive scope variable associated with the `var`.
References to the `var` are then checked in a flow-sensitive manner which allows the type of the `var` to be refined over the course of the function.

##### Scope generalization in `var` type inference

When any part of the type of a local `var` is inferred from its initializer, the inferred type is *scope-generalized*: any scope arguments in the inferred portion of the type are replaced with placeholders.
This applies to full inference (e.g. `var x = foo()`), partial inference (e.g. `var y: Set = bar()`), and placeholder inference (e.g. `var z: [String: _] = baz()`).
Scope generalization does not apply to any scope arguments which were written explicitly in the type of the variable.

For example:

```swift
func visit<scope s>(values: Span<s, Int>) {
  // `temp` is scope-generalized to `Span<scope _, Int>`.
  var temp = values
}
```

Scope generalization ignores any type sugar in the inferred type.
For example:

```swift
typealias IntSpanPair<scope s> = (Span<s, Int>, Span<s, Int>)

func makePair() -> IntSpanPair<immortal>

// `pair` is scope-generalized to `(Span<scope _, Int>, Span<scope _, Int>)`.
// That is, the flow-sensitive checking permits the scopes of the
// two spans to be refined independently, even though this would not
// be allowed by `IntSpanPair`.
var pair = makePair()
```

##### Flow-sensitive checking

Uses of the `var` are classified as follows:

- *Assignments* to the `var` are simple assignments to it (`x = foo()`), including its immediate initialization (if any).

- *Non-assignment accesses* to the `var` are any other direct use of it, including copies, borrows, `inout` mutations, and its destruction (if any).

- *Escapes* of the variable are captures of the variable in an escaping closure, local function, or accessor.

The *escape shadow* of the `var` is the set of points in the control flow graph which can be reached following an escape of the `var`.
At these points, Swift can no longer reason locally about the uses of the `var`, so flow-sensitive analysis is impossible even for other accesses.
The *escape zones* of the `var` are the maximal partition of the escape shadow using the rule that no zone is reachable from another.

If an assignment is not in an escape zone, then new bindings for the flow-sensitive scope variables are inferred from the type of the assigned value using the same rules as [scope inference from initializers](#scope-inference-from-initializers).
Any prior bindings on this control path are forgotten.

If a non-assignment access is not in an escape zone, bindings for the flow-sensitive scope variables are *observed*.
Swift attempts to deduce a type for the current access to the `var` which both:
- satisfies the requirements of the access and
- is a [scope supertype](#scope-subtyping) of the type of the `var` after its last use on each control path that reaches the access.
This type then becomes the type of the `var` following the access.
It is an error if the deduction fails.

For each escape zone, Swift attempts to deduce a type for the `var` which both:
- satisfies the requirements of all accesses in the zone and
- is a [scope supertype](#scope-subtyping) of the type of the `var` after its last use on each control path that enters the zone.
This type then becomes the type of the `var` at each access in the zone.
It is an error if the deduction fails.

Let's work through this in an example:

```swift
func choose(one: Span<Int>, two: Span<Int>) -> [Span<scope one ^ scope two, Int>] {
  var array = [Span<Int>]()
  if !one.isEmpty {
    array.append(one)
  } else {
    array.append(two)
  }
  return array
}
```

This example type-checks; let's see why.

```swift
// Let's spell out the scope parameters here.
func choose<scope _one, scope _two>(one: Span<_one, Int>,
                                    two: Span<_two, Int>)
  -> [Span<_one ^ _two, Int>] {

  // The initializer expression `[Span<Int>]()` has type `[Span<immortal, Int>]`.
  // The type of `array` is fully inferred from this type, so scope
  // generalization transforms it to `[Span<scope _, Int>]`.
  // Placeholder inference then replaces these placeholders with new
  // flow-sensitive scope variables: `[Span<scope fsv_0, Int>]` over `{fsv_0}`.
  var array: [Span<Int>]

  // The initialization can now be thought of as a separate assignment.
  // This is a simple assignment, and it's not part of any escape zone,
  // so it replaces any prior bindings and infers fsv_0 := immortal.
  array = [Span<Int>]()

  // If we used `array` at this point, we'd observe the type
  // `[Span<immortal, Int>]` for it.

  if !one.isEmpty {
    // This access refines the type of `array` to `[Span<_s0, Int>]` for
    // some as-yet-unknown scope variable `_s0`. This type:
    // (1) must be usable as the `self` argument for this call to `append` and
    // (2) must be a scope-supertype of the last type of `array` on
    //     all control paths leading to this point. Here, this is just
    //     `[Span<immortal, Int>]`.
    //
    // Let's look at (1) first:
    //
    // `Array.append` has type `<Element> (inout [Element], Element) -> ()`.
    //
    // `one` is a by-value argument, so its type (`Span<_one, Int>`) must be
    // a scope-subtype of `Element`.
    //
    // `array` is an `inout` argument, so its type (`[Span<_s0, Int>]`) must
    // exactly match `[Element]`.
    //
    // Meanwhile, (2) tells us that `[Span<_s0, Int>]` must be a
    // scope-supertype of `[Span<immortal, Int>]`.
    //
    // One solution to this set of constraints is:
    //   Element := Span<_one, Int>
    //   _s0 := _one
    //
    // So we can observe the type `[Span<_one, Int>]` for `array` here.
    array.append(one)

  } else {

    // Using the same logic, we can observe the type `[Span<_two, Int>]` here.
    array.append(two)
  }

  // This access refines the type of `array` to `[Span<_s1, Int>]` for
  // some as-yet-unknown scope variable `_s1`.
  //
  // The access requires this to be a scope-subtype of
  // `[Span<_one ^ _two, Int>]` because it must be converted to
  // the return type.
  //
  // Flow-sensitivity requires it to be a scope-supertype of both
  // `[Span<_one, Int>]` (the last type of `array` from the path through
  // the `if` block) and `[Span<_two, Int>]` (the last type of `array`
  // from the path through the `else` block).
  //
  // One solution to this set of constraints is:
  //   _s1 := _one ^ _two
  //
  // So we can observe the type `[Span<_one ^ _two, Int>]` for `array` here.
  return array
}
```

### Scope constraint inference

A function, initializer, or subscript may implicitly constrain its scope parameters based on how they are used in the signature.
If a scope constraint is necessary in order to make the signature valid, and the constraint involves one or more of the declaration's own scope parameters, it is implicitly added to the declaration's scope signature.
If the constraint would only constrain enclosing scope parameters, it is an error; such a constraint must be explicitly specified with a `where` clause in order to make it clear that the member is not always present on the type.

For example:

```swift
struct Pair<scope inner, scope outer> where inner <= outer {}

// Implicitly interpreted as:
//   func use<scope a, scope b>(pair: Pair<a, b>) where a <= b
func use(pair: Pair) {}
```

### Result types of initializers

Initializers of types with scope parameters typically construct values that are restricted to the scopes expressed in the initializer's parameters.
Since the constructed type is not normally written in the initializer signature, this requires some special rules and additions to the language.

All of the inference rules in this proposal apply to initializers as if they were `static` functions written as returning the unsaturated `Self` type:

```swift
extension Span {
  // The scope argument of the constructed Span will be inferred as if this
  // were written:
  //   static func _init(over: borrowing Array<Element>) -> Span<Element>
  //
  // The static 
  init(over: borrowing Array<Element>) {...}
}
```

(Note that this notional `static` function does still use the default parameter ownership rules of initializers, which are [different][SE-0377] from those of other functions.)

Result scope inference is not always good enough to select the right scope.
To allow a scope to be specified directly, we propose a general feature that initializers be allowed to specify their result type explicitly:

```text
initializer-declaration ::= initializer-head generic-parameter-clause? parameter-clause async? throws-clause? initializer-result? generic-where-clause? initializer-body
initializer-result ::= '->' attributes? type
```

The type in an `initializer-result` must be a specialization of the type that would ordinarily be inferred for the initializer, including any optionality from the `initializer-head`.
Here are some examples demonstrating the general feature without using scope parameters:

```swift
struct A<T,U> {
  // Valid: A<T, U> is a specialization of A<T, U>.
  init() -> A<T, U> {...}

  // Valid: A<T, Int> is a specialization of A<T, U>.
  init(overridingRight: Int) -> A<T, Int> {...}

  // Valid: A<Int, Int> is a specialization of A<T, U>.
  init(pairing: Int) -> A<Int,Int> {...}

  // Invalid: this is a failable initializer, so its ordinary result
  // type is A<T, U>?, but the declared result type is not optional.
  init?(invalidPairing: Int) -> A<Int, Int> {...}

  // Valid: A<Int, Int>? is a specialization of A<T, U>?.
  init?(maybePairing: Int) -> A<Int, Int>? {...}
}

extension A where T == U {
  // Valid: A<Float, Float> is a specialization of A<T, T>.
  init(pairing: Float) -> A<Float, Float> {...}

  // Invalid: A<Int, Float> is not a specialization of A<T, T>.
  init(left: Int, right: Float) -> A<Int, Float> {...}
}
```

Getting back to scopes, this new syntax can now be used to explicitly specify the scope restrictions of the constructed value:

```swift
extension Span {
  // The empty span has no scope restrictions.
  init() -> Span<immortal, Element> {...}

  // This is just the explicit version of the initializer above.
  init(over: borrowing Array<Element>) -> Span<scope &over, Element> {...}
}

```

Some initializers may benefit from using a parameter of [`Scope` type](#scope-type).

### Scope parameters and escapability

This proposal replaces the existing rule for how type declarations interact with the [suppressible `Escapable` protocol][SE-0446].
Existing declarations are reinterpreted under the new rule in a way that should largely be source compatible, with some novel restrictions and capabilities.
The new rule is:

> A type conforms to `Escapable` if and only if it contains no *open* scope references after scope argument inference.

References to the `immortal` scope are not considered "open" in this sense, so a fully `immortal` application of a type is always `Escapable`.

For example:

```swift
// This is Escapable because the scope argument is immortal.
Span<immortal, Int>

// This is ~Escapable because the scope argument is not immortal.
Span<s, Int>

// The rule applies recursively within tuple elements.
(Span<immortal, Int>, Span<immortal, Int>)    // Escapable
(Span<s, Int>, Span<immortal, Int>)           // ~Escapable
(Span<immortal, Int>, Span<s, Int>)           // ~Escapable

// The rule applies recursively within generic arguments.
Array<Span<immortal, Int>>                    // Escapable
Array<Span<s, Int>>                           // ~Escapable

// Nested types must be fully applied to immortal at all levels.
Outer<immortal>.Inner<immortal>               // Escapable
Outer<s>.Inner<immortal>                      // ~Escapable
Outer<immortal>.Inner<s>                      // ~Escapable

// Function types that abstract over a scope parameter are Escapable.
<scope s> (Span<s, Int>) -> Bool              // Escapable

// Function types that refer to scope parameters from the enclosing
// context are not.
(Span<s, Int>) -> Bool                        // ~Escapable
```

Note that Swift's existing support for non-escaping function parameters has not yet been unified with its general support for non-escapable values.
These parameters have restrictions that go beyond simple escapability.
If they are unified at some point, their types will gain a (typically inferred) scope argument reflecting their scope restriction, making them fit into this rule.

Under the new rule, it is no longer necessary for types to explicitly declare conformances to `Escapable` or `~Escapable`.
For source compatibility, types that do declare these constraints are implicitly interpreted under this proposal's language model as follows:

- A type without explicit scope parameters that is unconditionally `~Escapable` has a single implicit scope parameter named `selfScope`.

It is an error if a type declares a conditional conformance to `Escapable` that is not conditioned on all of its `~Escapable` generic parameters being `Escapable`, or that has other conditions.

It is an error if a type with scope parameters declares a conditional conformance to `Escapable`.

For example:

```swift
// This is unconditionally ~Escapable, so it is interpreted as:
//   struct MySpan1<scope selfScope, T> {}
//
// MySpan1<immortal, Int> is Escapable. Applications where the scope
// parameter is non-immortal are ~Escapable.
struct MySpan1<T>: ~Escapable {}

// This is also unconditionally ~Escapable, so it is interpreted as:
//   struct MySpan2<scope selfScope, T> {}
//
// MySpan2<immortal, Ref<immortal, Int>> is Escapable. Applications
// where either the scope parameter is non-immortal or the type
// parameter is not Escapable are ~Escapable.
struct MySpan2<T: ~Escapable>: ~Escapable {}

// This is only conditionally Escapable, so it does not gain an
// implicit selfScope parameter. The conformance declaration is now
// redundant with the parameter structure, but it's harmless.
//
// Applications of MyArray are Escapable if and only if
// T is Escapable, exactly as they were prior to this proposal.
struct MyArray<T: ~Escapable>: ~Escapable {}
extension MyArray: Escapable where T: Escapable {}

// The conditional conformance does not cover all of the ~Escapable
// parameters, so this is an error.
struct MyDictionary<K: ~Escapable, V: ~Escapable>: ~Escapable {}
extension MyDictionary: Escapable where V: Escapable {}

// The unconditional conformance to ~Escapable is redundant with
// the scope parameter, but it's harmless.
//
// MyNewSpan1<immortal, Int> is still Escapable.
struct MyNewSpan1<scope s, T>: ~Escapable {}

// Types with scope parameters may not declare conditional conformances
// to Escapable, so this is an error.
struct MyNewSpan2<scope s, T>: ~Escapable {}
extension MyNewSpan2: Escapable where T: Escapable {}
```

#### Consequences for type-checking

The rule that types are `Escapable` when applied to `immortal` arguments interacts poorly with Swift's statement-by-statement type-checking rules.
The type checker does not always have enough information to check whether all of the scope arguments in a type are `immortal`.
Doing so may require flow-sensitive analysis, both within and outside of the current expression.
There are simple cases where it could do a reasonable job, but there are only slightly less simple cases where it would be tricky.
The influence of overloading can theoretically even introduce paradoxes.

In general, we do not feel that overloading based on the escapability of a type is a good idea.
We propose to dodge the problem by saying that all types are considered to conform to `Escapable` during type-checking.
If a conformance to `Escapable` is actually required by the type-checked expression, it will be validated by the lifetime-checking analysis in a proper, flow-sensitive way.

### Scope subtyping

Consider a type like `Span`.
It's always sound to replace the scope argument of a span with a narrower scope argument (a strictly smaller scope).
This is because `Span`'s relationship to its scope parameter is that values of the span can only be used within that scope.
Code that only uses the span within a strictly smaller scope than S is necessarily not using the span outside of S.

Similarly, it is always sound to narrow the scope restriction of the element type of a `Span`.
This is because `Span` is solely a *producer* of its elements.
Code that can safely work with a narrower restriction on the elements is necessarily also able to work with the original restriction.

However, it is not sound to narrow the scope restriction of the element type of a `MutableSpan`.
This is because `MutableSpan` is not solely a producer of its elements; it can also store them.
If you could narrow the scope restriction of the elements of a mutable span over an array, you could store an element with a narrower restriction into the array, and then code working with the original array could read that element out as if it had the original restriction.

We can express this core soundness property using a relationship of *scope subtyping* between types.
Scope subtyping is similar in many ways to Swift's normal subtyping rules.
Most importantly, values of a scope subtype of `T` can be converted to `T`, just like values of subclass type can be converted to their superclasses.

But Swift's normal subtyping rules can change the representations of types; for example, `Int` is considered a subtype of `Int?`.
Applying this to arbitrary component values of an arbitrary type at runtime can get expensive, and it would require a complex, user-customizable system of subtype transformation.
Swift therefore only supports variant conversions for specific builtin and library types, like functions, tuples, `Optional`, and `Array`.
This caveat does not apply to scope subtyping: because scope restrictions use erasure semantics, scope subtyping conversions never change the representation of a value.
Scope subtyping can therefore be efficiently supported whenever it is sound for the type.

Types with an "immutable value semantics" relationship to a particular type parameter should generally declare it as narrowable.
Arrays, dictionaries, and immutable spans match this criterion.
Mutable spans and classes usually do not.

#### Scope variance declarations

Variance can be expressed as a modifier on scope parameters and non-escapable type parameters:

```text
scope-parameter-modifier ::= scope-variance-modifier
generic-parameter ::= scope-variance-modifier? type-name
generic-parameter ::= scope-variance-modifier? type-name ':' type-identifier
generic-parameter ::= scope-variance-modifier? type-name ':' protocol-composition-type

scope-variance-modifier ::= 'narrowable'
scope-variance-modifier ::= 'nonnarrowable'
```

Scope parameters are assumed to be `narrowable` by default.
Generic parameters are assumed to be `nonnarrowable` by default.

Variance modifiers are only allowed on the parameters of types.
A type parameter may only be declared with a variance modifier if it is `~Escapable`.

For now, Swift does not support the reverse relationship to `narrowable` (perhaps `widenable`?).
It is of theoretical interest, but it seems unlikely to be used in practice.
Very few types are strict consumers of a type or scope argument.
Functions have this relationship with their parameters, and Swift does support this contravariant relationship on function types, but we see little reason to allow further abstraction over it.

The definition of a type is restricted with respect to its narrowable parameters:

- If a `typealias` declares a `narrowable` parameter, that parameter may only be used in a covariant position in the underlying type of the `typealias`.

- If a `struct` declares a `narrowable` parameter, that parameter may only be used in a covariant position in the types of the stored properties of the `struct`.

- If an `enum` declares a `narrowable` parameter, that parameter may only be used in a covariant position in the payload types of the `enum`.

- If a `class` or `actor` declares a `narrowable` parameter, that parameter may only be used in a covariant position in the types of the immutable stored properties of the `class` or `actor`, and it may not be used in the type of a mutable stored property at all.

A covariant position in a type `T` is a component of the type expression of `T` such that, if the component were replaced by `A` to form `T_A` and by `B` to form `T_B`, then `T_A` would be a scope subtype of `T_B` if (if the component is a type) `A` is a scope-subtype of `B` or (if the component is a scope argument) `A >= B`.

As a technical note, `narrowable` is a covariant relationship for type parameters.
It is actually a contravariant relationship for scope parameters, because the "sub" direction flips (a span constrained to a *sub*scope is a *super*type).
The Rust documentation plays a neat trick where it talks about lifetimes having a *subtype* relationship that is the opposite of the *sub-lifetime* relationship.
Overall, however, we feel that it is clearer to sidestep this discussion by avoiding the formal terms outside of these definitions.
"Narrowability" captures the intuitive direction for both scopes and types.

<a name="scope-subtyping-relation"/>

#### The scope subtyping relation

The scope subtyping relation is a partial order defined by the transitive closure of the following rules.
For convenience, the following are true throughout these rules:
- Any name starting with `T` is an arbitrary type.
- `X` and `Y` are arbitrary types where `X` is a scope subtype of `Y`.
- `a` and `b` are arbitrary scopes such that `a >= b`.
- `...` expansions in parallel positions match identical structure in types.

- If a type `A` has a `narrowable` type parameter `P`, then `A<..., X, ...>` is a scope subtype of type `A<..., Y, ...>` (where `X` and `Y` correspond to `P`).

- If a type `A` has a `narrowable` scope parameter `s`, then `A<..., a, ...>` is a scope subtype of type `A<..., b, ...>` (where `a` and `b` correspond to `s`).

- The tuple type `(..., X, ...)` is a scope subtype of `(..., Y, ...)`.

- The function type `@... (...) -> X` is a scope subtype of `@... (...) -> Y` (for non-scope-generic function types).

- The function type `@... (..., consuming Y, ...) -> T` is a scope subtype of `@... (..., consuming X, ...) -> T` (for non-scope-generic function types).

- The function type `@... (..., borrowing<b> Y, ...) -> T` is a scope subtype of `@... (..., borrowing<a> X, ...) -> T` (for non-scope-generic function types).

- The function type `@... (..., inout<b> T0, ...) -> T1` is a scope subtype of `@... (..., inout<a> T0, ...) -> T1` (for non-scope-generic function types).

- A scope-generic function type `F0` is a scope subtype of a function type `F1` if there exists a specialization of `F0` that is a scope subtype of an [opaque specialization](#opaque-specializations) of `F1`.

Note that there is no scope subtyping relation for metatypes (`X.Type`).

### Scope-generic function types

Function types (not just function declarations) may declare scope parameters:

```text
function-type ::= attributes? generic-parameter-clause? function-type-argument-clause async? throws-clause? -> type
```

The `generic-parameter-clause` may contain only scope parameters.
The names in the parameter clause are only in scope within the rest of the `function-type`.

A scope-generic function type `F0` is a subtype of a function type `F1` (and therefore values of type `F0` may be converted to `F1`) if there exists a specialization of `F0` that is a subtype of an [opaque specialization](#opaque-specializations) of `F1`.

Note that this is a slightly different rule from [scope subtyping](#scope-subtyping-relation) because it permits *arbitrary* subtyping conversions on the component types, not just *scope* subtyping conversions.
General function conversions are permitted to change representations of parameters and results.
Scope subtyping conversions can apply to a value in the abstract, like the stored elements of arbitrary types, and need to have no impact on representation.

#### Opaque specializations

An *opaque specialization* of a function type is a type that substitutes each of the scope parameters of the type with an *opaque scope*: a new, unique notional scope that is constrained only as specified in the function's scope signature.
You can think of this as the scope parameters suddenly "becoming real".
Because the opaque scopes are minimally constrained under the signature, only type operations that would be valid for all possible scope arguments are permitted.

Opaque specializations are a tool used in checking subtyping relationships for scope-generic function values.
For example, we can use them to prove that it's safe to use a `<scope a, scope b> (Span<a, Int>, Span<b, Int>) -> Bool` as if it were actually a `<scope s> (Span<s, Int>, Span<s, Int>) -> Bool` (that is, that the former is a scope subtype of the latter):

1. We first form an opaque specialization of `<scope s> (Span<s, Int>, Span<s, Int>) -> Bool`.
   Let `_s` be the opaque scope invented for the scope parameter `s`.
   Then the opaque specialization substitutes `_s` for `s`: `(Span<_s, Int>, Span<_s, Int>) -> Bool`.

2. We then try to find a specialization of `<scope a, scope b> (Span<a, Int>, Span<b, Int>) -> Bool` that is a scope subtype of the opaque specialization.
   In this case, assigning `_s` to both `a` and `b` will do.
   This produces the type `(Span<_s, Int>, Span<_s, Int>) -> Bool`, which is exactly the required type.

A non-scope-generic function type is its own opaque specialization.

#### Implications for type checking

There are situations in type checking in which a common type must be found for two expressions.
This can arise with the ternary operator (`cond ? X : Y`), collection literals (`[X, Y]`), and generic function calls (`X ?? Y`).
If the expressions naturally have different types, type systems like Swift's with implicit subtyping conversions must look for a type that is a supertype of both expression types.
Finding a common supertype of two generic function types is a fundamentally difficult problem in type systems, and Swift cannot promise to do so successfully when the types do not match exactly.
Certain expressions may fail to type-check because of this.
For example:

```swift
func takesTwoComparators(condition: Bool,
       singleFn: <scope s> (Span<s, Int>, Span<s, Int>) -> Bool,
       doubleFn: <scope a, scope b> (Span<a, Int>, Span<b, Int>) -> Bool) {

  // In theory, the type of singleFn is a supertype of both of these
  // types, but finding this would be problematic, so Swift may instead
  // reject this expression.
  let fn = condition ? singleFn : doubleFn
}
```

Programmers can explicitly coerce functions to specific types with `as` as a workaround.

### `Scope` type

Some APIs benefit from forcing the caller to specify a scope explicitly.
This is most common with unsafe APIs, especially initializers, where the constructed value cannot depend on a parameter because the relevant parameter is actually an unsafe type.
Requiring the caller to specify its scope expectations explicitly makes the code more self-documenting and clarifies the obligations that it is unsafely required to meet.

Swift provides no way to directly provide a scope argument to a function call in `<...>` brackets, the way they can to a type.
But programs can use the built-in `Scope` type to specify scopes in the normal call arguments, just like they can use type values to specify generic arguments:

```swift
extension Span {
  unsafe init(over: UnsafeBufferPointer<Element>, during s: Scope) -> Span<scope s, Element> {...}
}
```

All of the forms that are valid as [scope arguments](#scope-arguments) are also valid as normal expressions.
They have type `Scope<s>`, where `s` is the scope that the scope argument resolves to.

The `Scope` type is defined in the standard library:

```swift
@frozen struct Scope<scope s> {}
```

`Scope` does not permit its scope argument to be narrowed, since it's meant to be a method for explicitly specifying an exact scope.

### Scope-generic type parameters

A type parameter or associated type may be declared with a scope signature:

```text
generic-parameter ::= type-name generic-parameter-clause generic-where-clause?

protocol-associated-type-declaration ::= attributes? access-level-modifier? associatedtype typealias-name generic-parameter-clause? type-inheritance-clause? typealias-assignment? generic-where-clause?
```

The `generic-parameter-clause` may contain only scope parameters.

Requirements in the `generic-where-clause` of an `associatedtype` declaration which refer to scope parameters declared in the `generic-parameter-clause` apply to the scope signature of the associated type, not to the requirement signature of the protocol.

The type corresponding to a type parameter or associated type with scope signature $Sig_P$ must be an unsaturated scope-generic type with a scope signature $Sig_T$ such that $Sig_T$ is a generalization of $Sig_P$:
- $Sig_P$ and $Sig_T$ have the same number of scope arguments and
- the scope arguments of an opaque specialization of $Sig_P$ satisfy the requirements of $Sig_T$.

For example:

```swift
protocol Iterable<Element, Failure>: ~Copyable, ~Escapable {
  /// We want to allow the Element associated type to be non-Escapable,
  /// but its scope restrictions are inherent to it: they're the same
  /// restrictions everywhere we use the associated type, and we will
  /// ultimately derive them from the type of Self. Therefore, Element
  /// is not scope-generic.
  associatedtype Element: ~Copyable & ~Escapable

  /// The BorrowingIterator associated type is expected to be non-Escapable,
  /// but its scope restrictions are *not* always the same or derived from
  /// the type of Self. Instead, we will apply different, narrower scope
  /// restrictions wherever we use this associated type in the protocol.
  /// Therefore, BorrowingIterator is scope-generic.
  associatedtype BorrowingIterator<scope s>: BorrowingIteratorProtocol<Element, Failure> & ~Copyable & ~Escapable

  /// References to BorrowingIterator are unsaturated types, so we
  /// can apply scope arguments to them, as we do here. The iterator
  /// we get back is scoped to the borrow of self that we do for this
  /// call.
  func makeBorrowingIterator() -> BorrowingIterator<scope &self>
}
```

These rules imply that the program can use scope-generic `typealias`es to bridge between differences in scope signatures.
However, this poses some implementation challenges and will likely not be implemented immediately.

### Library adoption

Swift has so far refrained from generalizing most existing library types and protocols to support `~Escapable` types.
In most cases, this has been driven (at least in part) by concerns about how lifetime restrictions will be interpreted under the existing model.
The model of scope restrictions introduced by this proposal is designed to address this concern, potentially unblocking generalization to `~Escapable` types.
Actual adoption will still need to be considered case-by-case.

Generalizing a protocol by removing the `Escapable` constraint from an associated type is not always a source-compatible change because of the impact on generic code written in terms of the protocol, including protocol extensions.
However, Swift's rules for [suppressible constraints][SE-0503] mean that it is fine to remove `Escapable` constraints from `Self` and any primary associated types, since existing generic code will continue to implicitly assume the removed constraint.

#### `Iterable`

We propose generalizing the `Iterable` protocol by making the `Element` associated type `~Escapable`.
Since this is a primary associated type, this is a source-compatible change.
We have already discussed this example briefly in the section on [scope-generic type parameters](#scope-generic-type-parameters), but we'll elaborate on the reasoning here.

`Element` is an ordinary associated type.
This imposes a subtle restriction on implementations of `Iterable` that is important to discuss.

Ordinary associated types are always *consistent*: there is a unique binding of that associated type for any particular conforming type.
For example, `Dictionary` conforms to `Sequence`, so for any given dictionary type `Dictionary<Key,Value>`, there is a unique `Element` associated type, which happens to be the tuple type `(key: Key, value: Value)`.
Everything needed to express this element type can be derived from the dictionary type.

What this means for scope restrictions is that the scope arguments in `Element` *also* must be derivable from the `Self` type.
This is fine for container types like `Array` that are fully parametric over their `Element` type, including any scope restrictions they might carry.
(In fact, it comes with a very nice theorem about that parametricity, because the type system itself enforces that nothing that `Array` (or `Iterable`) does with its elements can ever disturb or narrow their scope restrictions.)
But it can be limiting for *abstract* containers that wish to synthesize their elements during iteration, because the type of those elements must somehow be derivable from the type of the container.

For example, you cannot write a `Permutations` type whose iterator lazily generates permutations of `0..<N` as temporary spans:

```swift
struct Permutations: Iterable {
  typealias Element = Span<Int>

  private let n: Int

  func makeBorrowingIterator() -> BorrowingIterator {
    return .init(n: n)
  }

  struct BorrowingIterator {
    private let n: Int
    private var storage: [Int]
    ...
  }
}
```

The iterator has to produce spans whose scope somehow depends only on things expressed in the `Permutations` type.
This contradicts the idea of lazily generating temporary spans that are only valid for a single iteration.
Or in formal terms, `Permutations.Element` cannot just be `Span<Int>`; it must be a *saturated* type, `Span<s, Int>`, for some scope argument `s`.
But what could `s` possibly be besides `immortal`, which surely isn't implementable without leaking every permutation the iterator makes?

Now, we *can* describe that situation in the system suggested by this proposal.
We just need to be able to fill in specific scope restrictions for different uses of the `Element` associated type.
To do that, we could make `Element` [scope-generic](#scope-generic-type-parameters):

```swift
protocol SGIterable<SGElement> {
  associatedtype SGElement<scope s>: ~Copyable, ~Escapable

  associatedtype SGBorrowingIterator<scope s>:
    ~Copyable, ~Escapable, SGBorrowingIteratorProtocol
    where SGBorrowingIterator.SGElement == SGElement

  func makeSGBorrowingIterator() -> SGBorrowingIterator<scope &self>
}

protocol SGBorrowingIteratorProtocol<SGElement> {
  associatedtype SGElement<scope s>: ~Copyable, ~Escapable

  mutating func nextSpan() -> Span<scope &self, SGElement<scope &self>>
}
```

This permits `nextSpan` to specifically produce spans of elements where both the span and the elements in the span are only valid until the next use of the iterator.

That would be more general, but it would not necessarily be a good design for `Iterable`.
When working with containers like `Array` that are purely parametric over their element type, it is expected that iteration will preserve that type.
But this scope-generic iterator always narrows the scope restriction of the element to a single call to `nextSpan`.
This would make generalizations to `~Escapable` types significantly more restrictive, when in fact most abstractions *are* purely parametric and should work without modification.
So even if Swift provided something like `SGIterable`, we would still want a refining protocol like `Iterable` to exist that guaranteed a consistent type for its `Element`.

Furthermore, it would be very problematic for different protocols in the hierarchy to disagree about the *kind* of the `Element` associated type, like whether it is scope-generic or not.
The compiler would not know how to interpret references to `Element`.
Since we want future refinements of `Iterable` to declare a consistent `Element` type, and may even try to unify the hierarchy with the existing `Sequence` / `Collection` protocols (which also declare a consistent `Element` type), it is best to reserve `Element` for this purpose and consider whether there's room for future generalizations above `Iterable`.

`Iterable`'s `BorrowingIterator` associated type does not have these same consistency considerations.
A `BorrowingIterator` really does need to be scope-restricted to a specific borrow of the iterable type: the borrow done for the call to `makeBorrowingIterator()`.
Since this scope is "local" to a specific requirement and not derived from the `Self` type, the associated type must be scope-generic.
Thus, as the example in the [scope-generic type parameters](#scope-generic-type-parameters) section already showed, `Iterable` ultimately looks like this:

```swift
protocol Iterable<Element, Failure>: ~Copyable, ~Escapable {
  associatedtype Element: ~Copyable & ~Escapable

  associatedtype BorrowingIterator<scope s>: BorrowingIteratorProtocol<Element, Failure> & ~Copyable & ~Escapable

  func makeBorrowingIterator() -> BorrowingIterator<scope &self>
}
```

#### `Span` and `Ref` types

The `Span` and `Ref` types all gain a single, `narrowable` scope parameter.
Additionally, `Span`, `MutableSpan`, and `OutputSpan` are all generalized to permit their `Element` type parameter to be `~Escapable`, and  `Ref` and `MutableRef` are generalized to permit their `Value` type parameter to be `~Escapable`.
The type parameters of `Span` and `Ref` are `narrowable`; the others are not.

```swift
struct RawSpan<scope elements> { ... }
struct MutableRawSpan<scope elements> { ... }

struct Span<scope elements, narrowable Element: ~Copyable & ~Escapable> { ... }
struct MutableSpan<scope elements, Element: ~Copyable & ~Escapable> { ... }
struct OutputSpan<scope elements, Element: ~Copyable & ~Escapable> { ... }

struct Ref<scope value, narrowable Value: ~Copyable & ~Escapable> { ... }
struct MutableRef<scope value, Value: ~Copyable & ~Escapable> { ... }
```

#### `UniqueArray`

Recent container types like `UniqueArray` that do not yet have conformances to `Sequence` and `Collection` should be immediately generalizable to support `~Escapable` elements as soon as `Iterable` permits them.

#### `Sequence`, `Collection`, and `MutableCollection`

The parametricity of `~Escapable` type parameters under this design makes generalizing Swift's existing collections to support `~Escapable` elements relatively easy.
Derived collections, like slices, simply need to carry the same scope restrictions as the original collection, presumably by being parameterized by the original element type.
This is a much simpler problem than we would face with trying to support `~Copyable` elements in these protocols, where e.g. the basic design of `Iterator` relies on producing an ownership-independent iterator value that can somehow still provide access to the original elements.

However, that is not to say that there wouldn't be challenges to overcome.
The `Iterator` and `SubSequence` associated types need to be allowed to be `~Escapable` because of `Element`, but source compatibility relies on them being `Escapable` whenever `Element` is.
This seems like a relatively tractable problem, but nonetheless, it would need to be solved.

#### `Array`, `Dictionary`, etc.

Supporting `~Escapable` elements in the `Sequence` and `Collection` protocols is probably a blocker for supporting them in the standard types that conform to them, like `Array` and `Dictionary`.
Otherwise we expect that this generalization should be straightforward because of parametricity.

### Class member overrides

(to be written)

### Protocol conformance

(to be written)


## Future directions

This proposal is meant to be an omnibus proposal that covers all the features necessary in order to adopt scope parameters throughout the Swift standard library.
Scope-generic type parameters are necessary in order to model the `BorrowingIterator` associated type of Swift's `Iterable` protocol.
Scope-generic function types are necessary in order to model the parameter function of the `withTemporaryAllocation` function, and probably others.
That is why this is such a large proposal.
Nonetheless, there are predictable features that it does not include.

### Associated scopes

Associated types are the reflection into protocols of the type parameters of generic types.
Similarly, to directly reflect the scope parameters of scope-generic types into protocols would require an *associated scope*.

This is necessary if the protocol wants to apply a specific scope to types in its requirement signatures.
For example, consider a protocol that represents a source of `Span`s:

```swift
protocol SpanSource {
  associatedtype Element
  associatedscope spans
  func forEachSpan(operation: (Span<spans, Element>) -> Void)
}
```

The protocol wishes to express that the spans must be valid for some type-linked scope, something broader than just the call to the `operation` passed to `forEachSpan`.
There is no way to talk about this in the protocol without having an associated scope binding.

This protocol might have the following conforming type, which represents the lazy concatenation of two spans:

```swift
struct SpanConcatenation<scope firstScope, scope secondScope, Element> {
  var first: Span<firstScope, Element>
  var second: Span<secondScope, Element>
}

extension SpanConcatenation: SpanSource {
  // From the declaration of forEachSpan, we can infer:
  //   spans == firstScope ^ secondScope
  // We would need some syntax to specify this directly when it
  // cannot be inferred.

  func forEachSpan(operation: (Span<firstScope ^ secondScope, Element>) -> Void) {
    operation(first)
    operation(second)
  }
}
```

But we don't need this feature immediately.
It is often not necessary to reflect associated scopes into protocols just to generalize over non-escapable types.
Another approach is to permit `Self` or an associated type to be `~Escapable`.
This does not constrain the exact cause and structure of the non-escapability; the type system will just preserve whatever it is wherever that type is used in the protocol requirements.
For example, we could rewrite our `SpanSource` protocol like follows:

```swift
protocol ElementSource {
  associatedtype Element
  associatedtype Container: Iterable & ~Escapable & ~Copyable
    where Container.Element == Element
  func forEachContainer(operation: (borrowing Container) -> Void)
}
```

`SpanConcatenation` could then still conform to `ElementSource`, using `Span<firstScope ^ secondScope, Element>` as its `Container` associated type.
This has different trade-offs and possibilities.

### Addressable value and scope parameters

Swift defaults to allowing borrowed values to be passed directly in registers.
This can be a nice optimization, but it means that the address of the value cannot be taken without narrowing the scope of the borrow.
This quietly affects the `Span(ofOne:)` initializer added by [SE-0551][], which can sometimes produce spans with an unexpectedly tight scope restriction because of this.

We could leverage scope parameters to give us a convenient mechanism for implicitly and precisely propagating the requirement that a borrowed parameter be passed indirectly.
We would need to carefully investigate the ABI implications of doing this, since we have some related rules already implemented in Swift's existing lifetime dependency model.
Still, we can sketch out what this feature might look like.

We would start by allowing a `borrowing` value parameter to be declared explicitly `@addressable`:

```swift
func createSpan<Element>(ofEither first: @addressable borrowing Element,
                         or second: @addressable borrowing Element)
  -> Span<scope first ^ scope second, Element>
```

A value parameter declared `@addressable` must be passed in a manner such that its address can be taken (e.g. by `Span(ofOne:)`) with the same scope as the parameter.
`@addressable` is therefore part of the type of the function and changes its ABI.

We would provide `@addressable` on parameters out of the general principle that important things should always have a way to spell them explicitly.
However, our goal would be to never need to write it explicitly on value parameters.
Instead, it should always be inferrable from the signature of the function by recognizing that specific scope arguments require addressability for any associated borrows.
This works in a manner similar to scope constraint inference.

Types could explicitly declare their scope parameters to be `@addressable`:

```swift
struct Span<@addressable scope elements, Element> { ... }
```

In the signature of a function, initializer, or subscript, if the access scope of a `borrowing` parameter resolves to a scope parameter `p`, and there is a scope argument somewhere in the signature that corresponds to an `@addressable` scope parameter and which contains `p`, then the `borrowing` parameter would be implicitly `@addressable`.

A scope argument "contains" a scope `p` if it is a reference to `p` or an intersection of scope arguments, one of which contains `p`.

The scope parameters of all the `Span` types would be `@addressable`.
Ideally this would be inferred for other types that store spans internally, but this is tricky; we generally try not to infer things about type parameters from the contents of a type definition this way.


## Alternatives considered

For a protracted discussion of why we decided that a different approach from the experimental lifetime dependencies feature was needed, it's best to read the [extensive writeup][scope-restrictions] we've previously written.

We considered scope/lifetime restrictions from several different languages before settling on this basic approach.

### Language comparison: Rust

The proposed feature here owes a great deal to Rust; it would be absurd to pretend that it isn't heavily based on it.
Nonetheless, it does differ from the Rust design in some ways.
Some of these differences are things that the Rust community has discussed before and simply not acted on; others are apparently novel.

#### Scope constraint syntax

Some of the differences are purely cosmetic.
For example, Rust writes lifetime constraints with a colon, where `a: b` means that `a` must outlive `b`.
This feels like an abuse of syntax to us; you can abstractly reason through *why* "`a` is constrained by `b`" means an outlives relationship, but it can be hard to interpret, and Rust programmers sometimes struggle to remember how it goes.
Our proposed `>=` syntax seems strictly better.

#### Access scopes

Other differences are driven by broader language divergences.
For example, Rust makes parameter ownership explicit in the parameter type (the choice between `T`, `&T`, and `&mut T`), whereas Swift makes top-level ownership a modifier on the parameter (`consuming`, `borrowing`, and `inout`, respectively).
This means that Swift needs a separate concept (and syntax) to specify access scopes on these modifiers.
Rust can simply allow a lifetime annotation to be written after the `&` or `& mut` as you normally would in these types.[^1]

[^1]: This is technically still a special syntax in Rust, since `&` types have special syntax.
      The point is that it works the same wherever you write it, whereas Swift has to have different rules for, say, a `borrowing` parameter than for a `Ref` type, even if these are closely related.

Similarly, Rust makes `self` parameters explicit, and so lifetime annotations can just be written on them directly, whereas Swift's implicit `self` parameters need special consideration.

#### Inference and sugar

Both Rust and this proposal include the ability to infer simple scope signatures for functions, including inferring simple dependencies of results on parameters.
Rust calls this "lifetime elision".
There are some differences, though, driven by both language differences and design philosophy.

One language-driven difference arises from the fact that Swift parameters default to being borrowed.
Almost any Swift parameter can therefore reasonably be the subject of a dependency.
So while Rust's inference can simply ignore parameters of type, say, `i32`, because they are owned and do not involve any lifetime annotations, Swift's cannot.
This creates an extra incentive to make it easier to express simple dependencies explicitly.

In Rust, once you need to write any lifetime annotations in a signature, you need to add a lifetime parameter list to the function to bind that lifetime.
The existence of that list then suppresses the ability to infer lifetime annotations within the function signature.
This creates a substantial syntax cliff between elided and unelided signatures.
This cliff would be extremely painful in Swift because of access scopes, but we wouldn't want it anyway.

These considerations drive the choice to offer sugar for simple dependencies: in particular, the `scope` operator's ability to extract access and type-based dependencies from parameters.
This means you don't need to introduce scope parameters just to say that the result depends on a particular parameter in some sufficiently simple way, like a `Ref` that has the same scope as the borrow of a parameter, or which simply propagates the scope restriction of the parameter value:

```swift
func subspans<T>(of span: Span<T>) -> [Span<scope span, T>]
```

The main place this proves inadequate is when you need to tie the scopes of two nested types together, like so:

```swift
// We might want to force all of these references to have the same scope.
// This will require a scope parameter.
func merge<T>(left: [Ref<T>], right: [Ref<T>]) -> [Ref<T>]
```

And this sort of thing can be fairly common.
We don't want to create a huge cliff when you need your first scope parameter.
Fortunately, the language rules around function calls, combined with the erasure semantics of the entire feature, mean that we can be very fast-and-loose with the exact list of scope parameters for a function.
That list essentially becomes an implementation detail of the compiler, one that doesn't even surface in the ABI.
(This would not work for types, because you can specify scope arguments explicitly for them.)
So we felt no compunction about inferring additional scope parameters even for functions that declare some explicitly.

```swift
// The code is now explicit about the scopes of the ref, but the access
// scopes for the parameters can stay implicit.
func merge<scope s, T>(left: [Ref<s, T>], right: [Ref<s, T>]) -> [Ref<s, T>]
```

Creating a large number of implicit scope parameters for access scopes would be burdensome for the implementation except that they can generally be folded into a single "body scope", a nameless scope that's simply known to outlive the function call.
This is possible for any access scope that isn't named elsewhere in the function signature.
In particular, existing function types that do not involve non-escapable types never have any non-"body" scope parameters.

#### Scope variance

Rust does not make variance (`narrowable`) explicit in the source.
Instead, lifetime and type variance are both inferred for a type based on the stored properties of the type.
Certain built-in types, like `&mut T`, are known to be invariant with respect to `T`.
If a `struct` has a field type that uses a type parameter in an invariant position like that, the type parameter is assumed to be invariant.
Otherwise, it is inferred to be covariant.
(Like Swift, Rust does not support arbitrary contravariance.)

Unfortunately, this is known to be bug-prone in Rust when interacting with unsafe code.
Types that are not pure "producers" of values of some dependent type --- like if they store values of that type with mutable reference semantics --- must be invariant in that type.
A *safe* implementation of such a type must use other such types in its implementation.
Assuming this bottoms out in an invariant type like `&mut T`, this will force Rust to infer the type parameter to be invariant.
But an *unsafe* implementation does not need to do this; it can use unsafe types that do not carry lifetime annotations.
In the absence of any other restrictions, Rust would therefore aggressively assume covariance (narrowability) of scope and type parameters in types with unsafe implementations.
To try to combat this problem, Rust requires all type and lifetime parameters to be used within the type, typically using the zero-sized [`PhantomData`][rust-phantom-data] type.
Programmers are meant to use a type argument for `PhantomData` that matches the semantics of their type, but this requires subtle reasoning about the correctness of the match in every dimension of analysis that Rust performs, and it is easy to get wrong.
We have chosen to make type parameters invariant (`nonnarrowable`) by default to avoid this safety problem.

We do default scope parameters to being `narrowable` because scope parameters are overwhelmingly safe to narrow in practice.
We believe that safety problems from this are unlikely.
It would require the type to have an unsafe implementation *and* have a mutable reference semantics relationship to some application of that scope parameter.
For example, you might have a primitive reference-semantics collection of `MutableRef<s, T>`.
The compiler will diagnose a safe implementation of such type because it will necessarily need to store a value of another type with the same semantics with respect to the scope parameter; by induction, the scope parameter should appear in an invariant position in that type.

For example:

```swift
struct MySafeRefCollection<scope span, scope refs, T>: ~Copyable {
  // The type parameter of MutableSpan is an invariant position, and so
  // all positions within it are also invariant. Therefore the narrowable
  // scope parameter 'refs' is used in an invariant position in the type
  // of this stored property, and the compiler will diagnose the error.
  let storage: MutableSpan<span, Ref<refs, T>>
}

struct MyUnsafeRefCollection<scope span, scope refs, T>: ~Copyable {
  // The implementation of this type stores Ref<refs, T> values into
  // this storage. The compiler will not see a reason to complain, but
  // it could be silently unsafe because of the implicit narrowability
  // of the 'refs' scope parameter. The programmer must explicitly
  // declare 'refs' to be 'nonnarrowable'.
  let storage: UnsafeMutableRawPointer
}
```


### Language comparison: Carbon

The analogous feature in Carbon is the [temporal safety model][carbon] for the strict subset of the language.
Carbon manages this using concepts of *place sets* and *invalidation effects*.
A place in this model is a logical set of locations in memory, such as the element storage of a particular dynamic array.
Every pointer is associated with a set of possible places that it might point at.
Operations can declare that they have invalidation effects on different places.
The language then enforces that pointers that may point into a place cannot be used after that place has been invalidated.

In some important ways, the Carbon model is significantly more permissive than the feature we propose here.
In particular, Carbon permits arbitrary aliasing of memory.
You can create as many mutable pointers into the same place as you'd like, and they can all be used freely as long as it can be proven that the place hasn't yet been invalidated.
This is critically important for Carbon's core goal of supporting C++-derived programming patterns, in which aliasing is pervasive and idiomatic.

There are some abstract reasons to not want all of that permissiveness.
Mutable aliasing can be difficult for programmers.
Even in the absence of safety issues, reentrant modification poses real challenges for reasoning about the correctness of code.
And those challenges can turn into safety problems in the implementation of intended-to-be-safe abstractions, where the code falls back on unsafe features and the compiler hits the limit of what it can check.
But Carbon does limit this to a degree, and there are surely some patterns of aliasing that can still be locally reasoned about.
In principle, Swift might be able to find a compromise position that we consider acceptable.

The more basic problem with adopting Carbon's model is that Swift already requires an absence of mutable aliasing in a lot of different situations.
[SE-0176][] established rules for exclusivity in which, for example, functions with `inout` parameters can assume that no other contexts can access that memory in any way while the function is still running.
And functions can depend on that for maintaining their basic safety.
A function can move the current value out of an `inout` parameter, do arbitrary work, and then re-initialize the parameter before returning.
An alias could potentially observe an uninitialized variable during that critical section.
So Swift has a basic responsibility to ensure a lack of aliasing in most situations, not just a lack of invalidation.
This rules out most of the code patterns that would make the model compelling.


## Acknowledgments

The authors have talked to many people during the development of this design, but we'd like to especially call out our closest collaborators: Andrew Trick, Doug Gregor, Joe Groff, Tim Kientzle, and Holly Borla.


[SE-0176]: https://github.com/swiftlang/swift-evolution/blob/main/proposals/0176-enforce-exclusive-access-to-memory.md
[SE-0377]: https://github.com/swiftlang/swift-evolution/blob/main/proposals/0377-parameter-ownership-modifiers.md
[SE-0446]: https://github.com/swiftlang/swift-evolution/blob/main/proposals/0446-non-escapable.md
[SE-0447]: https://github.com/swiftlang/swift-evolution/blob/main/proposals/0447-span-access-shared-contiguous-storage.md
[SE-0503]: https://github.com/swiftlang/swift-evolution/blob/main/proposals/0503-suppressed-associated-types.md
[SE-0519]: https://github.com/swiftlang/swift-evolution/blob/main/proposals/0519-ref-mutableref-types.md
[SE-0551]: https://github.com/swiftlang/swift-evolution/blob/main/proposals/0551-span-of-one.md
[lifetime-dependencies]: https://forums.swift.org/t/experimental-support-for-lifetime-dependencies-in-swift-6-2-and-beyond/78638
[scope-restrictions]: https://forums.swift.org/t/a-possible-type-based-model-for-scope-restrictions-on-escapable-types/88856
[single-yield]: https://forums.swift.org/t/pitch-single-yield-functions/90319
[carbon]: https://docs.carbon-lang.dev/docs/design/safety/#temporal-safety
[rust-phantom-data]: https://doc.rust-lang.org/nomicon/phantom-data.html
