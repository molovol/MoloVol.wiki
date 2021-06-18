```c++
void Space::assignAtomVsCore()
```

Method of the [[Space]] class. Iterates through all top level voxels stored in the object instance and calls [[a recursive function|evalRelationToAtoms()]] that evaluates the [[voxel|Voxel]] type. By the end of the function every voxel will have been evaluated in relation to all atoms, so that their type is either 'atom', 'probe core', or undefined.