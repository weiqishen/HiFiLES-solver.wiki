## Previous HiFiLES upgrades 2017-2018

- [x] Rewrote BC input and implementation to enable more flexible and robust boundary conditions

- [x] Rewrote non-dimensionalization

- [x] Fixed concentration method for tensor product elements

- [x] Added new initial conditions (patch, shock, complex vortex)

- [x] Added numerical probes for all supported element types

- [x] Fixed some critical bugs to make the program more efficient and stable

- [x] Added MKL and sparse matrix solver support (3X faster than baseline BLAS)

## New plan for HiFiLES 2018-

- [x] Low storage SSP-RK

- [x] Polynomial de-aliasing(unlock very high order turbulence simulation)

- [x] Perrson's shock detector with exponential filter for all types of elements

- [ ] test filters for all types of elements

- [x] Stabilize SGS models

- [x] HLLC Riemann Solver

- [ ] Roe flux in 3D

- [ ] BR2 viscous flux in 2/3D

- [ ] S-A turbulence model in 3D

- [x] Parallel output using CGNS

- [ ] Parallel restart file I/O using CGNS