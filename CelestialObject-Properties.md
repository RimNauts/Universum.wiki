File: [Defs/CelestialObject.cs](https://github.com/RimNauts/Universum/blob/main/Source/Universum/Universum/Defs/CelestialObject.cs)

| Name                        | Data Type                 | Default Value      | Description                                           |
|-----------------------------|---------------------------|--------------------|-------------------------------------------------------|
| celestialObjectClass        | Type                      | null               | Specifies the class type for celestial objects.       |
| namePackDefName ([wiki page](NamePack-Properties))             | string                    | null               | Identifier for the name pack definition.              |
| scalePercentageBetween      | Vector2                   | (1.0, 1.0)         | Percentage range of scales based on the orbiting celestial object. |
| speedPercentageBetween      | Vector2                   | (1.0, 1.0)         | Percentage range of movement speeds based on the orbiting celestial object. |
| orbitPathOffsetPercentage   | float                     | 1.0                | Percentage offset for the orbit path relative to the celestial object it orbits. |
| orbitSpreadBetween          | Vector2                   | (1.0, 1.0)         | Range within which the orbit spread will be randomly chosen. |
| yOffsetBetween              | Vector2                   | (0.0, 0.0)         | Random Y-offset range for the object's position.      |
| orbitEccentricityBetween    | Vector2                   | (0.0, 0.0)         | Range within which the orbit's eccentricity will be randomly chosen. |
| orbitDirection              | OrbitDirection            | LEFT               | Specifies the direction of the orbit (either left or right). |
| axialAngleBetween           | Vector2                   | (0.0, 0.0)         | Range within which the axial angle will be randomly chosen. |
| spinRotationSpeedBetween    | Vector2                   | (0.0, 0.0)         | Range within which the object's spin rotation speed will be randomly chosen. |
| inclinationAngleBetween     | Vector2                   | (0.0, 0.0)         | Range within which the inclination angle will be randomly chosen. |
| objectHolder ([wiki page](ObjectHolder-Properties))                | ObjectHolder              | null               | Container for the associated object of the celestial body. |
| components ([wiki page](Component-Properties))                  | List(Component)           | null               | List containing components related to the celestial object. |
| shape ([wiki page](Shape-Properties))                       | Shape                     | null               | Describes the shape of the celestial object.          |
| icon ([wiki page](Icon-Properties))                        | Icon                      | null               | Represents the celestial object as an icon.           |

