# `nowait` and `@oneway` method calls

* Proposal: [SE-0575](0575-oneway-methods.md)
* Authors: [Konrad 'ktoso' Malawski](https://github.com/ktoso), [Payas Rajan](https://github.com/PayasR)
* Review Manager: [Holly Borla](https://github.com/hborla)
* Status: **Active review (December 22, 2026 - January 5, 2027)**
* Implementation: https://github.com/swiftlang/swift/pull/93760
* Review: ([pitch 1](https://forums.swift.org/t/pitch-distributed-remotecall-semantics/89357)), ([pitch 2](https://forums.swift.org/t/pitch-2-send-and-oneway-method-calls/90305)), ([review](https://forums.swift.org/t/se-0575-nowait-and-oneway-method-calls/91919))

## Introduction

This proposal introduces oneway method calls, spelled with the `nowait` keyword, that make it easier to interact with isolated code from synchronous contexts. It also introduces the `@oneway` attribute for distributed methods, which declares that a distributed method may be called with `nowait`, so that such calls can leverage underlying fire-and-forget transport mechanisms. Oneway calls offer an intentional, safe, and more efficient way of enqueueing asynchronous work in isolated contexts in-order from any context.

## Motivation 

Methods declared on actors are implicitly asynchronous when called from another isolation context. This is inherent due to how actor isolation works. Actors ensure thread-safety by processing all tasks one-by-one on a specific serial executor, and therefore in order to enqueue a method call and obtain its result, one has to suspend until the the tasks gets to run on the actor, meaning that all such callsites are a potential suspension point. Optimizations may happen at runtime that actually execute the target method immediately on the calling task without suspension, but it is not possible to determine this at compile time as it's a dynamic, timing sensitive property.

This means that it is not possible to send common commands to an actor from synchronous contexts, such as calling a `complete()` or similar method on an actor from a synchronous callback. In order to enable such calls anyway, today, developers are often forced into writing the following pattern:

```swift
test(onComplete: { 
  if #available(...) {
    Task { await actor.complete() }
  } else {
    Task.immediate { await actor.complete() }
  }
})
```

Not only it this overly verbose, but also wasteful: such calls often actually never have interesting results (they return `Void` and don't throw), and the additional Task creation is comparatively heavy. 

Even worse, while the use of `Task.immediate` attempts to provide some kind of FIFO-ness to the calls, this isn't actually guaranteed in any way, because one might actually escalate a later task, causing the `complete()` in the following example to be (potentially) processed before the `onNext(1)`:

```swift
Task.immediate { await actor.onNext(1) } // enqueued first, at the current priority
let t = Task.immediate { await actor.complete() } // enqueued second

// Somewhere else, the retained task is escalated;
// either explicitly, or implicitly by awaiting it from a higher priority task:
Task.escalatePriority(of: t, to: .high) // Oh no!
// or: Task(priority: .high) { await t.value }
```

This results in a brittle "hope no-one changes the code" programming model which isn't very robust or intentional about the desired behavior.

### Inter-process communication

Crucially, in inter-process calls, offered by `distributed` functions, the lack of first class "send, don't wait" is even more problematic. Without explicit information about whether or not a call is truly uni-directional (sometimes called "oneway") runtimes can't know if they can use more optimized fire-and-forget messaging primitives, and force the callers to wait on a response even if the response is semantically meaningless. 

This makes it impossible to implement some network protocols effectively as implementations are forced into request-reply where they truly do need the ability to fire-and-forget messages across the network. The cost of a request-reply roundtrip is astronomically higher in a distributed system than it is within a process with just asynchronous methods, so this is a large performance problem for some systems. 

For example, it would be incredibly inefficient to implement a Sequence-like concept using distributed methods today, since they are forced into request/reply round-trips:

```swift
// we know remoteRecipient is guaranteed to be able to receive 3 elements (flow-control on protocol level)
try await remoteRecipient.send(1) // needs to await response before sending second element
try await remoteRecipient.send(2)
try await remoteRecipient.send(3)
try await remoteRecipient.complete()
```

And even if we did improve this with `Task.immediate` wrapping every remote call, we would still be using up resources for the network replies we are actually not interested in at all. It would be much more efficient to be able to make the transport use the apropriate oneway transport mechanism.

## Proposed Solution

This proposal introduces the `nowait` keyword which allows calling actor isolated functions without awaiting their results, in a fire-and-forget "oneway" manner.

For example, the following streaming like use-case, which previously would be forced into creating unstructured tasks explicitly, with all their implications discussed above, can now use the `nowait` instead of `await` when calling the actor isolated functions like this:

```swift
actor Collector { 
  func onNext<T: Sendable>(_: T) { ... }
  func complete() { ... }
}

func subscribe(stream: LegacyStream, collector: Collector) {
  stream.subscribe(
    onNext: { value in nowait collector.onNext(value) }, // call async-code from synchronous callback
    onComplete: { nowait collector.complete() } // call async-code from synchronous callback
  )
}
```

Any actor isolated method which does not throw and returns `Void` may be called with `nowait` instead of `await`. Semantically, this is similar to creating an ad-hoc task's operation will call and await the target method.

The called method does not need any annotation, so existing methods with a compatible signature can be called with `nowait` without any changes to their declarations. However, distributed methods are an exception to this, and they must be declared `@oneway`, which allows actor system implementations to use more efficient fire-and-forget transport specific mechanisms.

Making `nowait` method calls creates a special light-weight job, and enqueues it immediately on the target actor, and there is no risk of accidental priority escalation reordering the enqueued tasks, as there is with any API returning an awaitable task value.

The explicit `nowait` keyword is crucial for understanding code semantics and makes oneway calls intentional. Using `nowait` must be acknowledged to be creating an unstructured task, consume memory and scheduling capacity, therefore omitting the keyword is not allowed. 

Unlike creating a `Task { await collector.onNext(value) }` for each call, consecutive `nowait` calls made from the same task to the same actor are enqueued, and therefore executed, in order. Oneway calls of synchronous methods can also be executed without allocating an asynchronous task stack.

Distributed methods declared `@oneway`, when invoked with `nowait`, carry this information to the underlying `DistributedActorSystem`, which then can make use of specialized fire-and-forget IPC mechanisms to perform more efficient IPC calls. For example, an [XPC](https://developer.apple.com/documentation/xpc/) actor system could use [xpc_session_send_message_async](https://developer.apple.com/documentation/xpc/xpc_session_send_message_async) for `nowait` messages, but still use the request-reply variant of this API ([xpc_session_send_message_with_reply_async](https://developer.apple.com/documentation/xpc/xpc_session_send_message_with_reply_async)) for calls which to expect a reply:

```swift
typealias DefaultDistributedActorSystem = MyOnewayActorSystem

distributed actor IPCWorker {
  @oneway
  distributed func enable()

  distributed func refresh()
}

func test(worker: IPCWorker) async throws {
  try nowait worker.enable()     // directly invokes the actor system's synchronous oneway send path
  try await worker.refresh()   // regular request-reply call
}
```

## Detailed Design

### The `nowait` call expression

We introduce a new `nowait` keyword which may be used in place of `await` when making calls to isolated methods. Making a `nowait` method call enqueues it on the target's isolation domain, and returns immediately without waiting for the call to return. It also deeply integrates with `distributed` functions, which we'll discuss in its dedicated section ([Oneway distributed method calls](#oneway-distributed-method-calls)).

One of the keywords, `await` or `nowait` must be used when invoking a method cross-isolation, as the caller either must potentially suspend and wait for the method to execute, or additional resources must be created to invoke the target method asynchronously. Omitting the `nowait` keyword is not permitted because it would lead to accidental and hidden introduction of concurrency and resource utilization.

The two keywords cannot be combined. You must either `await` or `nowait` a call, but cannot do both at the same time.

```swift
await nowait worker.finish() // error: 'await' cannot be combined with 'nowait'
nowait await worker.finish() // error: 'nowait' cannot be combined with 'await'
```

The `nowait` keyword's effect is similar to manually creating a task on the right isolation and ignoring its result; however it is vastly more efficient when the target method is a synchronous function, as the created task may omit creating the asynchronous context otherwise necessary for such task. 

Using `nowait` rather than the pattern of wrapping calls in  `Task { await actuallyAsync() }` and hiding this behind a "synchronous looking" API is vastly clearer in source as it spells out the actual intent of the code, rather than hiding it in helper functions. For example, we often see code like this, that attempts to hide the Task creation in a synchronous function, in order to make it easier to call from a synchronous context:

```swift
actor Worker { 
  func actuallyAsynchronous(_ string: String) async {
    print("got: \(string)")
  }

  nonisolated func looksEntirelySynchronousButIsnt(_ string: String) {
    Task { // Don't do this.
      await actuallyAsynchronous(string)
    }  
  }
}

// Could result in any ordering being printed!
func syncTest(worker: Worker) {
  worker.looksEntirelySynchronousButIsnt("A")
  worker.looksEntirelySynchronousButIsnt("B")
}
//   got: A
//   got: B
// or
//   got: B
//   got: A
// are both possible in such implementation.
```

Instead, the `nowait` based variant of the above code, wouldn't need this helper function at all:

```swift
actor Worker { 
  func actuallyAsynchronous(_ string: String) async {
    print("got: \(string)")
  }
}

// Guaranteed to print (using default executor):
//   got: A
//   got: B
func syncTest(worker: Worker) {
  nowait worker.actuallyAsynchronous("A")
  nowait worker.actuallyAsynchronous("B")
}
```

This more clearly expresses the intent of the code, rather than working around limitations caused by awaiting actor methods. It also is more correct, as it guarantees the delivery of the `"A"` call before `"B"`. 

Tasks created by `nowait` cannot be priority escalated from the calling context, because they are effectively unstructured tasks/jobs, so automatic priority escalation does not risk reordering of the tasks. It is possible to obtain a reference of the self task and attempt to escalate it once the `"A"` call arrives at the actor, however this too would not be able to reorder it with respect to `"B"` because A is already executing.

> Custom actor executors might reorder task execution, however this is not a concern for "default actors" which have the default executor implementation; and the majority of typical `SerialExecutor` implementation.

There is also an additional benefit related to the runtime efficiency of `nowait` calls: if the called method is synchronous, the created job does not need to allocate a full asynchronous context to execute it, and therefore the job created in order to execute the oneway call can be significantly lower overhead than the naive `Task.init` approach.

> `nowait` method calls do not prevent actor reentrance issues; so if an asynchronous method suspends, you may still get interleaving execution.

Unlike `await`, `nowait` does not create a potential suspension point, and therefore can be used in any context, including synchronous code:

```swift
actor Collector {
  func onNext(_ value: Int) { ... }
  func finish() { ... }
}

func notify(collector: Collector, value: Int) {
  nowait collector.onNext(value) // OK, no 'async' context necessary
}
```

A method can also be called with `nowait` from within its own isolation domain, such as `nowait self.finish()` from inside the actor. Such a call is not made immediately, and instead it is enqueued on the actor, and run at a later point in time, in order with other `nowait` calls to the same actor. This can be used to defer work, or to easily break up long running processing.

`nowait` expressions can handle optional chaining whose links are synchronous and accessible from the caller's isolation, if the unwrapped target would be actor isolated:

```swift
actor Callable {
  func call(_ value: Int)
  nonisolated var next: any Callable? { ... }
}

func test(callable: Callable?) {
  nowait callable?.call(1)       // OK
  nowait callable?.next?.call(2) // OK, optional chaining can have multiple steps
}
```

The optional chain is evaluated at the call site, and if any of the chain is `nil`, the rest of the chain and the arguments are not evaluated, and no call is enqueued. This is an example of a syntax that would be difficult to achieve with any closure-style APIs (e.g. `Task.<some-name> {...}`), as we have to evaluate the target before we decide if we will create a task for the call or not.

Since the chain is evaluated at the call site, every link before the final call must be accessible synchronously from the caller's context. A link which is isolated to another actor, or which is `async`, would require awaiting at the call site, and is therefore not allowed:

```swift
actor Callable {
  func call(_ value: Int) {}
  
  var next: Callable? { ... }       // actor isolated
  nonisolated var nonisolatedSynchronousNext: Callable? { ... }
  nonisolated var nextAsync: Callable? { 
    get async { ... } 
  }
}

func syncTest(callable: Callable?) {
  nowait callable?.call(1)                             // OK
  nowait callable?.nonisolatedSynchronousNext?.call(2) // OK, synchronous and nonisolated
  
  nowait callable?.next?.call(3)                       // error: actor-isolated property 'next' can not be referenced from a nonisolated context
  nowait callable?.nextAsync?.call(4)                  // error: 'async' property access in a function that does not support concurrency
}

func asyncTest(callable: Callable?) async {
  nowait callable?.nonisolatedSynchronousNext?.call(5) // OK, synchronous and nonisolated
  nowait callable?.next?.call(6)                       // error: actor-isolated property 'next' cannot be accessed from outside of the actor
  nowait callable?.nextAsync?.call(7)                  // error: expression is 'async' but is not marked with 'await'

  if let next = await callable?.next {
    nowait next.call(8)                                // OK
  }
}

extension Callable {
  func inside() {
    nowait next?.call(9)                               // OK, 'next' is accessed on 'self', in the same isolation
  }
}
```

Evaluating the chain in the enqueued job instead would mean that the target of the call is only known once the job has hopped through the isolation of every link, so that consecutive `nowait` calls could no longer be enqueued on their target in program order.

Multiple async hops are not supported in such chains, so e.g. we can unwrap a local optional, but it is not supported to call through an asynchronous function or getter (like `nextAsync` in the above example) returning a `Callable` which then contains the target of a `nowait`. Doing so would hide a potential suspension-point, which always must be acknowledged with an explicit `await`.

#### `nowait` compatible declarations

It is not allowed to `nowait` method calls which return a value or throw, as there would be no way to obtain the result or the error. 

```swift
actor Worker {
  func ensureRunning() {}
  func process(_ item: Item) async {}
  func count() -> Int { 0 }
  func validate() throws {}
}

func test(worker: Worker, item: Item) {
  nowait worker.ensureRunning() // OK
  nowait worker.process(item)   // OK

  nowait worker.count()         // error: 'nowait' cannot discard the result of a call to 'count()'
                              // fixit: nowait -> await

  nowait worker.validate()      // error: 'nowait' cannot discard error thrown by call to 'validate()'
}                             // fixit: nowait -> await
```

A `nowait`-called function must explicitly return `Void`. 

This includes functions annotated with `@discardableResult`: the attribute expresses that a caller which awaits the call may ignore its result, not that the function was designed to be called without anybody waiting for it. Requiring `Void` keeps the rule simple and makes the intent of a `nowait`-able API visible in its signature:

```swift
actor Worker {
  @discardableResult
  func confirm() -> Bool { ... }
}

func test(worker: Worker) {
  nowait worker.confirm()           // error: 'nowait' cannot discard the result of a call to 'confirm()'
                                  // fixit: nowait -> await
  await worker.confirm()          // OK, the returned 'Bool' is discarded
}
```

It is not allowed to `nowait` property or subscript accesses. Discarding the result of a `get` would be rather unusual, and would hide an expensive or side-effecting getter behind what looks like a property access. Similarly, asynchronous `set` accessors are not supported today.

```swift
actor Worker {
  var count: Int = 0

  var message: String {
    get async { ... }
  }

  var name: String {
    get { ... }
    set { ... }
  }

  subscript(index: Int) -> String {
    get { ... }
    set { ... }
  }
}

func test(worker: Worker) async {
  nowait worker.count            // error: 'nowait' cannot be applied to property access
  nowait worker.message          // error: 'nowait' cannot be applied to computed property access
  nowait worker.name             // error: 'nowait' cannot be applied to computed property access
  nowait worker.name = "Caplin"  // error: 'nowait' cannot be applied to computed property assignment
  nowait worker[0]               // error: 'nowait' cannot be applied to subscript access
}
```

Only isolated methods can used with `nowait`, and the call is immediately enqueued onto the target actor from the calling context. Neither  `nonisolated`, `nonisolated(nonsending)` or `@concurrent` functions, can be called using `nowait`.

```swift
actor Worker {
  nonisolated func describe() {}
  nonisolated(nonsending) func log(_ s: String) async {}
  @concurrent func compute() async {}
}

func test(worker: Worker) async {
  nowait worker.describe()    // error: 'nowait' can only be applied to calls of actor isolated methods
  nowait worker.log("hello")  // error: 'nowait' can only be applied to calls of actor isolated methods
  nowait worker.compute()     // error: 'nowait' can only be applied to calls of actor isolated methods
}
```

Since methods may also be isolated to an actor using an `isolated` parameter, such methods are also supported:

```swift
actor Metrics {
  var count = 0
}

func record(_ value: Int, in metrics: isolated Metrics) { metrics.count += value }

func test(metrics: Metrics) {
  nowait record(1, in: metrics) // OK, enqueued on 'metrics'
}
```

Functions isolated through an optional `isolated` parameter, such as the common `isolation: isolated (any Actor)? = #isolation` pattern, cannot be called with `nowait`. The argument of such a parameter may be `nil`, in which case the call is not isolated to any actor, and there is no actor the call could be enqueued on. The restriction applies to the parameter's type, so it also applies when a non-`nil` actor is passed explicitly:

```swift
func log(_ message: String, isolation: isolated (any Actor)? = #isolation) {}

actor Worker {
  func work() {
    nowait log("working")                 // error: 'nowait' cannot be applied to a call isolated through an optional 'isolated' parameter
    nowait log("working", isolation: self) // error: 'nowait' cannot be applied to a call isolated through an optional 'isolated' parameter
  }
}
```

In summary, `nowait` may be applied to calls of functions that:

- are actor isolated in any way: to an actor instance, to a global actor, or through an `isolated` parameter,
  - isolation through an optional `isolated` parameter is not allowed,
- and return `Void`,
- and do not throw (`throws(Never)` is equivalent to not throwing, and is allowed),
- are not property or subscript accesses,
- are not `mutating`,
- do not have `inout`, non-escapable, or pack expansion arguments (see [Arguments of a `nowait` call](#arguments-of-a-nowait-call)),
- and, if they are `distributed` methods, are declared `@oneway` (see [Oneway distributed method calls](#oneway-distributed-method-calls)).

The called method does not need any annotation in order to be called with `nowait`, unless it is a distributed method, see [The `@oneway` attribute](#the-oneway-attribute). Any method which fulfills the above requirements can be called with either `nowait` or `await`, and the caller decides which one to use, depending on their use-case. This is similar to today's situation where callers can call any piece of code with `await target.wait()`, or create an unstructured task to make the same call: `Task { await target.wait() }`.

This includes methods which were not written with `nowait` in mind, such as imported Objective-C methods, which are a common target of such oneway calls, or methods of a library which cannot be changed:

```swift
// Imported from Objective-C:
//   NS_SWIFT_UI_ACTOR @interface ProgressView : NSObject
//   - (void)updateProgress:(double)fraction completionHandler:(void (^)(void))completionHandler;
//   @end
//
// The completion handler makes the method import as an `async` method:
//   @MainActor func updateProgress(_ fraction: Double) async

// Or an existing method in a library which cannot be changed:
actor Metrics {
  func record(_ name: String, value: Int) { }
}

func report(view: ProgressView, metrics: Metrics) {
  nowait view.updateProgress(0.5)             // OK, the method is eligible for 'nowait'
  nowait metrics.record("requests", value: 1) // OK
}
```

#### Arguments of a `nowait` call

The receiver, the callee and the arguments of a `nowait` call are evaluated at the call site, in order, before the next statement, just like those of a direct call. Only the call itself is executed later, on the target's actor. Any effects of evaluating them therefore happen at the call site, and need their own `try` or `await` there. In an optional chain, nothing after a link that fails is evaluated, and no call is made:

```swift
actor Logger {
  func log(_ value: Int) { ... }
}

func test(logger: Logger?, makeValue: () throws -> Int) throws {
  nowait logger?.log(try makeValue()) // 'makeValue()' runs here, and throws to 'test'
                                    // if 'logger' is nil, 'makeValue()' is not called
}
```

The same applies to a receiver which is produced by a throwing call. If evaluating it throws, the error propagates to the caller, and the `nowait` does not happen:

```swift
func test(makeLogger: () throws -> Logger) throws {
  try nowait makeLogger().log(1) // 'makeLogger()' runs here, and throws to 'test'
                               // if it throws, nothing is enqueued, and 'log(_:)' is never called
}
```

The arguments of a `nowait` call cross into the target's isolation domain, the same way as the arguments of an `await` call would.

Semantically, one can think of a `nowait` as if it were an implicit target isolated closure, capturing the arguments passed to it. That closure is guaranteed to be executed exactly once, as if it were an `@once` closure [SE-NNNN: Called once closures](https://github.com/swiftlang/swift-evolution/pull/3429). Therefore region based isolation ([SE-0414](0414-region-based-isolation.md)) applies to `nowait` expressions as you would expect: a non-`Sendable` argument must be in a disconnected region, and it is sent to the target actor, so it cannot be used by the caller afterwards:

```swift
actor Worker {
  func take(_ value: NonSendable) { ... }
}

func test(worker: Worker) {
  let nonSendable = NonSendable()
  nowait worker.take(nonSendable)
  nonSendable.poke() // error: sending 'nonSendable' risks causing data races
}
```

Declarations that have `inout` arguments are not allowed to be used with `nowait`, as the target function may be still executing after the surrounding caller context has completed:

```swift
actor Worker {
  func update(_ value: inout Int) { ... }
}

func test(worker: Worker) {
  var value = 0
  nowait worker.update(&value) // error: 'nowait' cannot be applied to a call with 'inout' arguments
}
```

Since `nowait` calls are executed exactly once, they may consume non-copyable arguments the same way a closure which is called at most once can.

A `nowait` call always consumes its noncopyable arguments, because the value must outlive the caller's scope.

```swift
struct FileHandle: ~Copyable { ... }

actor Logger {
  func retarget(to handle: consuming FileHandle) { ... }
  func inspect(_ handle: borrowing FileHandle) { ... }
}

func test(logger: Logger) {
  let a = FileHandle(...)
  nowait logger.retarget(to: a) // OK, 'a' is moved into the enqueued call
  a.write(...)                // error: 'a' used after consume

  let b = FileHandle(...)
  nowait logger.inspect(b) // OK, 'b' is consumed by 'nowait', and destroyed after 'inspect' returns
}
```

Non-escapable values cannot be passed to `nowait` calls, because the job created for the call escapes the surrounding context, just like an unstructured task would:

```swift
actor Summer {
  func add(_ values: Span<Int>) { ... }
}

func test(summer: Summer, numbers: [Int]) async {
  await summer.add(numbers.span) // OK, 'numbers' outlives the awaited call
  nowait summer.add(numbers.span)  // error: 'nowait' cannot be applied to a call with non-escapable argument of type 'Span<Int>'
}
```

### `nowait` and task-local values

Since `nowait` creates an unstructured job, similar to `Task.init`, it copies the task-local values at the call site of the function, and the called function observes those values when it eventually executes.

```swift
enum Trace {
  @TaskLocal static var requestID: String = "none"
}

actor Logger {
  func log(_ message: String) {
    print("[\(Trace.requestID)] \(message)")
  }
}

func handle(logger: Logger) {
  Trace.$requestID.withValue("req-42") {
    nowait logger.log("started")  // prints: [req-42] started
  }

  nowait logger.log("finished")   // prints: [none] finished
                                // the binding is not in effect at this call site
}
```

Today, there is no way to drop task local values from a `nowait` call, which would be the equivalent of `Task.detached` which does does not copy task locals into the new task at creation time. We believe this is the right choice to copy TaskLocal values in ordinary `nowait` calls, however we may explore a way to detach such calls if it ever were to become necessary (see [Allow detaching the implicit unstructured task of `nowait` calls](#allow-detaching-the-implicit-unstructured-task-of-nowait-calls)).

### `nowait` is not Structured Concurrency

It is worth calling out explicitly that any use of `nowait` is explicitly breaking the Structured Concurrency contract: that callers wait until the code they call completes before continuing execution.

We believe having an explicit, well understood, optimized, and intentional way of breaking out of structured concurrency for the purpose of notifying an actor using specific, well-ordered calls, is an improvement over the status quo, where developers faced with a problem where they _must_ break out of structured concurrency, every time have to build ad-hoc solutions to the issue. Some developers reach to `Task.init` without realizing the loss of ordering guarantees they might be betting on. Other solutions might reach to manual management of queues with `AsyncStream` and yielding into it from synchronous contexts, which quickly becomes very verbose.

The explicit `nowait` keyword also makes it simple for linters to prevent its use. It would be difficult to ban use of task creation outright, but it is simpler to form policy around the use of `nowait` using linters or other tools, since it's purpose and behavior is very specific and well defined.

### Oneway distributed method calls

Oneway fire-and-forget methods are commonplace in distributed systems, as the cost of a request/response roundtrip is drastically higher than in a local call between two concurrency domains. Remote calls involve serializing the request, making a networking call of some sort, deserializing the request on the remote side, executing the target distributed method, and finally encoding and delivering the response to the caller.

Many distributed protocols are built on low level fire-and-forget primitives that skip the response part of this entirely, and build reliable request/response or streaming protocols on top of these lower-level primitives, or make use of the fire-and-forget semantics to embrace the nature of message loss in networked distributed systems explicitly.

Without a way to express oneway methods, distributed systems developers in Swift were not given an option, and had to work with request/response mechanisms, invent sneaky ways to pretend a fire-and-forget message by inspecting target method identifiers, or were simply prevented from using `distributed func` where they would have otherwise liked to do so. 

Oneway methods solve this problem elegantly, by expressing the intent of the API to both developers, the distributed runtime, and most importantly, the `DistributedActorSystem` implementation handling the transport layer of such calls.

#### The `@oneway` attribute

In order to enable the end goal of efficient and transport specific remote oneway calls, we introduce the `@oneway` attribute, which can only be applied to distributed methods. 

Distributed methods can *only* be called with `nowait` if they are declared `@oneway`. The usual `nowait` rules apply to them as well, i.e. such methods must not throw, and must return `Void`:

```swift
distributed actor Greeter {
  typealias ActorSystem = ExampleActorSystem // conforms to DistributedOnewayActorSystem

  @oneway
  distributed func greet(name: String) {
    print("Hello, \(name)!")
  }

  distributed func wave() { 
    print("*Greeter waves*")
  }
}

func test(greeter: Greeter) async throws {
  try nowait greeter.greet(name: "Caplin") // OK

  try nowait greeter.wave()
  // error: 'nowait' of distributed instance method 'wave()' requires it to be '@oneway'
  // fixit: nowait -> try await
  // fixit: add '@oneway' to 'wave()'

  try await greeter.wave()           // OK, regular request-reply call
}
```

Unlike methods of local actors, which can be called with `nowait` without marking their declaration with any specific attribute, distributed methods require the `@oneway` attribute. 

This is because a `nowait` of a distributed method must forward a remote invocation to the underlying actor system's new *synchronous* `remoteCallOneway` method, which is what can be used to guarantee that the order of consecutive `nowait` calls is preserved for remote actors and that such calls are possible to make from synchronous calling contexts. Existing `remoteCall` call requirements of the `DistributedActorSystem` are all declared `async`, and would not allow making calls from a synchronous context, which is the primary difference that necessitates the existence of `remoteCallOneway` over just using the existing (async) `remoteCallVoid`.

Since the actor system does not enforce a specific actor isolation, executing multiple `nowait` jobs on it would result in executing them potentially concurrently, and could lead to unexpected enqueue order violations which we intend to preserve when using `@oneway` calls.

The `@oneway` attribute performs declaration site-checking for the method being compatible with the `nowait` call rules:

```swift
actor LocalActor {
  @oneway func test() {} // error: '@oneway' can only be applied to a distributed method
}

@MainActor
@oneway func test() {} // error: '@oneway' can only be applied to a distributed method

distributed actor Worker {
  typealias ActorSystem = ExampleActorSystem // conforms to DistributedOnewayActorSystem

  @oneway distributed func stop() {} // OK
  @oneway func pause() {}            // error: '@oneway' can only be applied to a distributed method

  @oneway distributed func count() -> Int { 0 } // error: '@oneway' distributed instance method 'count()' must return 'Void'
  @oneway distributed func validate() throws {} // error: '@oneway' distributed instance method 'validate()' must not be 'throws'
}

protocol DistributedWorker: DistributedActor where ActorSystem: DistributedOnewayActorSystem<any Codable> {
  @oneway distributed func stop() // OK
}
```

`@oneway` is not accepted on `distributed var` properties, because properties are generally intended to represent getting a value, and while `Void` computed properties can exist, we don't envision there being a strong use-case for such, that wouldn't be better expressed as a `Void` returning function:

```swift
distributed actor Worker {
  @oneway distributed var status: String { ... } // error: '@oneway' can only be applied to a distributed method
  @oneway distributed var refresh: Void { ... }  // error: '@oneway' can only be applied to a distributed method
  
  func refreshWork() { ... } // ok
}
```

`@oneway` is a declaration attribute. It is not part of a function's type and does not affect its mangled name, the same way as `@discardableResult` does not, and it cannot be written on a function type:

```swift
let callback: @oneway (Int) -> Void = { _ in } // error: attribute can only be applied to declarations, not types
```

Since `@oneway` is not part of the function type, two methods which only differ in `@oneway` redeclare each other:

```swift
distributed actor WorkQueue {
  distributed func flush() { ... }
  @oneway distributed func flush() { ... } // error: invalid redeclaration of 'flush()'
}
```

A `@oneway` method can be overloaded with other methods, in the other usual ways, e.g. by having a different return type, or parameters. During overload resolution, a `nowait` call only considers candidates which can be called with `nowait`, that is, methods which do not throw and return `Void`; at the same time, if multiple methods were to match the call any method marked with `@oneway` is matched first, as it is most likely to be the intended target of the `nowait` call. On the other hand, calls using `await` prefer not-@oneway methods, but can invoke an oneway method if no other candidate matches entirely.

```swift
distributed actor WorkQueue {
  typealias ActorSystem = ExampleActorSystem // conforms to DistributedOnewayActorSystem

  distributed func stop() -> Summary {
    // "graceful" stop which returns when the stopping has completed
    // ...
  }

  @oneway
  distributed func stop() {
    // initiates stopping, but the caller will not wait for the stopping to finish
  }
}

func test(queue: WorkQueue) async throws {
  let summary = try await queue.stop() // calls the 'Summary' returning overload, waits for the result
  try nowait queue.stop()              // calls the '@oneway' overload
}
```

#### Synchronous oneway distributed thunks

When the compiler encounters an `@oneway distributed` method, it emits an additional, synchronous (!), distributed thunk that handles `nowait` calls directly, without creating a light-weight task at the call site. This allows distributed functions to exhibit the exact same behavior when the target instance is local, and efficiently call into the distributed actor system if the target is remote. The emitted distributed thunk handles calls as follows:

- When the target is a **local** distributed actor:
  - the thunk performs a `nowait` call on the underlying local actor method.
- When the target is a **remote** distributed actor:
  - the thunk encodes the arguments, and synchronously calls the new `remoteCallOneway` method of the actor system, which hands off the message without waiting for any reply.

```swift
// Pseudo code of the oneway thunk logic generated for a `@oneway distributed func greet(name:)`
extension Greeter {
  nonisolated func <oneway thunk for greet>(
    name: sending String
  ) throws /* [distributed_thunk] */ {
    guard __isRemoteActor(self) else {
      nowait self.greet(name: name) // same semantics as normal local-actor 'nowait' call
      return
    }

    var invocation = actorSystem.makeInvocationEncoder()
    try invocation.recordArgument(RemoteCallArgument(label: "name", name: "name", value: name))
    try invocation.doneRecording()
    var target = RemoteCallTarget(<identifier of '@oneway' greet(name:)>)
    target.isOnewayTarget = true // the target method is declared '@oneway'

    try actorSystem.remoteCallOneway(
      on: self, target: target, invocation: &invocation)
  }
}

// Pseudo code of the normal thunk generated for a `distributed func greet(name:)`
extension Greeter {
  nonisolated(nonsending) func <thunk for greet>(
    name: sending String
  ) async throws /* [distributed_thunk] */ { /*...*/ }
}
```

A `@oneway` distributed method can still be called using `await`, which makes a regular request-reply call through `remoteCallVoid`. In such a call, `target.isOnewayTarget` is `true`, because the target method is declared `@oneway`, even though the caller expects a reply. 

The actor system can use this to decide whether it supports request-reply calls of `@oneway` methods. A system which does not support them can throw an error from `remoteCallVoid`, which the caller receives at its `try await`. Other systems can simply perform a request-reply call to the target, and return once the reply arrives.

If a system does allow handling `@oneway` methods with request/response calls, it should also transfer to the recipient that a response is expected (even though it is `Void`) as the return may be used as a simple form of acknowledgment.

Since the whole send path of a remote oneway call is synchronous, an actor system may provide stronger ordering guarantees across the wire for consecutive `nowait` calls made by the same task on the same target actor. It is up to a specific transport to define how strong ordering guarantees to expect from such calls, so please refer to your system's documentation. Most systems should attempt to offer "as enqueued" order to be carried throughout to the call enqueue on the recipient though.

#### Implicit throws on oneway distributed method calls

While it may seem surprising at first, oneway calls on distributed methods retain the implicitly throwing behavior of their non-oneway counterparts.

The semantic meaning is quite clear: a distributed thunk may throw also on the local-side of the call, while serializing the arguments, or attempting to establish or use a connection. While remote oneway calls express the intent to not wait for the _remote_ side's reply, the local side of the call is still interesting, and it is beneficial to be able to expose e.g. a potential encoding problem to the caller.

> `DistributedOnewayActorSystem` implementations can decide for themselves if and how they make use of this throwing capability. Some systems may not be able to leverage this "throw early" capability, but in general it is a useful semantic capability we can offer to potentially remote oneway calls.

So, even though the target method of a remote oneway call itself cannot throw, the caller's side of a remote may still fail and therefore oneway remote calls must be marked with `try nowait` as follows:

```swift
distributed actor Greeter { 
  @oneway 
  distributed func greet(name: String) { ... } // does not throw
}

func test(greeter: Greeter) throws {
  try nowait greeter.greet(name: "Caplin") // OK, encoding and transport hand-off errors are thrown

  nowait greeter.greet(name: "Caplin") // error: call can throw but is not marked with 'try'
}

func testIsolated(greeter: isolated Greeter) throws {
  // greeter is known-to-be-local
  nowait greeter.greet(name: "Caplin") // OK, not a remote call, cannot throw
}
```

This does not contradict the rule that `nowait` cannot be applied to calls of methods that throw: the target method does not throw, and the errors thrown by a `try nowait` are only ever about the caller's side of the call. In other words, we are "trying to send" this call, which may still fail. Whether the call was actually delivered, and whether the method executed successfully on the recipient, is not reported and there is no way to ferry back this information back to the caller -- it is truly an fire-and-forget, though the "fire" may still fail.

#### Handle oneway remote calls in `DistributedOnewayActorSystem`

This proposal introduces a third way of making remote calls, the `remoteCallOneway` method, which complements the existing `remoteCall` and `remoteCallVoid` asynchronous methods. This is necessary to support `nowait` callsites from synchronous code; because otherwise calling the distributed method thunk might need to call the asyncornous `remoteCallVoid(...)` method with a `nowait`, however those functions are not actor isolated, and we would not necessarily be able to enforce strict invocation ordering, which is something we want to support for remote oneway calls.

The new `remoteCallOneway` requirement is similar to `remoteCallVoid`, with the only difference that it is a synchronous methods requirement. It is declared by a new protocol, `DistributedOnewayActorSystem`, which refines `DistributedActorSystem`, so an actor system opts into supporting oneway calls by conforming to it:

```swift
@available(SwiftStdlib 6.5, *)
public protocol DistributedOnewayActorSystem<SerializationRequirement>: DistributedActorSystem {
  /// Invoked when a `@oneway` distributed method is called using `nowait` on
  /// a remote distributed actor reference.
  ///
  /// The call is synchronous and must return as soon possible when the
  /// message was handed off to the underlying transport.
  /// Implementations must not wait for the remote side's reply in any way.
  /// If reasonable, the `remoteCallOneway` method is allowed to wait for
  /// the message to be enqueued on the underlying transport, however it should
  /// not take excessive time doing so, as the method will be executing on the calling
  /// task/thread, and therefore should avoid any IO work. 
  ///
  /// The `remoteCallOneway` method is only invoked by the synthesized distributed
  /// thunk of a `nowait` call, so no reply is expected for any call made through it.
  /// The `isOnewayTarget` property of the `target` is always `true` in this method,
  /// since only `@oneway` methods can be called with `nowait`.
  ///
  /// If necessary, the implementation may itself use `nowait ...` to ship off any 
  /// asynchronous work to an unstructured task, without awaiting for its result.
  ///
  /// If the `remoteCallOneway` method itself needs to invoke any asynchronous code
  /// in order to perform the message send, it should itself use `nowait` to hand the
  /// remaining work off to an actor, or find another way to offload the
  /// heavier work off the calling thread.
  ///
  /// - Parameters:
  ///   - actor: the remote actor reference on which the call is made
  ///   - target: identifies the distributed method, `target.isOnewayTarget` is `true`
  ///   - invocation: the encoded arguments of the call
  /// - Throws: if the message could not be handed off to the transport;
  ///   the error is thrown to the caller of the `try nowait` call
  func remoteCallOneway<Act>(
      on actor: Act,
      target: RemoteCallTarget,
      invocation: inout InvocationEncoder
  ) throws
      where Act: DistributedActor,
            Act.ID == ActorID
}
```

Unlike `remoteCall` and `remoteCallVoid` the method has no `throwing:` parameter, because only methods which do not throw can be `@oneway` methods. It still is `throws` because it may throw an encoding error, as discussed earlier.

> `DistributedActorSystem` currently does not support typed errors for the transport errors or distributed methods. Once this is supported, the thrown error here would be a "transport error" or "distributed actor system error", and not the error of the target function (since it cannot throw).

Since a `@oneway` distributed method must be able to use the synchronous call path, it is an error to declare one in an actor whose `ActorSystem` is not known to conform to `DistributedOnewayActorSystem`:

```swift
distributed actor BadWorker {
  typealias ActorSystem = NotOnewaySystem // does not conform to DistributedOnewayActorSystem

  @oneway distributed func stop()
  // error: '@oneway' distributed instance method 'stop()' requires
  // 'NotOnewaySystem' to conform to 'DistributedOnewayActorSystem'

  distributed func pause() // OK, but cannot be called with 'nowait'
}

distributed actor GoodWorker {
  typealias ActorSystem = OnewaySystem // conforms to DistributedOnewayActorSystem

  @oneway distributed func stop() // OK
}
```

The conformance may also be known through a generic constraint, a constrained extension, or a protocol constraint:

```swift
distributed actor GenericWorker<ActorSystem: DistributedOnewayActorSystem<any Codable>> {
  @oneway distributed func stop() // OK
}

distributed actor FlexibleWorker<ActorSystem: DistributedActorSystem<any Codable>> {
  distributed func pause() // OK, but cannot be called with 'nowait'
}

extension FlexibleWorker where ActorSystem: DistributedOnewayActorSystem<any Codable> {
  @oneway distributed func stop() // OK, only available with oneway capable actor systems
}

@Resolvable
public protocol MyService: DistributedActor
  where ActorSystem: DistributedOnewayActorSystem<any Codable> {
  @oneway distributed func stop() // OK
}
```

In addition to the new `remoteCallOneway` method, the existing `RemoteCallTarget` type gains a boolean marker, `isOnewayTarget`, which is `true` if the target method was declared `@oneway`.

Whether a specific call expects a reply is determined by which method of the actor system is invoked: calls made with `nowait` invoke `remoteCallOneway`, while calls made with `await` invoke `remoteCall` or `remoteCallVoid`. Since a `@oneway` distributed method may still be called using `await`, `isOnewayTarget` determines if the target method is declared `@oneway`, regardless of how it was called. This allows a system to determine if "downgrading" a oneway call to a request/response is supported or not.

```swift
public struct RemoteCallTarget {
  // ... existing members ...

  /// Whether the target method is declared '@oneway', regardless of whether
  /// the call was made using 'nowait' or 'await'.
  public var isOnewayTarget: Bool { get set }
}
```

The new property is settable in order to make unit testing simpler, in case a system implementation would simply like to test their `remoteCall` implementations directly, without going through the synthesized distributed call thunks.

The flag is not part of the identity of the target, and is ignored by the `Equatable` and `Hashable` conformances of `RemoteCallTarget`, which keep comparing only the identifier of the target.

The `isOnewayTarget` property is used to inform the runtime if the target function was explicitly declared `@oneway`. The actor system may use this information to determine if a `@oneway` method was called using `try await` in which case the `remoteCallVoid` method would be invoked with a remote call target which would have the `isOnewayTarget` flag set to `true`. The actor system runtime may decide to outright fail such call and have the caller be failed with an error immediately. We believe this flexibility is useful for highly specialized actor systems.

An actor system which needs to inform the recipient that no reply is expected can do so in its own message envelope, from within its `remoteCallOneway` implementation.

A simplified implementation of `remoteCallOneway` may look like this:

```swift
extension ExampleActorSystem {
  func remoteCallOneway<Act>(
    on actor: Act,
    target: RemoteCallTarget,
    invocation: inout InvocationEncoder
  ) throws where Act: DistributedActor, Act.ID == ActorID {
    let envelope = try makeEnvelope(recipient: actor.id, target: target, invocation: invocation)

    nowait transport.send(envelope) // only a single job is created
                                  // as the remoteCallOneway was called into synchronously
  }
}
```

### `nowait` and protocol requirements

Since any Void returning actor-isolated method may be used in a `nowait` call, there are no specific requirements for protocols which intend some of their methods to be used in this way:

```swift
protocol Worker: Actor {
  func stop()
}

func stopAll(_ workers: [any Worker]) {
  for worker in workers {
    nowait worker.stop()
  }
}

func stop(_ worker: some Worker) {
  nowait worker.stop()
}
```

### `@oneway` protocol requirements

Distributed actors generally use `@Resolvable` protocols ([SE-0428: Resolve DistributedActor protocols](0428-resolve-distributed-actor-protocols.md)) to express their public API surface, and later implement these APIs in a server component using distributed methods. It is also possible for distributed methods to witness non-distributed protocol requirements, as long as those are asynchronous and throwing.

#### Witnessing protocol requirements with `@oneway distributed func`

Protocol requirements may be declared as `distributed func` methods as long as the protocol refines `DistributedActor`.
 
Same in concrete distributed actors, a distributed requirement can be called using `nowait` only if it is declared `@oneway`, in which case the protocol must guarantee that the actor system conforms to `DistributedOnewayActorSystem`. A `nowait` call of such a requirement uses the synchronous call path and invokes `remoteCallOneway` directly:

```swift
@Resolvable 
protocol Mailman: DistributedActor where ActorSystem: DistributedOnewayActorSystem<any Codable> {
  @oneway
  distributed func deliver(_ mail: Mail)

  distributed func inspect(_ mail: Mail)
}

distributed actor MailmanImpl: Mailman {
  @oneway distributed func deliver(_ mail: Mail) { ... }
  distributed func inspect(_ mail: Mail) { ... }
}

func test(mailman: any Mailman, other: some Mailman) async throws {
  try nowait mailman.deliver(Mail())  // OK, synchronous oneway call path
  try nowait other.deliver(Mail())    // OK
  try await mailman.deliver(Mail())   // OK, regular request-reply call through 'remoteCallVoid'

  try nowait mailman.inspect(Mail())
  // error: 'nowait' of distributed instance method 'inspect' requires it to be '@oneway'
}
```

Since the call goes through the protocol's synchronous distributed thunk, it uses the oneway call path regardless of whether the call is made on a concrete type, a generic parameter, or an existential.

Declaring an `@oneway` requirement in a protocol which does not guarantee that its actor system conforms to `DistributedOnewayActorSystem` is an error:

```swift
protocol BadMailman: DistributedActor {
  @oneway
  distributed func deliver(_ mail: Mail)
  // error: '@oneway' distributed instance method 'deliver' requires the actor system
  // to conform to 'DistributedOnewayActorSystem'
}
```

Allowing this would result in compile time issues later on when this protocol would attempt to be witnessed by an actor whose actor system does not support the required `remoteCallOneway` function. The solution to declaring `@oneway` requirements is to specify that the distributed actor system which must be used with such a distributed actor protocol, must support the oneway call semantics: 

```swift
protocol OkMailman: DistributedActor where ActorSystem: DistributedOnewayActorSystem<any Codable> {
  @oneway
  distributed func deliver(_ mail: Mail) // OK
}
```

The common way this is used in practice, is with a known actor system, that does implement the oneway actor system protocol, like so:

```swift
import Distributed

@Resolvable
protocol DistributedWorker: DistributedActor where ActorSystem == ExampleActorSystem {
  @oneway
  distributed func stop()
}

func test(system: ExampleActorSystem, id: ExampleActorSystem.ActorID) throws {
  let worker: some DistributedWorker = try $DistributedWorker.resolve(id: id, using: system)
  try nowait worker.stop() // OK, internally calls 'actorSystem.remoteCallOneway'
}
```

#### Witnessing non-`distributed` protocol requirements with `@oneway distributed` methods 

A distributed actor may also conform to a protocol which does not refine `DistributedActor`. To witness any requirement methods, these requirements must be declared as `async throws`, due to the implicitly throwing nature of remote calls:

```swift
protocol Mailman {
  func deliver(_ mail: Mail) async throws
}

distributed actor MailmanImpl: Mailman {
  distributed func deliver(_ mail: Mail) { ... } // witnesses the requirement
}
```

However, due to the rule about `nowait` calls not being allowed on throwing declarations in general, calling such method on `any Mailman` would fail:

```swift
func test(mailman: any Mailman) {
  nowait mailman.deliver(Mail()) // error: 'nowait' cannot discard error thrown by call to 'deliver'
}
```

This is direct outcome of the general rules for `nowait` calls discussed in [`nowait` compatible declarations](#nowait-compatible-declarations), and not specific to distributed actors per se:

- The requirement is declared `throws`. Any type may conform to the protocol, so the requirement may be witnessed by a method which actually throws errors, which a `nowait` call would have silently discarded.
- The protocol does not guarantee that its conforming types are isolated to an actor, so there may be no actor on which the call could be enqueued.

To enable `nowait` calls through a protocol on a distributed actor, the protocol should refine `DistributedActor` and declare its requirements as `@oneway distributed` methods, as shown above. We view this limitation as reasonable, as the combination of needing `@oneway` along with witnessing not-oneway requirements by a distributed actor seem quite rare. And the more common case, where the requirement is itself declared `@oneway`, is handled correctly:

```swift
protocol DistributedMailman: DistributedActor where ActorSystem: DistributedOnewayActorSystem<any Codable> {
  @oneway
  distributed func deliver(_ mail: Mail)
}

distributed actor MailmanImpl: DistributedMailman {
  typealias ActorSystem = OnewaySystem // conforms to DistributedOnewayActorSystem

  @oneway distributed func deliver(_ mail: Mail) { ... }
}

func test(mailman: any DistributedMailman) throws {
  try nowait mailman.deliver(Mail()) // OK, uses the actor system's oneway call path
}
```

The `@oneway` requirement enforcement rule is required to make witness checking sound for distributed actors.
Specifically, the combination of the following rules, prevents any ill formed witnesses from being accepted:

- a `@oneway distributed func` in a protocol, must enforce that the used actor system has an implementation of the `remoteCallOneway` method, i.e. that the actor system of the actor conforms to `DistributedOnewayActorSystem`.
- a `@oneway distributed func` witness enforces that the method must not be throwing, and therefore no error thrown by the target method can be silently dropped by a `nowait` call, whether the call is made through a protocol requirement or on the concrete actor. A `nowait` call through a requirement is only possible if the requirement itself is `@oneway`, and therefore not throwing either.
- a non-distributed non-throwing requirement, cannot be witnessed by any (even oneway) `distributed func` because of its implicit throwing nature.

It is allowed to declare a `distributed func` requirement, in a protocol that requires the actor system to conform to `DistributedOnewayActorSystem`, and later implement it with a `@oneway` witness:

```swift
protocol DistributedMailman: DistributedActor where ActorSystem: DistributedOnewayActorSystem<any Codable> {
  distributed func deliver(_ mail: Mail)
}

distributed actor MailmanImpl: DistributedMailman {
  typealias ActorSystem = OnewaySystem // conforms to DistributedOnewayActorSystem

  @oneway distributed func deliver(_ mail: Mail) { ... }
}
```

This is allowed, because `await` calls of `@oneway` methods are allowed. It only means that callers calling the implementation through the `DistributedMailman` protocol will not be able to make a `nowait mailman.deliver(mail)` call, because the protocol requirement does not *guarantee* that all implementations are going to be `@oneway`. Such calls are regular request-reply calls through `remoteCallVoid`.

The `isOnewayTarget` flag of such a call is determined by the distributed thunk which makes the call. A call which reaches the thunk of `MailmanImpl.deliver(_:)`, either directly on the concrete type or through the protocol's witness table, reports `isOnewayTarget` as `true`. A call made through a `@Resolvable` stub of the protocol only knows the requirement, which is not `@oneway`, and reports `false`. Therefore `isOnewayTarget` being `true` guarantees that the target method is declared `@oneway`, while `false` only means that the caller did not know the target to be `@oneway`. Actor systems may rely on the former, but should not reject or handle a call differently only because the flag is `false`.

The opposite is not allowed: a `@oneway distributed func` requirement cannot be witnessed by a `distributed func` which is not `@oneway`. A `nowait` call through such requirement would send a oneway message to a target which was not declared `@oneway`, while reporting `isOnewayTarget` as `true`.

In the above example, code which has the concrete `MailmanImpl` instance to call on, would be allowed to make an oneway call if it knew the concrete type of the mailman like so `try nowait mailmanImpl.deliver(mail)`.

There are no soundness issues with this approach, although preferably the protocol requirement should state the `@oneway` capability explicitly to avoid this situation.

### Lack of Local Backpressure

It is worth acknowledging that similar to just creating many tasks using `Task.init`, task is never backpressured in Swift. Even TaskGroups which could account for some "at most" active task number, do not currently exert any backpressure on creating tasks, and this is left to a higher level API or end-user to orchestrate. While we do very much value flow-control and back-pressure in our systems, we also acknowledge that sometimes a plain old fire-and-forget is the right tool for the job. 

This is especially true for remote `nowait` calls: it could be a totally valid strategy to either drop, or `throw` on send attempts when the underlying transport is overwhelmed. With the currently proposed design, a distributed actor system could implement either strategy, and e.g. throw an error if a caller is trying to make a `nowait` call to a target which is exerting backpressure on the wire somehow.

We do not anticipate a form of such back-pressure for local `nowait` calls though; as they are effectively equivalent to task creation, albeit a bit more efficient, which also do not offer any way of backing off if an executor is "overloaded" - as determining what "overloaded" means can be a very difficult question in itself.

## Source compatibility

This proposal is entirely additive.

When a distributed protocol is published with an `@oneway` attribute, code is allowed to compile with `try nowait` calls of that method. Removing the `@oneway` from a published method against which clients have compiled, is both ABI and source breaking, as clients may no longer compile if they invoked the method with `nowait`, as well as the in client code may have references to the synchronous method dispatch thunk which would no longer be produced when a method becomes not-oneway again.

## ABI compatibility

This proposal is ABI additive, it adds:

- the `DistributedOnewayActorSystem` protocol, 
- the `isOnewayTarget` property to the existing `RemoteCallTarget` type.

The `@oneway` attribute does not affect a method's type or mangled name, however it causes a synchronous distributed thunk to be emitted, which `try nowait` calls use. Adding `@oneway` to a distributed method is ABI additive, but removing it removes that thunk, which breaks clients compiled to call the method with `nowait`. The effect of `@oneway` on the remote call target identifier, and so on wire compatibility between peers which disagree about `@oneway`, is specified together with distributed `@oneway` methods, see [Distributed: Wire compatibility](#distributed-wire-compatibility).

Because the emitted distributed thunks call into the new `remoteCallOneway` method, `try nowait` can only be present in code as available as that method.

## Distributed: Wire compatibility

This proposal does not affect the wire protocol of remote calls by itself, however supporting `@oneway` may have different implications to various transports, so please refer to your actor system documentation for wire compatibility specifics.

`@oneway` does not change the mangled name of a method. Since the default remote call identifier naming scheme uses the existing mangling scheme, this implies that changing a method from oneway to not-oneway or back again, does not have any impact on the ability to identify and invoke such method remotely. In the future we may introduce other identifier schemes, but we envision the same would be true for them as well.

## Future directions

### More semantic attributes for remote distributed calls (e.g. `@idempotent`)

Another potential semantic that would be useful to express in the future might be the concept of idempotent calls. The same as as `GET` operations are generally considered idempotent in well-designed RESTful APIs, or other RPC systems identify idempotent calls in other ways, allowing them to retry operations of e.g. the connection breaks while obtaining the response etc.

In general an actor system cannot safely automatically retry operations because it is not clear if a call was delivered and may have caused a side-effect, which must not by accidentally caused twice. Idempotent methods would indicate to the actor system that a call may be invoked multiple times and will not cause unexpected or duplicated side-effects. 

### Allow detaching the implicit unstructured task of `nowait` calls

In the majority of situations, carrying the base priority of the task an unstructured task is created from, copying the related task-locals as well as carrying vouchers which may be important for the correct operation of the `nowait` called function, is the right thing to do.

However, in some rare situations it might be the case that carrying forward these properties of the creating task are unwelcome, and could cause complications. For the same reason as Swift offers `Task.init` and `Task.detached` it might become necessary to offer a way of making `nowait` calls with a "like detached" task mechanism. We are unsure of the necessity of this mechanism so it is not yet proposed in this initial revision, however it could be introduced in the future, e.g. as a modifier of the `nowait` keyword.

## Alternatives considered

### Do nothing

One could argue to "do nothing" and keep the status quo where developers must reach for manually invoking `Task.init`, `Task.immediate` or building ad-hoc queing mechanisms using `AsyncStream`... We strongly believe a dedicated, well-understood operation for a fundamental actor operation such as this is warranted. 

Oneway calls can be more efficient, are explicit and intentional in code, and can be employed by developers intentionally. Rather than hiding the same semantics in partial or half-correct attempts to emulate this behavior using nonisolated methods starting unstructured tasks. So we strongly believe this is a net positive addition to the understandability and clarity of the language.

It also prevents the anti-pattern of APIs pretending to be synchronous, but aren't:

```swift
actor Logger {
  private var lines: [String] = []

  private func appendLine(_ line: String) {
    lines.append(line)
  }

  // Looks synchronous to callers, but actually spawns an unstructured task;
  // BUG: the order of logged lines is not guaranteed
  // ISSUE: the use of unstructured concurrency is entirely invisible
  nonisolated func log(_ line: String) {
    Task { await self.appendLine(line) }
  }
}

func handle(request: Request, logger: Logger) {
  logger.log("Received \(request.id)") // no indication anything asynchronous is happening
  logger.log("Handled \(request.id)") // may be appended before the line above
}
```

Instead, with `nowait`, the boilerplate method and task are not necessary, and the call-site makes it clear that the call is enqueued on the actor:

```swift
actor Logger {
  private var lines: [String] = []

  func log(_ line: String) {
    lines.append(line)
  }
}

func handle(request: Request, logger: Logger) {
  nowait logger.log("Received \(request.id)")
  nowait logger.log("Handled \(request.id)") // guaranteed to be appended after the line above
}
```

### Allow `@oneway` on local actor methods

An earlier revision of this proposal allowed `@oneway` on any actor isolated method, however it is not necessary for the feature's functionality, and rather was only a warning-only mechanism, which could be used to signal "intent" of a method use. We also considered an `@oneway(never)` attribute which would issue warnings if such method was used with `nowait`.

In the end, we concluded that this functionality was rather limited in usefulness, as developers could always just ignore the warnings, and functionally this is equivalent to creating unstructured tasks, which also don't issue warnings, even though they are understood to be sub-optimal whenever structured cocurrency _can_ be used instead.

That part of the feature would have worked as follows:

```swift
actor Collector {
  @oneway func collect(_ value: Int) { ... }

  @oneway(never) func drain() { ... }
}

func test(collector: Collector) async {
  nowait collector.collect(1) // OK
  await collector.collect(2)  // warning: '@oneway' instance method 'collect' is not intended to be awaited on, use 'nowait' instead

  await collector.drain()     // OK
  nowait collector.drain()    // warning: '@oneway(never)' instance method 'drain()' is not intended to be called with 'nowait', use 'await' instead
}
```

Warnings would be grouped using a warning group such that they can be controlled using the existing warning control mechanisms ([SE-0443](0443-warning-control-flags.md), [SE-0480](0480-swiftpm-warning-control.md), [SE-0522](0522-source-warning-control.md)).

Since, we decided that such warnings-only feature is somewhat too heavy and would not be used in practice, and have removed it from the final revision of the proposal.

### Alternative spellings for `@oneway`

We considered an `oneway` effect modifier similar to `async`, however it may suggest to readers that this introduces a "function color" similar to `async` which isn't the case:

```swift
distributed actor Worker {
  distributed func tell() oneway { ... } // hypothetical 'oneway' effect spelling
  distributed func work() { ... }
}

// An 'async' function forces its callers to be 'async' as well,
// a 'oneway' effect spelled in the same position suggests a similar restriction:
func caller(worker: Worker) throws oneway { // ?
  try nowait worker.tell()
}

// It also suggests the effect is part of the function type, like 'async' is:
let fn: () oneway -> Void = worker.tell // ?
```

Neither is the case: `nowait` can be used from synchronous and asynchronous contexts alike, and a `@oneway` method can still be awaited. `@oneway` is not part of the function type either, see [`@oneway` is a declaration attribute](#oneway-is-a-declaration-attribute). An attribute expresses the "this method supports oneway calls" nature of the annotation better than an effect would.

We also explored spellings which lean into the keyword used at the call site, such as `@callable(nowait)`, see [Allow `@oneway` on local actor methods](#allow-oneway-on-local-actor-methods). However, for distributed methods the attribute does not only express intent, but also enables the synchronous `remoteCallOneway` call path, and `@oneway` more clearly describes this property of the method, matching the established "oneway" terminology used by many RPC systems (see [Prior art](#prior-art)).

### Allow any method to be `nowait`-called

We could allow any method, including value returning or throwing ones, to be called with `nowait` and therefore "not awaited" on. 

We feel this would encourage over-use of the oneway capability, and we still believe encouraging awaiting and structured concurrency is an overall goal of Swift Concurrency and therefore we want to allow this new way of calling asynchronous methods only in specific scenarios.

### Allow `nowait` calls to `@discardableResult` functions

We considered allowing `nowait` to call functions which return a value, as long as they are annotated with `@discardableResult`, however ultimately discarded this idea as it may lead to complex interactions, for little payoff. 

```swift
actor Worker {
  @discardableResult
  func confirm() -> Bool { ... }
}

func test(worker: Worker) {
  nowait worker.confirm() // alternative: OK, the result is discarded
}
```

`@discardableResult` only states that a caller which awaits the call may ignore the result; it does not say the function was designed to be called without anybody waiting for it. A value returning function is rarely a good fit for fire-and-forget calls, and allowing it would encourage over-use of `nowait`.

Requiring an explicit `-> Void` keeps the rule simple and makes the intent of a `nowait`-able API visible in its signature. An author who wants to offer both flavors can declare two methods, or an awaiting caller can keep using `await` and discard the result.

If we find that this combination would be very useful in practice in the future, it would be possible to add this without source breakage, which is why we decided to take the convservative route for now, and only allow explicit `Void` returning methods.

### Allow `nowait` of any distributed method

We considered allowing `nowait` of any distributed method which does not throw and returns `Void`, regardless of whether it is declared `@oneway`. For such methods, a `nowait` would make a regular `remoteCall` or `remoteCallVoid` call from within an enqueued call, and mark the remote call target as oneway using a dedicated marker on `RemoteCallTarget`, leaving it up to the actor system to not wait for a reply and return eagerly.

We decided against this, because such calls could not provide the guarantees which `nowait` provides for local actors, and for `@oneway` distributed methods:

- The order of consecutive `nowait` calls would not be preserved for remote actors: there is no local executor on which the enqueued calls could be ordered, so each of them would be scheduled independently, and the actor system's `remoteCall` methods could be invoked in any order.
- Whether the call actually results in a oneway message would depend on the actor system honoring such marker; otherwise a full request-reply roundtrip would happen within the enqueued call, without the caller being aware of it.
- Errors on the caller's side of the call, such as failing to encode the arguments, could never be observed by the caller, since they would happen within the enqueued call, while the synchronous oneway call path throws them directly to the caller of `try nowait`.

Requiring `@oneway` makes every `nowait` of a distributed method use the actor system's oneway call path, with the same ordering guarantees as for local actors.

### Make oneway calls without a call-site keyword

In theory, we could allow calling methods with plain call syntax, e.g. `actor.complete()`, without any marker at the call-site. This would make calls which enqueue work on another actor indistinguishable from synchronous calls which would be very problematic for reading and analyzing performance and semantics of such code..

Requiring `nowait` at every call-site keeps the "something is happening asynchronously here" information visible in source code, the same way `await` marks potential suspension points.

### Allow `nowait` calls of throwing methods

Throwing is a form of returning a value to the caller, which the caller may want to inspect. Since a `nowait` call is never awaited, there is nobody to receive the thrown error. Allowing throwing methods to be called with `nowait` would mean that errors are silently dropped, which is a significant footgun.

If a method intended to be called with `nowait` needs to signal a failure, it should do so explicitly, e.g. by sending another message back to the caller.

`nowait` calls of distributed methods are implicitly throwing, the same as `await` calls of distributed methods, and must be written as `try nowait`. The sending side of the operation may fail to encode the message, or fail to hand it off to the transport, and such errors are thrown to the caller. It is not possible to carry back an error from the recipient to the caller, which is consistent with the rationale for banning throws to begin with.

### Alternative spellings of `nowait`, e.g. `send`, `tell`, `cast` ...

The `nowait` keyword used throughout this proposal is a placeholder spelling, and the final name of the call site keyword is still to be decided. We explored various words we could use for the callsite.

Some examples of explored alternative spellings:

- `nowait actor.tell()` - is quite explicit, and similar to await, but perhaps too cute. If we are okay inventing a "nowait" word, this might be the best option, as it explicitly conveys what this kind of call is doing. And we know that "not waiting" is what we cause here, including breaking out of structured concurrency guarantees. It's somewhat unpleasant spelling perhaps could be thought of as a benefit here, we indeed don't want these `nowait` calls to be used as much as await ones...
- `send actor.tell()` - leans into existing terminology around sending, feels quite natural, and expresses the right `sending` semantics as arguments are sent to the target context. While `send` may be confused with the `sending` parameter modifier and the `Sendable` protocol, these are actually closely related concepts: the arguments of a `send` call are themselves sent to the target actor's isolation domain, and are checked accordingly, similar to how the sending inference works for the operation closure of a Task.
- `tell actor.hello()` - is quite cute, and leans into the actor terminology that "actor tells another actor something" as well as some Akka heritage where this word was used, however doesn't really explain to non-experts what is going on, and could be too cute and doesn't discourage using this mechanism.
- `cast actor.hello()` - would be leaning into the Erlang terminology, where gen servers use the term "cast" for oneway messages, as compared to "call" which do wait for the call response. It doesn't really make much sense in plain english though, so we feel it's a bad choice for Swift which favors code readability and understanding.
- `fire actor.hello()` - would be a short form of "fire-and-forget" which would be too long of a keyword... Doesn't really convey what we're doing here.
- `post`, `enqueue` and `notify` are words which may come to mind, but don't really convey the right meaning. Enqueue potentially being the closest to intended semantics however it would be weird to speak in terms of job enqueueing in this high level operation keyword, as it seems to be mixing concerns of implementation details into the high level semantic keyword.

### Respect Objective-C `oneway` when importing

Objective-C has a `oneway` method qualifier, e.g. `- (oneway void)ping:(NSInteger)value;`, and one might expect the Clang importer to import such methods as `@oneway`. Today the obj-c `oneway` modifier is dropped during importing. Objective-C's oneway semantics are different than the ones introduced in this proposal, and `@oneway` only applies to distributed methods, so we do not import objc-oneway as Swift `@oneway`.

Objective-C's `oneway` related specifically to Distributed Objects and allows the distributed objects, such as `NSDistantObject`, to forward the message without waiting for the remote side to reply. This is very similar to the `distributed actor` implementation of this proposal. However, a message sent to a "local" object is still a synchronous `objc_msgSend`: the method runs to completion on the caller's thread before the call returns. These semantics do not match what we are aiming to express for actors in `Swift`, i.e. "enqueue but don't wait" rather than Objective-C's run synchronously to completion anyway. We could not implement the Objective-C semantics in Swift without blocking calling threads, which is not an option for performance and thread starvation risk reasons.

Imported Objective-C methods which fulfill the `nowait` requirements can be called with `nowait` regardless of the qualifier, the same as any other actor isolated method, see [`nowait` compatible declarations](#nowait-compatible-declarations).

### Task executor preference and `nowait`

Since the task/job created by `nowait` is effectively an unstrucutred task similar to those created by `Task.init`, it does not respect task executor preference (defined in [SE-0417: Task Executor Preference](0417-task-executor-preference.md)) of the calling task. This makes `nowait` introduced unstructured concurrency, and should not be used when we have contextual requirements for the downstream calls.

Making the `nowait` respect task executor preference, but not be structured concurrency would confuse developers and blur the lines between what is structured concurrency and what isn't. And at the end of the day, we still very much want to encourage using structured concurrency wherever possible.

## Prior art

### Other ecosystem's "oneway" equivalents

Oneway calls are common in various actor systems across many RPC systems.

**Orleans (2010):** The system most similar to DistributedActorSystem because of its leaning into "looks like a method call" usability is Microsoft Orleans. Orleans offers oneway method calls using the `[OneWay]` attribute:

```c#
public interface IOneWayGrain : IGrainWithGuidKey
{
    [OneWay]
    Task Notify(MyData data);
}
```

We feel this is a useful precedent and it expresses the same semantic we are aiming to offer.

**Akka (2009):** Akka actor messaging defaults to oneway messages where they're expressed using the `!` operator (spelled as "`tell`" in the Java API). Request response messaging is expressed using the `?` operator (spelled as "`ask`" in Java API). 

The terminology of `actor tell message` reads well with messages, but not as much in the method-oriented syntax of Swift, so using "tell" as our way of signalling oneway wouldn't really read naturally.

**Apache Thrift (2007):** Thrift's IDL also offers a `oneway` modifier, e.g. `oneway void log(1: string message)`, with the same restriction that oneway methods must return void and cannot propagate declared exceptions back to the caller. 

**Erlang/Elixir/OTP (1986):** Erlang's raw actor primitive, `!` (read as "send"), is unidirectional and does not wait for any response from the recipient. The popular way to build RPC actors, `gen_server` however does expose a request/response pattern which is known as "`call`": `gen_server:call/2`, as opposed to "`cast`" which is oneway/unidirectional. 

Using the terms the term "send" expresses the right meaning, but using "cast" in order to differentiate from `sending` and `Sendable` would not really fit Swift very well as it is a rather uncommon word.

**Distributed Objects (1992):** Objective-C Distributed Objects, `NSDistantObject`, dating back to NeXTSTEP, implemented synchronous blocking remote calls, and were sometimes criticized for being too implicit in their remote call handling. Calls would look like normal local methods yet perform remote blocking calls by default. Distributed Actors differ here significantly because both effects (`throws` and `async`) are modeled by the language, and it is simple to notice where remote calls might be happening.

Objective-C offers a literal `oneway` method-declaration keyword: `- (oneway void)update:(id)data;`. A message to a `oneway` method which goes through a Distributed Objects proxy returns without waiting for the remote side, which matches the proposed semantics of `oneway`. A message to an ordinary object is still delivered synchronously, see [Respecting Objective-C `oneway` when importing](#respect-objective-c-oneway-when-importing).

**Windows COM / DCOM (1993):** Microsoft COM/DCOM are described in an IDL called MIDL (Microsoft Interface Definition Language). MIDL defines an [`[maybe]` attribute](https://learn.microsoft.com/en-us/windows/win32/midl/maybe), which marks fire-and-forget operations: the client does not wait for the call to complete, so such operations must return `void` and cannot have `[out]` parameters. MIDL also defines an [`[idempotent]` attribute](https://learn.microsoft.com/en-us/windows/win32/midl/idempotent), which is a future direction for remote call semantics mentioned above.

**CORBA (1991):** CORBA's IDL has a literal `oneway` keyword predating this proposal by decades. An operation declared as `oneway void notify(in Data d);` must return `void`, may not declare any raised exceptions, and may not have `out` or `inout` parameters. The ORB is explicitly permitted, though not required, to deliver oneway calls best-effort rather than guaranteed, and to return control to the caller without waiting for the call to reach the server at all. These restrictions map almost exactly onto the void-only restriction this proposal places on `oneway`, and the term "oneway" used here likely traces back to this CORBA IDL usage, or to Distributed Objects, which is where it appears on Apple platforms.

Interestingly, **gRPC (2015)** does not offer any unidirectional calls, as in practice every call may end with a trailing response. However oneway messages are implemented as passing a stream of messages in an initial RPC which is later on consumed by the recipient. This pattern is also already possible in Swift.

Summing up, we see that the majority of RPC frameworks and systems use the term `oneway` and it explains the semantics we're exposing quite well.

## Revisions

- 1.0: Initial revision, `@remoteCall(oneway)` and `blocking` distributed methods
- 2.0:
  - Remove `blocking` from this proposal, it may be revisited separately
  - Generalize oneway calls from distributed actors to all actors
  - Introduce the `nowait` call keyword: any isolated method which does not throw and returns `Void` can be called with `nowait`, and its arguments are evaluated at the call site. `@discardableResult` functions which return a value are not supported, the callee must explicitly return `Void`
  - Replace `@remoteCall(oneway)` with the `@oneway` declaration attribute, which only applies to distributed methods. It is not part of the function type or the mangling, and methods which only differ in `@oneway` are redeclarations
  - `nowait` of a distributed method requires it to be `@oneway`, and is written `try nowait`
- 2.5:
  - Methods of local actors do not need any annotation in order to be called with `nowait`
  - `@oneway` distributed methods get a synchronous thunk which calls the new `remoteCallOneway` requirement of `DistributedOnewayActorSystem`, which the actor system must conform to
  - Remove `RemoteCallTarget.isOnewayRemoteCall`
