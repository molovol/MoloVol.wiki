```c++
bool Voxel::isProbeExcluded(const Atom& atom, const std::array<double,3>& vxl_pos, const double& r_probe);
```

This method is part of the [[type assignment routine|traverseTree()]]. It checks whether a voxel is inaccessible by a spherical probe. The radius of the probe is specified by the user. The method checks whether the probe is excluded from the voxel by [[pairs|isExcludedByPair()]], triples, or quadruples of atoms <sup>[[To be implemented|https://github.com/jmaglic/MoloVol/issues/4]]</sup>. If so, the type of the voxel is changed to 'x' and ``true`` is returned. Otherwise, the method returns ``false``.

## Process

A voxel can be made inaccessible by being in the vicinity of multiple atoms. A single atom does not hinder a spherical probe. Only when at least two atoms are close enough to make it impossible for a probe to pass between them, can a voxel become inaccessible. This is shown in the image below for a simple case of two atoms.

[[images/isProbeExcluded_01.png]]

In the image, two probe positions are marked by the letter P. These show the position that the probes can maximally protrude into the space between the atoms. The probes themselves are only a helpful way to understand which parts of the space are accessible and which are not. They have, however, no fixed position.

The circle arcs show the radius of the probes. The position of the atoms, their radii, and the radius of the probe fully determine what space is inaccessible by the probe.

In order to simplify subsequent calculations, the position of the [[Atom]] object ``atom`` is set as the origin. Afterwards, the method loops over all neigbour atoms of ``atom``, which have previously been saved with [[linkAtomsToAdjacentAtoms()]]. For each pair of atoms the method [[isExcludedByPair()]] is queried, to determine whether to change the voxel type.

The routines for triples and quadruples have yet to be implemented.
