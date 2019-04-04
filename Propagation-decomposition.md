I would be desirable to have the propagation of velocities and positions (and, possibly, extended system variables) built up in a modular fashion to facilitate recomposing them.

## Current GROMACS solution
### Leap-frog
#### `updateMDLeapfrogSimpleSimd`
SIMD accelerated update, only if
* no partially frozen atoms (cache pressure of `invMassPerDim` too large to SIMD-parallelize over dimensions)
* no (Parinello-Rahman) pressure scaling
* only a single temperature scaling value
* no acceleration
* no Nose-Hoover thermostat
#### `updateMDLeapfrogSimple`
Simpler leapfrog update, only if
* either no or only diagonal Parinello-Rahman pressure scaling (templated)
* one or multiple temperature scaling values (templated)
* no acceleration
* no Nose-Hoover thermostat
#### `updateMDLeapfrogGeneral`
General leapfrog update, allowing all combinations, templated for acceleration type
* none
* group-based (deprecated?)
* cosine

### Velocity-verlet
`do_update_vv_vel` and `do_update_vv_pos`
* Supports (partial) freezing
* Supports group-based acceleration only (deprecated?)
* Scales positions & velocities for extended system pressure coupling

## Current draft approach
The approach in the current draft consists of two levels, the `UpdateStep`, which owns any number of `UpdatePosition`, `UpdateVelocity` and `UpdateLeapfrog`. The `UpdateStep` opens and closes the OMP region. `UpdateLeapfrog` is updating both positions and velocities. The `Update*` elements call the legacy `do_update_vv_*` or `updateMDLeapfrog*` functions. This approach works and is similar in performance as the current GROMACS implementation, but does not have the flexibility we hoped from the new implementation.

## Other explorations
The goal is to create a framework under which using two instructions as
```
updateVelocities(...);
updatePositions(...);
```
gets compiled to the same as a single instruction
```
updateLeapfrog(...);
```

We confirmed that indeed the current approach creates a fused update: https://godbolt.org/z/6xsS7B

This fusion does not work across particle loops (https://godbolt.org/z/o0hJzI) or across functions containing particle loops (https://godbolt.org/z/trXppT). What seems to work however, is (inline) functions which only act on a single particle (https://godbolt.org/z/8Xjf86). This does not seem to be valid when using function pointers to std::function (as used in the current integrator draft) - the compiler probably doesn't have enough insight? (https://godbolt.org/z/bkFx1z). It works however with lambda expressions (https://godbolt.org/z/8CbdQg) and raw function pointers (https://godbolt.org/z/gGNcP3).

Another possibility to create fast code would be templating: https://godbolt.org/z/qX6ZMk.

This seems to hint that the idea of having a general `UpdateStep` element which could accept any function pointers (and loop over the OMP regions, and possibly over the particles, calling the function pointers while being agnostic of their exact nature) will not lead to optimized code. A (possibly heavily) templated approach seems to produce fast code, but it remains to be seen whether this is feasible from a programming point of view (are we creating a monster of a function with tons of template branches? produces fast code, but is it workable?), and from a compile-time point of view (I'm guessing compile time will suffer if we overdo it...). Also, we'd need to think what cases need to be templated.