## Previous HiFiLES upgrades 2017-2018

- [x] Rewrote BC input and implementation to enable more flexible and robust boundary conditions

- [x] Rewrote non-dimensionalization

- [x] Fixed concentration method for tensor product elements

- [x] Added new initial conditions (patch, shock, complex vortex)

- [x] Added numerical probes for all supported element types

- [x] Fixed some critical bugs to make the program more efficient and stable

- [x] Added MKL and sparse matrix solver support (3X faster than baseline BLAS)

- [x] Low storage SSP-RK

- [x] Polynomial de-aliasing(unlock very high order turbulence simulation)

- [x] Perrson's shock detector with exponential filter for all types of elements

- [x] Stabilize SGS models

- [x] HLLC Riemann Solver

- [x] Parallel output using CGNS

## New plan for HiFiLES 2019

- [ ] test filters for all types of elements

- [ ] Roe flux in 3D

- [ ] S-A turbulence model in 3D

- [ ] Parallel restart file/probe file I/O using hdf5