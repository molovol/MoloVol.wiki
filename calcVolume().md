```c++
CalcReportBundle Model::calcVolume()
```

Method of the [[Model]] class. After calling this function, each [[voxel|Voxel]] stored inside the [[Space]] object stored inside Model will have been assigned a type. This function calls the [[type assignment algorithm|assignTypeInGrid()]] inside the Space class and tallies up all voxels to determine all required volume values.

## Implementation

The [[type assignment algorithm|assignTypeInGrid()]] inside the Space class is called. Afterwards each voxel will have been assigned a type. Then the volumes are computed and returned as part of [[CalcReportBundle]].

## [[Error codes|Error Codes]]
* 201