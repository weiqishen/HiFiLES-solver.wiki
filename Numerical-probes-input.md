# Numerical probes input

Source file to define numerical probes is specified in the main input file under the option ```probe_source_file```.

There are 2 types of numerical probes supported by HiFiLES. The first one is ```From scripts```, where user can write a scripts providing parameters to define points, lines, surfaces and/or volumes. The second one allows users to create a surface or volume mesh using commercial meshing software(gambit/PointWise) to define numerical probes. 

If the probe mesh is a surface mesh or surface scripts are specified and the simulation is 3D, then the program will write the surface area and unit surface normal vector to the probe output files. Currently, only linear elements supported surface mesh probe.

**Note: The script and mesh probe input parameters must be consistent with the coordinates in computational mesh file (which is non-dimensional). Probe outputs are all dimensional in SI units.**

***For example:*** If in the main input file, the ```L_free_stream``` is 0.025, then the probe coordinates and areas of surface probe elements calculated from the probe script/mesh should be scaled by 0.025 and 0.025^2 respectively to get the dimensional physical length and area.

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