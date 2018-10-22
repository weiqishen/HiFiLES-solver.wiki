Due to the limitation of my knowledge and time, the GPU version of HiFiLES is no longer maintained. All new features and bug fix are in CPU/MPI version only. GPU version will not work properly.

The core functionality of solving the Navier-Stokes, Euler in 2D and 3D on unstructured grids (with triangular and quadrilateral elements, or tetrahedral, hexhahedral and prismatic elements) in CPU is mature. Sub-Grid Scale models can be used in all elements with CPU. However there're are still some functionality on certain elements haven't been implemented or checked yet:

- advection/diffusion equation
- testcases
- Surface force
- body force
- local time stepping
- Pertubation initial condition 
- RANS-based turbulence models
- LES filters, similarity SGS model and wall models
- Roe Riemann solver