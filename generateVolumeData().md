```c++
CalcReportBundle Model::generateVolumeData()
```
Method of the [[Model]] class. It makes preparations for the type assignment algorithm, then calls the type assignment. It returns a structure containing the volume data and user options.

## Implementation

Before beginning the type assignment algorithm, a few preparations are done:

* If the user has selected to analyze a unit cell, then the [[structure data is processed|processUnitCell]] now.
* A list of [[atoms|Atom]] that will be taken into account is [[generated and stored|setAtomListForCalculation()]]. This list differs from the input structure if the user has unselected any atoms, or if they have selected to analyze a unit cell.
* A [[Space]] object is [[generated and stored|defineCell()]] in order to provide a cuboid cell, large enough to contain all atoms. The size of the cell is determined based on the position of the atoms.
* A [[chemical formula is generated|generateChemicalFormula()]] based on the atoms that are included in the calculation.

Once all preparations are done, the [[type assignment algorithm is started|calcVolume()]] and a [[CalcReportBundle]] is returned.