Due to the limitation of my knowledge and time, the GPU version of HiFiLES is no longer maintained. All new features and bug fix are in CPU/MPI version only. GPU version will not work properly in new versions.

The core functionality of solving the Navier-Stokes, Euler, and Advection-Diffusion equations in 2D and 3D in unstructured grids (with triangular and quadrilateral elements, or tetrahedral, hexhahedral) in CPU is mature. Sub-Grid Scale models can be used in all elements with both CPU. However there're are still some functionality on certain elements haven't been implemented yet


- Shock capturing: implemented in quadrilateral and hexahedral elements for CPU using concentration method
- Global and local time-stepping: has been implemented in 2D elements and 3D hexahedral elements for CPU
- RANS-based turbulence models: implemented in 2D elements, for CPUs
- LES filters for similarity SGS model: implemented for all elements except prism
- Roe Riemann solver: has been implemented for 2D elements only
- Numerical probes: has been implemented for quadrilateral elements only