# Delayed Enqueuing for Executors

* Proposal: [SE-0505](0505-delayed-enqueuing.md)
* Authors: [Alastair Houghton](https://github.com/al45tair)
* Review Manager: [Freddy Kellison-Linn](https://github.com/Jumhyn)
* Status: **Awaiting Review**
* Implementation: https://github.com/swiftlang/swift/pull/93619
* Review: ([first
  pitch](https://forums.swift.org/t/pitch-custom-main-and-global-executors/77247))
  ([second pitch](https://forums.swift.org/t/pitch-2-custom-main-and-global-executors/78437))
  ([third pitch](https://forums.swift.org/t/pitch-3-custom-main-and-global-executors/80638))
  ([review](https://forums.swift.org/t/se-0505-delayed-enqueuing-for-executors/84157)) ([returned for revision](https://forums.swift.org/t/returned-for-revision-se-0505-delayed-enqueuing-for-executors/84705))
  ([fourth pitch](https://forums.swift.org/t/pitch-4-delayed-enqueuing-for-executors/87918))
  ([fifth pitch](https://forums.swift.org/t/pitch-5-delayed-enqueuing-for-executors/91731))

## Introduction

(This was previously pitched as part of the Custom Main and Global
Executors proposal, but has been split out into a separate proposal
here.)

The Swift Concurrency runtime provides some C entry points that allow
code to schedule jobs on the global executor after a delay or at a
point in time.  These entry points are not ideal; in particular:

  * `swift_task_enqueueGlobalWithDelay` does not support tolerances,
    will only use the continuous clock, and will only schedule on the
    global executor

  * `swift_task_enqueueGlobalWithDeadline` expresses the timestamp as
    two `long long` values, one for seconds and one for nanoseconds,
    using a similar format for the tolerance (or "leeway").  It only
    supports the built-in clocks, and will only schedule on the global
    executor.

The `Executor` protocol already provides a means for Swift code to
enqueue a job, and it makes sense that it should also provide a way
for Swift code to enqueue with a delay or deadline.

## Motivation

As part of the work on custom executors, we will need to be able to
implement the aforementioned entry points such that calling them will
hand off to the user's custom executor implementation.

We would also like to be able to support arbitrary `Clock`
implementations, rather than being stuck with either just the
`ContinuousClock`, or a choice of `ContinuousClock` and
`SuspendingClock`.

## Proposed solution

### Executor job scheduling

`Executor` gains a generic method that can be used to schedule a job at a
specific time or after a specified delay against any clock, and one for each of
the two standard clocks, so that those do not pay for a generic call:

```swift
protocol Executor: AnyObject, Sendable {
  ...

  /// Schedule a job to run at a specified time.
  ///
  /// Parameters:
  ///
  /// - job:       The job to schedule.
  /// - at:        A ``SchedulingExecutorFireTime`` specifying when the job
  ///              should execute.  The job will not execute before the
  ///              specified time.
  /// - tolerance: The maximum additional delay permissible before the
  ///              job is executed.  `nil` means that the executor chooses a
  ///              default (Dispatch, for example, allows about 6.7% of the
  ///              delay, up to a minute).
  /// - clock:     The clock used to interpret `at`.
  ///
  /// Returns a ``ScheduledJobToken`` that can be used to
  /// cancel the job before it runs.
  ///
  /// The default implementation handles the standard clocks by calling
  /// `scheduleContinuous` or `scheduleSuspending`, and any other clock by
  /// asking the clock, with `clock.schedule(_:at:tolerance:)`, to run a job
  /// that enqueues `job` on this executor.
  func schedule<C: Clock>(_ job: consuming ExecutorJob,
                          at: SchedulingExecutorFireTime<C>,
                          tolerance: C.Duration?,
                          clock: C)
    -> ScheduledJobToken

  /// Schedule a job against `ContinuousClock`.  The default implementation
  /// asks the default executor to run a job that enqueues `job` on this one;
  /// the default executor must override it.
  func scheduleContinuous(_ job: consuming ExecutorJob,
                          at: SchedulingExecutorFireTime<ContinuousClock>,
                          tolerance: Duration?)
    -> ScheduledJobToken

  /// Schedule a job against `SuspendingClock`.  As for `scheduleContinuous`.
  func scheduleSuspending(_ job: consuming ExecutorJob,
                          at: SchedulingExecutorFireTime<SuspendingClock>,
                          tolerance: Duration?)
    -> ScheduledJobToken

  ...
}
```

The specialised requirements are separate, rather than having one that takes
a clock identifier, because the standard clocks do not share an `Instant`
type, and because an executor can then implement the ones that it cares about
without any cast.  If a wall-clock joins the standard library it will get one
of its own.

There is also an extension method that omits `tolerance`, which is
equivalent to passing `nil`.

There are default implementations for these methods that forward to the
default executor.  A consequence of this design is that the default executor
_must_ implement these methods, or any attempt to schedule a job would turn
into an infinite recursion.

### Delays versus instants

Some executors may find it more efficient to run after a delay rather than
at a specific instant (or vice-versa).  A previous iteration of this design
attempted to provide two versions of the `enqueue()` method, one for a delay
and one for an instant, but since we only wanted to require an implementation
of _one_ of them, that created an unfortunate situation where an
implementation that provided neither would trigger an infinite recursion.

This seems undesirable, but we can fix it by adding a new type,
`SchedulingExecutorFireTime`, as follows:

```swift
/// Represents the time at which a job should be scheduled.
///
/// A ``SchedulingExecutorFireTime`` is either relative or absolute, and
/// provides methods to convert to relative or absolute as required by its
/// user.
public enum SchedulingExecutorFireTime<C: Clock> {
  /// A relative time
  case after(C.Duration)

  /// An absolute time
  case at(C.Instant)

  /// Return the duration from now until the fire time.
  public func asDuration(clock: C) -> C.Duration

  /// Return the absolute time represented by the fire time.
  public func asInstant(clock: C) -> C.Instant
}

extension SchedulingExecutorFireTime: Equatable {}
extension SchedulingExecutorFireTime: Hashable where C.Duration: Hashable {}
extension SchedulingExecutorFireTime: Sendable {}
```

which allows us to have a single `schedule()` method that can take either
a `Duration` or an `Instant`, while still making it easy to implement if
a given executor wishes to only actually use one or other behind the
scenes.  (The type has a long name because users will normally write
`.after(...)` or `.at(...)` and never need to spell it out, and we would
rather not claim a short name such as `FireTime` in the global namespace.)

Two fire times are equal if both are relative with equal durations, or both
absolute with equal instants; a relative time never equals an absolute one,
because whether they describe the same moment depends on when you ask.

### Job tokens and `JobCanceller`s

We may wish to manipulate a scheduled job somehow after it has been
scheduled, for instance to cancel it or to escalate its priority.

The `schedule()` API therefore returns a `ScheduledJobToken` that can be used
to cancel or escalate a scheduled job:

```swift
/// Represents a job that is scheduled for future execution.
public struct ScheduledJobToken: ~Copyable, Sendable {
  /// What to ask to cancel the job: the executor it was scheduled on or,
  /// for work scheduled by a ``Clock``, possibly the clock
  public let canceller: any JobCanceller

  /// Opaque, JobCanceller-specific data
  public let opaqueData: InlineArray<2, Int>

  /// Create a token.  This is unsafe: executors trust the contents of the
  /// tokens they are given back, so a token that didn't come from `canceller`
  /// could make it misbehave.
  @unsafe
  public init(
    canceller: any JobCanceller,
    opaqueData: InlineArray<2, Int>
  )

  deinit {
    canceller.release(token: self)
  }

  /// Tell the scheduler that the job's priority is now `newPriority`.
  public borrowing func escalate(to newPriority: JobPriority)

  /// A convenience method that calls ``canceller.cancel(jobWithToken:)`` with
  /// this token.
  ///
  /// This method can safely be called more than once, and may safely
  /// be called from any thread, as well as from a ``Task``'s cancellation
  /// handler.
  ///
  /// - Returns:
  ///   - ``.cancelled`` - there is nothing for the caller to do.
  ///     This may mean that the job has already run, or is about to run,
  ///     or that it has already been cancelled.
  ///   - ``.removed(job)`` - the caller is now responsible for the job,
  ///     which generally means it must run, or enqueue the job.
  ///     
  /// N.B. You *MUST NOT* ignore this result; if you get ``.removed(job)``,
  ///      your code is responsible for running, enqueuing or otherwise
  ///      disposing of the job in question.
  ///
  public borrowing func cancel() -> JobCancellationResult
}
```

The token records the entity responsible for cancellation and/or escalation
as a `JobCanceller` existential.  This allows executors and/or clocks to
delegate cancellation, for example where they implement scheduling by asking
some other executor (or clock) to schedule a job.

The token also contains two words of `JobCanceller`-specific data, which
can be used to identify the job (for example by storing a job ID or a pointer
to a job record).

The initializer is marked `@unsafe` because the `JobCanceller` implicitly
trusts the data in the `opaqueData` array; cancellers should rely only on
tokens they have themselves issued and should not inspect tokens issued by
other cancellers.

When a token is destroyed, the canceller's `release(token:)` method will be
called, which allows cancellers the opportunity to perform some clean-up
where necessary.  This is useful for the Dispatch executor implementation,
which may need to dispose of a Dispatch source when the job token is
destroyed.

The `cancel()` method _borrows_ the token, rather than _consuming_ it,
because doing that latter would force us to heap-box the token in order to
use it from a cancellation or escalation handler (since closures can't
capture a token that is being consumed).  The upshot of that is that it
is possible to call `cancel()` more than once, and `JobCanceller`
implementations must cope with that by returning `.cancelled` for every
call after the first.

The `JobCanceller` API is as follows:

```swift
enum JobCancellationResult: ~Copyable {
  /// The scheduler took the job off its timer and has given it back.  The
  /// caller owns it, and has to run it, enqueue it, or (if it made it, and has
  /// no use for it) dispose of it.
  case removed(ExecutorJob)

  /// The scheduler is running the job early, or will promptly, or it has
  /// already started, or finished, or been cancelled.  The caller has nothing
  /// to do for it, other than wait for it if it needs it to be gone.
  case cancelled
}

protocol JobCanceller: AnyObject, Sendable {
  ...

  /// Cancel a scheduled job.
  ///
  /// This method can safely be called more than once, and may safely
  /// be called from any thread, as well as from a ``Task``'s cancellation
  /// handler.
  ///
  /// - Returns:
  ///   - ``.cancelled`` - there is nothing for the caller to do.
  ///     This may mean that the job has already run, or is about to run,
  ///     or that it has already been cancelled.
  ///   - ``.removed(job)`` - the caller is now responsible for the job,
  ///     which generally means it must run, or enqueue the job.
  ///     
  /// N.B. You *MUST NOT* ignore this result; if you get ``.removed(job)``,
  ///      your code is responsible for running, enqueuing or otherwise
  ///      disposing of the job in question.
  ///
  /// N.B. Because this method may be called from a task's cancellation
  ///      handler, it may be called with a task's status record lock
  ///      held.  It must therefore take care not to take other locks,
  ///      unless it can show that the lock will not be held by another
  ///      thread that is attempting to take the status record lock.
  ///
  /// An implementation can rely only on the tokens that it issued.
  func cancel(jobWithToken: borrowing ScheduledJobToken)
    -> JobCancellationResult

  /// Called exactly once when a token that this canceller issued is
  /// destroyed, whether or not the job was cancelled.
  func release(token: borrowing ScheduledJobToken)

  /// Escalate a scheduled job.
  ///
  /// This method can safely be called from any thread, as well as from
  /// a ``Task``'s escalation handler.
  ///
  /// - Parameters:
  ///   - ``jobWithToken`` - the token representing the scheduled job.
  ///   - ``to newPriority`` - the new job priority
  ///
  /// There is a default implementation that does nothing.
  ///
  /// N.B. Because this method may be called from a task's escalation
  ///      handler, it may be called with the task's status record lock
  ///      held.  It must therefore take care not to take other locks,
  ///      unless it can show that the lock will not be held by another
  ///      thread that is attempting to take the status record lock.
  func escalate(jobWithToken: borrowing ScheduledJobToken,
                to newPriority: JobPriority)
}
```

Because `JobCanceller` is class-bound, a `Clock` that keeps jobs itself
will need to be a class.  This has no effect for `Executor` implementations
because the latter is already class-bound.

(We do this because a non-class-bound existential is five words; requiring
`JobCanceller` to be class-bound reduces that to two.)

#### Implementing `cancel` and `escalate`

`cancel` and `escalate` can both be called from arbitrary threads, and in
particular they may be called within a task's cancellation or escalation
handlers.

Because the concurrency runtime runs these handlers with the task's status
record lock held, there are a number of restrictions on what implementations
may safely do within these methods.

Therefore:

* Avoid taking locks within these methods.  Remember that you can use
  atomics instead for many operations.

* If you must take a lock, don't call out while holding it, and ensure that
  no other thread that might hold that lock does so while performing any
  operation on a task that might take the status record lock.

* As a last resort, you could _try_ to take a lock, and if you can't then
  pass the request to whatever owns the lock or your timers (for `cancel()`
  specifically, in this case you'd return `.cancelled`).

Some executors may specify that they are for single-threaded use only,
and can therefore avoid some of these concerns, but in that case the
documentation for the executor should make very clear what the restrictions
are.

Note also that cancellation is inherently racy, so a result of `.cancelled`
from the `cancel()` API does not provide any information to the caller other than that the `JobCanceller` has handled the call.  It doesn't tell you that
the job was actually cancelled — it might have run already, or it might
already have been cancelled, or it might be just about to run.

Executors are expected to implement cancellation; waiting for the deadline
to release resources creates a risk of denial of service attacks and should
be avoided.

#### Deciding between the timer and `cancel`

There is a potential race between a timer firing and a cancellation, and
in that case we need at most one of the two to succeed.

To that end, `ExecutorJob` provides

```swift
extension ExecutorJob {
  /// Claim a scheduled job for its timer.  An executor calls this when the
  /// job's timer fires, before it runs or enqueues the job.
  ///
  /// - Returns: `nil` if the job was cancelled, in which case the executor
  ///            must no longer touch the job; otherwise it will return the
  ///            job itself.
  ///
  public consuming func claimForTimer() -> ExecutorJob?
}
```

(There is also a corresponding `borrowing` version on `UnownedJob`, for
executors that track their jobs using `UnownedJob`s.)

An executor can call `claimForTimer()` and do nothing if it fails; this
works because the split continuation implementation knows when it has been
cancelled, so we can guarantee that _either_ `claimForTimer()` returns the
job, _or_ cancellation happens, but not both.

Timer jobs created by the runtime are always split continuations; if
`claimForTimer()` is called on a non-spit-continuation job, it will just
return the job.

For other jobs, the token must do nothing if used after a job has gone,
however for the specific case of timer jobs constructed by the runtime,
the runtime guarantees that it will call `cancel()` at most once, and
only why the job hasn't yet run.  This makes it easier to use an address
in the token, but it does mean that the executor must not keep or copy the
token, or use it to cancel the job itself.

Note: some executors may allow `cancel()` to run on another thread *and then
execute the job immediately*.  This would free the underlying job, and so
executors with this property cannot use `claimForTimer()` but must
implement their own claim mechanism not based on the job, because the job may
have gone away.  The Dispatch executor is an example of such an executor.

#### Escalation

A job's priority is fixed when the job is created, and the job that resumes
a sleeping task takes the task's priority at that point.  If the task is
escalated while it sleeps, the job doesn't know, so an executor that enqueues
the job when its timer fires puts it in the queue at the old priority, where
it can wait behind work of lower priority than the task's, creating a
priority inversion.

To avoid this, the runtime installs an escalation handler while waiting for
a timer, and from that handler it calls `escalate(jobWithToken:to:)` on
the job's canceller, by way of `ScheduledJobToken.escalate(to:)`.  This
call is made once when the task starts to wait, and again each time the
task is escalated.

This allows an executor to handle the updated priority (for instance by
reordering the job in its internal queues, or by telling the operating system
to boost the timer's priority).

#### Storage for the scheduler

A job has two words of executor-private data, which is all that the job header
has room for, and it isn't enough for a timer: a lock-free executor that keeps
its timers in a heap behind an inbox needs two links and a heap index, a timer
wheel needs more, and every executor needs somewhere to keep the deadline.  An
executor that has nowhere to put these has to allocate, for every timer, which
`Task.sleep()` would otherwise not have to do.  The header can't be made
bigger: its layout is known to libdispatch (which reads the priority and
writes the queue at fixed offsets), to the compiler, to the debugger and to
back-deployed code, and every task starts with it.

The job that resumes a sleeping task is not a task, though, so it need not be
the size of a job header.  When the runtime schedules the continuation of a
sleeping task, it prepares it, and allocates, from the sleeping task's own
allocator, storage for the scheduler, which it frees when the task has been
resumed.  `ExecutorJob` (and `UnownedJob`) provide access to that storage.  A
continuation that is never scheduled, which is nearly all of them, is no bigger
than it would have been, there is no new type of continuation for the purpose,
and the allocation is the task's own, so it costs a push and a pop of the task's
stack allocator and no call to `malloc`:

```swift
extension ExecutorJob {
  /// Execute a closure, passing it the scheduler's own storage for a job that
  /// has been scheduled, if it has any.
  ///
  /// A job that the runtime scheduled itself, as `Task.sleep()` does with the
  /// continuation that it is waiting on, has eight words of storage, zeroed
  /// before the job is given to the scheduler, for the scheduler that it was
  /// given to.  Any other job has none, and the closure is passed `nil`.  (Only
  /// a continuation with no result can be scheduled, and the runtime only
  /// prepares one for it.)
  public func withUnsafeScheduledPrivateData<R, E>(
    body: (UnsafeMutableRawBufferPointer?) throws(E) -> R
  ) throws(E) -> R
}
```

The storage belongs to the scheduler from when it is given the job until it runs
the job, or until a cancellation that it was asked for has run it, so it can use
the words for whatever it likes in that time: links for an inbox, a
position in a heap, the deadline.  It can be used from `cancel` too, which can
rely on the job being there (see "Deciding between the timer and `cancel`"),
and which is how an executor can put the address of the job in its token (see
above for why that is enough) and keep everything else in the job.  The
storage is not valid once the job has run, since the runtime frees it once the
task has been resumed, and, as with the executor private data, the scheduler has
to clean up anything that it refers to before it runs the job.

Eight words is enough for the executors that we have looked at: an inbox with
an array-based heap needs three, a timer wheel four, an intrusive tree five,
and an `io_uring` timeout four with its `timespec`; the rest of the room is
for the deadline and for whatever else an executor turns out to need.  The
size is part of the contract, so it can't be changed once it has shipped.

Jobs without this storage (a job that a client gave to `schedule(_:at:…)`, or
the nullary continuation that `Task.sleep()` uses if it has to fall back to the
runtime's global enqueue functions) get `nil`, and the scheduler has to keep
what it needs somewhere else, which for most executors means allocating.  Such
an executor can use the storage where it is available and allocate where it
isn't.  A job that has storage can also be given to the `enqueue` of an
executor that did not schedule it (a clock that hops through a trampoline does
that with the job that it was given); that executor has no claim on the storage,
which belongs to whoever was asked to schedule the job.

### Clocks

`Clock` gains a low-level requirement, parallel to the one on `Executor`, and
its high-level `sleep` gets a default that is built on the executor's:

```swift
protocol Clock<Duration>: Sendable {
  ...

  /// Run the given job on an unspecified executor at some point
  /// after the fire time.
  ///
  /// - Parameters:
  ///
  ///   - job:         The job we wish to run
  ///   - at:          The time at which we would like it to run.
  ///   - tolerance:   The ideal maximum delay we are willing to tolerate.
  ///
  /// - Returns: a ``ScheduledJobToken`` that can be used to cancel the
  ///            job before it runs.
  ///
  /// The default implementation creates a task that calls `sleep(until:)` and
  /// then runs the job.  It exists for compatibility, and a clock should
  /// implement this, or `sleep`, itself: it is used by `Executor`'s default
  /// implementation for a clock that it doesn't recognise, and so by anything
  /// that schedules a job (such as a deadline) against a clock.
  func schedule(_ job: consuming ExecutorJob,
                at: SchedulingExecutorFireTime<Self>, tolerance: Duration?)
    -> ScheduledJobToken

  /// Suspend until the instant, as before, now with a default implementation
  /// built on the executor's `schedule` for the executor that the task is
  /// running on.
  func sleep(until: Instant, tolerance: Duration?) async throws
}
```

`ContinuousClock` and `SuspendingClock` implement both: `sleep` hands the
resuming job to the task's executor with `scheduleContinuous` or
`scheduleSuspending`, and `schedule` hands the job to the *default* executor
with the same requirement, which the default executor is required to implement
directly.  A clock must implement `sleep` or `schedule` (the defaults call one
another, so a clock that implements neither never finishes).  We expect a
clock that wraps a platform notification system to implement `schedule`, and
`sleep` to follow from it, and an existing clock to keep its `sleep`, so that
the default `schedule` is for compatibility, and for operations such as
deadlines that need to schedule a job against a clock that has no better way (it
costs about what it does today).  A clock that implements `sleep` by calling the
executor's `schedule` must also implement `schedule` in a way that doesn't lead
back to that executor: it should schedule against one of the standard clocks, or
keep the work itself and enqueue the job when the time arrives, since an
executor that does not recognise the clock will call the clock's `schedule`, and
if that calls the executor's for the same clock, that never ends.

A clock that keeps jobs itself (one over a hardware timer, say) conforms to
`JobCanceller` as well (so it must be a class), and names itself in the tokens
it returns; one that forwards to an executor returns the executor's token.

Creating the job that resumes a task is not something that a clock outside the
standard library can do at present, since it depends on runtime support that is
not public.  A custom clock that needs the executor to wait for it can take the
approach that it takes today, and implement `sleep` against whatever it waits
on, or can define a protocol that its executors conform to, and check for it
in its own `sleep`; giving clocks a way to create a job that resumes a task is
left to a later proposal, and a clock written in C can use the runtime's job
functions meanwhile.

### Executors and the standard clocks

The standard clocks, `ContinuousClock` and `SuspendingClock`, are the ones that
matter most, since nearly every use of `Task.sleep()` is against one of them,
and an executor can only wait on what its platform can wait on.

Executors can handle arbitrary clocks by implementing `schedule<C: Clock>`;
the default implementation knows about the standard clocks and will defer to
the clock if it is handed a clock it doesn't recognise.

The default versions of `scheduleContinuous()` and `scheduleSuspending()`
work by asking the default executor to do the scheduling; as a result, an
executor that is used as the default executor _must_ implement these methods
itself rather than relying on the default.

### Staging in the implementation

Everything that this proposal adds as API is SPI in the current
implementation (under `ExperimentalScheduling`), and will become API if the
proposal is approved.  That includes `JobCanceller`, `ScheduledJobToken`,
`JobCancellationResult`, `SchedulingExecutorFireTime`, and `claimForTimer()`
and `withUnsafeScheduledPrivateData(body:)` on `ExecutorJob` and `UnownedJob`.

The requirements on `Executor` and `Clock` are staged differently from how they
are described here, because a requirement of a public protocol can't be added as
SPI, and one that has a default can't be hidden: they are requirements of two
new SPI protocols, `SchedulingExecutor` and `SchedulingClock`, that refine
`Executor` and `Clock`, with the defaults in extensions, and the runtime finds
them with a cast (which an internal `Executor` member avoids for an executor
that says what it is).  If the proposal is accepted the requirements move to
`Executor` and `Clock`, the two protocols go, and the cast goes with them.

### Embedded Swift

There is no delayed enqueuing on Embedded Swift (or with the task-to-thread
concurrency model) at present.  Embedded Swift does not allow a generic method
of a protocol to be called through an existential, which is how the runtime
has to call the `schedule` requirement, so that requirement and the
`Clock`-based APIs cannot be supported there, and the new requirements of
`Executor` are not present; `JobCanceller`, `ScheduledJobToken`,
`SchedulingExecutorFireTime`, and the requirements on `Clock` do not exist,
and nor do `claimForTimer()` and `withUnsafeScheduledPrivateData(body:)` on
`ExecutorJob` and `UnownedJob`.

## Source compatibility

There should be no source compatibility concerns.  The requirements added to
`Executor` and `Clock` have default implementations, so existing conformances
keep working, with the same behaviour as before: an executor that does not
schedule for itself hops through the default executor, and a clock that
implements only `sleep` keeps it.

## ABI compatibility

On Darwin we have a number of functions in the runtime that form part of the
ABI and we will need those to continue to function as expected.

The `SchedulingExecutor` SPI that shipped in Swift 6.3, with separate
`enqueue(after:)` and `enqueue(at:)` requirements, is replaced by the
requirements described here, so its symbols (and those of the default
implementations) are removed.  It was SPI, so should not have been used outside
of the Concurrency implementation itself.

Jobs that are not tasks now reach the runtime's deadline entry points,
`swift_task_enqueueGlobalWithDeadline` and its hook and `Impl` function. When
`Task.sleep()` has to use them as a fallback, it passes a nullary
continuation job, where it used to pass a task, and the standard clocks'
`schedule` methods pass on whatever job they were given, which may be a split
continuation (the job that resumes a sleeping task) or a trampoline.  The C
interface in `ExecutorImpl.h` already allowed for this (`swift_job_alloc` is
documented as possibly returning `NULL`), but the implementation cast the job
to a task without checking, which asserted in a build with assertions and was
undefined behaviour in one without. It now returns `NULL` for any job that
isn't a task, and `swift_job_dealloc` does nothing, so a C executor that
calls `swift_job_alloc` in its deadline implementation has to cope with
`NULL` (by allocating the memory some other way), which it did not have to
for jobs that were tasks.

The storage that the compiler allocates for a split continuation does not change
size, and neither does anything that generated code reads: the job header of a
split continuation sits in the space that is already reserved in front of
`ResumeContext` for the header of a task, and the runtime's own fields (which
are not ABI) come after it.  A split continuation is recognised by its job kind,
which is one of the kinds that are private to the implementation, rather than by
a marker word, and it can be run as a job only once the runtime has prepared it
for that, which it does only for a continuation with no result.  The storage for
the scheduler, eight words, comes from the sleeping task's allocator when the
runtime schedules the continuation, and is freed when the task has been resumed;
the continuation is not bigger for it.  The runtime gains the entry points
`swift_job_claimForTimer` and `swift_job_getScheduledPrivateData`, which the
Swift API described above uses, and two that allocate and free the scheduler's
storage.

## Implications on adoption

Software wishing to adopt these new features will need to target a Concurrency
runtime version that has support for them.

All of the new API in this proposal is introduced together, and so has a
single availability: it is available only in the Concurrency runtime that
ships it, rather than being back-deployed.

## Future directions

This is a prerequisite for the custom main and global executors work.  The
following are not part of this proposal, but the design is intended to leave
room for them.

### Deadlines

`withDeadline` needs a job that cancels a scope when a deadline passes, and it
must not return while that job might still run, since the job refers to the
scope.  We expect that the scheduling API here is suitable as a basis for the
`withDeadline` implementation.

### High-level customisation points

`Clock.sleep` is already a high-level operation that a clock can override, and
it has a default that is built on the low-level requirements.  Executors may in
future be able to override operations such as `sleep` or `withDeadline` outright
as well, for the sake of an executor that can do better than the generic
implementation.  The low-level requirements here do not stand in the way of
that: the generic implementations are the default and an override is a
specialisation.

### Resuming inline

When a timer fires on the executor that the sleeping task will resume on, the
task could take over the thread, instead of being enqueued.  The runtime
already has the means (`swift_continuation_resumeOnExecutors`, which offers the
resuming thread to the task), but the job that resumes a continuation calls
the plain `swift_continuation_resume`, so a timer always enqueues the task.
Cancelling has to enqueue it in any case, since that runs under the task's
status record lock.  Offering
the thread from the timer path only is a change to the runtime, with no change
to the API, since an executor that calls `claimForTimer()` has already said
that it is on the timer path.

### Embedded Swift

`ContinuousClock` and `SuspendingClock` are not available on Embedded Swift, and
what a platform has is whatever its hardware provides, so the executor side of
this proposal, which is organised around the standard clocks, does not fit, and
is not intended to.  The clock side does: a clock that schedules work itself
(one that implements `schedule`) needs no help from the executor but `enqueue`,
and a clock over a platform's hardware timer, with the job held by the clock and
enqueued by the timer's interrupt, is exactly the case that the design has for a
clock that keeps jobs itself.  Nothing in that needs a generic method to be
called through an existential, which is what Embedded Swift rejects: the
requirement of `Clock` that takes a job mentions only `Self`, and the token's
`any JobCanceller` is a class-bound existential.  Making these available on
Embedded Swift is future work.

## Alternatives considered

### No explicit support for cancellation

Without returning some kind of token from the scheduling methods, it would not
be possible to implement cancellation robustly.  This is the situation with
the existing implementation, and it leads to a problem wherein a cancelled
`Task.sleep()` effectively leaks resources until its timer expires.  This is
particularly problematic for server-side development as that leans heavily on
cancellation to cope with the situation where clients prematurely disconnect,
and would therefore be vulnerable to a denial-of-service attack as a result.

### Separate `enqueue()` methods for delays and instants

A previous version of this proposal had two `enqueue()` methods, one that took
a `Duration` and another that took an `Instant`.  It then had a default
implementation of each that called the other, the intent being that an
implementation of the protocol would only need to provide an implementation
of _one_ of the two APIs (but could provide both where that made sense).

This is an anti-pattern.  It means that protocol implementations are not
forced to implement either function, and worse, if they do not, there is an
infinite recursion.

The solution is to add a new type that can hold either a `Duration` or an
`Instant`.

### Adding conversion functions and traits for `Clock`s

An alternative approach to the two `clock.schedule()` APIs was explored in an
earlier revision of this proposal; the idea was that `Clock` would provide
API to convert its `Instant` and `Duration` types to those provided by some
other `Clock`, and then each `Clock` would expose a `traits` property that
specified features of the clock that could be matched against the support a
given executor might have for time-based execution.

The benefit of this is that it allows any executor to use any `Clock`, albeit
on a best-effort basis.  The downside is that clock conversions will
necessarily be lossy in nature, and also would only work on the assumption
that `Clock` types were actually measuring time in a similar manner (i.e. one
second in `Clock` A is equal to one second in `Clock` B).  It might also
result in unusual behaviour in some cases, e.g. where an executor did not pay
attention to some clock trait that ordinarily would affect behaviour.

We decided after some discussion that it was better instead for executors to
know which `Clock` types they directly support, and in cases where they are
handed an unknown `Clock`, have the `Clock` itself take responsibility for
appropriately scheduling a job.

This choice does have the downside that the job cancellation token needs to
keep a reference to the chosen executor, mind.

### Adding special support for canonicalizing `Clock`s

There are situations where you might create a derived `Clock`, that is
implemented under the covers by reference to some other clock.  One way to
support that might be to add a `canonicalClock` property that you can fetch
to obtain the underlying clock, then provide conversion functions to convert
`Instant` and `Duration` values as appropriate.

After implementing this, it became apparent that it wasn't really necessary
and complicated the API without providing any significant additional
capability.  A derived `Clock` can simply implement the `schedule` methods
instead.

### Separate `SchedulingExecutor` and `SchedulingClock` protocols

An earlier revision of this proposal put the scheduling requirements in two new
refining protocols, `SchedulingExecutor` and `SchedulingClock`, so that the
runtime could ask whether an executor or clock could schedule, and
`Task.sleep()` could look for the best executor in a chain (the one that the
task was running on, then its preferred task executor, then the current task
executor, then the default) and skip those that said that they didn't schedule
against a standard clock (`supportsScheduling(on:)`).  We decided that this
was unnecessary, because:

* Every executor can schedule, because the default hops through the default
  executor, and the extra hop for an executor that doesn't do its own timers
  is what the chain was trying to avoid in the first place.  A protocol check
  (or a cheaper `asSchedulingExecutor` to avoid it) to find out is not needed
  when the answer is "yes, perhaps by way of a hop".
* A chain of executors to try was of little use: an executor that the task is
  running on, or the one that it prefers, with timers of its own is the case
  that matters, and the executor that the task is running on is already asked
  first.  Anything it can't do goes to the default executor, as the user of a
  custom executor would expect, and as the NIO event loops that motivated
  parts of this design already require.
* `SchedulingClock` was a second protocol to learn, and code that was generic
  over `Clock` and wanted to schedule a job had to constrain to it or cast.
  `Clock` already has a high-level scheduling operation, `sleep`, so a low-level
  one alongside it, with a default, is the natural shape.

This does mean that we're extending existing, public, protocols, which is
something that we need to bear in mind because once things are added to
public protocols, those things are set in stone and cannot easily be removed;
additionally, as they are existing protocols that are already in use, we must
supply default implementations.  Further, it is presently impossible to stage
these kinds of changes as SPI (which is why this proposal has them staged as
SPI on refining protocols instead).

### A consuming `cancel`

An earlier revision had `cancel` consume the token, which reads naturally:
once you have cancelled, you have no more use for it.  In practice the place
that cancels is usually a cancellation handler, and a handler is a closure
that can only borrow the values that it captures, so the token had to be put
in a heap-allocated box that the handler could take it out of.  Making
`cancel` borrow the token removes the box (about one allocation less for each
`Task.sleep()`), at the cost of a token being usable to cancel more than
once, which executors already have to handle: the second attempt finds that
the job is gone and returns `.cancelled`.  It also makes the token's lifetime
simpler, since `release(token:)` is then always called when the token is
destroyed and never as a side effect of cancelling.

### A job ID in `ScheduledJobToken`

An earlier revision of the token had a separate `jobID: UInt64` alongside
`opaqueData`.  In practice we found that `opaqueData` was sufficient: an
executor that wants to use a job ID can still do so, by putting it in the
opaque data, and one that does not need one no longer has to fill in a field
that means nothing to it.

### A `CancellationBehavior` option on `enqueue()`

An earlier revision of this proposal had `enqueue()` take an `onCancellation:`
argument (and the token record it), saying whether a cancelled job should be
dropped or executed immediately.  This forced the caller to decide, when
scheduling, what should happen if it later cancelled, and made the executor
responsible for carrying that out.  But a job can't simply be dropped (it
must be run, if only to free it, and the job that resumes a task must run for
the task to continue), so "executed immediately" is the only behaviour that
works in general, and the option has no reason to exist.

### Always running the job when it is cancelled

An earlier revision had `cancel` always run the job early, and return only a
`Bool` that said whether it had taken the job.  

The downside is that it would have meant `withDeadline` would, on cancellation,
need to wait for the job to run.  Allowing `cancel` to give the job back
instead allows the `withDeadline` implementation to do whatever it likes with
the job in the case where the executor supports returning the job to the
caller.

### A public API for scheduling a continuation

Earlier revisions had `SchedulingExecutor.schedule(_:at:tolerance:clock:)` and
`SchedulingClock.schedule(_:at:tolerance:)` taking a `Continuation` and
returning a `ScheduledContinuation`, which could be passed to
`ContinuationWaiter.wait(for:)` to cancel the timer when the task was
cancelled.  The job-based `schedule` is enough for clients: the only client
that needs to cancel a timer on behalf of a suspended task is `Task.sleep()`,
and that is implemented in the runtime, which keeps `ScheduledContinuation` and
`wait(for:)` internal.  Variants with a `cancel(throwing:)` method, or a
`wait(for:onCancel:)` that handed the handler a way to make the continuation
throw, were also considered, but cancelling has to happen while the
continuation's storage is certainly there (it is freed once the waiting task
has moved on), which a method on a `Sendable` value, or a caller's handler,
can't guarantee.

### Exposing the job for a continuation

We also explored making `asJob()` public on `Continuation` and
`UnsafeContinuation`, so that a client could give a continuation to an
executor as a job and keep a copy to resume it by hand if it got the job
back.  That is easy to get wrong.  The copy can be resumed while the job is
still scheduled; the `UnsafeContinuation` can be copied, so more than one job
can be made for the same continuation; and the job lives in the
continuation's own storage, which is freed as soon as the continuation has
been resumed and awaited, so a job that is still held by anyone at that point
is a dangling pointer.  Nothing in the type of an `UnsafeContinuation` says
whether it supports `asJob()` (only a continuation that began as a split
continuation does).  Keeping the job internal, and
scheduling the continuation within the runtime, which consumes it, avoids all
of that: there is nothing else to resume it, and the job is never visible.

### A separate continuation-based scheduling API

Another exploration gave `Executor` a second pair of requirements that took a
continuation (wrapped in a new `TimerContinuation` type) rather than a job, with
default implementations that wrapped the continuation in a stand-in job, plus
matching `Clock` and `ExecutorImpl.h` hooks.  The intent was to let executors
resume the task directly.  It doubled the API surface, needed conversions
whenever a token issued for one form was cancelled as the other, and still
allocated a stand-in job for any executor that did not implement it natively.
Making the continuation itself a job avoids the stand-in job with none of that.
The runtime schedules a continuation (for `Task.sleep()`) with the job-based
requirement, so executors still implement only one method.

Note that we need the Job-based API in order to implement the existing C
APIs and hooks, which are public API and are in active use outside of the
core Swift repository.  Having just a continuation-based API is therefore
not a viable option.

### A `fire` method that runs the job when its timer fires

An alternative to `claimForTimer()` is to give a job a `fire` method, which an
executor calls when the timer fires in place of running the job, and which runs
it only if cancellation has not claimed it.  That does the same arbitration, but
ties it to running the job, which an executor does in different ways (it may
enqueue it or run it on another thread), and which would then have to be
something the job did on the executor's behalf.  Separating the claim from the
run instead lets the executor keep control of how and where a job runs.

### Letting executors run resumption jobs directly

An earlier revision gave `ExecutorJob` an `isResumption` property (and
`ExecutorImpl.h` a `swift_job_isResumption()`), saying that running the job does
nothing but make a task runnable.  An executor that saw it was to run the job as
soon as its timer fired or it was cancelled, rather than enqueue it, since
running it enqueues the task at its own, current, priority, which avoids the
inversion described above.  It worked, but it needed every executor to check and
to be safe to run a job in the places where it did, including from `cancel`, and
it was a promise about a kind of job that every executor had to remember.
Telling the executor that the priority has changed leaves the decision to the
executor, with nothing to check, and the runtime runs the job itself when it is
given back.

### Asynchronous requirements for `sleep` and `withDeadline`

An alternative to a job-based primitive is for `Executor` to require `sleep` and
`withDeadline` themselves, as `async` methods, with the runtime's entry points
doing no more than finding the executor and calling it.  The state of a timer
then lives in the frame of the sleeping task, so there is nothing for the
executor to allocate or to fit into a fixed-size area of a job.  An executor can
see the task that is waiting, rather than an anonymous job; it can resume the
task directly when its timer fires on its own thread; and it chooses its own
synchronisation, with no atomic or cancellation handler from the runtime for an
executor that does not need them.  Prototypes of both approaches on the same
executor performed about the same.

We did not do this, for these reasons:

* Each executor would have to implement the race between a timer, a cancellation
  and the scope's exit for each operation, and for each one that is added later,
  where a primitive has to get it right once, and the generic implementations
  built on it are shared.  `withDeadline` also has behaviour that is tied into
  the runtime (cancellation scopes), which each executor would have to be
  trusted with.
* It serves tasks, and only the operations that have entry points.  Jobs that
  are not the continuation of a sleeping task, and the C entry points that this
  proposal has to keep working, need a job-based way to schedule in any case, so
  this would be a second API alongside the first, not instead of it.
* What it offers that the job-based requirements do not (resuming inline,
  customising how an operation synchronises) can be added later as overrides of
  the generic implementations, for the executors that want them: see "Future
  directions".

### Scheduling against only the system clocks

An executor can only wait on things that are supported by the underlying
platform, so it has been suggested that executors should deal only in the
system clocks, with requirements that are not generic over the clock, and
that any other clock should be left to the clock.

This design adopts most of that: the system clocks have requirements of their
own, which an executor implements without a cast, and any clock that an
executor does not recognise goes to the clock.  We keep the generic requirement
as well, for two reasons:

* An executor that can do better for a clock that is not a system clock (an
  event loop with a clock of its own, say) can say so in `schedule<C>`, without
  the clock's help.  A clock that is not a system clock needs nothing else from
  an executor, and an executor that does not know the clock hands it back.
* The generic requirement hands the executor the clock's own `Instant` and
  `Duration`.  A requirement that took a time in some common unit would have the
  runtime convert between them, and decide what happens to a tolerance, and a
  clock with a different notion of time does not convert cleanly (see "Adding
  conversion functions and traits for `Clock`s").

The cost is that the set of system clocks is built into the protocol: each one
that the standard library gains is a new requirement, with a default, and the
two that there are today are what the requirements describe.  The cost for
Embedded Swift, which does not allow the generic requirement to be called
through an existential, is that it doesn't have the generic one.

### Letting the executor ask a chain of executors

An earlier revision had `Task.sleep()` look for an executor that could schedule,
in the order of the executor the task is on, its preferred task executor, the
current task executor and then the default executor, rather than ask the one
that the task is on and let the default hop through the default executor.  The
chain gave a task whose preferred executor has timers of its own a way to use
them while it was running on something that has none.  We decided that that case
was not worth the contract: an executor that wants timers for its tasks has to
be the one that the task is running on, or the default, as for `enqueue`.

## Acknowledgements

Thanks to Cory Benfield, Franz Busch, David Greenaway, Rokhini Prabhu, Rauhul
Varma, Johannes Weiss, Matt Wright and John McCall for their input on this
proposal.
