File: [Source/Universum/Universum/Defs/CelestialObject.cs](Source/Universum/Universum/Defs/CelestialObject.cs)

| Name                        | Data Type                 | Default Value      | Description                                           |
|-----------------------------|---------------------------|--------------------|-------------------------------------------------------|
| celestialObjectClass        | Type                      | null               | Specifies the class type for celestial objects.       |
| namePackDefName             | string                    | null               | Name pack definition identifier.                       |
| scalePercentageBetween      | Vector2                   | (1.0, 1.0)         | Range of scale percentages for the object.             |
| speedPercentageBetween      | Vector2                   | (1.0, 1.0)         | Range of speed percentages for the object's movement.  |
| orbitPathOffsetPercentage   | float                     | 1.0                | Percentage offset for the orbit path.                  |
| orbitSpreadBetween          | Vector2                   | (1.0, 1.0)         | Range for the spread of the orbit.                     |
| yOffsetBetween              | Vector2                   | (0.0, 0.0)         | Y-offset range for the object's position.              |
| orbitEccentricityBetween    | Vector2                   | (0.0, 0.0)         | Range for the eccentricity of the orbit.               |
| orbitDirection              | OrbitDirection            | LEFT               | Direction of the orbit (left or right).                |
| axialAngleBetween           | Vector2                   | (0.0, 0.0)         | Range for the axial angle of the object.               |
| spinRotationSpeedBetween    | Vector2                   | (0.0, 0.0)         | Range of rotation speeds for the object's spin.        |
| inclinationAngleBetween     | Vector2                   | (0.0, 0.0)         | Range for the inclination angle of the object.         |
| objectHolder                | ObjectHolder              | null               | Holds the associated object for the celestial body.    |
| components                  | List(Component)           | null               | List of components associated with the celestial object. |
| shape                       | Shape                     | null               | Shape of the celestial object.                         |
| icon                        | Icon                      | null               | Icon representation of the celestial object.           |
