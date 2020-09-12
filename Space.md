Objects of this class define a "box" or "cell" that contains a grid of voxels. All top level voxels are stored within this object along with all necessary information to access them.

## Constructor
```c++
Space(std::vector<Atom>& atoms, const double& bottom_level_voxel_dist, const int& depth)
```
The constructor is a wrapper function that calls [[setBoundaries]]() and [[setGrid]](). This first defines the size of the box containing all atoms, then populates the box with the appropriate number of voxels. The box size is given by ``cart_min`` and ``cart_max`` and the voxels are stored in ``grid``.
## Private Methods
`void Space::setBoundaries(const std::vector<Atom>&)`
[[setBoundaries]]
## Private Members
```c++
std::array<double,3> cart_min
std::array<double,3> cart_max
std::vector<Voxel> grid
```
