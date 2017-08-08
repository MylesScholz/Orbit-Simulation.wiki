<nowiki>*</nowiki> features that have not been implemented yet

# Simulation Physics

## Particle-Particle & Particle-Mesh

### Particle-Particle

The basic method of calculating net accelerations for each body involves adding the gravitational attraction from all other bodies.

### Particle-Mesh *
Space is divided up and particles are added to individual grids. Rather than calculating the gravitational attractions for every body on every other body, attraction is calculated for every grid, reducing computational time. However, this is inaccurate for bodies close together.

### Particle-Particle Particle-Mesh (P3M) *

A combination of particle-particle and particle-mesh.

## Numerical Integration

The orbital simulator can change between three types of numerical integration algorithms in order to iterate position and velocity values from acceleration and previous values.

### Euler's Method

The basic, first-order method used to integrate. Trajectories are less accurate, but are faster to compute.

### Range-Kutta 4 (RK4) *

A fourth-order method based off of Euler's method that creates more accurate orbital paths.

### Leapfrog (Velocity Verlet)

Second-order and symplectic. Being second-order, it is more accurate than Euler's method, but less accurate than RK4 in the short-term. However, it is symplectic, which means that it remains consistent with Hamilton's equations, thereby conserving total energy every iteration: It is less prone to systematic errors in the long-term as compared to non-symplectic methods like Euler's and RK4.