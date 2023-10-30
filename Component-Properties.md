File: [Defs/Component.cs](https://github.com/RimNauts/Universum/blob/main/Source/Universum/Universum/Defs/Component.cs)

| Name               | Data Type    | Default Value       | Description                                                           |
|--------------------|--------------|---------------------|-----------------------------------------------------------------------|
| componentClass     | Type         | null | Specifies the class type for the object component.                    |
| materialDefName ([wiki page](Material-Properties))    | string       | null                | Name of the material definition associated with the component.        |
| offSet             | Vector3      | (0.0, 0.0, 0.0)        | Positional offset of the component.                                   |
| color              | Color        | (255, 255, 255)         | Color applied to the component.                                       |
| hideAtMinAltitude  | float        | float.MaxValue      | Minimum altitude at which the component is hidden.                    |
| hideAtMaxAltitude  | float        | float.MinValue      | Maximum altitude at which the component is hidden.                    |
| overwriteText      | string       | null                | Text that overwrites any default text associated with the component.  |
| fontSize           | float        | 0.0      | Size of the font for the component's text.                            |
| outlineColor       | Color        | (0, 0, 0)         | Color of the outline for the component's text.                        |
| outlineWidth       | float        | 0.0     | Width of the outline around the component's text.                     |
| trailWidth         | float        | 0.0     | Width of the trail associated with the component.                     |
| trailLength        | float        | 0.0     | Length of the trail associated with the component.                    |
| trailTransparency  | float        | 0.0     | Transparency level of the trail associated with the component.        |
