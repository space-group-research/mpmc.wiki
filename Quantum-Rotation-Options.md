| **Command** | **Description** |
|:------------|:----------------|
| ` quantum_rotation [on\|off] ` | Enables quantum rotational eigenspectrum calculation. **(default = off)** |
| ` quantum_rotation_hindered [on\|off] ` | Calculates the rotational energy levels using the hindered potential sin<sup>2</sup>θ. **(default = off)** |
| ` quantum_rotation_hindered_barrier [double] ` |  |
| ` quantum_rotation_B [double] ` | Sets the rotational constant. For H<sub>2</sub>, it is 85.35060622 Kelvin. |
| ` quantum_rotation_level_max [int] ` | Number of rotational energy levels to solve for (Equal to (l\_max + 1)<sup>2</sup>). **(default = 36)** |
| ` quantum_rotation_l_max [int] ` | Total angular momentum quantum number. **(default = 5)** |
| ` quantum_rotation_sum [int] ` | Number of rotational energy levels to sum over. **(default = 10)** |
| ` quantum_vibration [on\|off] ` | **(default = off)** |