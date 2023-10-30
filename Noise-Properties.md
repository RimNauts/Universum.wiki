File: [Defs/Noise.cs](Source/Universum/Universum/Defs/Noise.cs)

| Name                    | Data Type  | Default Value  | Description                                                                             |
|-------------------------|------------|----------------|-----------------------------------------------------------------------------------------|
| isMask                  | bool       | (not specified)| Indicates if the noise acts as a mask for the next noise layers.                                                  |
| useMask                 | bool       | (not specified)| Indicates if a mask should be applied using last noise layer.                                 |
| strenghtBetween         | Vector2    | (1.0, 1.0)    | Range within which a random strength value for the noise will be chosen.                |
| roughnessBetween        | Vector2    | (1.0, 1.0)    | Range within which a random roughness value for the noise will be chosen.               |
| iterationsBetween       | Vector2    | (1, 1)    | Range within which a random iteration value for the noise will be chosen.               |
| persistenceBetween      | Vector2    | (1.0, 1.0)    | Range within which a random persistence value for the noise will be chosen.             |
| baseRoughnessBetween    | Vector2    | (1.0, 1.0)    | Range within which a random base roughness value for the noise will be chosen.          |
| minNoiseValueBetween    | Vector2    | (0.0, 0.0)    | Range within which a random minimum noise value will be chosen.                          |
