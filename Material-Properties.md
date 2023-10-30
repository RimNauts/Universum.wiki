File: [Defs/Material.cs](Source/Universum/Universum/Defs/Material.cs)

| Name              | Data Type                      | Default Value                                         | Description                                                           |
|-------------------|--------------------------------|-------------------------------------------------------|-----------------------------------------------------------------------|
| shaderName        | string                         | null                                                  | Name of the shader used by the material.                              |
| texturePath       | string                         | null                                                  | Path to the texture associated with the material.                      |
| color             | Color                          | Color.white                                           | Color applied to the material.                                        |
| renderQueue       | int                            | RimWorld.Planet.WorldMaterials.WorldObjectRenderQueue | Rendering order of the material in the scene.                         |
| bumpMap           | string                         | null                                                  | Path to the bump map used to give the material a 3D appearance.       |
| shaderProperties  | List<ShaderProperties>         | new List<ShaderProperties>()                          | List of properties related to the shader used by the material.        |
