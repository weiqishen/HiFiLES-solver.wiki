## Numerical probes input definition

Parameters related to numerical probes are all put into an individual input file. The name of the probe input file is given to the main input file through ```probe_file_name```. The input format is the same as the main input file.

There are 3 types of numerical probes available to the users. The first one is ```point inputs```, where User gives the coordinates of arbitrary number of points to sample on. The second one is ```line inputs```, where user gives parameters that can define a series of probe points along a line in space. The last one and also the most powerful one is the ```gambit mesh file input```, where user can create a surface or volume mesh using the powerful gambit software to define a large number of numerical probes. If the mesh is surface mesh, then the program will also write the surface area and unit surface normal to the probe output files.

**Note**: The input coordinates and mesh of probe input file should all be non-dimensional which is consistent with the computational mesh while outputs are all dimensional in SI units.

***For example:*** If in the main input file, the ```L_free_stream``` is set to be 0.025,  then the probe coordinates and areas of surface mesh elements will be scaled by 0.025 and 0.025^2 respectively to get the dimensional length and area.

All the available options and parameters of probe inputs are given below:

## Probe input sample

### **Common parameters**

- probe_fields
  - available fields: rho u v w pressure specific_energy

- probe_layout
  - 0 | Point input
  - 1 | Line input
  - 2 | Gambit mesh file input

- probe_freq: Frequency (in iterations) at which to output the sample data

### **Point input**

- probe_x: Array of x coordinates of probes
- probe_y: Array of y coordinates of probes
- probe_z: Array of z coordinates of probes (3D only)

### **Line input**

- p_0: coordinate of line starting point
- p_1: coordinate of line ending point
- init_incre: the first increment between two probes
- n_probe: total number of probes on the line

### **Gambit mesh file**

- neu_file: the name of gambit neutral file