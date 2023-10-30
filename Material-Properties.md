File: [Defs/Material.cs](https://github.com/RimNauts/Universum/blob/main/Source/Universum/Universum/Defs/Material.cs)

| Name              | Data Type                      | Default Value                                         | Description                                                           |
|-------------------|--------------------------------|-------------------------------------------------------|-----------------------------------------------------------------------|
| shaderName        | string                         | null                                                  | Name of the shader used by the material.                              |
| texturePath       | string                         | null                                                  | Path to the texture associated with the material.                      |
| color             | Color                          | (255, 255, 255)                                          | Color applied to the material.                                        |
| renderQueue       | int                            | 3550 | Rendering order of the material in the scene.                         |
| bumpMap           | string                         | null                                                  | Path to the bump map used to give the material a 3D appearance.       |
| shaderProperties ([wiki page](Shader-Properties))  | List(ShaderProperties)         | null                          | List of properties related to the shader used by the material.        |
