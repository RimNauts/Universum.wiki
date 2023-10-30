| Name                        | Data Type                 | Default Value      | Description                                           |
|-----------------------------|---------------------------|--------------------|-------------------------------------------------------|
| celestialObjectClass        | Type                      | typeof(World.CelestialObject)  | Specifies the class type for celestial objects.       |
| namePackDefName             | string                    | (none)             | Name pack definition identifier.                       |
| scalePercentageBetween      | Vector2                   | Vector2.one        | Range of scale percentages for the object.             |
| speedPercentageBetween      | Vector2                   | Vector2.one        | Range of speed percentages for the object's movement.  |
| orbitPathOffsetPercentage   | float                     | 1.0f               | Percentage offset for the orbit path.                  |
| orbitSpreadBetween          | Vector2                   | Vector2.one        | Range for the spread of the orbit.                     |
| yOffsetBetween              | Vector2                   | Vector2.zero       | Y-offset range for the object's position.              |
| orbitEccentricityBetween    | Vector2                   | Vector2.zero       | Range for the eccentricity of the orbit.               |
| orbitDirection              | OrbitDirection            | OrbitDirection.LEFT | Direction of the orbit (left or right).                |
| axialAngleBetween           | Vector2                   | Vector2.zero       | Range for the axial angle of the object.               |
| spinRotationSpeedBetween    | Vector2                   | Vector2.zero       | Range of rotation speeds for the object's spin.        |
| inclinationAngleBetween     | Vector2                   | Vector2.zero       | Range for the inclination angle of the object.         |
| objectHolder                | ObjectHolder              | null               | Holds the associated object for the celestial body.    |
| components                  | List<Component>           | new List<Component>() | List of components associated with the celestial object. |
| shape                       | Shape                     | null               | Shape of the celestial object.                         |
| icon                        | Icon                      | null               | Icon representation of the celestial object.           |
