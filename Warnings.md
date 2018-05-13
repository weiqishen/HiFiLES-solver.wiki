Due to the limitation of my knowledge and time, the GPU version of HiFiLES is no longer maintained. All new features and bug fix are in CPU/MPI version only. GPU version will not work properly.

The core functionality of solving the Navier-Stokes, Euler, and Advection-Diffusion equations in 2D and 3D on unstructured grids (with triangular and quadrilateral elements, or tetrahedral, hexhahedral and prismatic elements) in CPU is mature. Sub-Grid Scale models can be used in all elements with CPU. However there're are still some functionality on certain elements haven't been implemented yet


- Shock capturing: implemented for tensor product elements using concentration method
- Global and local time-stepping: has been implemented for 2D elements and 3D elements
- RANS-based turbulence models: implemented in 2D only
- LES filters for similarity SGS model: implemented for all elements except prismatic element
- Roe Riemann solver: implemented in 2D only