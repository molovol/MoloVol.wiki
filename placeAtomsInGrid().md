```c++
void Space::placeAtomsInGrid(const AtomTree& atomtree);
```
This method of the [[Space]] class is part of the volume calculation routine. It iterates over all top-level voxels stored in the ``grid`` vector, previously initialised in [[setGrid()]]. For each voxel, its absolute position is determined and its type is then determined by calling [[determineType()]].

## Process
First, the member ``cart_min`` is accessed via [[getOrigin()]] and saved for later use. This is the positional vector **r**<sub>0</sub> containing the "origin" of the box.

Instances of the [[Voxel]] class do not store their own position due to memory cost. Instead, it is possible to access the position of any voxel in the [[Space]] class via its members. The distance between voxels _r_<sub>max</sub> can be obtained from the bottom-level voxel distance _r_  and the maximum octree depth _d_, stored as ``grid_size`` and ``max_depth`` respectively.

![f-dist]

Using ``n_gridsteps``, obtained in [[setGrid()]], the method iterates over all voxels in all dimensions. The voxel centre position **r**<sub>_x,y,z_</sub> is determined using the integer indices _x_, _y_, and _z_.

[[images/placeAtomsInGrid_f-pos.png]]

In each dimension, half the voxel distance has to be added. This is an offset that results from ``cart_min`` being the positional vector that points to the vertex of the box, whereas the centre position of the voxel is needed.

[[images/placeAtomsInGrid_01.png]]

[f-pos]: https://chart.apis.google.com/chart?cht=tx&chl=\mathbf{r}_{x,y,z}=\mathbf{r}_0+r_{\mathbf{max}}\begin{pmatrix}1/2\\1/2\\1/2\end{pmatrix}+r_{\mathbf{max}}\begin{pmatrix}x\\y\\z\end{pmatrix}
[f-dist]: https://chart.apis.google.com/chart?cht=tx&chl=r_{\mathrm{max}}=r\cdot2^d
