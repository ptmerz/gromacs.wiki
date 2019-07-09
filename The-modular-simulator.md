A new modular approach to the GROMACS simulator is described. The simulator in GROMACS is the object which carries out a simulation. The simulator object is created and owned by the runner object, which it outside of the scope of this new approach, and will hence not be changed. The simulator object provides access to some generally used data, mostly owned by the runner object, see [[iSimulator data]].

# Legacy implementation
In the legacy implementation, the simulator consisted of a number of independent functions carrying out different type of simulations, such as `do_md` (MD simulations), `do_cg` and `do_steep` (minimization), `do_rerun` (force and energy evaluation of simulation trajectories), `do_mimic` (MiMiC QM/MM simulations), `do_nm` (normal mode analysis), and `do_tpi` (test-particle insertion).

The legacy approach has some obvious drawbacks:
* *Data management:* Each of the `do_*` functions defines local data, including complex objects encapsulating some data and functionality, but also data structures effectively used as "global variables" for communication between different function(alitie)s. Neither the ownership nor the access rights (except for `const` qualifiers) are clearly defined.
* *Dependencies:* Many function calls in the `do_*` functions are dependent on each others, i.e. rely on being called in a specific order, but these dependencies are not clearly defined.
* *Branches:* The flow of the `do_*` functions are hard to understand due to branching. At setup time, and then at every step of the simulation run, a number of booleans are set (e.g. `bNS` (do neighbor searching), `bCalcEner` (calculate energies), `do_ene` (write energies), `bEner` (energy calculation needed), etc). These booleans enable or disable branches of the code (for the current step or the entire run), mostly encoded as `if` statements in the main `do_*` loop, but also in functions called from there.
* *Task scheduling:* Poorly defined dependencies and per-step branching make task scheduling (e.g. parallel execution of independent tasks) very difficult.
* *Error-prone for developers:* Poorly defined dependencies and unclear code flow make changing the simulator functions very error-prone, rendering the implementation of new methods tedious.

# The modular simulator approach
We propose a new, fully modular simulator approach. Main design goals include
  * *Extensibility:* We want to ease maintenance and the implementation of new integrator schemes.
  * *Monte Carlo:* We want to add MC capability, which can be mixed with MD to create hybrid MC/MD schemes.
  * *Data locality & interfaces:* We aim at localizing data in objects, and offer interfaces if access from other objects is needed.
  * *Multi-stepping:* We aim at a design which intrinsically supports multi-step integrators, e.g. having force calls at different frequencies, or avoid having branches including rare events (trajectory writing, neighbor search, ...) in the computation loops.
  * *Task parallelism:* Although not first priority, we want to have a design which can be extended to allow for  task parallelism.

The general design approach is that of a **task scheduler**. *Tasks* are argument-less functions which perform a part of the computation. Periodically during the simulation, the scheduler builds a *queue of tasks*, i.e. a list of tasks which is then ran through in order (FIFO). Over time, with data dependencies clearly defined, this approach can be modified to have independent tasks run in parallel.

## Simulator elements
The task scheduler holds a list of *simulator elements*, defined by the `ISimulatorElement` interface. These elements have a `scheduleRun(Step, Time)` function, which gets called by the task scheduler. This allows the simulator element to register one (or more) function pointers to be ran at that specific `(Step, Time)`. From the point of view of the element, it is important to note that the computation will not be carried out immediately, but that it will be called later during the actual (partial) simulation run. From the point of view of the builder of the task scheduler, it is important to note that the order of the elements determines the order in which computation is performed. The task scheduler periodically loops over its list of elements, builds a queue of function pointers to run, and returns this list of tasks. As an example, a possible application would be to build a new queue after each domain-decomposition / neighbor-searching step, which might occur every 100 steps. The scheduler would loop repeatedly over all its elements, with elements like the trajectory-writing element registering for only one or no step at all, the energy-calculation element registering for every tenth step, and the force, position / velocity propagation, and constraining algorithms registering for every step. The result would be a (long) queue of function pointers including all computations needed until the next dd / ns step, which can be ran without any branching.

## Signallers
Some elements might require computations by other elements. If for example, the trajectory writing is an element independent from the energy-calculation element, it needs to signal to the energy element that it is about to write a trajectory, and that the energy element should be ready for that (i.e. perform an energy calculation in the upcoming step). This requirement, which replaces the boolean branching in the current implementation, is fulfilled by a Signaller - Client model. Classes implementing the `ISignaller` interface get called *before* every loop of the element list, and can inform registered clients about things happening during that step. The trajectory element, for example, can tell the energy element that it will write to trajectory at the end of this step. The energy element can the register an energy calculation during that step, being ready to write to trajectory when requested.

## Data model: Localized data, client model
  * Create new state object containing only the most fundamental system data -  positions, velocities, forces, box, ...?
  * Determine a logical owner for any other data - e.g. scaling factors are owned by thermostat algorithm, free energy history by expanded ensemble modules, ...
    - Access via getter / interface or client model (see below)
  * *Infrastructure modules* provide functionality - checkpointing, global data accumulation, trajectory writing, MC state saving and restoring
  * Infrastructure interacts with data owners via client model:
    - Modules requiring infrastructure functionality implement client interface and register with infrastructure module
    - Infrastructure interacts with clients to provide functionality
    - Infrastructure needs no or minimal knowledge of clients
  * Allow modules to keep references to data they will re-use later
  * Metadata allows for contract-based design and easier debugging

### Example 1: A replacement for `compute_globals`
A gerrit change explores this approach ([I44a7193c](https://gerrit.gromacs.org/q/I44a7193cc5492e3d6b37b896e16c6b438d2e28cc,n,z)), but it is not currently part of the new simulator approach list of commits.
![](https://github.com/ptmerz/dummy/blob/master/AccumulateGlobals.png)

### Example 2: A new checkpointing approach
A gerrit change explores this approach ([I28c5cd01](https://gerrit.gromacs.org/q/I28c5cd01a43bd1a452cc5e4bd4b3291a506fcb0c,n,z)), but it is not currently part of the new simulator approach list of commits - the new simulator approach does not read / write checkpoints for now.
![](https://github.com/ptmerz/dummy/blob/master/Checkpoint.png)

## Approach
The approach chosen is:
  * Develop new approach on a reduced set of functionality (first, only NVE MD, then add thermostatting, barostatting, ...)
  * Start from a stripped down version `of do_md()` named `do_simple_md()`
  * Use feature flag to run `do_simple_md()` instead of `do_md()`
  * Require equivalence of new version and legacy `do_md()` for chosen test cases through all changes
  * Implement required elements one-by-one, replacing the respective functionality in `do_simple_md()`
  * Once all required elements were implemented, assemble an integrator following the new framework, still requiring equivalence
  * Remove `do_simple_md()`

*Note:* `do_simple_md()` is only used as a developing tool. As it is never intended to make its way into the GROMACS code, the commits staged for inclusion in GROMACS will not contain it. This means that there will be some commits containing code which is not immediately used, but can be understood seeing the working prototype.

### Acceptance tests and further plans

Acceptance tests before this can be made default code path (as defined with Mark Jan 2019)
  * End-to-end tests pass on both `do_md` and the new loop in Jenkins pre- and post-submit matrices
  * Physical validation cases pass on the new loop
  * Performance on different sized benchmark cases, x86 CPU-only and NVIDIA GPU are at most 1% slower (collaborate with core KTH team on defining and automating the range of cases, because that is needed also for e.g. the pure-GPU implementations planned for GROMACS 2020) → _Update:_ Pascal developed https://github.com/ptmerz/gmxbenchmark to this purpose.

After the NVE MD bare minimum, we will want to add support for 
  * Thermo- / barostats
  * FEP
  * Pulling
  * Multi-rank, multi-node, multi-GPU runs
  * Checkpointing

We will probably not prioritize support for (and might consider removing from do_md for GROMACS 2020)
  * Simulated annealing
  * REMD
  * Simulated tempering
  * Multi-sim
  * Membrane embedding
  * QM/MM
  * FEP lambda vectors
  * Fancy mdp options for FEP output
  * MTTK
  * Shell particles
  * Essential dynamics
  * Enforced rotation
  * Constant acceleration groups
  * Ensemble-averaged restraints
  * Time-averaged restraints
  * Freeze, deform, cos-acceleration

# Gerrit changes
## Part 1 - Preparation

The first few commits make (small) changes to the legacy approach, such as adding `const` qualifiers where possible or reducing the dependency on large data structures such as t_state, to facilitate changes further down the relation chain:

* ~[I3ad39050](https://gerrit.gromacs.org/q/I3ad39050bfd5d7bb0792f3b158bad0817907e029,n,z): Remove dependence of mdoutf_write_to_trajectory_files on global top~ (merged)
* ~[Id9a501a3](https://gerrit.gromacs.org/q/Id9a501a37bafb4ac25ef6157429d6fb5cb1ff098,n,z): Make global topology constant in trajectory writing~ (merged)
* [I3c168bf1](https://gerrit.gromacs.org/q/I3c168bf185c6bb746c07d2bb10ff0bf6782c05cf,n,z): Const qualifier for forces in update_coords
* [Id9e93c12](https://gerrit.gromacs.org/q/Id9e93c1254634e45fd0ef4f951a74670deae8607,n,z): Added trivial const qualifier to relax_shell_flexcon()
* [Iec3d0aea](https://gerrit.gromacs.org/q/Iec3d0aea7462325963341b1d192cff697b764a7c,n,z): Make relax_shell_flexcon independent of t_state
* [If913656f](https://gerrit.gromacs.org/q/If913656fe9bf07567a29f68592402bb5ff17fc52,n,z): Remove dependence of compute_globals on t_state
* [I7345e987](https://gerrit.gromacs.org/q/I7345e987e91051c9688cb2e8a96026682f025b6b,n,z): Get rid of clang-tidy warning in do_md/rerun/mimic

Then, preparations are made to allow having more than one `Simulator` object being used - the current `Simulator` class is renamed, a base class and a builder are introduced, and a test to compare equivalent simulator implementations is added:
* [Iaa5cca33](https://gerrit.gromacs.org/q/Iaa5cca332130b8324e11206e2044af799a52f9c0,n,z): Rename Simulator to LegacySimulator
* [I6afa478e](https://gerrit.gromacs.org/q/I6afa478e4d01f6d52b2ed7689acea51a0f69ad5c,n,z): Introduce Simulator base class
* [Ib51a481c](https://gerrit.gromacs.org/q/Ib51a481ccc5019c4e916165102c808e7553cc539,n,z): Introduce SimulatorBuilder
* [I5a36ce0c](https://gerrit.gromacs.org/q/I5a36ce0c488ba4baf65ad4a137c6d1ea75fa6e60,n,z): Added Simulator comparison test

Finally, the ownership of the kinetic energy object is moved to match the general energy object:
* [I995d1465](https://gerrit.gromacs.org/q/I995d14652dae25bcbcaa0a75437382a053e76f74,n,z): Move ownership of kinetic energy object to ISimulator  
This change could happen earlier in the relation chain, but would require some refactoring to do so.

## Part 2 - Implement elements of the modular simulator

* [Iaae1e205](https://gerrit.gromacs.org/q/Iaae1e20581df464090979da9b05d04829f267300,n,z) Introduce the main modular Simulator interfaces  
The elements taking part in the modular simulator are either _signallers_ or _elements_.
* [If2153923](https://gerrit.gromacs.org/q/If2153923dd9421288ad57337c7255000bb7c1d91,n,z) Introduce Signallers  
Signallers replace the code-branching via booleans (e.g. bNS, do_ene, bCalcEner, etc)
* [I1a1f66f1](https://gerrit.gromacs.org/q/I1a1f66f1efe63c791ef3fe51ce2f99da3367adca,n,z) Introduce MicroState  
New data structure 1: The MicroState replaces the t_state structure.
* [Ie04b995f](https://gerrit.gromacs.org/q/Ie04b995fc34801967427825bb2842411a448a677,n,z) Energy element  
New data structure 2: The energy element is responsible for all energy-related data
* [I1be44427](https://gerrit.gromacs.org/q/I1be444270e79cf1391f5a228c8ce3a9934d92701,n,z) Topology  
New data structure 3: The topology object is offers access to the topology to its clients
* [I0923ddfc](https://gerrit.gromacs.org/q/I0923ddfc9f8f477b8920d212bcbdcf641075f80b,n,z) ComputeGlobalsElement  
This element encapsulates the calls to `compute_globals`
* [I35f310da](https://gerrit.gromacs.org/q/I35f310daed6355dc9ea6b574d855929ec2fee6fe,n,z) ForceElement and ShellFCElement  
These elements encapsulate the calls to do_force and relax_shell_flexcon
* [I89e40068](https://gerrit.gromacs.org/q/I89e4006809ac74785205c549781a90b2d8233688,n,z) Domain decomposition and PME load balancing  
This change encapsulates domain decomposition and PME load balancing
* [Iae8d666e](https://gerrit.gromacs.org/q/Iae8d666e1c38b5a817d7ef2018adb13567d4760b,n,z) Constraint element  
This change encapsulates the current implementation of constraints
* [Id1a22892](https://gerrit.gromacs.org/q/Id1a22892c2dcf2f30127a9fd780b89d4c860640f,n,z) Coordinate Propagators  
A draft for a new propagator implementation, allows to have performance comparable to the current update elements while keeping easily reordable single instructions. See [[Propagation decomposition]] for details on the chosen approach.

## Part 3 - Piecing it all together
* [Ic58a18a3](https://gerrit.gromacs.org/q/Ic58a18a374ff0ec5a47d0853c514e439ba1a45a3,n,z) CompositeSimulatorElement  
This element allows to have a list of elements behave as a single one. This simplifies building algorithms.
* [Iefc9a0c7](https://gerrit.gromacs.org/q/Iefc9a0c729223cc5da0b500f0b410027c14d1f68,n,z) Introduce the modular simulator  
The change that uses all the previously introduced elements to deliver a working prototype of a leap-frog and velocity-verlet NVE MD. The results are tested to be equivalent to the legacy `do_md` implementation.

## Part 4 - Extending functionality
* Add stochastic thermostat. 
The Ornstein–Uhlenbeck operator effectively thermostats the system. It is especially simple as it is not relying on the current temperature, i.e. not requiring global communication.
* Monte-Carlo barostat.  
The MC barostat performs a constant-pressure simulation by periodically attempting to scale the box of the system.

# Validation
TODO: Add plots
* The NVE simulator passes the integrator test in physical validation
* The thermostat and the MC barostat pass the ensemble tests of physical validation
* The NVE simulator's performance is nearly identical to the legacy do_md implementation (todo: upload gmxbenchmark results as shown [here](https://htmlpreview.github.io/?https://github.com/ptmerz/gmxbenchmark/blob/master/examples/analysis.html))
* The new simulator and NVE `do_md` are equivalent to numerical precision for the current test cases (Argon & water, single core / 2 OMP threads / 2 MPI cores)  
TODO: Add better test coverage to ensure equivalence - other constraint algorithms, shells / flex constraints, other parallelization schemes, GPU

# Next steps
* Add other thermo- / barostats
* Add checkpointing