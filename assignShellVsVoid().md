```c++
void Space::assignShellVsVoid()
```

Method of the [[Space]] class. Iterates through all top level [[voxels|Voxel]] stored in the object instance and calls [[a recursive function|evalRelationToVoxels()]] that evaluates the voxel type. By the end of the function every voxel will have been evaluated in relation to other voxels, so that their type is either 'shell' or 'excluded', or a previously assigned type.