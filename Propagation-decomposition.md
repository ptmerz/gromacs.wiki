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
```c++
using real = float;
using rvec = float[3];
#define gmx_restrict __restrict__
#define DIM 3

void
updateMDLeapfrogSimple(int                               start,
                       int                               nrend,
                       real                              dt,
                       const rvec * gmx_restrict         invMassPerDim,
                       const rvec * gmx_restrict         x,
                       rvec       * gmx_restrict         xprime,
                       rvec       * gmx_restrict         v,
                       const rvec * gmx_restrict         f)
{
    for (int a = start; a < nrend; a++)
    {
        for (int d = 0; d < DIM; d++)
        {
            v[a][d]      += f[a][d]*invMassPerDim[a][d]*dt;
            xprime[a][d]  = x[a][d] + v[a][d]*dt;
        }
    }
}
```

This fusion does not work across particle loops (https://godbolt.org/z/o0hJzI)
```c++
void
updateMDLeapfrogSimple(int                               start,
                       int                               nrend,
                       real                              dt,
                       const rvec * gmx_restrict         invMassPerDim,
                       const rvec * gmx_restrict         x,
                       rvec       * gmx_restrict         xprime,
                       rvec       * gmx_restrict         v,
                       const rvec * gmx_restrict         f)
{
    for (int a = start; a < nrend; a++)
    {
        for (int d = 0; d < DIM; d++)
        {
            v[a][d]      += f[a][d]*invMassPerDim[a][d]*dt;
        }
    }
    for (int a = start; a < nrend; a++)
    {
        for (int d = 0; d < DIM; d++)
        {
            xprime[a][d]  = x[a][d] + v[a][d]*dt;
        }
    }
}
```
or across functions containing particle loops (https://godbolt.org/z/trXppT)
```c++
static void inline
updateVelocities(int                               start,
                 int                               nrend,
                 real                              dt,
                 const rvec * gmx_restrict         invMassPerDim,
                 rvec       * gmx_restrict         v,
                 const rvec * gmx_restrict         f)
{
    for (int a = start; a < nrend; a++)
    {
        for (int d = 0; d < DIM; d++)
        {
            v[a][d]      += f[a][d]*invMassPerDim[a][d]*dt;
        }
    }
}

static void inline
updatePositions(int                               start,
                int                               nrend,
                real                              dt,
                const rvec * gmx_restrict         x,
                rvec       * gmx_restrict         xprime,
                rvec       * gmx_restrict         v)
{
    for (int a = start; a < nrend; a++)
    {
        for (int d = 0; d < DIM; d++)
        {
            xprime[a][d]  = x[a][d] + v[a][d]*dt;
        }
    }
}

void
updateMDLeapfrogSimple(int                               start,
                       int                               nrend,
                       real                              dt,
                       const rvec * gmx_restrict         invMassPerDim,
                       const rvec * gmx_restrict         x,
                       rvec       * gmx_restrict         xprime,
                       rvec       * gmx_restrict         v,
                       const rvec * gmx_restrict         f)
{
    updateVelocities(start, nrend, dt, invMassPerDim, v, f);
    updatePositions(start, nrend, dt, x, xprime, v);
}
```
What seems to work, however, is (inline) functions which only act on a single particle (https://godbolt.org/z/8Xjf86)
```c++
static void inline
updateVelocities(int                               a,
                 real                              dt,
                 const rvec * gmx_restrict         invMassPerDim,
                 rvec       * gmx_restrict         v,
                 const rvec * gmx_restrict         f)
{
    for (int d = 0; d < DIM; d++)
    {
        v[a][d]      += f[a][d]*invMassPerDim[a][d]*dt;
    }
}

static void inline
updatePositions(int                               a,
                real                              dt,
                const rvec * gmx_restrict         x,
                rvec       * gmx_restrict         xprime,
                rvec       * gmx_restrict         v)
{
    for (int d = 0; d < DIM; d++)
    {
        xprime[a][d]  = x[a][d] + v[a][d]*dt;
    }
}

void
updateMDLeapfrogSimple(int                               start,
                       int                               nrend,
                       real                              dt,
                       const rvec * gmx_restrict         invMassPerDim,
                       const rvec * gmx_restrict         x,
                       rvec       * gmx_restrict         xprime,
                       rvec       * gmx_restrict         v,
                       const rvec * gmx_restrict         f)
{
    for (int a = start; a < nrend; a++)
    {
        updateVelocities(a, dt, invMassPerDim, v, f);
        updatePositions(a, dt, x, xprime, v);
    }
}
```
It also works if this functions are used as function pointers (https://godbolt.org/z/K4myQ9)
```c++
void
updateMDLeapfrogSimple(int                               start,
                       int                               nrend,
                       real                              dt,
                       const rvec * gmx_restrict         invMassPerDim,
                       const rvec * gmx_restrict         x,
                       rvec       * gmx_restrict         xprime,
                       rvec       * gmx_restrict         v,
                       const rvec * gmx_restrict         f)
{
    void (*velPtr) (int, real, const rvec*, rvec*, const rvec*) = updateVelocities;
    void (*posPtr) (int, real, const rvec*, rvec*, rvec*) = updatePositions;

    for (int a = start; a < nrend; a++)
    {
        velPtr(a, dt, invMassPerDim, v, f);
        posPtr(a, dt, x, xprime, v);
    }
}
```

Fusion also works with lambda expressions (https://godbolt.org/z/YSAT4A) or `std::bind` (https://godbolt.org/z/NQ0euu)
```c++
void
updateMDLeapfrogSimple(int                               start,
                       int                               nrend,
                       real                              dt,
                       const rvec * gmx_restrict         invMassPerDim,
                       const rvec * gmx_restrict         x,
                       rvec       * gmx_restrict         xprime,
                       rvec       * gmx_restrict         v,
                       const rvec * gmx_restrict         f)
{
    auto vel = [dt, invMassPerDim, v, f](int a){
            updateVelocities(a, dt, invMassPerDim, v, f);};
    auto pos = [dt, x, xprime, v](int a){
            updatePositions(a, dt, x, xprime, v);};

    for (int a = start; a < nrend; a++)
    {
        vel(a);
        pos(a);
    }
}
```
```c++
void
updateMDLeapfrogSimple(int                               start,
                       int                               nrend,
                       real                              dt,
                       const rvec * gmx_restrict         invMassPerDim,
                       const rvec * gmx_restrict         x,
                       rvec       * gmx_restrict         xprime,
                       rvec       * gmx_restrict         v,
                       const rvec * gmx_restrict         f)
{
    auto velBind = std::bind(&updateVelocities, std::placeholders::_1, dt, invMassPerDim, v, f);
    auto posBind = std::bind(&updatePositions, std::placeholders::_1, dt, x, xprime, v);

    for (int a = start; a < nrend; a++)
    {
        velBind(a);
        posBind(a);
    }
}
```

The fusion does not seem to be working, however, when using function pointers to std::function (as used in the current integrator draft) - some of the additional weight of std::function compared to raw function pointers? (https://godbolt.org/z/bkFx1z).
```c++
typedef std::function<void(int)> UpdateRunFunctionType;
typedef std::unique_ptr<UpdateRunFunctionType> UpdateRunFunctionTypePtr;

void
updateMDLeapfrogSimple(int                               start,
                       int                               nrend,
                       real                              dt,
                       const rvec * gmx_restrict         invMassPerDim,
                       const rvec * gmx_restrict         x,
                       rvec       * gmx_restrict         xprime,
                       rvec       * gmx_restrict         v,
                       const rvec * gmx_restrict         f)
{
    auto vel = std::make_unique<UpdateRunFunctionType>(
        [dt, invMassPerDim, v, f](int a){
            updateVelocities(a, dt, invMassPerDim, v, f);
        }
    );
    auto pos = std::make_unique<UpdateRunFunctionType>(
        [dt, x, xprime, v](int a){
            updatePositions(a, dt, x, xprime, v);
        }
    );

    for (int a = start; a < nrend; a++)
    {
        (*vel)(a);
        (*pos)(a);
    }
}
```
Fusion works using objects binding to data (https://godbolt.org/z/3OTbTy)
```c++
class UpdateVelocities
{
public:
    UpdateVelocities(
            real                              dt,
            const rvec * gmx_restrict         invMassPerDim,
            rvec       * gmx_restrict         xprime,
            const rvec * gmx_restrict         f) :
        dt(dt),
        invMassPerDim(invMassPerDim),
        v(v),
        f(f) {}

    void run(int a)
    {
        for (int d = 0; d < DIM; d++)
        {
            v[a][d]      += f[a][d]*invMassPerDim[a][d]*dt;
        }
    }
private:
    real                              dt;
    const rvec * gmx_restrict         invMassPerDim;
    rvec       * gmx_restrict         v;
    const rvec * gmx_restrict         f;
};

class UpdatePositions
{
public:
    UpdatePositions(
            real                              dt,
            const rvec * gmx_restrict         x,
            rvec       * gmx_restrict         xprime,
            rvec       * gmx_restrict         v) :
        dt(dt),
        x(x),
        xprime(xprime),
        v(v) {}

    void run(int a)
    {
        for (int d = 0; d < DIM; d++)
        {
            xprime[a][d]  = x[a][d] + v[a][d]*dt;
        }
    }
private:
    real                              dt;
    const rvec * gmx_restrict         x;
    rvec       * gmx_restrict         xprime;
    rvec       * gmx_restrict         v;
};

void
updateMDLeapfrogSimple(int                               start,
                       int                               nrend,
                       real                              dt,
                       const rvec * gmx_restrict         invMassPerDim,
                       const rvec * gmx_restrict         x,
                       rvec       * gmx_restrict         xprime,
                       rvec       * gmx_restrict         v,
                       const rvec * gmx_restrict         f)
{
    auto vel = UpdateVelocities(dt, invMassPerDim, v, f);
    auto pos = UpdatePositions(dt, x, xprime, v);

    for (int a = start; a < nrend; a++)
    {
        vel.run(a);
        pos.run(a);
    }
}
```
Fusion stops working when using `std::bind` to make the element function independent (https://godbolt.org/z/WD0PlC):
```c++
void
updateMDLeapfrogSimple(int                               start,
                       int                               nrend,
                       real                              dt,
                       const rvec * gmx_restrict         invMassPerDim,
                       const rvec * gmx_restrict         x,
                       rvec       * gmx_restrict         xprime,
                       rvec       * gmx_restrict         v,
                       const rvec * gmx_restrict         f)
{
    auto vel = UpdateVelocities(dt, invMassPerDim, v, f);
    auto pos = UpdatePositions(dt, x, xprime, v);

    auto velBind = std::bind(&UpdateVelocities::run, vel, std::placeholders::_1);
    auto posBind = std::bind(&UpdatePositions::run, pos, std::placeholders::_1);

    for (int a = start; a < nrend; a++)
    {
        velBind(a);
        posBind(a);
    }
}
```

It also seems to stop working when using pointers to the elements, making it difficult to think about common interfaces for elements (https://godbolt.org/z/OVmM7C, https://godbolt.org/z/hY_afF): 
```c++
void
updateMDLeapfrogSimple(int                               start,
                       int                               nrend,
                       real                              dt,
                       const rvec * gmx_restrict         invMassPerDim,
                       const rvec * gmx_restrict         x,
                       rvec       * gmx_restrict         xprime,
                       rvec       * gmx_restrict         v,
                       const rvec * gmx_restrict         f)
{
    auto vel = new UpdateVelocities(dt, invMassPerDim, v, f);
    auto pos = new UpdatePositions(dt, x, xprime, v);
    for (int a = start; a < nrend; a++)
    {
        vel->run(a);
        pos->run(a);
    }
    delete vel;
    delete pos;
}
```
```c++
void
updateMDLeapfrogSimple(int                               start,
                       int                               nrend,
                       real                              dt,
                       const rvec * gmx_restrict         invMassPerDim,
                       const rvec * gmx_restrict         x,
                       rvec       * gmx_restrict         xprime,
                       rvec       * gmx_restrict         v,
                       const rvec * gmx_restrict         f)
{
    auto vel =
        std::make_unique<UpdateVelocities>(dt, invMassPerDim, v, f);
    auto pos =
        std::make_unique<UpdatePositions>(dt, x, xprime, v);
    for (int a = start; a < nrend; a++)
    {
        vel->run(a);
        pos->run(a);
    }
}
```

Another possibility to create fast code would be templating: https://godbolt.org/z/qX6ZMk.
```c++
enum class VelocityUpdate {
    no,
    yes
};
enum class PositionUpdate {
    no,
    yes
};

template <VelocityUpdate velocityUpdate, PositionUpdate positionUpdate>
void updateMDLeapfrogSimple(int                               start,
                       int                               nrend,
                       real                              dt,
                       const rvec * gmx_restrict         invMassPerDim,
                       const rvec * gmx_restrict         x,
                       rvec       * gmx_restrict         xprime,
                       rvec       * gmx_restrict         v,
                       const rvec * gmx_restrict         f)
{
    for (int a = start; a < nrend; a++)
    {
        if (velocityUpdate == VelocityUpdate::yes)
        {
            updateVelocities(a, dt, invMassPerDim, v, f);
        }
        if (positionUpdate == PositionUpdate::yes)
        {
            updatePositions(a, dt, x, xprime, v);
        }
    }
}
```

This seems to hint that the idea of having a general `UpdateStep` element which could accept any function pointers (and loop over the OMP regions, and possibly over the particles, calling the function pointers while being agnostic of their exact nature) will not lead to optimized code. A (possibly heavily) templated approach seems to produce fast code, but it remains to be seen whether this is feasible from a programming point of view (are we creating a monster of a function with tons of template branches? produces fast code, but is it workable?), and from a compile-time point of view (I'm guessing compile time will suffer if we overdo it...). Also, we'd need to think what cases need to be templated.