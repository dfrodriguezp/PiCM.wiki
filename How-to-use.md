## The JSON file

A JSON file with all the necessary input parameters is needed to perform a simulation. Here, each of these parameters is explained.

```json
{
    "N": 1000,
    "steps": 100,
    "grid_size": [
        64,
        64
    ],
    "ss_frequency": 10,
    "dt": 0.05,
    "sys_length": [
        64,
        64
    ],
    "output": "path/to/results",
    "sample": "path/to/sample/sample.dat",
    "results": [
        "space",
        "velocities",
        "phase_space",
        "electric_potential",
        "electric_field",
        "charge_density"
    ],
    "Bfield": [
        0.0,
        0.0,
        0.0
    ]
}
```

* `N`: total number of particles of the system. It must be an integer and it must match the number of rows in the sample file. Default value is `None`. It must be provided.

* `grid_size`: number of grid points in the *x* and *y* dimensions. It must be a list with exactly two integers. Default value is `[16, 16]`.

* `sys_length`: length of the system in the *x* and *y* dimensiones. It must be a list with exactly two floats. Default value is `[1.0, 1.0]`.

* `steps`: total number time steps for the simulation. It must be an integer. Default value is `50`.

* `dt`: time step. It must be a float. Default value is `0.1`.

* `ss_frequency`: snapshot frequency. It sets the frequency with which the simulation data is saved. For instance, a value of 10 means that each 10 time steps, data of the simulation is saved. It must be an integer. Default value is `10`.

* `Bfield`: constant external magnetic field. It must be a list with three floats. Default value is `[0.0, 0.0, 0.0]`.

* `output`: path to the folder where the simulation data shall be saved. It must be a string. Default value is a folder named `"data"`.

* `sample`: path to the sample file. It must be a string. Default value is `None`. It must be provided.

* `results`: simulation data to be saved for each writing step aside from energy. It must be a list of strings. It is an empty list by default. The options are:
  * `"space"`: saves positions for all mobile particles.
  * `"velocities"`: saves velocities for all mobile particles.
  * `"electric_potential"`: saves electric potential for all grid points.
  * `"electric_field"`: saves electric field components for all grid points.
  * `"charge_density"`: saves charge density for all grid points.