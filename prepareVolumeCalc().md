```c++
void Model::prepareVolumeCalc();
```

Method of the [[Model]] class. Makes preparations for the [[volume calculation|generateVolumeData()]].

## Implementation

* If the user has selected to analyze a unit cell, then the [[structure data is processed|processUnitCell]] now.
* A list of [[atoms|Atom]] that will be taken into account is [[generated and stored|setAtomListForCalculation()]]. This list differs from the input structure if the user has unselected any atoms, or if they have selected to analyze a unit cell.
* A [[Space]] object is [[generated and stored|defineCell()]] in order to provide a cuboid cell, large enough to contain all atoms. The size of the cell is determined based on the position of the atoms.
* A [[chemical formula is generated|generateChemicalFormula()]] based on the atoms that are included in the calculation.

## [[Error codes]]
* 201