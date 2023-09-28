This is the structure of the DHLLDV project. The lowest levels (Framework and Utils) are pure Python code. The classes (Slurry, Pipe, Pump, Driver, Pipeline) also require scikit.optimize. The top level is the viewer, that also depends on the Bokeh visualization framework and Openpyxl to read/write Excel files.

```mermaid
classDiagram

    note for DHLLDV_Viewer "Python, Scipy, Bokeh, Openpyxl"
    DHLLDV_Viewer --> Pipeline : Python, Scipy.optimize, SI Units
    Pipeline --> Pipe
    Pipeline --> Slurry
    Pipeline --> Pump
    Slurry --> DHLLDV_framework : Pure Python, SI Units
    Slurry --> DHLLDV_Utils
    Pump --> DHLLDV_Utils
    Pump --> Driver
    Driver --> DHLLDV_Utils
    DHLLDV_framework --> homogeneous
    DHLLDV_framework --> heterogeneous
    DHLLDV_framework --> stratified
    homogeneous --> DHLLDV_constants
    heterogeneous --> DHLLDV_constants
    stratified --> DHLLDV_constants

    class DHLLDV_Viewer{
        SlurryTab
        PipelineTab
        unit_conv
        open_from_excel()
        write_to_excel()
    }

    class Pipeline{
        name
        pipe_list
        slurry
        calc_system_head()
        qimin()
        find_operating_point()
        hydraulic_gradient()
    }
    
    class Pump{
        name
        speed
        impeller
        suction_dia
        discharge_dia
        design_QH_curve
        design_QP_curve
        avail_power
        limited
        driver
        slurry
        efficiency(Q)
        power_required(Q, n)
        power_available(n)
        find_curve_limited_speed(Q)
        point(self, Q)
    }

    class Driver{
        name
        design_power_curve
        power(speed)
    }

    class Pipe{
        name
        Dp
        length
        total_K
        elev_change
        flow(vls)
        velocity(Q)
    }

    class Slurry{
        name
        Dp
        D50
        fluid
        Cv
        epsilon
        rhos
        rhoi
        generate_GSD(d15_ratio, d85_ratio)
        il(vls)
        im(vls)
        Erhg(vls)
        generate_Erhg_curves()
        generate_im_curves()
        generate_LDV_curves()
    }

    class DHLLDV_framework{
        alpha_xi
        use_sf
        use_sqrtcx
        Cvs_Erhg()
        Cvs_regime()
        LDV()
        slip_ratio()
        Cvs_from_Cvt()
        Cvt_Erhg()
        Cvt_regime()
        Erhg_graded()
    }  

    class homogeneous{
        pipe_reynolds_number()
        swamee_jain_ff()
        fluid_pressure_loss()
        fluid_head_loss()
        Erhg()
        homogeneous_pressure_loss()
        homogeneous_head_loss()
    }

    class heterogeneous{
        Acv
        kvK
        vt_ruby()
        Shr()
        Srs()
        Erhg
        heterogeneous_pressure_loss()
        heterogeneous_head_loss()
    }

    class stratified{
        fb_pressure_loss()
        fb_head_loss()
        fb_Erhg()
        Erhg()
        sliding_bed_head_loss()
        sliding_bed_pressure_loss()
    }

    class DHLLDV_Utils{
        interpDict()
    }

    class DHLLDV_constants{
        steel_roughness
        musf
        water_density
        water_viscosity
    }
```