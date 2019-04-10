# Current approach
## General

* `IntegratorElement` registering setup, run, and teardown callbacks (of type `void()`)
* `Signaller` communicates with interested elements via callbacks (replaces `bool bDo*` type of variables)
* Client approach to trajectory output, checkpointing, MC state, global communication: An element provides the general functionality (e.g. prepare file and give handle, reduce arbitrary vector over ranks, etc), interested elements register and interact with that provider

## Integrator loop approach

* `IntegratorLoop` holds a list of elements. At setup time, each element can register a callback (in order of the list). The integrator loop then repeatedly loops over these callbacks.
* `IntegratorLoop`s can be nested for multi-level integrators
* `Signaller`s are ran as elements

## Scheduler approach

* `LoopScheduler` holds a list of elements. Periodically, the loop scheduler loops over the elements allowing them to register callbacks for the upcoming `N` steps. The loop scheduler then returns a list of callbacks which can be ran unconditionally.
* `LoopScheduler`s can be nested for multi-level integrators
* `Signaller`s are used during callback registering, don't need to be ran anymore during runtime.

# Ongoing work

* Investigations into propagators: Outer element opening OpenMP region and looping over particles. Inner elements / functions propagating position, velocity, (constraining?). What is the right set of inner elements / functions that allow for necessary freedom to implement coupling algorithms and preserve performance?
* Monte Carlo state save & reset
* Benchmarking