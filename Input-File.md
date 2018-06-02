## **Input file definitions**
The input file controls all the operations performed by HiFiLES. All available parameters are given below:

The general format of the parameter in the file is:

1. For scalar input

```<parameter name> <parameter value>```

2. For vector input

```<parameter name> <number of values> <value 1> <value 2>....<value n>```

***

### **Basic solver parameters**

- equation
  - 0 | Solve for Euler/Navier-Stokes equation
  - 1 | Solve for scalar advection/diffusion equation

- viscous
  - 0 | inviscid(Euler)
  - 1 | viscous(Naiver-Stokes) [default]

- riemann_solve_type
  - 0 | Rusanov flux
  - 1 | Lax-Fredrich(advection/diffusion equation only)
  - 2 | Roe flux

- vis_riemann_solve_type
  - 0 | LDG flux

- turb_model
  - 0 | no RANS turbulence model [default]
  - 1 | S-A model (2D only)

- ic_form
  - 0 | Isentropic vortex (Euler/N-S)
  - 1 | Uniform flow (Euler/N-S) [default]
  - 2 | Single sine wave (advection/diffusion equation)
  - 3 | Group sine wave (group) (advection/diffusion equation)
  - 4 | Spherical distribution (advection/diffusion equation)
  - 5 | uniform flow (advection/diffusion equation)
  - 6 | Up to 4th order polynomials for u, v, w (Euler/N-S)
  - 7 | Taylor-Green vortex (Euler/N-S)
  - 9 | Stationary shock (Euler/N-S)
  - 10| Shock tube (Euler/N-S)

- test_case
  - 0 | do not run test case [default]
  - 1 | Isentropic vorted (Euler/N-S)
  - 2 | Single sine wave (advection/diffusion equation)
  - 3 | Group sine wave (group) (advection/diffusion equation)
  - 4 | Spherical wave (advection/diffusion equation)
  - 5 | Couette flow (Euler/N-S)

- order: order of polynomial representation

- dt_type
  - 0 | User defined time step (dt is needed)
  - 1 | Global time stepping (CFL is needed)
  - 2 | Local time stepping (CFL is needed)

- n_steps: number of time steps to run

- adv_type
  - 0 | Forward Euler
  - 1 | RK25
  - 2 | RK34
  - 3 | RK45
  - 4 | RK414

- tau: tau for ldg flux [default 0]

- pen_fact: penalty factor for ldg flux [default 0.5]

### **De-aliasing method**

- over_int: over-integration [default 0]
  - 0 | off
  - 1 | on

- N_under: under sampling polynomial order (must be smaller than `Order`, recommend `1/2~2/3*Order`) [default `Order-1`]

### **Restart parameters**

- restart_flag
  - 0 | Start a new simulation [default]
  - 1 | Read restart file

- restart_iter: Iteration number to restart from

- n_restart_files: number of restart file to read

### **Mesh options**

- mesh_file: name of mesh file

- dx_cyclic: Displacement (in x-direction) of periodic domain [default INFINITY]
- dy_cyclic: Displacement (in y-direction) of periodic domain [default INFINITY]
- dz_cyclic: Displacement (in z-direction) of periodic domain [default INFINITY]

### **LES parameters**

- LES
  - 0 | off [default]
  - 1 | on

- filter_type
  - 0 | Vasilyev high-order commuting filter
  - 1 | Discrete Gaussian
  - 2 | Modal Vandermonde

- filter_ratio: specify the ratio of filter width over element size. Enter any positive real.

- SGS_model

  - 0 | Smagorinsky
  - 1 | Wall Adapting Local Eddy Viscosity (WALE)
  - 2 | WALE + Similarity Mixed (WSM)
  - 3 | Spectral Vanishing Viscosity (SVV): simply filters the solution
  - 4 | Bardina Similarity

- wall_model
  - 0 | No wall model
  - 1 | Werner-Wengle model
  - 2 | Breuer-Rodi 3-layer model

- wall_layer_thickness: pecify the distance from a no-slip surface within which the wall model is applied. Enter any positive real.

## **Monitoring, plotting parameters**

- p_res: number of nodes to plot on each edge of the element

- write_type
  - 0 | paraview
  - 1 | tecplot

- inters_cub_order: Order of cubature rule for integrating over element interfaces

- volume_cub_order: Order of cubature rule for integrating over element volumes

- plot_freq: Frequency (in iterations) at which to output the solution [default 500]

- data_file_name: Prefix to use for all output files ["Mesh" by default]

- restart_dump_freq: Frequency at which to output a restart file

- monitor_res_freq: Frequency at which the residual is computed & output to the terminal [default 100]

- calc_force
  - 0 | Don not calculate surface force
  - 1 | calculate surface force

- monitor_cp_freq Frequency at which the Cp on wall boundaries is output to a file [default 1000]

- res_norm_type
  - 0 | infinity norm
  - 1 | L1 norm
  - 2 | L2 norm

- error_norm_type
  - 0 | infinity norm
  - 1 | L1 norm
  - 2 | L2 norm

- diagnostic_fields
  - available fields: u v w energy mach pressure vorticity q_criterion(3D only) sensor

- average_fields
  - available fields: rho_average u_average v_average w_average e_everage

- integral_quantities
  - available fields: kineticenergy enstropy pressuredilatation straincolonproduct devstraincolonproduct

- probe
  - 0 | Do not set numerical probes
  - 1 | Set numerical probes

- probe_file_name name of probe input file

## **Element parameters**

==== Tris ====

- upts_type_tri
  - 0 | internal points (good quadrature points)
  - 1 | alpha optimized

- fpts_type_tri
  - 0 | internal points (good quadrature points)
  - 1 | alpha optimized

- vcjh_scheme_tri
  - 0 | use value of 'c' specified by user
  - 1 | 'DG'-like scheme (c = 0)
  - 2 | 'SD'-like scheme
  - 3 | Huyhn scheme
  - 4 | c+ scheme

- c_tri: c for vcjh scheme

- sparse_tri
  - 0 | Dense BLAS [default]
  - 1 | Sparse BLAS

=== Quads ====

- upts_type_quad
  - 0 | Gauss
  - 1 | Gauss Lobatto

- vcjh_scheme_quad
  - 0 | use value of 'c' specified by user
  - 1 | 'DG'-like scheme (c = 0)
  - 2 | 'SD'-like scheme
  - 3 | Huyhn scheme
  - 4 | c+ scheme

- eta_quad: c for vcjh scheme

- sparse_quad
  - 0 | Dense BLAS [default]
  - 1 | Sparse BLAS

==== Hexs ====

- upts_type_hexa
  - 0 | Gauss
  - 1 | Gauss Lobatto

- vcjh_scheme_hexa
  - 0 | use value of 'c' specified by user
  - 1 | 'DG'-like scheme (c = 0)
  - 2 | 'SD'-like scheme
  - 3 | Huyhn scheme
  - 4 | c+ scheme

- eta_hexa: c for vcjh scheme

- sparse_hexa
  - 0 | Dense BLAS [default]
  - 1 | Sparse BLAS

==== Tets ====

- upts_type_tet
  - 0 | internal points (good quadrature points)
  - 1 | alpha optimized

- vcjh_scheme_tet
  - 0 | use value of 'c' specified by user
  - 1 | 'DG'-like scheme (c = 0)
  - 2 | 'SD'-like scheme
  - 3 | Huyhn scheme
  - 4 | c+ scheme

- eta_tet: c for vcjh scheme

- sparse_tet
  - 0 | Dense BLAS [default]
  - 1 | Sparse BLAS

==== Prisms ====

- upts_type_pri_tri
  - 0 | internal points (good quadrature points)
  - 1 | alpha optimized

- upts_type_pri_1d
  - 0 | Gauss
  - 1 | Gauss Lobatto

- vcjh_scheme_pri_1d
  - 0 | use value of 'c' specified by user
  - 1 | 'DG'-like scheme (c = 0)
  - 2 | 'SD'-like scheme
  - 3 | Huyhn scheme
  - 4 | c+ scheme

- eta_pri: c for vcjh scheme

- sparse_pri
  - 0 | Dense BLAS [default]
  - 1 | Sparse BLAS

## **Gas Parameters**

- gamma: ratio of specific heat [default 1.4]
- prandtl: prandtl number [default 0.72]
- S_gas: "S" from Sutherland's Law for viscosity [default 120.]
- T_gas: emperature of the gas for Sutherland's Law in Kelvin [default 291.15]
- R_gas: Ideal gas constant [default 286.9]
- mu_gas: Dynamic viscosity (kg/m-s) [default 1.827E-05]
- fix_vis
  - 0 | fixed viscosity
  - 1 | Sutherland's Law
    /* ---- Boundary Conditions ---- */

## **Boundary conditions**

    //Sub_In_Simp(use T_freestream)
    opts.getScalarValue("Sub_In_Simp",Sub_In_Simp,0);
    if (Sub_In_Simp)
    {
        opts.getScalarValue("Mach_Sub_In_Simp",Mach_Sub_In_Simp);
        opts.getScalarValue("Rho_Sub_In_Simp",Rho_Sub_In_Simp);
        opts.getScalarValue("nx_sub_in_simp",nx_sub_in_simp,1.);
        opts.getScalarValue("ny_sub_in_simp",ny_sub_in_simp,0.);
        opts.getScalarValue("nz_sub_in_simp",nz_sub_in_simp,0.);
    }
    //Sub_In_Simp2
    opts.getScalarValue("Sub_In_Simp2",Sub_In_Simp2,0);
    if (Sub_In_Simp2)
    {
        if (Sub_In_Simp)
        {
            opts.getScalarValue("Mach_Sub_In_Simp2",Mach_Sub_In_Simp2);
            opts.getScalarValue("Rho_Sub_In_Simp2",Rho_Sub_In_Simp2);
            opts.getScalarValue("nx_sub_in_simp2",nx_sub_in_simp2,1.);
            opts.getScalarValue("ny_sub_in_simp2",ny_sub_in_simp2,0.);
            opts.getScalarValue("nz_sub_in_simp2",nz_sub_in_simp2,0.);
        }
        else
        {
            FatalError("Sub_In_Simp has to be set");

        }

    }
    //Sub_In_Char
    opts.getScalarValue("Sub_In_Char", Sub_In_char,0);
    if(Sub_In_char)
    {
        opts.getScalarValue("P_Total_Nozzle",P_Total_Nozzle);
        opts.getScalarValue("T_Total_Nozzle",T_Total_Nozzle);
        opts.getScalarValue("Pressure_Ramp",Pressure_Ramp,0);
        opts.getScalarValue("nx_sub_in_char",nx_sub_in_char,1.);
        opts.getScalarValue("ny_sub_in_char",ny_sub_in_char,0.);
        opts.getScalarValue("nz_sub_in_char",nz_sub_in_char,0.);
        if (Pressure_Ramp)
        {
            opts.getScalarValue("P_Ramp_Coeff",P_Ramp_Coeff,0.);
            opts.getScalarValue("T_Ramp_Coeff",T_Ramp_Coeff,0.);
            opts.getScalarValue("P_Total_Old",P_Total_Old);
            opts.getScalarValue("T_Total_Old",T_Total_Old,T_free_stream);
        }
    }
    //Sub_Out
    opts.getScalarValue("Sub_Out",Sub_Out,0);
    if (Sub_Out)
    {
        opts.getScalarValue("P_Sub_Out",P_Sub_Out);
        opts.getScalarValue("T_total_Sub_Out",T_total_Sub_Out);
    }
    //Sup_In
    opts.getScalarValue("Sup_In",Sup_In,0);
    if (Sup_In)
    {
        opts.getScalarValue("P_Sup_In",P_Sup_In);
        opts.getScalarValue("Mach_Sup_In",Mach_Sup_In);
        opts.getScalarValue("nx_sup_in",nx_sup_in,1.);
        opts.getScalarValue("ny_sup_in",ny_sup_in,0.);
        opts.getScalarValue("nz_sup_in",nz_sup_in,0.);
        opts.getScalarValue("T_sup_in",T_sup_in);
    }
    //Sup_In2
    opts.getScalarValue("Sup_In2",Sup_In2,0);
    if (Sup_In2)
    {
        if (Sup_In)
        {
            opts.getScalarValue("P_Sup_In2",P_Sup_In2);
            opts.getScalarValue("Mach_Sup_In2",Mach_Sup_In2);
            opts.getScalarValue("nx_sup_in2",nx_sup_in2,1.);
            opts.getScalarValue("ny_sup_in2",ny_sup_in2,0.);
            opts.getScalarValue("nz_sup_in2",nz_sup_in2,0.);
            opts.getScalarValue("T_sup_in2",T_sup_in2);
        }
        else
        {
            FatalError("Sup_In has to be set");
        }
    }
    //Sup_In3
    opts.getScalarValue("Sup_In3",Sup_In3,0);
    if (Sup_In3)
    {
        if (Sup_In&&Sup_In2)
        {
            opts.getScalarValue("P_Sup_In3",P_Sup_In3);
            opts.getScalarValue("Mach_Sup_In3",Mach_Sup_In3);
            opts.getScalarValue("nx_sup_in3",nx_sup_in3,1.);
            opts.getScalarValue("ny_sup_in3",ny_sup_in3,0.);
            opts.getScalarValue("nz_sup_in3",nz_sup_in3,0.);
            opts.getScalarValue("T_sup_in3",T_sup_in3);
        }
        else
        {
            FatalError("Sup_In and Sup_In2 has to be set");
        }
    }
//Far_Field
    opts.getScalarValue("Far_Field",Far_Field,0);
    if (Far_Field)
    {
        opts.getScalarValue("P_Far_Field",P_Far_Field);
        opts.getScalarValue("Mach_Far_Field",Mach_Far_Field);
        opts.getScalarValue("nx_far_field",nx_far_field,1.);
        opts.getScalarValue("ny_far_field",ny_far_field,0.);
        opts.getScalarValue("nz_far_field",nz_far_field,0.);
        opts.getScalarValue("T_far_field",T_far_field);
    }

//free_stream values are used for reference values
    opts.getScalarValue("Mach_free_stream",Mach_free_stream,1.);
    opts.getScalarValue("L_free_stream",L_free_stream,1.);
    opts.getScalarValue("T_free_stream",T_free_stream,300.);
    opts.getScalarValue("rho_free_stream",rho_free_stream,1.17723946);


//Wall
    opts.getScalarValue("Mach_wall",Mach_wall,0.);
    opts.getScalarValue("nx_wall",nx_wall,0.);
    opts.getScalarValue("ny_wall",ny_wall,0.);
    opts.getScalarValue("nz_wall",nz_wall,0.);
    opts.getScalarValue("T_wall",T_wall,300.);

    opts.getScalarValue("fix_vis",fix_vis,1.);
    opts.getScalarValue("tau",tau,0.);
    opts.getScalarValue("pen_fact",pen_fact,0.5);

    /* ---- Initial Conditions ---- */
    if(viscous)
    {
        opts.getScalarValue("Mach_c_ic",Mach_c_ic);
        opts.getScalarValue("nx_c_ic",nx_c_ic,1.);
        opts.getScalarValue("ny_c_ic",ny_c_ic,0.);
        opts.getScalarValue("nz_c_ic",nz_c_ic,0.);
        opts.getScalarValue("T_c_ic",T_c_ic);
    }
//Inviscid
    else
    {
        opts.getScalarValue("u_c_ic",u_c_ic);
        opts.getScalarValue("v_c_ic",v_c_ic);
        opts.getScalarValue("w_c_ic",w_c_ic);
        opts.getScalarValue("p_c_ic",p_c_ic);
    }
    opts.getScalarValue("rho_c_ic",rho_c_ic);

    /* ---- solution patch ---- */
    opts.getScalarValue("patch",patch,0);
    if(patch)
    {
        opts.getScalarValue("patch_type",patch_type,0);//0: vortex
        opts.getScalarValue("patch_freq",patch_freq,0);//0: patch once
        if (patch_type==0)//vortex patch
        {
            opts.getScalarValue("Mv",Mv,0.5);
            opts.getScalarValue("ra",ra,0.075);
            opts.getScalarValue("rb",rb,0.175);
            opts.getScalarValue("xc",xc,0.25);
            opts.getScalarValue("yc",yc,0.5);
        }
        else if (patch_type==1) //uniform patch for x>patch_x with ics
        {
            opts.getScalarValue("patch_x",patch_x);
        }
    }

    /* ---- stationary shock/shock tube ic----*/
    if(ic_form==9||ic_form==10)
        opts.getScalarValue("x_shock_ic",x_shock_ic);

    /* ---- Shock Capturing / Filtering ---- */

    opts.getScalarValue("ArtifOn",ArtifOn,0);
    if (ArtifOn)
    {
        opts.getScalarValue("artif_type",artif_type,1); //default: concentration method
        opts.getScalarValue("s0",s0);
        if(artif_type==1)
        {
            opts.getScalarValue("con_fact",con_fact,36.0);
            opts.getScalarValue("con_exp",con_exp,4.0);
        }
    }


    /* ---- Advection-Diffusion Parameters ---- */
    if (equation == 1)
    {
        opts.getScalarValue("wave_speed_x",wave_speed(0));
        opts.getScalarValue("wave_speed_y",wave_speed(1));
        opts.getScalarValue( "wave_speed_z",wave_speed(2));
        opts.getScalarValue("diff_coeff",diff_coeff,0.);
        opts.getScalarValue("lambda",lambda);
    }

    /* ---- Uncategorized / Other ---- */

    opts.getScalarValue("const_src",const_src,0.);
    opts.getScalarValue("body_forcing",forcing,0);
    opts.getScalarValue("perturb_ic",perturb_ic,0);

// NOTE: the input file line must look like "x_coeffs <# coeffs> x1 x2 x3..."
    opts.getVectorValueOptional("x_coeffs",x_coeffs);
    opts.getVectorValueOptional("y_coeffs",y_coeffs);
    opts.getVectorValueOptional("z_coeffs",z_coeffs);