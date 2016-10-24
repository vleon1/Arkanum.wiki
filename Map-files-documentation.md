The Arcanum map format is relatively complex, every map created with WorldEd will start with two file:
1. map.prp - I assume it stands for map properties, because that is generally what it contains
2. terrain.tdf - I assume that tdf stands for **T**errain **D**e**f**inition.

The map.prp is relatively simple:
4 bytes - An unsigned integer containing the original terrain type that the map was created with, the type numbers can be found in the first section of > arcanum1.dat/terrain/terrain.mes