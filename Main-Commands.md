| **Command**                                    | **Description**                                                                                   |
|:-----------------------------------------------|:--------------------------------------------------------------------------------------------------|
| ` cuda [on\|off] `                        | Turns on/off nVIDIA CUDA **(default = off)**                                                      |
| ` preset_seeds [int] [int] [int] [int] ` | Initialize the random number generator using the specified seed values.                         |
| ` seed `                                 | **DEPRECATED**                                                                                    |
| ` numsteps [double] `                    | Total number of steps (moves) for Monte Carlo simulations.                                      |
| ` corrtime [double] `                    | Sets the correlation time in steps. Each corrtime averages and trajectory outputs are produced. |
| `temperature [double]` | Sets the initial temperature |
| `pressure [double]` | Sets the initial pressure for NPT and uVT simulations. In uVT the pressure is converted to a fugacity via fugacity function or assuming ideal gas limit (P==f) |

## Monte Carlo Options ##

| **Command** | **Description** |
|:------------|:----------------|
| ` move_factor [double] ` | Scale factor for translational moves in a fraction of the simulation box. **(default = 1.0)** |
| ` rot_factor [double] ` | Scale factor for rotational moves in a fraction of a complete rotation. **(default = 1.0)** |
| ` insert_probability [double] ` | In a uVT simulation, the probability to randomly choose an insert or delete move. **(default = 0.0)** |
| ` volume_probability [double] ` | In a NPT simulation, the probability to randomly choose a volume change move. **(default = 0.0)** |
| ` volume_change_factor [double] ` | In a NPT simulation, the scale factor for the change of cell parameters in a fraction of the current cell parameters. **(default = 0.25)** |
| ` adiabatic_probability [double] ` | ??? **(default = 0.0)** |
| ` spinflip_probability [double] ` | ??? **(default = 0.0)** |
| ` gwp_probability [double] ` | ??? **(default = 0.0)** |

## Choosing specific ensembles ##
` ensemble [ENSEMBLE] `

| **Ensemble**            | **Description**                                                                      |
|:-----------------------|:-------------------------------------------------------------------------------------|
| ` npt `          | Monte Carlo simulation in the isobaric-isothermal ensemble                         |
| ` nve `          | Monte Carlo simulation in the micro-canonical ensemble                             |
| ` nvt `          | Monte Carlo simulation in the canonical ensemble                                   |
| ` uvt `          | Monte Carlo simulation in the grand canonical ensemble                             |
| ` surf `         | Generate potential energy surface for some specified orientation                   |
| ` surf_fit `     | Perform surface fitting via simulated annealing over parameter space               |
| ` total_energy ` | Calculate the single-point energy for a given system                               |
| ` replay `       | Recalculate observables over a set of configurations read from an input trajectory |

## NVE Options ##

| **Command**            | **Description**                          |
|:-----------------------|:-----------------------------------------|
| ` total_energy ` | Sets total energy for NVE Monte Carlo. |

## uVT Options ##

| **Command**                                                    | **Description**                                                                                                                        |
|:---------------------------------------------------------------|:---------------------------------------------------------------------------------------------------------------------------------------|
| ` pressure `                                             | Sets the initial pressure for NPT and [[uVT](uVT.md)] simulations. In uVT the pressure is converted to a fugacity via fugacity function or assuming ideal gas limit (P==f)                                                        |
| ` h2_fugacity [on\|off] `                                 | Used for converting pressure to fugacity of H2 uVT simulations. (Zhou/Shaw/BACK depending on state point) **(default = off)**          |
| ` co2_fugacity [on\|off] `                                | Used for converting pressure to fugacity of CO2 uVT simulations. (Peng-Robinson) **(default = off)**                                   |
| ` ch4_fugacity [on\|off] `                                | Used for converting pressure to fugacity of CH4 uVT simulations. (Peng-Robinson/BACK depending on state point) **(default = off)**     |
| ` n2_fugacity [on\|off] `                                 | Used for converting pressure to fugacity of N2 uVT simulations. (Zhou/Peng-Robinson/BACK depending on state point) **(default = off)** |
| ` user_fugacities [double] ([double]) ([double]) (...) ` | Specifies the fugacities for species in insert\_input. Accepts up to eight arguments. _(Limited by tokens read in input.c)_           |
| ` cavity_bias [on\|off] `                                 | Use cavity bias for insertions in uvt Monte Carlo. **(default = off)**                                                                 |
| ` cavity_grid [double] `                                 | ???                                                                                                                                  |
| ` cavity_radius [double] `                               | ???                                                                                                                                  |

## Replay Options ##

| **Command**                         | **Description**                                                                             |
|:------------------------------------|:--------------------------------------------------------------------------------------------|
| ` calc_pressure [on\|off] `    | Perform Frenkel pressure calculation over the uvt/nvt input trajectory. **(default = off)** |
| ` calc_pressure_dv [double] ` | Size of volume moves to perform in the pressure calculation.                              |

## Basis Vectors ##

| **Command** | **Description** |
|:------------|:----------------|
| `basis1 [double] [double] [double]` | Specifies the basis vector's x-, y- and z- components |
| `basis2 [double] [double] [double]` | Specifies the basis vector's x-, y- and z- components |
| `basis3 [double] [double] [double]` | Specifies the basis vector's x-, y- and z- components |
| `carbasis [double] [double] [double] [double] [double] [double]` | Specifies the .car style a,b,c,alpha,beta,gamma of the unit-cell |

## Miscellaneous Options ##

| **Command** | **Description** |
|:------------|:----------------|
| ` free_volume [double] ` | Used for statistics calculations in MOF sorption simulations. |
| ` independent_particle [on\|off] ` | Treats each atom as an independent particle. Assigns unique molecule\_id to each atom. **(default = off)** |
