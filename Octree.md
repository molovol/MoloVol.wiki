> An octree is a tree data structure in which each internal node has exactly eight children.
(see the [wikipedia](https://en.wikipedia.org/wiki/Octree) article for more information)

In the program MoloVol, the octree is used to improve the efficiency of the analysis of the voxel-based 3D space.

# Why using an octree
The program MoloVol analyzes space divided into cubic [voxels](https://github.com/jmaglic/MoloVol/wiki/Voxel).

The voxels are arranged on a 3D grid with a chosen grid step size. Decreasing the grid step size increases the resolution of the space analyzed and increases the accuracy of the calculated volumes and surface areas.

However, the number of voxels increases at the rate of the cube of the resolution increase (e.g. dividing the grid step size by 2 will multiply the number of voxels by 8), and so does the calculation time as each voxel type needs to be identified and analyzed.

Is is inefficient to check every single voxel as many groups of close voxels will have the same type. 

# How is the octree concept used in MoloVol
Rather than dividing the space into voxels of the same size, the space is divided in large voxels that are subdivided into eight children voxels if necessary and so on until the last grand-children voxels have the size of the grid step.

Dividing the space in such an octree of voxels considerably reduces the number of voxels to be analyzed, even when using a very small grid step for high resolution analysis.

In the MoloVol GUI, the user can choose the octree level (names "**Maximum tree depth**") which will lead to a largest voxel size equal to `grid_step_size * 2^octree_level`

# Example

To illustrate the concept, the figure below shows the equivalent in 2D with a quadtree of pixels instead of an octree of voxels. There are 6 atoms with a radius of 1.5 A, the grid step size is 0.1 A and the quadtree level is 5.

In this simple case, the algorithm would check the largest pixel level to determine whether the pixel is completely inside any atom, completely outside of all atoms, or partly inside and outside. In the last case, the pixel would be divided in four pixels of half length and continue until pixels of length 0.1 A are analyzed.

<img src="https://user-images.githubusercontent.com/65511614/100461141-a2ed8680-30c8-11eb-8835-f39271e3d3c1.png" width="513"> <img src="https://user-images.githubusercontent.com/65511614/100461143-a4b74a00-30c8-11eb-8eb4-21720b2f3fb0.png" width="513">

If the quadtree level was set to 0 (i.e. no quadtree), there would be 12288 pixels to analyze (96*128).

With the level 5 quadtree presented, there are a total of 1712 pixels analyzed which is 7 times more efficient than for level 0.

(detailed pixel numbers: 12 at level 5, 44 at level 4, 116 at level 3, 228 at level 2, 432 at level 1, and 880 at level 0)

Of course, the efficiency increase is expected to be higher in 3D with an octree than in 2D with a quadtree since each additional octree level would lead to up to 8 times fewer voxels to analyzed (as opposed to the 4 times fewer pixels with a quadtree). 

# Optimal octree level

Interestingly, in the example above, a level 4 quadtree would have led to 4 more pixels at level 4 but no pixel at level 5 which means a total of 1704 pixels to analyze. Technically, the level 4 quadtree would have been more efficient than the level 5 illustrated above. 

The difference between level 4 and 5 is negligible but this shows that for a given structure and set of parameters, there is an optimal quadtree level (same for octree level in 3D). This means that it is useless to use an extremely large octree level in MoloVol. 

Considering the typical size of atoms and potential voids present in molecules, the optimal octree level with a given grid step size would lead to a largest voxel side length of 2-6 A (e.g. with a grid step size of 0.1 A, the optimal octree level would likely be 5 or 6 depending on the structure). Accordingly, by default in MoloVol, the grid step size is set to 0.1 A and the octree level to 5. These parameters should provide results with a good resolution in a decent calculation time.