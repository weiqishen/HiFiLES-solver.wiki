## Previous HiFiLES updates 2017-2018

- [x] Rewrote viscous and inviscid BC implementation

- [x] Rewrote non-dimensionalization

- [x] Fixed concentration method for tensor product elements

- [x] Added new initial conditions (patch, shock, complex vortex)

- [x] Added numerical probes for all supported element types

- [x] Fixed some critical bugs in LES model and MPI

- [x] Added MKL and sparse matrix solver support (3X faster than baseline BLAS)

- [x] Low storage SSP-RK

- [x] Polynomial de-aliasing (enable very high order turbulence simulation)

- [x] Persson's shock detector with exponential filter for all types of elements

- [x] Stabilize SGS models near no-slip wall

- [x] HLLC Riemann Solver

- [x] Parallel visualization output using CGNS

- [x] Fixed integral error calculation for testcases

- [x] Fixed surface force coefficient calculation

## New plan for HiFiLES 2019

- [ ] test filters for all types of elements

- [x] RoeM flux in 3D

- [ ] S-A turbulence model in 3D

- [x] Parallel restart file I/O using hdf5

- [x] New wall model implementation