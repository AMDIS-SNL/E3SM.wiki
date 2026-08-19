Basic structure of the ROL objective computation for training:
| ROL Objective                                                | Primal             | Forward Derivative | Adjoint Derivative | Python Hook        |
| :---                                                         | :---:              | :---:              | :---:              | :---:              |
| Loop over data points                                        |                    |                    |                    |                    |
| &nbsp; Load IC                                               |                    |                    |                    |                    |
| &nbsp; Load FC                                               |                    |                    |                    |                    |
| &nbsp; Integrate from IC to FC                               | :white_check_mark: |                    |                    |                    |
| &nbsp;  Evaluate and accumulate loss                         |                    |                    |                    |                    |

Structure of the HOMMEXX time integration loop (very incomplete):
| Integrate from IC to FC                                      | Primal             | Forward Derivative | Adjoint Derivative | Python Hook        |
| :---                                                         | :---:              | :---:              | :---:              | :---:              |
| Loop over time steps (`prim_main`)                           | :white_check_mark: |                    |                    |                    |
| &nbsp; Loop over subcycles (`prim_main`)                     | :white_check_mark: |                    |                    |                    |
| &nbsp;&nbsp; `prim_run_subcycle`                             | :white_check_mark: |                    |                    |                    |
| &nbsp;&nbsp;&nbsp; `prim_run_subcycle_c`                     | :white_check_mark: |                    |                    |                    |
| &nbsp;&nbsp;&nbsp;&nbsp; tracers_levels?                     | :white_check_mark: |                    |                    |                    |
| &nbsp;&nbsp;&nbsp;&nbsp; cam_forcing?                        | :white_check_mark: |                    |                    |                    |
| &nbsp;&nbsp;&nbsp;&nbsp; `prim_step`                         | :white_check_mark: |                    |                    |                    |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; `prim_advance_exp`            | :white_check_mark: |                    |                    |                    |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; `ttype?_imex_timestep`  | :white_check_mark: |                    |                    |                    |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; `CaarFunctor`     | :white_check_mark: | :white_check_mark: | :white_check_mark: |                    |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; `DirkFunctor`     | :white_check_mark: | :white_check_mark: | :white_check_mark: |                    |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; `HybridVCoord`?   | :white_check_mark: |                    |                    |                    |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; `LimiterFunctor`? | :white_check_mark: |                    |                    |                    |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; `HyperViscosityFunctor` | :white_check_mark: |                    |                    |                    |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; tracers?                      | :white_check_mark: |                    |                    |                    |
| &nbsp;&nbsp;&nbsp;&nbsp; vertical remap?                     | :white_check_mark: |                    |                    |                    |

Questions:
1. Do we need to do anything with tracers, forcing, remap, `HybridVCoord`, or `LimiteFunctor`? Or is there a version of a problem where we don't need these?
2. Where does the neural network plug into this?
