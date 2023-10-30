File: [Defs/Mesh.cs](https://github.com/RimNauts/Universum/blob/main/Source/Universum/Universum/Defs/Mesh.cs)

| Name                 | Data Type      | Default Value     | Description                                                         |
|----------------------|----------------|-------------------|---------------------------------------------------------------------|
| materialDefName ([wiki page](Material-Properties))      | string         | null              | Name of the material definition associated with the mesh.           |
| type                 | ShapeType      | null   | ShapeType is an enumeration representing different geometric shapes: PREV uses the last mesh created, SPHERE for a standard spherical shape, QUADSPHERE for a sphere derived from subdividing a cube, BOX for a rectangular cuboid, and VORONOI for shapes based on Voronoi tessellation.                                         |
| subdivisionIterations| int            | 0   | Number of times the mesh is subdivided to increase detail.          |
| detailBetween        | Vector2        | (5, 5)            | Range for the detail levels on the mesh.                            |
| radius               | float          | 1.0              | Radius of the mesh if it represents a spherical shape.               |
| dimensions           | Vector3        | (1, 1, 1)       | Dimensions of the mesh.                                             |
| maxElevationColor    | Color?         | null              | Optional color for the maximum elevation on the mesh.               |
| minElevationColor    | Color?         | null              | Optional color for the minimum elevation on the mesh.               |
| craterDepth          | float          | 0.0   | Depth of any craters on the mesh.                                   |
| craterRimHeight      | float          | 0.0   | Height of the rim of any craters on the mesh.                       |
| noiseLayers ([wiki page](Noise-Properties))          | List(Noise)    | null | List of noise layers used to generate variations on the mesh.       |
