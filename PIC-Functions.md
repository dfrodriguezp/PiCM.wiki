In the `cycle.py` module are implemented the following functions:

`density()`: returns the charge density on each node of the system.

`potential()`: returns the electric potential on each node of the system.

`field_n()`: returns the electric field components x, y, and z on each node of the system.

`field_p()`: returns the electric field components x, y, and z acting on each particle.

`boris()`: performs the Boris algorithm on the velocities of the particles.

`update()`: updates the velocity and positions of the particles.

`outphase()`: performs the leapfrog scheme on the velocities.


## Density function
```python
def density(NGx, NGy, dx, dy, hx, hy, currentNodesX, currentNodesY, nxtX, nxtY, indexesInNode, charges):
```
### Parameters:
Parameter | Description | Type
--- | --- | ---
`NGx, NGy` | Grid size of the system | `int, int`
`dx, dy` | Cell size | `float, float`
`hx, hy` | Particles coordinates on each node | `float, float`
`currentNodesX, currentNodesY` | Origin node for each cell | `numpy.ndarray (N,), numpy.ndarray (N,)`
`nxtX, nxtY` | Neighbor nodes of each origin node | `numpy.ndarray (N,), numpy.ndarray (N,)`
`indexesInNode` | Particles indexes for each origin node | `numpy.ndarray (NGx * NGy,)`
`charges` | Electric charge of each particle | `numpy.ndarray (N,)`