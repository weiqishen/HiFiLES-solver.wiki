# Numerical probes input

Source file to define numerical probes is given to the main input file through ```probe_source_file```.

There are 2 types of numerical probes available to the users. The first one is  ```From scripts```, where user write a script file gives parameters that define points, lines, surfaces and/or volumes. In addition, there's an option named  ```From Gambit mesh file```, where user can create a surface or volume mesh using commerical meshing softwares(gambit/Pointwise) to define a large number of numerical probes. If the mesh is surface mesh, then the program will also write the surface area and unit surface normal to the probe output files. **Currently only linear elements supported for surface mesh.**

**Note**: The script and mesh of probe input file should all be non-dimensional which are consistent with the computational mesh while outputs are all dimensional in SI units.

***For example:*** If in the main input file, the ```L_free_stream``` is set to be 0.025,  then the probe coordinates and areas of surface probe will be scaled by 0.025 and 0.025^2 respectively to get the dimensional length and area.

All the available options and parameters of probe inputs are given below:

## Probe input sample

### **Common parameters**

- probe_fields
  - available fields: rho u v w pressure specific_energy

- probe
  - 0 | Off [default]
  - 1 | From script
  - 2 | From Gambit mesh file

- probe_freq: Frequency (in number of iterations) at which to sample data

### **From script**

- probe_source_file: the name of script file

### **Gambit mesh file**

- probe_source_file: the name of gambit neutral file

### **Script file format**

```c++
volume <name>
{
    cube (<origin vector>) (<n_xyz vector>) (<d_xyz vector>)
}

surface <name>
{
    circle (<centroid vector>) (<orientation vector>) (radius n_layers)
    cone (<starting point vector>) (<orientation vector>) (radius0 radius1 n_layers_r) (length n_layers_l)
    ...
}

line <name> (<starting point vector>) (<end point vector>) (init_incre n_pts)
...

point
{
    (<point vector>)
    (<point vector>)
    ...
}

```

Components of vector in scripts are delimited by space, ie. (0 0 0)