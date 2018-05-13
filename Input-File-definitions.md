The input file controls all the operations performed by HiFiLES. All available parameters are given below:

The general format of the parameter in the file is:

1. For scalar input

```<parameter name> <parameter value>```

2. For vector input

```<parameter name> <number of values> <value 1> <value 2>....<value n>```

***


# Sample input file

### Basic solver inputs

* equation

* 0 | Solve for Euler/Navier-Stokes equation
* 1 | Solve for scalar advection/diffusion equation

* order: order of polynomial representation

* viscous

* 0 | inviscid(Euler)
* 1 | viscous(Naiver-Stokes) [default]

    opts.getScalarValue("mesh_file",mesh_file);
    opts.getScalarValue("ic_form",ic_form,1);
    opts.getScalarValue("test_case",test_case,0);
    opts.getScalarValue("n_steps",n_steps);
    opts.getScalarValue("restart_flag",restart_flag,0);
    if (restart_flag == 1)
    {
        opts.getScalarValue("restart_iter",restart_iter);
        opts.getScalarValue("n_restart_files",n_restart_files);
    }

    /* ---- Visualization / Monitoring / Output Parameters ---- */

    opts.getScalarValue("plot_freq",plot_freq,500);
    opts.getScalarValue("data_file_name",data_file_name,string("Mesh"));
    opts.getScalarValue("restart_dump_freq",restart_dump_freq,0);
    opts.getScalarValue("monitor_res_freq",monitor_res_freq,100);
    opts.getScalarValue("monitor_cp_freq",monitor_cp_freq,0);
    opts.getScalarValue("calc_force",calc_force,0);
    opts.getScalarValue("res_norm_type",res_norm_type,2);
    opts.getScalarValue("error_norm_type",error_norm_type,2);
    opts.getScalarValue("res_norm_field",res_norm_field,0);
    opts.getScalarValue("p_res",p_res,3);
    opts.getScalarValue("write_type",write_type,0);
    opts.getScalarValue("inters_cub_order",inters_cub_order,3);
    opts.getScalarValue("volume_cub_order", volume_cub_order,3);
    opts.getScalarValue("probe",probe,0);
    if(probe==1)
    {
        opts.getScalarValue("probe_file_name",probe_file_name);
    }
    opts.getVectorValueOptional("integral_quantities",integral_quantities);
    opts.getVectorValueOptional("diagnostic_fields",diagnostic_fields);
    opts.getVectorValueOptional("average_fields",average_fields);
    n_integral_quantities = integral_quantities.get_dim(0);
    n_diagnostic_fields = diagnostic_fields.get_dim(0);
    n_average_fields = average_fields.get_dim(0);

    for (int i=0; i<n_integral_quantities; i++)
    {
        std::transform(integral_quantities(i).begin(), integral_quantities(i).end(),
                       integral_quantities(i).begin(), ::tolower);
    }
    for (int i=0; i<n_diagnostic_fields; i++)
    {
        std::transform(diagnostic_fields(i).begin(), diagnostic_fields(i).end(),
                       diagnostic_fields(i).begin(), ::tolower);
    }
    for (int i=0; i<n_average_fields; i++)
    {
        std::transform(average_fields(i).begin(), average_fields(i).end(),
                       average_fields(i).begin(), ::tolower);
    }

    /* ---- Basic Solver Parameters ---- */

    opts.getScalarValue("riemann_solve_type",riemann_solve_type);
    opts.getScalarValue("vis_riemann_solve_type",vis_riemann_solve_type);
    opts.getScalarValue("adv_type",adv_type);
    opts.getScalarValue("dt_type",dt_type);
    if (dt_type == 2 && rank == 0)
    {
        cout << "!!!!!!" << endl;
        cout << "  Note: Local timestepping is still in an experimental phase,";
        cout << "  especially for viscous simulations." << endl;
        cout << "!!!!!!" << endl;
    }

    if (dt_type == 0)
    {
        opts.getScalarValue("dt",dt);
    }
    else
    {
        opts.getScalarValue("CFL",CFL);
    }

    /* ---- Turbulence Modeling Parameters ---- */

    opts.getScalarValue("turb_model",turb_model,0);
    opts.getScalarValue("LES",LES,0);
    if (LES)
    {
        opts.getScalarValue("filter_type",filter_type);
        opts.getScalarValue("filter_ratio",filter_ratio);
        opts.getScalarValue("SGS_model",SGS_model);
        opts.getScalarValue("wall_model",wall_model);
        opts.getScalarValue("wall_layer_thickness",wall_layer_t);
    }

    /* ---- Gas Parameters ---- */

    opts.getScalarValue("gamma",gamma,1.4);
    opts.getScalarValue("prandtl",prandtl,.72);
    opts.getScalarValue("S_gas",S_gas,120.);
    opts.getScalarValue("T_gas",T_gas,291.15);
    opts.getScalarValue("R_gas",R_gas,286.9);
    opts.getScalarValue("mu_gas",mu_gas,1.827E-5);

    /* ---- Boundary Conditions ---- */

    opts.getScalarValue("dx_cyclic",dx_cyclic,(double)INFINITY);
    opts.getScalarValue("dy_cyclic",dy_cyclic,(double)INFINITY);
    opts.getScalarValue("dz_cyclic",dz_cyclic,(double)INFINITY);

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

    /* ---- FR Element Solution Point / Correction Function Parameters ---- */
// Tris
    opts.getScalarValue("upts_type_tri",upts_type_tri,0);
    opts.getScalarValue(" fpts_type_tri",fpts_type_tri,0);
    opts.getScalarValue("vcjh_scheme_tri",vcjh_scheme_tri,0);
    opts.getScalarValue("c_tri",c_tri,0.);
    opts.getScalarValue("sparse_tri",sparse_tri,0);
// Quads
    opts.getScalarValue("upts_type_quad",upts_type_quad,0);
    opts.getScalarValue("vcjh_scheme_quad",vcjh_scheme_quad,0);
    opts.getScalarValue("eta_quad",eta_quad,0.);
    opts.getScalarValue("sparse_quad",sparse_quad,0);
// Hexs
    opts.getScalarValue("upts_type_hexa",upts_type_hexa,0);
    opts.getScalarValue("vcjh_scheme_hexa",vcjh_scheme_hexa,0);
    opts.getScalarValue("eta_hexa",eta_hexa,0.);
    opts.getScalarValue("sparse_hexa",sparse_hexa,0);
// Tets
    opts.getScalarValue("upts_type_tet",upts_type_tet,0);
    opts.getScalarValue("fpts_type_tet",fpts_type_tet,0);
    opts.getScalarValue("vcjh_scheme_tet",vcjh_scheme_tet,0);
    opts.getScalarValue("c_tet",c_tet,0.);
    opts.getScalarValue("eta_tet",eta_tet,0.);
    opts.getScalarValue("sparse_tet",sparse_tet,0);
// Prisms
    opts.getScalarValue("upts_type_pri_tri",upts_type_pri_tri,0);
    opts.getScalarValue("upts_type_pri_1d",upts_type_pri_1d,0);
    opts.getScalarValue("vcjh_scheme_pri_1d",vcjh_scheme_pri_1d,0);
    opts.getScalarValue("eta_pri",eta_pri,0.);
    opts.getScalarValue("sparse_pri",sparse_pri);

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