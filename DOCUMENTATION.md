# Detailed Code Documentation

## Table of Contents
1. [Mathematical Background](#mathematical-background)
2. [Code Structure](#code-structure)
3. [Function Reference](#function-reference)
4. [Algorithm Details](#algorithm-details)
5. [Output Format](#output-format)

## Mathematical Background

### The 1D Wave Equation

The one-dimensional wave equation describes the propagation of waves (like vibrations on a string):

```
∂²u/∂t² = c² ∂²u/∂x²
```

For this implementation, the wave speed c = 1, simplifying to:

```
∂²u/∂t² = ∂²u/∂x²
```

### Problem Setup

- **Domain**: x ∈ [0, 1]
- **Boundary Conditions**: u(0,t) = u(1,t) = 0 (string fixed at both ends)
- **Initial Displacement**: u(x,0) = sin(πx)
- **Initial Velocity**: ∂u/∂t(x,0) = 0
- **Analytical Solution**: u(x,t) = cos(πt) sin(πx)

### Finite Difference Discretization

The wave equation is discretized using central differences:

**Time derivative** (second order):
```
∂²u/∂t² ≈ (u[n+1] - 2u[n] + u[n-1]) / k²
```

**Space derivative** (second order):
```
∂²u/∂x² ≈ (u[j+1] - 2u[j] + u[j-1]) / h²
```

Where:
- `n` = time index
- `j` = space index
- `k` = time step
- `h` = spatial step

### The Leapfrog Scheme

Combining the discretizations and assuming k² = h² (for this implementation), we get:

```
u[j,n+1] = 2*u[j,n] - u[j,n-1] + (k²/h²)*(u[j+1,n] - 2*u[j,n] + u[j-1,n])
```

This is called the "leapfrog" method because it jumps over the current time step using information from the past.

## Code Structure

### onda.c - Wave Simulation

**Purpose**: Simulate wave propagation and compare with analytical solution

**Flow**:
1. Initialize arrays and parameters
2. Set initial condition: u(x,0) = sin(πx)
3. Compute first time step using Taylor expansion
4. Main time loop:
   - Output current state to file
   - Update wave using leapfrog method
   - Copy arrays for next iteration
5. Close output file

**Key Variables**:
- `u_now[jmax]` - Current time step values
- `u_old[jmax]` - Previous time step values
- `u_new[jmax]` - Next time step values (to be computed)
- `jmax = 50` - Number of spatial points
- `tmax = 1000` - Total simulation time
- `k = 1` - Time step size
- `h = 1/(jmax-1)` - Spatial step size

### leap1derro.c - Error Analysis

**Purpose**: Analyze how error changes with different time steps

**Flow**:
1. Loop over different time step sizes (k = 0.001 to 0.999)
2. For each time step:
   - Run complete simulation until t = 10
   - Compare final state with analytical solution
   - Compute average error
   - Write (k, error) to file
3. This allows analysis of convergence and stability

**Key Differences from onda.c**:
- Shorter simulation time (tmax = 10)
- Variable time step in outer loop
- Computes only final error, not intermediate states
- Uses adaptive time step near the end to hit tmax exactly

## Function Reference

### `void atualizar_onda(double u_new[], double u_now[], double u_old[], int jmax, double k)`

Updates the wave using the leapfrog method.

**Parameters**:
- `u_new[]` - Output: array to store the new time step
- `u_now[]` - Input: current time step values
- `u_old[]` - Input: previous time step values
- `jmax` - Number of spatial points
- `k` - Time step size

**Algorithm**:
1. Set boundary conditions (endpoints remain at zero)
   ```c
   u_new[0] = 0;
   u_new[jmax-1] = 0;
   ```

2. Update interior points using leapfrog formula
   ```c
   for(j = 1; j < jmax-1; j++) {
       u_new[j] = 2*u_now[j] - u_old[j] + k²*(u_now[j+1] - 2*u_now[j] + u_now[j-1]);
   }
   ```

**Note**: The function assumes h = 1, so the spatial derivative coefficient simplifies.

## Algorithm Details

### Initial Conditions

**First time step (t=0)**:
```c
for (j = 0; j < jmax; j++) {
    u_now[j] = sin(M_PI * j / (jmax - 1));
}
```

This sets u(x,0) = sin(πx) at each spatial point.

### Bootstrap (t=k)

Since leapfrog requires two previous time levels, we need a special method for the first step. Using Taylor expansion with zero initial velocity:

```c
for (j = 1; j < jmax-1; j++) {
    u_old[j] = u_now[j] + 0.5 * k² * (u_now[j+1] - 2*u_now[j] + u_now[j-1]);
}
```

This is a second-order accurate approximation for the first step.

### Time Stepping

The main loop uses `memcpy` to efficiently shift arrays:

```c
memcpy(u_old, u_now, sizeof(double)*jmax);  // u_old ← u_now
memcpy(u_now, u_new, sizeof(double)*jmax);  // u_now ← u_new
```

This avoids element-by-element copying and prepares for the next iteration.

### Error Computation

In both programs, error is computed as the absolute difference:

```c
double analitica = cos(M_PI*t/(jmax-1)) * sin(M_PI*j/(jmax-1));
erro = fabs(analitica - u_now[j]);
```

The error analysis program computes the average error:

```c
erro = (erro/jmax);  // Mean absolute error
```

## Output Format

### onda.txt

Each block corresponds to one time step, with columns:
```
j  u_numerical  u_analytical  error
```

Blocks are separated by blank lines for easy plotting with gnuplot.

**Example**:
```
0 0.000000 0.000000 0.000000
1 0.127877 0.127877 0.000000
2 0.253655 0.253655 0.000000
...
49 0.000000 0.000000 0.000000

```

### erro.txt

Each line shows the relationship between time step and error:
```
k  average_error
```

**Example**:
```
0.001000000000 0.000012345678
0.002000000000 0.000049382716
0.003000000000 0.000111111111
...
```

This allows plotting error vs. time step to verify convergence rates and identify stability limits.

## Stability Analysis

### CFL Condition

For the 1D wave equation with the leapfrog method, the stability condition is:

```
k ≤ h
```

**For this code**:
- h = 1/(50-1) ≈ 0.0204
- k = 1.0 (in onda.c)

This means **k/h ≈ 49**, which **violates the stability condition**!

### Expected Behavior

- **k < h**: Stable, accurate solution
- **k ≈ h**: Stable but near the limit
- **k > h**: **Unstable** - solution will grow exponentially

The `leap1derro.c` program is designed to explore this by testing different values of k.

### Recommended Fix

To ensure stability in `onda.c`, change:
```c
k = 1;
```
to something like:
```c
k = 0.02;  // Safely below h ≈ 0.0204
```

And adjust `tmax` accordingly since you'll need more time steps to cover the same duration.

## Common Questions

### Why "leapfrog"?

The method is called leapfrog because it computes u[n+1] directly from u[n] and u[n-1], "leaping over" the intermediate half-steps that some other methods use.

### Why use memcpy?

`memcpy` is highly optimized for bulk copying and is faster than a manual loop. It's also clearer in intent.

### Why the bootstrap step?

Leapfrog needs two previous time levels (u[n] and u[n-1]) to compute u[n+1]. At t=0, we only have one level, so we need a different method for the first step. The Taylor expansion provides a consistent second-order accurate approximation.

### Can this be extended to 2D or 3D?

Yes! The same leapfrog approach works for higher dimensions, but you'd need to discretize spatial derivatives in all dimensions and handle multi-dimensional arrays.

## Further Reading

1. **Numerical Methods Textbooks**:
   - "Numerical Methods for Conservation Laws" by LeVeque
   - "Finite Difference Methods for Ordinary and Partial Differential Equations" by LeVeque

2. **Online Resources**:
   - [Wikipedia: Leapfrog Integration](https://en.wikipedia.org/wiki/Leapfrog_integration)
   - [Wikipedia: Wave Equation](https://en.wikipedia.org/wiki/Wave_equation)
   - [CFL Condition](https://en.wikipedia.org/wiki/Courant%E2%80%93Friedrichs%E2%80%93Lewy_condition)

3. **Related Numerical Methods**:
   - Crank-Nicolson method (implicit, unconditionally stable)
   - Runge-Kutta methods (for time integration)
   - Spectral methods (for spatial discretization)
