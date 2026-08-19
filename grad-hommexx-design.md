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

Comments:
- We talked about wrapping these components into python and calling them through DIMSWE (sp?).  That will likely require some refactoring to create clean interfaces that can be wrapped into python.
- Regardless, we need to start building the adjoint time integrator.  Eric suggests the following incremental course of action that allows for testing at each stage:
  1. Re-verify we can instantiate the code with a Fad scalar type to do a global forward sensitivity
  2. Create a duplicate time integration hierarchy that does the forward sensitivity without using Fad as the global scalar type.
  3. Incrementally replace components that use the Jacobian-vector product implementation as they come online.
  4. Create a FIFO data structure for storing state variables.
  5. Modify the forward integration to push states into the FIFO and modify the forward sensitivity integrator to pull them back out.  The structure of this will be do a full forward integration followed by a full sensitivity integration.  At this point, we will have a structure that mirrors the adjoint integration infrastructure but goes forward in time and should provide identical results to the initial version using a global Fad scalar type.
  6. Create the adjoint time integration hierarchy that goes backwards (not sure how we can independently test this is correct).
  7. Create a stack data structure for storing state variables.
  8. Modify the forward integration to push states into the stack and pop them out in the adjoint integrator.
