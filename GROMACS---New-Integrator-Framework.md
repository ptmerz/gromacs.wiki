# Integrator framework

WIP draft of a new integrator framework. Main design goals include
  - Extensibility: We want to ease maintenance and the implementation of new integrator schemes
  - Monte Carlo: We want to add MC capability, which can be mixed with MD to create hybrid MC/MD schemes
  - Data locality & interfaces: We aim at localizing data in objects, and offer interfaces if access from other objects is needed.
  - Multi-stepping: We aim at a design which intrinsically supports multi-step integrators, e.g. having force calls at different frequencies, or avoid having rare events (trajectory writing, neighbor search, ...) in the inner-most loops
  - Task parallelism: Although not first priority, we want to have a design which can be extended to allow for task parallelism.

The current design includes:
  - An interface for integrator elements (any object being part of the integration process), requiring to provide a callback (function pointer) to a setup function (to be ran once before the integration loop), a run function (to be ran multiple times during the integration), and a teardown function (to be ran once at the end of the integration). Elements can chose to return nullptr if no callback is needed for one or more of these call points.
  - Currently, the elements can capture "global data" (i.e., data currently in the scope of the runner or the integrator) at build time via their constructors, which can require any number of pointers to such data. The setup / run / teardown functions are required to be argument-less. This capturing of global data should gradually disappear as elements are developed further and data is localized.
  - Loop elements own any number of elements, and call their run functions repeatedly (a prescribed number of times, or until a stop condition is met).
  - Loop elements are integrator elements themselves, allowing loops to be nested.
  - Update elements are a special type of elements: They can be bundled in a UpdateStep element, and thereby combined in a single OpenMP region. The UpdateStep element itself is an integrator element which can be added to integrator loops as any other element.
  - The design could easily be changed to generate lists of callbacks on the fly, e.g. at each domain decomposition step.
  - The design relies heavily on callbacks expressed as `std::function` objects this approach is up for discussion.

The approach chosen is:
  - Develop new approach on a reduced set of functionality (first, only NVE MD, then add thermostatting, barostatting, ...)
  - Start from a stripped down version of do_md() named do_simple_md()
  - Use feature flag to run do_simple_md() instead of do_md() [currently, I just hacked inputrec->userint1 - to be changed to something more elegant!]
  - Require equivalence of new version and legacy do_md() for chosen test cases through all changes
  - Implement required elements one-by-one, replacing the respective functionality in do_simple_md()
  - Once all required elements were implemented, assemble an integrator following the new framework, still requiring equivalence
  - Work on elements to reduce the grade of data sharing

## Acceptance tests and further plans

Acceptance tests before this can be made default code path (as defined with Mark Jan 2019)
* End-to-end tests pass on both do_md and the new loop in Jenkins pre- and post-submit matrices
* Physical validation cases pass on the new loop
* Performance on different sized benchmark cases, x86 CPU-only and NVIDIA GPU are at most 1% slower (collaborate with core KTH team on defining and automating the range of cases, because that is needed also for e.g. the pure-GPU implementations planned for GROMACS 2020)

We will want to add support for 
* FEP
* Pulling
* Multi-rank, multi-node, multi-GPU runs

We will probably not prioritize support for (and might consider removing from do_md for GROMACS 2020)
* Simulated annealing
* REMD
* Simulated tempering
* Multi-sim
* Membrane embedding
* qm/mm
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


## Uploaded Changes
The following list contains the uploaded commits - it can be easier to understand the different changes and their connections in this form.

### Preparation
* **[RFC] Introduce AccumulateGlobals** [eff0caf](https://github.com/ptmerz/gromacs/commit/eff0caf8b409cf8e8bc38fd6d16cc3b6d30aba56)

  This should be useful in the data reorganization, so this is taken as a starting point.

* **Remove unnecessary dependence on full global topology in mdoutf_write** [44562a6](https://github.com/ptmerz/gromacs/commit/44562a67a412fc5b51c694d05f3b18e64f66d8da)

  Just a small thing, but since we're trying to reduce data dependency, here we go...

* **Put current integrators in `namespace legacy`** [610afc0](https://github.com/ptmerz/gromacs/commit/610afc03fba53b5cd4ec363b8c3d879df16ac392)

  I didn't too much like that `Integrator` was taken, but we need to keep the legacy integrators around for a while - here's a possible solution.

  _Update Feb 12:_ New namespaces are not desirable - will change this to renaming `Integrator` to `LegacyIntegrator`.

* **Created Integrator base class, derived legacy integrator** [48951d2](https://github.com/ptmerz/gromacs/commit/48951d2d2f42fc946735fe2f09b6214fdbe55cc9)

  In view of a builder introduced later on, Integrator is now an interface, the legacy integrator implements it.

* **Added do_simple_md()** [65a7a59](https://github.com/ptmerz/gromacs/commit/65a7a597083524bd8e32f69aedef7dc900acab8d)

  Duplicated the current do_md() as do_simple_md(), hacked `inputrec→userint` as a temporary feature switch (should be changed into something more elegant).

* **Added Integrator comparison test, currently testing simple_md()** [abf4c58](https://github.com/ptmerz/gromacs/commit/abf4c5840639eeb7505c21ccfb849eef01cb9e08)

  To ensure that following changes do not introduce bugs, we compare the position, velocity, force and energy output of NVE systems (Argon, water) with both md and md-vv using do_md() and do_simple_md().

  **TODO:** Do we need additional systems? What should the tolerances be? For now, copied tolerances from rerun test.

* **Remove unnecessary functionality from do_simple_md()** [a193e7e](https://github.com/ptmerz/gromacs/commit/a193e7e77585a4ebdee657387990d673f180e046)

  Stripped away functionality we are not going to support in a first approach - essentially everything except NVE using leap-frog and velocity verlet.

### Introduce integrator elements
* **Introduced integrator element interface** [3ab0922](https://github.com/ptmerz/gromacs/commit/3ab0922f6e38f44a3d3e32bad8694ca2118371d8)

  The base class for any integrator element - needs to provide argument-less callbacks called at setup time, during integration, and at teardown time. This approach has the advantage that no dynamic typing during run time is necessary (as registering callbacks can be done once at the start, or infrequently), and that it's easily usable in an approach where we would want to decide ahead of time what function / element will run when. Downside might be that `std::function` is a heavy object.

* **Introduced step manager** [eef1bdd](https://github.com/ptmerz/gromacs/commit/eef1bddcc366baf9725de264c0bbef49e838d38e)

  Who is responsible for step number and time? Suggestion here is to give that responsibility to an element which should be ran at the innermost loop. Other elements can query the current step / time using callbacks, and can asked to be informed before the last step. This element expected to run at the end of the loop, which requires a little workaround to play well with the current loop formulation in do_simple_md(), requiring the introduction of `previousbLastStep`. It is more natural, however, for the new framework formulation.

* **Introduced NS Signaller** [22bc916](https://github.com/ptmerz/gromacs/commit/22bc916839241ba072b5cf114540e97a17c92dc6)

  This element has the responsibility to inform clients when a neighbor searching step is about to occur.

* **Introduced logging signaller** [c2c37ea](https://github.com/ptmerz/gromacs/commit/c2c37ea903104bad2bf2e1f7a00f4e52f12595be)

  This element has the responsibility to inform clients when a logging step is about to occur.

* **Introduced energy signaller** [ffa717f](https://github.com/ptmerz/gromacs/commit/ffa717f4397129559e744314c6ed6ff5abc1204f)

  This element has the responsibility to inform clients about special energy-related steps - energy calculation, virial calculation, free energy calculation, energy writing.

* **Introduced force and shell / flex constraints element** [8f00e30](https://github.com/ptmerz/gromacs/commit/8f00e30c96b54d3dd5a4e1438817598f97b6ce24)

  These elements encapsulate the calls to `do_force` and `relax_shell_flexcon`, respectively. Rewriting calls to force routines is not part of the scope of this effort, so this allows us not to worry about it.

* **Introduced domain decomposition element** [8b1f131](https://github.com/ptmerz/gromacs/commit/8b1f131329410979cfb39277b4c75dacaa25a556)

  This element encapsulates the call to `dd_partition_system`. This element binds a lot of "global" data, a new approach has not been discussed yet. 

* **Introduced global reduction element** [e001046](https://github.com/ptmerz/gromacs/commit/e001046d110651d1c5b048ca7d66d5a71a104b97)

  This element encapsulates the call to `compute_globals`. This element binds a lot of "global" data, but will be significantly simplified by using an approach similar to the AccumulateGlobals draft included earlier.

* **Introduced energy and trajectory writer elements** [5cd028d](https://github.com/ptmerz/gromacs/commit/5cd028d4a11f9f7241227771a868fe834f67a1f4)

  This commit introduces a number of elements:
  - TrajectoryWriter: The trajectory writer handles writing of microstate (position, velocity, box, forces) and energy trajectories. It calls clients via a callback handing them a file pointer.
  - TrajectorySignaller: Signals its clients when a microstate trajectory step occurs.
  - EnergyElement: Handles energy calculation and writing (via TrajectoryElement client), will be further developed to own all of its data exclusively and offering interfaces.
  - MicroState: Handles the micro state (+forces) of the simulation and trajectory writing (via TrajectoryElement client), will be further developed to own all of its data exclusively and offering interfaces. 

* **Introduced update elements** [2d06250](https://github.com/ptmerz/gromacs/commit/2d06250f285f7ac40d2b008b28da51d5dadd646e)

  This change introduces propagator elements. Specifically, it
  - Encapsulates calls to `constrain_coordinates` and `constrain_velocities`
  - Encapsulates the call to `finish_update` - this should get obsolete by data reorganization
  - Encapsulates the hack to reset the vv velocities after the first half step (done only to get the constrain virial) - this will get obsolete by reordering of the elements
  - Introduces UpdatePosition, UpdateVelocity and UpdateLeapFrog elements. These encapsulate the **low-level** calls and can be called within an OpenMP region
  - Introduces the UpdateStep (meta-)element, which owns UpdateXXX elements and opens the OpenMP region before calling them

  Further work will / could include
  - Rearranging md-vv to avoid needing to reset the velocities
  - Making finish_update obsolete - handling x / xp should be take care of by new micro state organization
  - Making constraint elements using the same OpenMP region as the UpdateXXX elements should allow for some speedup

* **Added pre and post loop elements** [86e6f2c](https://github.com/ptmerz/gromacs/commit/86e6f2c732e2c6927bd74268e4d6e7dbf0312757)

  These do some pre- and post-step work - can hopefully be made obsolete further down the road.

### Implement new integrator framework
* **Introduced IntegratorBuilder** [8453604](https://github.com/ptmerz/gromacs/commit/8453604dc6fc98aa11c7c758651bac23c3e22001)

  The builder will allow us to either use the legacy code-path, if feature switch not activated, or the new code path.

* **Introduce IntegratorLoop element, build simple integrator using elements** [1561b19](https://github.com/ptmerz/gromacs/commit/1561b190b4e6d00912fe54275441a1762bcd9ae8)

  The IntegratorLoop owns any number of elements, and calls their setup, run, and teardown callbacks. It is an integrator element itself, so it can be nested.
  The SimpleIntegrator owns the outermost loop and runs it, and does some setup and teardown work.
  The integrator builder does now create an integrator equivalent to `do_simple_md`, if the feature switch hack is activated.
  The equivalence test is now automatically testing the new code path instead of `do_simple_md`.

  The built integrator consists of an outer loop, including the neighbor search signaller and the domain decomposition element, and an inner loop containing all other elements. The inner loop is ran `nstlist` times before returning to the outer loop, thereby showing a simple example of a multi-stage integrator.

* **Remove simple_md()** [902f367](https://github.com/ptmerz/gromacs/commit/902f3671c45c88c9f6e517d27b930c9dc32a85cb)

  Could be squashed into previous commit

* **Have force elements use array ref instead of pointers** [0e34a97](https://github.com/ptmerz/gromacs/commit/0e34a9769354eb9abd0fe49bd119cd81ae12089d)

  Could be squashed into commit 8f00e30

### Improve data management

* **Replaced dependence on t_state by MicroState** [f7b000d](https://github.com/ptmerz/gromacs/commit/f7b000d85de4e20d087fb064d1cb1b5e48f56847)

  First step towards cleaning up the state: The local state is now owned by MicroState, and elements needing access have a shared pointer to access it. Position, velocity and forces are accessed via accessors, but several elements still rely on the legacy t_state.

* **Make constraining elements use MicroState interfaces** [8e15ebe](https://github.com/ptmerz/gromacs/commit/8e15ebe0e68bf4f60e2858d9186f16e9cda6e22b)

  The constraining elements were relying on the legacy t_state as input. This commit changes this to accessing the parts of the MicroState explicitly. Note that this required a change to do_constrain_first, which causes an additional function call for the current do_md - since it's only called once, I'm not worried about any performance issues.

* **Make finish_update() use position and box** [567b6ab](https://github.com/ptmerz/gromacs/commit/567b6ab886617479ac8dc909e7b25fb590926498)

  This commit changes finish_update() to explicitly use the position vector and box matrix instead of a pointer to a t_state object. This requires to change the respective function calls in do_md() as well.

* **Introduced box and natoms getter in MicroState** [9fc26b7](https://github.com/ptmerz/gromacs/commit/9fc26b7e794a718d67677acd177f1a12c12e1a48)

  Access to these no longer requires to access to the legacy t_state.

* **Remove dependence of energy element on state** [23f26f2](https://github.com/ptmerz/gromacs/commit/23f26f222e1f62b9039fc152999e19b3980f5850)

  The dependency on the legacy state object is only needed for free energy calculations, and different thermostatting and barostatting schemes, which we don't support for now. We still need access to the box, so there is still a dependence on the new MicroState.

* **Remove dependence of compute_globals() on t_state** [b9c0f84](https://github.com/ptmerz/gromacs/commit/b9c0f847d67137215c50f35df7f81b9478a87539)

  compute_globals(...) and checkNumberOfBondedInteractions(...) do not depend on the full t_state pointer anymore, but explicitly on the parts necessary for their respective computations. This also allows the respective element to interact with MicroState via its interfaces, instead of relying on the legacy state.

* **MicroState is not based on t_state anymore** [3ac87d8](https://github.com/ptmerz/gromacs/commit/3ac87d848098fb8e42d370f582b211236ffb99ca)

  MicroState now owns the vectors for position, velocity and forces directly. t_state* is only used in communication with the domain decomposition element (and, temporarily, the shellfc element - changing this element is not a priority, maybe we should turn if off for now).

  Looking at the current state, the question arises whether the domain decomposition element should actually be the same entity as the MicroState - to discuss further.

* **Replaced dependence on Update object by xprime in finish_update** [70a06ce](https://github.com/ptmerz/gromacs/commit/70a06ce3e22a6e64995713c37dcf9a24d15d81c0)

  As we try to reorganize the data, it is helpful to avoid having dependencies on large composite data structures, especially if only a fraction of the data is actually used. This change replaces the entire `Update` object as an input by only the x-prime vector, the only part of the `Update` object actually used.

* **[RFC] Replace functionality of `Update` by `MicroState`** [a20eb04](https://github.com/ptmerz/gromacs/commit/a20eb04c590ddb52a5172f8d1307df27e5c50c97)

  The `Update` class is a bit of a "catch-all" class for different concepts related to the update phase. The concept of a catch-all class is not fitting to an approach where data is distributed to be owned by their respective algorithm objects. The current integrator framework needs only one part of the `Update` class, the x-prime vector. This change transfers this to the MicroState.

  Ideally, the objects would keep copies of data they need privately (e.g., the constrain algorithm keeps a reference position if needed). The concept of the x-prime vector is, however, deeply incorporated in the update algorithms, so it might be worth to keep this as a part of the MicroState.

### Explore scheduler approach

The new integrator framework as described above is arranged in elements, which register a run function, which in turn is repeatedly called by a loop.  There is the possibility to register run functions in different levels of nested loops to express that not all elements have to run at the same frequency. The scheduler approach takes a different approach to this, by querying elements for every step separately whether they want to run a function. This can be pre-computed - currently, run functions for all steps between neighbor-searches are requested at once, and then ran. This is explored in branch [scheduler_v1](https://github.com/ptmerz/gromacs/tree/scheduler_v1).

* **[RFC] Scheduler approach** [7a21ae2](https://github.com/gromacs/gromacs/commit/7a21ae28eeed633d6838e10b7941f88199a3baa5)
  This change explores the possibility to express the integrator in a scheduled way - i.e., the needed run methods are precomputed for several steps, and then ran. Currently, this is arranged around the neighbor searching steps - at each NS step (+ domdec, if needed), all steps until the next NS step are precomputed.

## Data at a quasi-global level
This lists data that is currently global to the elements (local at runner or integrator level). As the integrator is owned by the runner, and the elements are owned by the integrator, the risk of dependencies on out-of-scope data is somewhat reduced. We should still try to localize at least some of this data.

### Runner-level data

#### Shared between many or most elements:
```
    FILE                               *fplog;
    t_commrec                          *cr;
    const MdrunOptions                 &mdrunOptions;  // but only for setup
    Constraints                        *constr;
    t_inputrec                         *inputrec;
    gmx_mtop_t                         *top_global;
    MDAtoms                            *mdAtoms;
    gmx_wallcycle                      *wcycle;
```

#### Shared between few elements:
```
    const MDLogger                     &mdlog;  // compute_globals, domdec
    t_fcdata                           *fcd;  // energy, forces
    t_nrnb                             *nrnb;  // compute_globals, domdec, forces    
    t_forcerec                         *fr;  // compute_globals, domdec, forces
    gmx_walltime_accounting            *walltime_accounting;  // setup and teardown of integrator
```

#### Single element:
```
    t_state                            *state_global;  // MicroState, shared with domdec via interface
    int                                 nfile;  // trajectory writer
    const t_filenm                     *fnm;  // trajectory writer
    const gmx_output_env_t             *oenv;  // trajectory writer
    IMDOutputProvider                  *outputProvider;  // trajectory writer
    AccumulateGlobalsBuilder           *accumulateGlobalsBuilder;  // compute globals, but shared via interface
    PpForceWorkload                    *ppForceWorkload;  // forces, "should probably be made/updated after the workload for the lifetime of a PP domain is understood.
```

#### (Currently) disabled
```
    const gmx_multisim_t               *ms;
    gmx_enfrot                         *enforcedRotation;
    BoxDeformation                     *deform;
    ObservablesHistory                 *observablesHistory;
    const ReplicaExchangeParameters    &replExParams;
    gmx_membed_t                       *membed;
    std::unique_ptr<StopHandlerBuilder> stopHandlerBuilder;
    gmx_vsite_t                        *vsite;
```

### Integrator-level data

#### Shared between few elements:
```
    gmx_localtop_t                 *localTopology_;  // compute globals, domdec, forces
    gmx_shellfc_t                  *shellfc_;  // domdec, shellfc (but the setup is done by integrator for now...)
    Update                         *upd_;  // domdec, update position, leapfrog, constrain position
    PaddedVector<gmx::RVec>         f_;  // domdec, forces, update velocity, leapfrog
    gmx_enerdata_t                 *enerd_;  // compute globals, energy element, forces
    rvec                            mu_tot_;  // compute globals, energy element, forces
    tensor                          force_vir_;  // compute globals, energy element, forces
    tensor                          shake_vir_;  // compute globals, energy element, constrain position / velocity
    tensor                          total_vir_;  // compute globals, energy element
    tensor                          total_vir_;  // compute globals, energy element
    std::unique_ptr<gmx_ekindata_t> eKinData_;  // compute globals, energy element, update leapfrog
    t_vcm                          *vcm_;  // compute globals, but used in setup
```
`enerd`, `eKinData`, `mu_tot` and the virials should probably be owned by the energy element.

## Notes
* The step manager is currently within the innermost loop, but the absolute last element to be called. We have to be careful if the outer loop is using other elements. Maybe the right place to call the step manager would be by the integrator loop, on every loop pass but the last (because then, it would be called by the calling loop). To think about further... _Update March 19: Not a problem for scheduler approach..._