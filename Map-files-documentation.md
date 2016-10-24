### General Description

An arcanum map will consist of sectors spread over two axis, in WorldEd the terms **width** and **height** are used when creating a new map, and no names are used for the axis coordinates.
We will use **rows** instead of **width** and **cols** (columns) instead of **height**, and for every set of coordinates the left one will be the **row** and the right one the **col** (column).
Each sector consist of 64x64 tiles, and each tile also has inner coordinates for objects within (you can for example place a tree with its base located in several different locations inside a tile).

This data is saved in the map's folder and is spread across several files.

The \*.[[sec]] files will contains most of the data of one sector in the map, it has an 64*64 array describing the tiles, a dynamic array for objects like trees, etc..
When a \*.[[sec]] file doesn't exist for one of the sectors, pointer data from the [[terrain.tdf]] file will contain the information needed to get the correct sector from one of the **arcanum1.dat/terrain/** folders.

### The Arcanum map format is relatively complex, every map created with WorldEd will start with two file:
1. map.prp - I assume it stands for map properties, because that is generally what it contains
2. terrain.tdf - I assume that tdf stands for **T**errain **D**e**F**inition.

### The map.prp is relatively simple:

4 bytes - An unsigned integer containing the original terrain type that the map was created with, the type numbers can be found in the first section of **arcanum1.dat/terrain/terrain.mes**
4 bytes - Some kind of a stamp, it doesn't seem to effect anything. different computers have different numbers and on some computers a restart could cause at least for part of the number to change.
8 bytes - An unsigned long long that holds the total number of tiles in one map row (so if you created a 4x3 map, this should be 4*64 = 256)
8 bytes - An unsigned long long that holds the total number of tiles in one map column (so if you created a 4x3 map, this should be 3*64 = 192)

### The terrain.tdf is a bit more complex:

Lets start with a general descriptions of how the map works.
For every

8 bytes - I think this is a collection of flags, but there are only three variations in the game files, it contains the type of sector pointers that will follow after the header (more on that later).
8 bytes - An unsigned long long that contains the the number of sector rows (WorldEd calls this number width), so when creating a 4x3 map, it will hold 4.
8 bytes - An unsigned long long that contains the the number of sector columns (WorldEd calls this number height), so when creating a 4x3 map, it will hold 3.
8 bytes - An unsigned long long that contains the original terrain type that the map was created with, the type numbers can be found in the first section of **arcanum1.dat/terrain/terrain.mes** (same as the first 4 bytes of map.prp)

The next section depends on the first 8 bytes in the header, but it 


