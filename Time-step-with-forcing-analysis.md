# Time step coupling with Homme dynamics plus forcing

Forcing gets coupled to Homme dynamics in the coupled atmosphere model, EAM, in different ways, depending on the namelist parameter `ftype`.   SCREAM/PG2 use `ftype=2`.   In the DCMIP dynamical core tests, forcing gets coupled to dynamics in a hard-coded manner that's different than the SCREAM/PG2 configuration.   In short, with Scream/PG2, "physics" are computed after dynamics; with DCMIP, "physics" forcing is applied before dynamics.

## EAM/PG2

```
  Atm step N (AtmosphereProcessGroup::run_sequential):

    sc_import           — updates surface coupler-imported fields
                          (does not touch T_mid, horiz_winds, tracers)

    HommeDynamics::run_impl(dt):
      homme_pre_process:
          FT_phys currently holds T_prev  ← written at end of step N-1's homme_post_process
          T_mid   currently holds T_now   ← written at end of step N-1's physics
          FT_phys := (T_mid − FT_phys) / dt   ≡ (T_after_phys_N-1 − T_after_dyn_N-1) / dt
                                                ─ the physics-induced tendency from step N-1
          p2d_remap FT/FM/FQ → GLL
          [ftype=0 branch skipped for pg2]

      nsplit × prim_run_subcycle_c   ← consumes FT/FM/FQ (adjustment=true) and advances dynamics

      homme_post_process:
          d2p_remap GLL → pg2
          Convert VTheta_dp → T; write into T_mid                ← T_after_dyn_N
          Also stash that same T into FT_phys (T_prev slot)      ← :756-757

    physics group (mac_aero_mic, rrtmgp):        ← runs ONCE
          Reads T_mid = T_after_dyn_N
          Writes T_mid in place = T_after_phys_N
          FT_phys is untouched; it still holds T_after_dyn_N

    sc_export         — packs T_mid, horiz_winds, tracers, precip, fluxes
                        into the a2x arrays for the coupler

  Then step N+1 starts, and homme_pre_process computes FT = (T_after_phys_N − T_after_dyn_N)/dt. That is the same physics call that ran in step N — its effect is just
  applied to dynamics one atm step later.
```

## DCMIP 2016 Test 1

This test is a dynamics + forcing idealized test case; atmosphere-only, no topography, non-hydrostatic dynamics plus the Reed-Jablonowski "simple physics" package where all water vapor above the saturation point is immediately condensed to rain.  It provides an example of how forcing can be coupled to dynamics.


### Call tree

Claude produced the call tree, below.  The main time step driver is still on the Fortran side.  The Fortran-C bridging is only necessary because simple physics exists only in the Fortran (it hasn't been ported to C++/Kokkos yet).  These bridges could be replaced with nanobind hooks to python or, if the forcing comes from C++/Kokkos, some of the calls below can be removed.  

```
prim_main   (Fortran top-level)                            prim_main.F90:258
└── while (tl%nstep < nextOutputStep):
    └── prim_run_subcycle (Fortran wrapper)                 prim_driver_mod.F90 (theta-l_kokkos)
        ├── [test_with_forcing == true]
        │   ├── compute_test_forcing_f                      prim_driver_mod.F90:495
        │   │   └── dcmip2016_test1_forcing (etc.)          dcmip16_wrapper.F90:440
        │   │       → fill elem%derived%FM/FT/FQ            dcmip16_wrapper.F90:569-584
        │   └── push_forcing_to_c        (F → C sync)       prim_driver_mod.F90:497
        │       → cxx_f90_interface_theta.cpp:568
        └── call prim_run_subcycle_c    (F → C bridge)      prim_driver_mod.F90:505
            └── prim_run_subcycle_c                         prim_driver.cpp:60
                │                                           (extern "C" entry)
                └── [independent_time_steps == false]
                    ├── apply_cam_forcing(dt_remap)          prim_driver.cpp:123
                    │   ├── ff.tracers_forcing                ForcingFunctor.hpp:259
                    │   └── ff.states_forcing                 ForcingFunctor.hpp:204
                    ├── loop rsplit ×
                    │   └── prim_step                        prim_step.cpp:68
                    │       ├── set_tracer_transport_derived_values   prim_step.cpp:81
                    │       ├── loop dt_tracer_factor ×
                    │       │   └── prim_advance_exp          prim_advance_exp.cpp:34
                    │       │       ├── ttype{5,9,10}_timestep
                    │       │       │   ├── CaarFunctor::run (×N)      CaarFunctorImpl.hpp:374
                    │       │       │   ├── DirkFunctor::run (IMEX)    DirkFunctor.hpp
                    │       │       │   └── LimiterFunctor::run (t9)   LimiterFunctor.hpp
                    │       │       └── HyperviscosityFunctor::run     HyperviscosityFunctorImpl_def.hpp:252
                    │       └── prim_advec_tracers_remap      prim_advec_tracers_remap.cpp:40
                    │           └── prim_advec_tracers_remap_RK2       prim_advec_tracers_remap.cpp:50
                    │               └── EulerStepFunctor::euler_step (×3)   EulerStepFunctorImpl.hpp:613
                    ├── vertical_remap (once, dt*rsplit)      prim_driver.cpp:154 → vertical_remap.cpp:17
                    │   └── VerticalRemapManager::run_remap   VerticalRemapManager.cpp:129
                    │       └── RemapFunctor<nonzero_rsplit>::run_remap   RemapFunctor.hpp:458
                    └── update_q                              prim_driver.cpp:161
```