This is a record of the compile-time settings used for SO-WISE (gyre configuration), i.e. those modifications in the `code` folder. It will also serve as a record of the development process.

We are comparing a B-SOSE setup (circa 2018) with [ECCOv4](https://github.com/ECCO-GROUP/ECCO-v4-Configurations/tree/master/ECCOv4%20Release%204) and [WFRIS](https://github.com/knaughten/UaMITgcm/tree/master/example/WSFRIS_999/mitgcm_run). 

# Initial configuration details
Below, 'x' indicates that the SO-WISE model setup differs from either ECCO or WFRIS. 

### File: `AUTODIFF_OPTIONS.h`
Appears to be the same as the ECCO configuration, using tape settings optimised by Gael Forget

### File: `CPP_OPTIONS.h`
|Option                    |Status       |Flag       |ECCO   |WFRIS | Note   |
|--------------------------|-------------|-----------|-------|-------|-------|
| Shortwave heating               | On       | `#define SHORTWAVE_HEATING`                    | | | |
| Geothermal heating              | Off      |  `#undef ALLOW_GEOTHERMAL_FLUX`                | | | Minor, may add later |
| Hydrostatic code                | On       |  `#define INCLUDE_PHIHYD_CALCULATION_CODE`     | | | |
| Convection subroutine           | On       |  `#define INCLUDE_CONVECT_CALL`                | | | |
| Diffusivity subroutine          | On       |  `#define INCLUDE_CALC_DIFFUSIVITY_CALL`       | | | |
| Use 3D vertical diffusivity     | On      |  `#define ALLOW_3D_DIFFKR`                      | |X| Defined in ECCO |
| Implicit vertical advection     | On       |  `#define INCLUDE_IMPLVERTADV_CODE`            | | | |
| Adams-Bashforth 3rd order code  | On       |  `#undef ALLOW_ADAMSBASHFORTH_3`              |X| | Not defined in WFRIS |
| Non-hydrostatic mode            | Off      |  `#undef ALLOW_NONHYDROSTATIC`                 | | | |
| Frictional heating              | Off      |  `#undef ALLOW_FRICTION_HEATING`               | | | |
| Allow source/sink in interior   | Off      |  `#undef ALLOW_ADDFLUID`                       | | | |
| Atmospheric loading             | On       |  `#define ATMOSPHERIC_LOADING`                 | | | ECCO also uses `#define ALLOW_IB_CORR`  | 
| **Vertical coordinate, free surface, and freshwater**  | | | | | Important for sea level rise?|     
| Balance surface forcing fluxes  | Off      |  `#undef ALLOW_BALANCE_FLUXES`                 |X|X| |
| Balance surface forcing relaxation | Off      |  `#undef ALLOW_BALANCE_RELAX`               |X| | |
| Exact conservation of fluid     | On      |  `#define EXACT_CONSERV`                        | | | |
| Non-linear free surface         | On      |  `#define NONLIN_FRSURF`                   |X|X| |
| **Implicit solver routines**
| Kinner solver                   | On      |  `#define SOLVE_DIAGONAL_KINNER`                |X| | Suitable for AD|

Below this line in the file there are other flags mostly for backwards compatibility. We don't need them here.

### File: `CPP_EEOPTIONS.h`
Here we'll stick with the SOSE (2018) file for starters. 

### File: `CTRL_OPTIONS.h`
|Option                                      |Status       |Flag                                         |Note   |
|--------------------------                  |-------------|-----------                                  |-------|
| Non-dimensional control I/O                | Off         | `#undef ALLOW_NONDIMENSIONAL_CONTROL_IO`    | Differs from ECCO approach    |
| Exclude control pack                       | On          | `#define EXCLUDE_CTRL_PACK`                 | Differs from ECCO approach    |
| Use pkg/ctrl correlation operator (3D)     | Off         | `#undef ALLOW_SMOOTH_CORREL3D`              | Differs from ECCO approach    |
| Use pkg/ctrl correlation operator (2D)     | Off         | `#undef ALLOW_SMOOTH_CORREL2D`              | Differs from ECCO approach    |
| Impose bounds on controls                  | Off         | `#undef ALLOW_ADCTRLBOUND`                  | Differs from ECCO approach    |
| Rotate controls                            | Off         | `#undef ALLOW_ROTATE_UV_CONTROLS`           | Differs from ECCO; probably not needed    |

### File: `ECCO_OPTIONS.h`
|Option                                      |Status       |Flag                                         |Note   |
|--------------------------                  |-------------|-----------                                  |-------|
| More flexible gencost                      | On          | `#define ALLOW_GENCOST_FREEFORM`            | Differs from ECCO approach (use w/caution)   |
| Include global mean steric sea level correction in etanFull  | Off          | `#undef ALLOW_PSBAR_STERIC`, `#undef ALLOW_SHALLOW_ALTIMETRY`, `#undef ALLOW_HIGHLAT_ALTIMETRY`            | Differs from ECCO approach  |
| Assume single files are climatologies      | On          | `#define COST_GENERIC_ASSUME_CYCLIC`        | Differs from ECCO approach    |
| To compute global mean cost                | Off         | `#define ALLOW_GENCOST_1D`                  | Differs from ECCO approach    |

### File: `EXF_OPTIONS.h`
|Option                        |Status       |Flag                                       |ECCO   |WFRIS  |Note               |
|--------------------------    |-------------|-----------                                |----   |-----  |----               |
| Large & Yeager bulk formulae | Off         | `#define ALLOW_BULK_LARGEYEAGER04`        |       |X      |Differs from WFRIS |
| Salt flux                    | Off         | `#undef  ALLOW_SALTFLX`                   |X      |       |Differs from ECCO  |

### File: `GGL90_OPTIONS.h`
Since WFRIS999 uses KPP, here we only compare with ECCO
|Option                    |Status       |Flag       |Note   |
|--------------------------|-------------|-----------|-------|
| Horizontal diffusion of TKE            | Off       | `#undef ALLOW_GGL90_HORIZDIFF`                  | Same as default    |
| Horizontal averaging enabled           | On        | `#define ALLOW_GGL90_SMOOTH`                    | Same as ECCO       |
 
### File: `OBCS_OPTIONS.h`
Since ECCO does not use OBCS, here we only compare with WFRIS
|Option                    |Status       |Flag       |Note   |
|--------------------------|-------------|-----------|-------|
| Individual open boundaries                           | On        | North, east, and west all enabled   |                           |
| Sponge layer treatment of sea ice variables          | Off       | `#undef ALLOW_OBCS_SEAICE_SPONGE`   | Defined in WFRIS999       |
| Balance barotropic velocity                          | Off       | `#undef ALLOW_OBCS_BALANCE`         | Defined in WFRIS999       |
| **Old UVICE approach**                              
| Avoid sea ice convergence                            | Off       | `#undef OBCS_SEAICE_AVOID_CONVERGENCE` | Not defined in WFRIS999       |
| Smooth edge-perpendicular component of sea ice vel   | Off       | `#undef OBCS_SEAICE_SMOOTH_UVICE_PERP` | Defined in WFRIS999           |
| Smooth edge-parallel component of sea ice vel        | Off       | `#undef OBCS_SEAICE_SMOOTH_UVICE_PAR`  | Not defined in WFRIS999       |

### File: `SEAICE_OPTIONS.h`
Fluxes are computed by EXF and then modified by the seaice package. 
|Option                    |Status       |Flag                              |Note               |
|--------------------------|-------------|-----------                       |----               |
| EVP code                 | Off         | `#undef SEAICE_ALLOW_EVP`        |                   |
| Clipvels                 | On          | `#define SEAICE_ALLOW_CLIPVELS`  |Same as ECCO       |
| Free drift code          | On          | `#define SEAICE_ALLOW_FREEDRIFT` |Same as ECCO       |

Note that JPL has been implementing the sea ice adjoint. They've made some progress, but it's still not working yet.  

### File: `tamc.h`
Adjoint optimisation (currently using ECCO default values)





