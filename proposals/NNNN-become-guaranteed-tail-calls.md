# Guaranteed tail calls with `become`

* Proposal: [SE-NNNN](NNNN-become-guaranteed-tail-calls.md)
* Authors: [Ben Cohen](https://github.com/airspeedswift), [Pavel Yaskevich](https://github.com/xedin)
* Implementation: [swiftlang/swift#NNNNN](https://github.com/swiftlang/swift/pull/NNNNN), [swiftlang/swift-syntax#NNNN](https://github.com/swiftlang/swift-syntax/pull/NNNN)
* Experimental Feature Flag: `BecomeStatements`

## Summary of changes

Adds a `become` statement that ends the current function or closure by calling
another one and returning its result, with a guarantee that the call reuses the
caller's stack frame. A chain of `become` calls runs in constant stack space at
every optimization level, or the compiler explains why it cannot. Also adds a
`tail` calling convention, `@convention(calling: tail)`, for function types and
function declarations, under which functions and closures with different
signatures can tail call each other.

## Motivation

Some programs are most naturally written as a set of functions that each do a
small piece of work and then hand control to the next. The best-known example
is an interpreter. Each opcode is implemented by a handler function, and every
handler ends by looking up the handler for the next opcode and jumping to it:

```swift
typealias Handler = (inout Interpreter, Int) -> Int

func opAdd(_ vm: inout Interpreter, _ pc: Int) -> Int {
  vm.push(vm.pop() &+ vm.pop())
  return handlers[vm.opcode(at: pc + 1)](&vm, pc + 1)
}
```

Threading dispatch through tail calls—whether by indexing a handler table with
the next opcode token as above (*tail-call token threading*), or by storing
handler pointers or closures directly in the decoded program (*direct* or
*closure-compiled threading*)—is the fastest portable way to structure an
interpreter. Each handler is a small function that the register allocator can
treat on its own, the interpreter's state stays in argument registers from one
handler to the next, and every handler ends with its own indirect branch.
Those separate branches are much easier for the processor's branch predictor
than a single shared dispatch point. Production interpreters get this shape by
writing their dispatch loop in assembly or in a portable assembler, as
JavaScriptCore's LLInt does, or by using a C compiler extension such as
Clang's `[[clang::musttail]]` attribute, as the protobuf parser `upb` and the
CPython 3.14 interpreter do.

In Swift, this code is correct only if every `return handlers[...](...)` is
compiled as a jump rather than a call. Swift currently makes no such promise. The
optimizer often turns a call in tail position into a jump at `-O`, but:

- At `-Onone`, nothing is turned into a jump. A debug build of the interpreter
  overflows the stack after a few hundred thousand instructions, so the program
  cannot be debugged in the configuration that exists for debugging.
- Even at `-O`, the transformation is a best-effort optimization. It silently
  stops happening when the function has any work left to do after the call. A
  local whose last use is before the call, but whose release comes after it,
  is enough. So is a `defer`, or an argument that needs reabstraction. Such a
  change looks harmless in review and turns a constant-stack program into one
  that crashes on large inputs.
- There is no way to ask the compiler whether a call was turned into a jump.

The workarounds are each costly and unergonomic:

- **A loop with a `switch` over the opcode** keeps the stack flat, but every
  handler becomes a `case` of one very large function. The interpreter's state
  must then be kept in local variables that the register allocator handles
  across the whole function, and all dispatch goes through one indirect branch.
  For an Embedded Swift port of the WasmKit WebAssembly interpreter, replacing
  its token-threaded `switch` loop with `become` handlers reduced the time of a
  ray-tracing benchmark from 24.1 to 15.6 seconds on the same machine, while
  keeping the stack, program counter and guest memory in safe
  `~Escapable & ~Copyable` `MutableSpan` and `MutableRawSpan` cursors.
- **A trampoline or jump-table loop**, where a driver loop calls each handler
  through a table (or each handler returns the next handler to the loop), keeps
  the stack flat at the cost of an extra call and return per operation from a
  single shared indirect branch, and makes the state round-trip through memory.
- **Writing the dispatch in C or assembly** and calling it from Swift gives up
  Swift's safety and ownership checking in exactly the code where the
  interesting state lives. Non-copyable and non-escapable Swift types such as
  `Span`, `MutableSpan` and `MutableRawSpan` cannot cross a C calling
  convention at all, so C trampolines force hot interpreter state back to raw
  pointers.

The same need comes up outside interpreters: state machines, parsers and
lexers written as one function per state, continuation-passing code, and
mutually recursive algorithms whose recursion depth depends on the input.

## Proposed solution

This proposal adds two things:

- a `become` statement. `become` is followed by a call. It ends the current
  function, makes the call, and returns the call's result to the current
  function's caller;
- a `tail` calling convention, written `@convention(calling: tail)` on a
  function, closure or function type. Functions that use it can `become` one
  another more freely than under Swift's default calling convention, including
  through function values such as the entries of a handler table.

Together they let the interpreter from the motivation dispatch from one handler
to the next with guaranteed tail calls:

```swift
typealias Handler = @convention(calling: tail) (inout Interpreter, Int) -> Int

let handlers: [Handler] = [opPush, opAdd, opHalt]

@convention(calling: tail)
func opAdd(_ vm: inout Interpreter, _ pc: Int) -> Int {
  vm.push(vm.pop() &+ vm.pop())
  become handlers[vm.opcode(at: pc + 1)](&vm, pc + 1)
}
```

The call is guaranteed to reuse the caller's stack frame. A chain of `become`
calls of any length runs in constant stack space at every optimization level,
including `-Onone`. If the compiler cannot make the guarantee for a particular
`become`, it reports an error that says why. It does not fall back to an
ordinary call:

```swift
func process(_ input: Input) -> Int {
  defer { log("done") }
  become step(input)
  // error: 'become' cannot guarantee a tail call because code must run after
  // the call returns
  // note: a 'defer' block or the end of a dynamically enforced access cannot
  // run after a tail call
}
```

Because the caller's frame is gone by the time the callee runs, `become`
differs from `return` in one important way. **The caller's local values are
destroyed before the call, not after it.** A value the callee needs must be
handed to it, either by passing it to a `consuming` parameter or by forwarding
a parameter that the caller itself received:

```swift
final class Machine { var steps = 0 }

func run(_ m: consuming Machine, _ n: Int) -> Int {
  if n == 0 { return m.steps }
  let scratch = Scratch()      // destroyed before the call
  m.steps += scratch.cost
  become step(m, n - 1)        // ownership of 'm' passes to 'step'
}
```

A call that would need the caller to keep something alive during the call is
an error. Examples are a borrow of a local value, or `inout` access to a local
variable:

```swift
func sum(_ total: inout Int, _ n: Int) -> Int {
  var running = total
  become accumulate(&running, n)
  // error: 'become' cannot guarantee a tail call because the call borrows a
  // value that the caller owns
  // note: pass the value to a 'consuming' parameter so that the callee owns it
}
```

Under Swift's default calling convention, a tail call requires the callee to
take the same parameters as the caller and to be a function rather than a
closure value, and a method can only tail call a method on `self`. The `tail`
convention lifts those restrictions. That is what allows the handler table
above. It also makes it possible, for example, to compile a program into
closures that tail call each other:

```swift
typealias Instruction = @convention(calling: tail) (Program, Int, Int) -> Int

final class Program {
  let code: [Instruction]
  init(_ code: [Instruction]) { self.code = code }
}

func makeAdd(_ k: Int) -> Instruction {
  { program, pc, acc in
    become program.code[pc + 1](program, pc + 1, acc &+ k)
  }
}
```

## Detailed design

### Grammar

`become` is a new statement:

```
statement → become-statement ';'?
become-statement → 'become' expression
```

`become` is a contextual keyword, like `discard` from
[SE-0390](0390-noncopyable-structs-and-enums.md). It begins a `become`
statement only when it appears at the start of a statement and the next token
is on the same line and is one of:

- an identifier, such as `step` in `become step(n)`;
- `self`, `Self` or `super`;
- `try` or `await`;
- a `$`-prefixed identifier, such as `$0`.

These are the tokens a call normally starts with. A call that starts
differently, such as the implicit member call `.make(n)`, can be written with
an explicit base, as in `become Self.make(n)`. In every other position,
`become` is an ordinary identifier, so the following keep their existing
meaning:

```swift
become(x)          // a call to a function named 'become'
become (x)         // the same call, written with a space
become.value       // a member of a value named 'become'
become .value      // the same member, written with a space
become[0]          // a subscript of a value named 'become'
become [0]         // the same subscript, written with a space
become = 2         // an assignment to a variable named 'become'
become { ... }     // a call with a trailing closure
become             // a value named 'become', followed by
f()                // a separate call on the next line
```

A `become` statement may not have a statement label. As with `return`, labels
are only valid on statements that `break` or `continue` can refer to.

`become` is a statement, not an expression, so `try` is written on the call:
`become try f()`. Writing `try become f()` is an error, with a fix-it that
moves the `try`.

### Where `become` may appear

A `become` statement may appear in the body of a function, method (including
`static` and `class` methods), or closure. Like `return`, it ends the enclosing
function or closure, and code after it in the same block is unreachable.

`become` is an error in each of these positions:

- outside a function or closure body, such as in top-level code;
- in an `@autoclosure` expression;
- in a `defer` block, from which `return` is also not allowed;
- in an `async` function or closure (including a closure inferred to be `async`
  from an `await` in its body). Asynchronous functions use a different calling
  convention, which is discussed in [Future directions](#future-directions);
- in an `if` or `switch` expression branch, which `return` cannot leave either
  ([SE-0380](0380-if-switch-expressions.md)). Use an `if` or `switch`
  statement instead;
- in a `@_transparent` function, whose body is always inlined into its caller,
  which would copy the call out of tail position;
- in an initializer or a deinitializer. Neither has a result for the call to
  provide: `return` in their bodies takes no value. A deinitializer also has
  work left after its body, which destroys the instance's stored properties;
- in a property or subscript accessor.

The [Future directions](#future-directions) section discusses lifting the
restrictions on accessors and `async` functions.

### The operand

The operand of `become` must be a function call. It may be preceded by `try`
or `await` and it is type-checked against the function's result type. Unlike the operand
of a `return`, the call's result must *be* the function's result. Nothing may
be applied to it after the call, so each of these is an error:

```swift
func f() -> Int? {
  become g()          // error: 'become' call returns 'Int', which would have
                      // to be converted to 'Int?' after the call
}

func h() -> Int {
  become makePair().first   // error: 'become' requires a function or method call
                            // ('.first' is applied to the call's result)
  become try! throwing()    // error: 'become' requires a function or method call
                            // ('try!' checks for an error after the call)
}

func i() -> Int? {
  become try? throwing()    // error: 'become' requires a function or method call
                            // ('try?' catches the error and wraps the result
                            // in an optional after the call)
}
```

The callee can be any function value. It can be a global function, a method, or
a value loaded from a table of functions, as in the interpreter example above.

### Type checking and overload resolution

The operand of a `return` is type-checked with the function's result type as
its contextual type, and its value may be implicitly converted to that type.
Every such conversion is code that runs after the call has produced its result,
which `become` does not allow. The operand of a `become` is therefore
type-checked with the requirement that the call's result type is *the same as*
the function's result type. No implicit conversion of the result is considered,
including:

- wrapping the result in an optional;
- implicitly force-unwrapping a result of implicitly unwrapped optional type
  (`T!`);
- erasing the result to an existential type, or upcasting it to a superclass;
- converting a `Never` result to the function's result type;
- erasing a result whose type refers to an existential opened for the call,
  as in `become identity(x)` where `x` has type `any P` and `identity` is
  generic over `T: P`.

For the same reason, a `become` never infers the underlying type of an opaque
result type. Only a call whose result is that same opaque type is allowed, as
in a recursive call:

```swift
func countdown(_ n: Int) -> some P {
  if n == 0 { return S() }   // infers the underlying type 'S'
  become countdown(n - 1)    // OK: the result already has type 'some P'
}
```

This equivalence requirement is part of overload resolution. It is not a check made after
an overload has been chosen. An overload whose result would need a conversion
is not a viable candidate for a `become` call. As a result, the type checker picks
an overload that needs no conversion when there is one, even if it would have
ranked another overload higher for the same expression after `return`:

```swift
func lookup(_ key: Int) -> Int { ... }
func lookup(_ key: Double) -> Int? { ... }

func find(_ key: Double) -> Int? {
  return lookup(1)   // calls lookup(_: Int), which the literal '1' prefers,
                     // and wraps its result in an optional
}

func findTail(_ key: Double) -> Int? {
  become lookup(1)   // calls lookup(_: Double); lookup(_: Int) is not a
                     // candidate because its result would need a conversion
}
```

So replacing `return` with `become` can change which function is called, and
not only cause an error. When no candidate's result type matches exactly, the
error names the call's result type and the function's result type, as in the
example in the previous section. The same rule applies when the function
returns `Void`: `become f()` chooses an overload of `f` that returns `Void`.
The thrown error type takes part in overload resolution in the same way, as
described in [Throwing calls](#throwing-calls).

The callee's calling convention takes part in overload resolution in the same
way. A `become` can only call a function that uses the enclosing function's
calling convention (see [The `tail` calling convention](#the-tail-calling-convention)), so a candidate
with a different convention is not viable for a `become` call. An ordinary
call has no such requirement, so here too `return` and `become` can choose
different overloads:

```swift
func step(_ n: Int) -> Int { ... }
@convention(calling: tail) func step(_ n: Double) -> Int { ... }

@convention(calling: tail)
func run(_ n: Double) -> Int {
  return step(1)   // calls step(_: Int), which the literal '1' prefers
}

@convention(calling: tail)
func runTail(_ n: Double) -> Int {
  become step(1)   // calls step(_: Double); step(_: Int) is not a candidate
                   // because it uses the default calling convention
}
```

When no candidate has a matching convention, the call is diagnosed during
type checking, with the error shown in [The `tail` calling convention](#the-tail-calling-convention).

These rules apply only to the call's result, its thrown error and the callee's
calling convention. Conversions of the arguments happen before the call and are
type-checked as usual. They are still subject to the
[signature compatibility](#signature-compatibility-and-calling-conventions) rule below.

### Throwing calls

In a throwing function, `become try f()` hands both the result and any error
thrown by `f` to the caller:

```swift
func run(_ m: consuming Machine) throws(Trap) -> Int {
  ...
  become try handlers[m.opcode](m)
}
```

Just as the call's result must be the function's result, the error type thrown
by `f` must be exactly the error type thrown by the enclosing function.
Converting the error would require code to run on the error path after the
call. Untyped `throws` is `throws(any Error)`, so:

- a call that throws a concrete type `E` cannot be tail called from a function
  with untyped `throws`, because the error would have to be boxed into
  `any Error` after the call, and a call with untyped `throws` cannot be tail
  called from a function that throws `E`;
- a call that throws `E` cannot be tail called from a function that throws a
  different type;
- a non-throwing call cannot be tail called from a throwing function, because a
  throwing function also reports to its caller whether it threw.

Like the result type, the thrown error type is part of
[overload resolution](#type-checking-and-overload-resolution). A candidate
whose error would need a conversion is not viable, and a generic thrown error
type is inferred to be exactly the function's:

```swift
func decode(_ n: Int) throws(DecodeError) -> Value { ... }
func decode(_ n: Double) throws -> Value { ... }

func read(_ n: Double) throws -> Value {
  return try decode(1)   // calls decode(_: Int), which the literal '1'
                         // prefers; a 'DecodeError' it throws is converted
                         // to 'any Error'
}

func readTail(_ n: Double) throws -> Value {
  become try decode(1)   // calls decode(_: Double); decode(_: Int) is not a
                         // candidate because its error would need a conversion
}
```

A `become try` cannot appear in the body of a `do` statement that has `catch`
clauses, including inside nested statements. An error thrown by the call would
have to be matched against those clauses, and caught, in a frame that no longer
exists:

```swift
func load(_ id: Int) throws(StoreError) -> Record {
  do {
    become try fetch(id)
    // error: 'become' cannot guarantee a tail call because code must run
    // after the call returns
  } catch .notFound {
    return .empty
  }
}
```

A `become` of a call that does not throw can appear anywhere in a `do`
statement, and a `become try` can appear in a `catch` clause, from which errors
propagate to the caller.

See [Platform support](#platform-support) for a current code generator limitation on throwing tail calls.

### Lifetimes and ownership

A `become` statement is evaluated in this order:

1. The callee and the arguments are evaluated, in the usual order. This
   includes the values of any default arguments.
2. Every value and variable in the function's scope that the call does not use
   reaches the end of its lifetime, as it would before a `return`. Owned values
   are destroyed, local storage is deallocated, and scopes such as formal
   accesses - end. Values the call does not use include parameters that are not
   forwarded to the call.
3. The call is made, reusing the caller's frame.

It follows that each argument of the call must be one of the following:

- a value whose ownership passes to the callee: an owned value passed to a
  `consuming` parameter, including through `consume`;
- a value of a trivial type, such as an `Int` or an `UnsafePointer`;
- a parameter of the enclosing function, or part of one, passed on as a
  borrowing or `inout` argument. Such a parameter is owned by the caller's
  caller and remains valid throughout the call. Its storage is not owned by
  the frame being replaced;
- a value borrowed from storage that outlives the call and that nothing can
  modify during it: a global `let`, a `let` property of a class instance that
  is itself one of these values, or an element of an array that is.

The same rule governs the callee itself when `become` calls a closure value
that carries a reference-counted capture context, because calling a closure
uses that context until the call returns. The compiler borrows the closure's
context at `+0`—emitting no retain before the jump and needing no release after
it—when the closure value is kept alive throughout the call by:

- an immutable `let` global (such as a global dispatch table `let ops: [Inst]`);
- one of the caller's own parameters, or a `Span`, `UnsafePointer`, or
  `UnsafeBufferPointer` derived from the caller's parameters without mutation;
  or
- an immutable `let` property of such a value, such as `prog.code[pc + 1]`
  when `prog` is a parameter and `code` is a `let` property.

A closure loaded from a `var` property is not kept alive this way, even when
the caller does not modify the property: the callee may receive the same
instance and replace the property's value, releasing the closure it is
running. If the closure's context is owned by the caller itself—for example, a
closure constructed in a local variable and not kept alive by an outliving
container—the `become` is rejected at compile time rather than leaking the
context or freeing it before the callee runs.

An argument that borrows, or points into, a value or storage that the
enclosing function owns is an error. Examples are a local `let` passed to a
borrowing parameter and a local `var` passed `inout`. The function would have to
keep that value alive until the callee returns, which a tail call cannot do. The
fix is usually to pass the value to a `consuming` parameter, so the callee owns
it.

Any code that would have to run after the call is also an error. That includes:

- a `defer` block that is active at the `become`;
- a `catch` clause that could catch an error thrown by the call;
- the end of a formal access that is checked dynamically, as for a class
  property or a global variable passed `inout`, because the exclusivity check
  runs when the access ends.

These rules are checked on lowered SIL after mandatory ownership analysis has
run—where implicit ARC releases, scope cleanups, dynamic `end_access` markers,
and reabstraction thunks are explicit instructions—rather than syntactically on
source statements. They therefore catch hidden post-call work reliably and apply
the same way at every optimization level. Moving an owned value into the call
never leaves a copy or a destroy behind to block the tail call.

Destroying locals before the call is an observable difference from `return`.
A class instance whose last use is before the `become` is deinitialized before
the callee starts. This is the same rule as for a value whose last use is
before any other call. Swift never promised to keep such a value alive until
the end of its scope.

### Signature compatibility and calling conventions

Under Swift's default calling convention, as under most platforms' C calling
conventions, a tail call that reuses the caller's frame requires the callee to
receive its arguments, and return its result, in the same registers and stack
slots as the caller, and to preserve every callee-saved register that the
caller's own ABI promises to preserve.

In particular, under the default convention (`swiftcc`), a method's `self` and a
closure's capture context are passed in a dedicated context register
(`swiftself`: `x20` on AArch64, `r13` on x86-64) that is **callee-saved**. A
tail call under `swiftcc` therefore cannot replace `swiftself` with a different
closure context or a different `self` instance: when the tail-called chain
eventually returned to its original caller, `swiftself` would hold the last
callee's context rather than the caller's own.

#### The default calling convention

Under the default calling convention, `become` requires the callee to have the
same *lowered* signature as the enclosing function: the same parameters and
result after Swift's calling-convention lowering, including implicit
parameters such as generic metadata, witness tables, `self`, and a closure's
context. The following rule is portable. A `become` compiles on every platform
when:

- the callee is the same kind of function as the caller: a free or static
  function calling another; or a method calling a method **on the same `self`
  instance** (such as self-recursion or calling a base or helper method on
  `self`);
- the callee has the same generic signature as the caller, so that it takes
  the same generic metadata and witness tables;
- its parameters have the same types as the caller's, once its generic
  arguments are substituted, and its result and thrown error types match.

Parameter labels, names and ownership modifiers (`borrowing`, `consuming`) do
not need to match. Parameter types must be the same, even when two types are
represented the same way on the target, such as `Int` and `UInt`. The one
exception is class references, which are passed the same way whatever their
class. That lets an override, for example, tail call a method of its base class
on `self`.

A call that does not meet the rule is diagnosed, and the diagnostic names the
first difference: the calling convention, the kind of function, the generic
signature, the parameters, the result type, the thrown error type, or the
instance:

```swift
func two(_ a: Int, _ b: Int) -> Int { a &+ b }

func one(_ a: Int) -> Int {
  become two(a, a)
  // error: 'become' cannot guarantee a tail call because the callee takes
  // different parameters from the caller
  // note: a tail call's callee must have the same parameter types, result
  // type, generic signature and kind of function as the caller
}
```

Calling a closure value, or a generic function from a non-generic one, does
not meet this rule, because the callee takes an extra context or metadata
parameter. Neither does `become` in a closure that calls anything but a closure
with the same context. When `become` targets a default-convention closure
value, the compiler also emits a note suggesting `@convention(calling: tail)` on
the function and the closure type. Plain free functions and self-recursive
methods do **not** need `tail`: the default convention is sufficient whenever
`swiftself` does not change.

When the compiler generates code for the target, it checks again that the
caller's and callee's machine-level signatures match. If they don't, it reports
an error that names the difference rather than emitting an ordinary call.

#### The `tail` calling convention

The `tail` calling convention is for tail calls that the default convention
cannot make: between functions with different parameters or generic
signatures, to a method on another instance, or to a closure value. Functions
that meet the default convention's rule do not need it. A function with the
`tail` convention can be the callee of a `become`, and it can still be called
normally.

`@convention` gains a `calling:` argument that selects the calling convention.
On a function type it follows the representation, if one is written, and the
representation keeps its default when it is omitted. On a function, method or
closure declaration, only the `calling:` argument may be written, because a
declaration has no representation of its own:

```
convention-arguments → representation (',' calling-argument)?
convention-arguments → calling-argument
calling-argument → 'calling' ':' calling-convention
calling-convention → 'tail'
```

```swift
typealias Handler = @convention(calling: tail) (inout Machine, Int) -> Int

@convention(calling: tail)
func dispatch(_ m: inout Machine, _ pc: Int) -> Int { ... }
```

`tail` lowers to LLVM's `swifttailcc`. It preserves thick closure
representation, Swift ownership conventions, and direct parameter passing.

A closure literal takes the convention from its contextual type, such as
`Instruction` in `makeAdd` in the [Proposed solution](#proposed-solution) or
the element type of an array literal, so individual closures do not repeat
the attribute. A closure can also write the attribute in its signature.
`calling:` cannot be combined with the `c` or `block` representations, and
cannot be applied to an `async` function or function type.

The convention is part of the function's type, mangled name and serialized
interface. A value of a `tail` function type does not implicitly convert to a
function type with the default convention, or the other way around. Storing a
`tail` function into an unannotated `[(Int, Int) -> Int]` table is a
compile-time type error. For the same reason, an override or a protocol
witness must have the same convention as the declaration it overrides or
satisfies.

The `tail` convention differs from the default one in two ways that matter for
tail calls. The callee, not the caller, removes arguments passed on the stack,
so the caller and callee can take different numbers and types of parameters,
including parameters passed on the stack. And the register that holds `self`
or a closure's context is **caller-saved**, so it does not have to be
preserved for the caller. As a result, when the caller and callee both use the
`tail` convention, `become` does not require the default convention's
signature rule. The callee can take a different number of parameters, or
parameters of different types, have a different generic signature, and be any
kind of Swift function: a global function, a method on any instance, or a
closure value:

```swift
@convention(calling: tail)
func step(_ n: Int, _ acc: Int) -> Int {
  become table[n == 0 ? 1 : 0](n, acc)   // a closure from a global 'let' table
}

extension Node {
  @convention(calling: tail)
  func walk(_ n: Int) -> Int {
    guard let next else { return n }
    become next.walk(n)                  // OK: a different instance
  }
}
```

The other rules still apply. The caller and callee must use the same
convention:

```swift
func defaultCaller(_ f: @convention(calling: tail) (Int) -> Int, _ n: Int) -> Int {
  become f(n)
  // error: 'become' cannot guarantee a tail call because the callee has a
  // different calling convention from the caller
}
```

The callee's result and thrown error must also be returned the same way as the
caller's. For example, a function whose result is an `Int` returned in
registers cannot tail call a generic function returning `T`, which returns its
result indirectly. Likewise, a function that throws a concrete error type
cannot tail call a generic function that throws `E`. The
[lifetime](#lifetimes-and-ownership) rules are also unchanged. In particular, a
closure being called must be kept alive by the caller's caller or by immutable
storage.

`tail` is an explicit opt-in, not the default, because it changes a function's
ABI. See [ABI compatibility](#abi-compatibility).

#### Large arguments

A struct or tuple too large to pass in registers is passed through memory,
under every calling convention and even to a `consuming` parameter. A tail
call can forward one of the caller's own parameters of such a type, because
that memory belongs to the caller's caller. It cannot pass a value of that type
that the caller builds, because the value would live in the frame that the
tail call reuses. Whether a type is passed through memory depends on the
platform, so this error can appear on one platform and not on another. See
[subtle case 6](#subtle-cases-that-do-not-compile).

### Default arguments

A default argument is an argument like any other. The caller computes its
value before the call, so the rules above apply to it even though it does not
appear at the call site.

First, under the default calling convention, the callee's parameters are its
declared parameters, not the arguments written in the call. Leaving out a
defaulted argument does not remove the parameter:

```swift
func step(_ n: Int, _ by: Int = 1) -> Int { n &- by }

func countdown(_ n: Int) -> Int {
  become step(n)
  // error: 'become' cannot guarantee a tail call because the callee takes
  // different parameters from the caller
}

func countdown(_ n: Int, _ by: Int) -> Int {
  become step(n)   // OK: passes 'n' and the default value 1 for 'by'
}
```

Second, the value of a default argument is a temporary that the caller owns.
If its type is not trivial, it must be passed to a `consuming` parameter, like
any other value the caller creates. A common case is a `String` parameter that
defaults to `#function`:

```swift
func trace(_ n: Int, _ function: String = #function) -> Int { ... }

func run(_ n: Int, _ function: String) -> Int {
  become trace(n)
  // error: 'become' cannot guarantee a tail call because the call borrows a
  // value that the caller owns
}
```

Declaring the parameter as `consuming String`, or using a trivial type such as
`StaticString` or `Int` (as for `#line`), makes the call valid. The same
applies to a default value of a type that is passed through memory, as
described in [Large arguments](#large-arguments).

### Results returned indirectly

Some results are returned indirectly. Examples are a generic or opaque result
type, a type whose layout is not known at compile time, and a struct too large
to return in registers. The caller of such a function passes it the address of
a buffer, and the function writes its result there. That buffer belongs to the
caller's caller, not to the frame that the tail call reuses, so it remains
valid throughout the call. A `become` passes the same address on to the callee,
which writes its result directly into the buffer:

```swift
func larger<T: Comparable>(_ a: T, _ b: T) -> T { a > b ? a : b }

func largest<T: Comparable>(_ a: T, _ b: T) -> T {
  become larger(a, b)   // 'larger' writes the result into the buffer
                        // that 'largest' received
}
```

Because the callee writes into the caller's buffer, the result must not be
written to a temporary first and copied into place after the call. That is
guaranteed by the [type checking](#type-checking-and-overload-resolution) rule,
which gives the call's result exactly the function's result type, and by the
requirement that the callee returns it the same way, which holds under every
calling convention.

### Subtle cases that do not compile

Several constructs look like ordinary tail calls in source code—and compile
without complaint when written with `return`—but require hidden work after the
call or violate register/lifetime invariants. Because `become` never falls back
to a stack-growing call, each of these is rejected at compile time:

1. **Calling a method on a different `self` instance (under the default
   convention).** Even when caller and callee are the exact same method,
   switching `self` from `self` to `next` would overwrite the callee-saved
   `swiftself` register (`x20` on AArch64, `r13` on x86-64) and corrupt the
   original caller's `self` on return:

   ```swift
   final class Node {
     let value: Int
     let next: Node?
   
     func lastValue() -> Int {
       guard let next else { return value }
       become next.lastValue()
       // error: 'become' cannot guarantee a tail call because the callee is a
       // method call on a different instance from 'self'
     }
   }
   ```

   Marking the method `@convention(calling: tail)` makes this call valid.

2. **Dispatching through an unannotated closure table.** A function reference
   stored into `[(Int, Int) -> Int]` (without `@convention(calling: tail)`) is
   implicitly converted to a default-convention thick closure value:

   ```swift
   let table: [(Int, Int) -> Int] = [step, done]
   
   func dispatch(_ n: Int, _ acc: Int) -> Int {
     become table[n == 0 ? 1 : 0](n, acc)
     // error: 'become' cannot guarantee a tail call because the callee is a
     // different kind of function from the caller
     // note: mark the function and closure type '@convention(calling: tail)' to
     // tail-call a closure
   }
   ```

3. **Calling a closure whose context is owned locally (or via a `Span` over a
   local array).** Ending the caller's lifetimes before the jump would destroy
   the closure's capture box or backing buffer before the callee runs:

   ```swift
   @convention(calling: tail)
   func runOnce(_ x: Int) -> Int {
     let box = Box(10)
     let f: @convention(calling: tail) (Int) -> Int = { y in box.k &+ y }
     become f(x)
     // error: 'become' cannot guarantee a tail call because the call borrows a
     // value that the caller owns
   }
   
   @convention(calling: tail)
   func runLocalSpan(_ x: Int) -> Int {
     let box = Box(10)
     let ops: [@convention(calling: tail) (Int) -> Int] = [{ y in box.k &+ y }]
     let span = ops.span
     become span[0](x)
     // error: 'become' cannot guarantee a tail call because the call borrows a
     // value that the caller owns
   }
   ```

   To use `Span` or `MutableSpan` cursors across a `become` chain, lend the
   span in a non-tail **entry function** whose frame stays on the stack for the
   entire run, and pass the span or `~Escapable` cursor into the handlers:

   ```swift
   mutating func run(sp: inout SpanCursor, pc: inout PcCursor) {
     let chainSp = SpanCursor(storage: sp.storage.mutatingExtracting(..<sp.count))
     let chainPc = PcCursor(storage: pc.storage.mutatingExtracting(..<pc.count))
     firstHandler(&self, chainSp, chainPc) // ordinary call: frame stays live
   }
   ```

4. **Passing a class property or global variable `inout`.** Unlike forwarding an
   existing `inout` parameter, passing `&self.state` or `&globalVM` begins a
   dynamically checked formal access whose `end_access` exclusivity check must
   run *after* the call returns:

   ```swift
   final class Runner {
     var vm = Interpreter()
     func start(_ pc: Int) -> Int {
       become opAdd(&vm, pc)
       // error: 'become' cannot guarantee a tail call because code must run
       // after the call returns
     }
   }
   ```

   Enter the `inout` access in a non-tail entry helper (`return opAdd(&vm, pc)`)
   and forward `vm: inout Interpreter` from handler to handler.

5. **Implicit return-type conversions (`T` to `T?`, concrete to existential, or
   widened error types).** `return computeInt()` inside a function returning
   `Int?` or `any Numeric` injects the result into the optional or existential
   box *after* `computeInt()` returns, which a tail call cannot do (see
   [Type checking and overload resolution](#type-checking-and-overload-resolution)):

   ```swift
   func lookup(_ k: Int) -> Int? {
     become fastLookupNonOptional(k)
     // error: 'become' call returns 'Int', which would have to be converted
     // to 'Int?' after the call
   }
   ```

6. **Constructing a large value-type argument inline vs. forwarding a
   parameter.** When a struct is large enough that the target ABI passes it
   indirectly by address, `become f(LargeState(...))` allocates the temporary
   in the caller's stack frame, which `become` is about to overwrite; forwarding
   `param: LargeState` reuses the caller's incoming argument slot and succeeds:

   ```swift
   func resetAndStep(_ s: LargeState) -> Int {
     become step(LargeState())
     // error: 'become' cannot guarantee a tail call because the call passes a
     // value in the caller's stack frame
     // (on targets where 'LargeState' is passed indirectly)
   }
   func forwardStep(_ s: LargeState) -> Int {
     become step(s)            // OK: reuses incoming parameter storage
   }
   ```

### Optimization

The guarantee does not depend on the optimizer. The compiler marks the call as
a required tail call and keeps that requirement through optimization, verifying
at IR generation that no pass dropped the tail-call marker. A function that
contains a `become` is not inlined into its callers, since inlining would move
the call out of tail position. Other optimizations that would change the
function's signature, such as removing unused parameters, are not applied to it.

If any later step of compilation fails to keep the call as a tail call, which
would be a bug in the compiler, compilation fails with `'become' cannot
guarantee a tail call here`. The compiler never silently emits an ordinary call
in place of a `become`.

### Debugging and diagnostics

A frame replaced by `become` no longer exists, so it does not appear in a
backtrace or in the debugger's call stack. This is inherent in the feature and
is the same as for tail calls in other languages.

### Platform support

`become` requires the code generator to support guaranteed tail calls for
the selected calling convention on the target. On a target where the compiler
cannot guarantee a tail call, `become` is an error. An example is WebAssembly
without the tail-call extension.

Under the default Swift convention and `@convention(calling: tail)`, thrown
errors are passed in LLVM's dedicated `swifterror` register, which LLVM's
AArch64 backend does not yet support on `musttail` calls. Until that backend
support lands, `become try` is diagnosed as unsupported.

In Embedded Swift every generic function is specialized, which changes how its
parameters are passed, so `become` cannot call a generic function there.
Non-generic `become` handlers—including handlers taking `~Copyable` and
`~Escapable` types such as `Span` and `MutableRawSpan`—are fully supported in
Embedded Swift.

## Source compatibility

`become` is a contextual keyword. Existing code that uses `become` as the name
of a function, variable, property or type keeps its meaning, as shown in the
grammar section. A `become` statement only begins where `become` is followed,
on the same line, by an identifier, `self`, `Self`, `super`, `try`, `await` or
a `$`-prefixed identifier, as in `become f(x)`. Two adjacent expressions on the
same line are an error, so no code that compiles today is affected.

Replacing `return` with `become` is not only a change in stack use. `become`
does not consider overloads whose result or thrown error would need a
conversion, or whose calling convention differs from the enclosing function's.
So the same call can resolve to a different overload after `become` than after
`return`, or fail to type-check where it type-checked before (see
[Type checking and overload resolution](#type-checking-and-overload-resolution)).
The same is true when replacing `become` with `return`. This affects only code
that is changed to use `become`; code that compiles today keeps its meaning.

The new `calling:` argument of
`@convention`, and `@convention` on function declarations, do not change the
meaning of any code that compiles today.

## ABI compatibility

`become` itself has no effect on the ABI: it changes only how the body of a
function that uses it is compiled, leaving the function's signature, mangled
name and calling convention unchanged.

`@convention(calling: tail)` does change the ABI of the function it is applied
to. It changes how the function is called and its mangled name, and it is part
of the function's type. A function type marked `@convention(calling: tail)` is
likewise a different type, and is mangled differently, from the same function
type with the default convention. The convention is part of the type at run
time too, so a dynamic cast never converts a function value from one convention
to the other. For deployment targets whose runtime predates the new mangling,
the compiler instantiates the metadata for such function types directly rather
than relying on runtime demangling.

## Implications on adoption

`become` and `@convention(calling: tail)` need no OS runtime support and can be
used when back-deploying to any OS version.

Replacing `return f(x)` with `become f(x)` changes when the caller's locals are
destroyed and how much stack is used. It can also change which overload of `f`
is called, and the same is true when replacing `become` with `return`, because
only `return` considers candidates whose result or thrown error needs a
conversion, or whose calling convention differs from the caller's (see
[Type checking and overload resolution](#type-checking-and-overload-resolution)).
Neither change affects source or ABI compatibility for clients of a library. A
function that uses `become` is never inlined, including when it is
`@inlinable`. This may matter for small public functions.

Adding `@convention(calling: tail)` to a public function or to a function type
used in public API, or removing it, breaks both source and ABI compatibility,
because it changes the type. A library that wants its clients to tail call its
functions, or to provide functions it can tail call, has to adopt the
convention when it first introduces that API.

## Future directions

### Automatic tail-callable entry points for internal methods

Under the default Swift convention, a method cannot `become` a method on a
different `self` instance (`become next.lastValue()`) because `swiftself` is
callee-saved. Marking the method `@convention(calling: tail)` makes such calls
valid, but changes the method's ABI. For methods whose implementation is
non-public or within a single module, the compiler could instead emit an
internal `swifttailcc` implementation body alongside a default-convention entry
point that calls into it, allowing cross-instance method chains to work
without changing the method's declared convention.

### `become` in `async` functions and accessors

Asynchronous functions already make their continuations with guaranteed tail
calls, using a convention in which the callee removes its own stack arguments,
like `tail`. `become` between `async` functions, written
`become await f()`, would fit that model naturally, as would `become` between
property or subscript accessors of the same kind. The grammar already treats
`become await` as the start of a `become` statement, so supporting it would not
change how any code parses.

### A `preserveNone` calling convention for interpreter handlers

In a directly threaded interpreter, the handlers' state travels in argument
registers. When a handler calls into ordinary code on a slow path, those
registers have to be saved around the call, and a handler with many arguments
passes some of them on the stack. A calling convention that preserves no
registers for the caller, such as LLVM's `preserve_none`, removes both costs.
It passes arguments—including the closure context and the thrown error—in
general registers that other conventions preserve (`x20`–`x28` and `x0` on
AArch64, up to ten integer or pointer arguments), and treats those registers as
caller-saved between handlers. Because ordinary Swift and C functions preserve
`x19`–`x28`, a handler can call out-of-line slow-path helpers without spilling
and reloading its interpreter state around the call.

The `calling:` argument could be extended with such a convention:

```swift
typealias Handler = @convention(calling: preserveNone) (
  _ vm: inout Execution,
  _ sp: consuming SpanCursor,
  _ pc: consuming PcCursor,
  _ mem: consuming MutableRawSpan
) throws(Trap) -> Void
```

The implementation has prototyped `@convention(calling: preserveNone)` on arm64
and x86-64, with promising results:

- In the Embedded Swift port of the WasmKit interpreter described in the
  [Motivation](#motivation), it reduced the ray-tracing benchmark from 15.6
  seconds under the default convention to 8.5 seconds.
- Replacing a jump-table driver loop with `become try` and `preserveNone` over
  a 256-entry `InlineArray` dispatch table, in a strictly memory-safe TrueType
  hinting bytecode interpreter, reduced end-to-end glyph hinting time by 5–9%.
- A ten-argument handler keeps all of its arguments in registers and spills
  nothing on its fast path.
- Because the thrown error is passed in an ordinary register rather than in
  `swifterror`, `become try` works under `preserveNone` on current backends.

A variant that leaves some registers untouched, for use by an enclosing
interpreter frame, was also prototyped. Clang supports the same convention
through its `preserve_none` attribute, so imported C functions that use it could
be written `@convention(c, calling: preserveNone)`.

This proposal does not include `preserveNone`, because unlike `tail` it is
available only on some architectures, and its register assignment is defined by
the code generator for each target rather than by Swift. It needs its own
design for portability, for how `self` and thrown errors are passed, and for
what happens on targets that don't support it.

### Tail recursion modulo cons

Functional languages such as OCaml support *tail recursion modulo cons* (TRMC),
where a recursive call whose result is immediately placed into a newly
constructed node (such as appending to a list) is transformed into a tail-recursive
pass that fills in an uninitialized destination slot. Supporting a similar
pattern in Swift would require destination-passing or in-place initialization
guarantees compatible with Swift's value semantics and exclusivity rules, and is
orthogonal to `become`, where the callee's result is returned directly without
post-call construction.

## Alternatives considered

### Infer `@convention(calling: tail)` from the presence of `become`

Because `@convention(calling: tail)` is required when tail-calling thick
closures, it is tempting to infer it automatically on closures—just as `async`
is inferred on closures that contain `await`—or even on `private` functions
whose bodies contain `become`.

Closure literals **do** infer the calling convention from contextual type
information under this proposal, so once a `typealias` or container element type
specifies `@convention(calling: tail)`, closure bodies do not repeat the
attribute. Going further and inferring `@convention(calling: tail)` from the
mere presence of `become` in an unannotated closure or `private` function
breaks down in three ways:

1. **Terminal handlers do not contain `become`.** Every recursive or threaded
   chain has at least one base-case or halt handler that returns a final value
   without `become` (for example, `private func done(_ n: Int, _ acc: Int) -> Int { acc }`
   in `let table = [step, done]`). If `step` inferred `@convention(calling: tail)`
   from its body while `done` kept the default convention, `[step, done]` would
   fail to type-check with a convention mismatch unless a type annotation was
   written anyway.
2. **A `private` function with `become` often calls an `internal` or `public`
   function.** Free functions under the default Swift convention already
   support `become` without `@convention(calling: tail)`. If a `private` helper
   containing `become publicEntry(x)` automatically switched its own convention
   to `tail`, it could no longer tail-call `publicEntry` (whose ABI is fixed to
   the default convention), and changing `private` to `internal` would silently
   alter a function's calling convention.
3. **Ordinary callers of a closure must see the convention in its static type.**
   Even the initial non-`become` call that enters a closure chain (for example,
   `self.code[0](...)` inside a method) must know from the closure's type that
   the `swiftself` register is clobbered by the call so the caller saves its own
   `self` across it. That requires the convention to live on the closure's type
   annotation (`typealias Inst = @convention(calling: tail) (...) -> Int`), from
   which all closures in the table—both `become` steps and non-`become`
   halts—already infer it contextually.

### Other spellings for the calling convention

`@convention` already describes how a function is called, and it already takes
a labeled argument besides the representation (`@convention(c, cType: ...)`),
so the calling convention is an argument of `@convention` rather than a new
attribute. The alternatives considered were:

- **A separate attribute**, such as `@callingConvention(tail)`. Representation
  and calling convention together decide how a function value is called, and
  splitting them across two attributes means diagnosing invalid combinations
  of attributes, such as `@callingConvention(tail) @convention(c)`, instead of
  invalid arguments of one.
- **An unlabeled argument**, as in `@convention(tail)` and
  `@convention(swift, tail)`. A single argument would then name either a
  representation or a calling convention depending on the word, and the
  existing second argument, `cType:`, is labeled.
- **A different label.** `cc:` is short but is compiler jargon.
  `callingConvention:` is clear but long, and repeats "convention" inside
  `@convention`. `calledAs:` and `callableAs:` describe only the callee side,
  read as though unmarked functions could not be tail called, and do not read
  as English with other conventions (`callableAs: preserveNone`). `abi:` says
  that this is an ABI choice, but the representation is part of the ABI too,
  and it would read as related to the existing `@abi` attribute
  ([SE-0476](0476-abi-attr.md)). With `calling:`, the attribute's name supplies
  "convention", so `@convention(calling: tail)` reads as "calling convention:
  tail".

### Use the `tail` convention for every function

If every Swift function used the `tail` convention, `become` would never need
the default convention's signature rule. But changing the default convention
would break the ABI of every existing Swift library, so the convention has to
be opted into function by function.

### A `reswitch` statement for `switch` dispatch loops

A targeted control-flow statement (sometimes called `reswitch`, or a guaranteed
jump-duplicating form of labeled `continue`) could re-evaluate a `switch`
condition at the end of each `case` so every `case` gets its own indirect
branch for hardware branch prediction without leaving a single function.

Duplicating the dispatch branch addresses branch prediction, but every opcode
handler still lives inside one monolithic function. The register allocator and
stack-frame layout must still accommodate the union of all `case` bodies—so cold
or register-heavy opcodes spill hot interpreter registers across the entire
function—and the construct cannot express closure-compiled threading, open or
modular handler tables, or mutually recursive state machines and parsers split
across separate functions. `become` solves both the indirect-branch problem and
per-handler register allocation with ordinary functions and closures.

### Rely on the optimizer

Swift could document that a call in tail position is turned into a jump when
possible and leave it at that. This is the status quo, and it is described in
the motivation. A tail call that matters for correctness needs a guarantee and
a diagnostic when the guarantee cannot be met. That is the reason Scheme, Lua,
WebAssembly (`return_call`), Clang (`[[clang::musttail]]`) and Rust (whose
explicit tail calls also use the keyword `become`) all have explicit or
guaranteed tail calls.

### An attribute on `return`

The call could be written `return @tailCall f(x)` or `@musttail return f(x)`,
following Clang. A tail call does not behave like a `return`, because it ends
the caller's lifetimes before the call, and the spelling should make that
difference visible. An attribute that changes when values are destroyed would
also be unusual in Swift, where attributes on expressions and statements are
rare.

### A function attribute such as `@tailrec`

Scala's `@tailrec` and Kotlin's `tailrec` check that a function's calls to
itself are in tail position, and compile them as a loop. That covers simple
self-recursion but none of the motivating cases. An interpreter's handlers call
each other through a table, and a state machine's states call one another.

### Keep the caller's values alive until the callee returns

`become` could keep `return`'s order of destruction by making the callee
responsible for destroying the caller's remaining values. That would require
passing them to the callee in some form, which changes the callee's signature,
and it is not possible for a callee reached through a function value. Ending
lifetimes before the call is simple to explain, matches Rust's design, and
matches what a programmer writing the call as a jump expects.

### Other spellings

Other spellings considered were `tailcall f(x)`, `jump f(x)` and
`return tail f(x)`. `become` was chosen because it reads well ("this function
becomes a call to `f`"), it describes the frame being replaced rather than the
mechanism, and it matches Rust. `become:` in Smalltalk swaps the identities of
two objects. That is unrelated, but unlikely to be confused with a statement in
Swift.
