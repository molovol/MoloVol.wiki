This small [[class|List of Classes]] defines individual voxels and subvoxels. Voxels are essentially 3D pixels, cubic in shape. The only information contained within instances of this class is their type in relation to the atoms in the space. Furthermore, every Voxel objects is also an octree, i.e., containing either no or eight children. Positional information about voxels is not stored explicitly, but can be inferred from the corresponding [[Space]] object.

## Top-Level and Bottom-Level Voxels
It makes sense to distinguish between without parent voxel, i.e., top-level voxels, and the smallest subvoxels that any voxel may be broken down to, i.e., bottom-level voxels.

Top-level voxels are stored in a vector within an instance of the [[Space]] class. If during the [[type assignment routine|traverseTree()]] a voxel is determined to be of "mixed" kind, the voxel is [[split|splitVoxel()]] into eigth subvoxels that have half the edge length and are spatially arranged in a 2×2×2 grid, such that they fill out the parent voxel. The eight subvoxels are stored in the `data` member.

This splitting cannot continue indefinitely, nor does it need to for a sufficiently accurate result. Once the subvoxels have hit a maximum tree depth and have thus also hit the minimum edge length (both specified by the user), the "mixed" type becomes forbidden and no more splitting can occur. These are bottom-level voxels. Whether a voxel is split depends on its surroundings so that it is not guaranteed, that every voxel tree will contain bottom-level voxels. They are however implied and it is none often useful to think of them as present.

The bottom-level voxel edge length is the value that determines the resolution of the volume calculation. The maximum tree depth, on the other hand, determines the efficiency of the algorithm. Increasing the tree depth can reduce the number of voxels that need to have a type assigned.

Since the user specifies both the bottom-level voxel edge length _r_ and the maximum tree depth _d_, the top-level voxel's edge length _r_<sub>max</sub> is never explicitly expressed. It can, however, be obtained from the other two inputs.

![f-dist]

## Types
Voxels can be assigned different types, based on their relation to surrounding atoms. In the case of bottom-level voxels only the centre position is relevant.

* `'a'` - Voxel is inside of atom.
* `'e'` - Voxel is outside of atom, i.e., empty.
* `'m'` - Voxel is mixed, i.e., partially inside an atom.

## Public Methods
* [[determineType()]]
* [[isProbeExcluded()]]
* [[isExcludedByPair()]]

## Private Members
```c++
char type
std::vector<Voxel> data
```

[f-dist]: https://chart.apis.google.com/chart?cht=tx&chl=r_{\mathrm{max}}=r\cdot2^d
