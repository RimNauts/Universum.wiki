File: [Defs/ObjectGeneration.cs](https://github.com/RimNauts/Universum/blob/main/Source/Universum/Universum/Defs/ObjectGeneration.cs)

| Name                   | Data Type                     | Default Value                | Description                                                                                      |
|------------------------|-------------------------------|------------------------------|--------------------------------------------------------------------------------------------------|
| total                  | int                           | 0              | Total number of objects to be generated.                                                         |
| initializationType     | InitializationType            | START_UP  | Specifies when the object generation is initialized (either START_UP or RANDOM).                     |
| spawnBetweenDays       | Vector2                       | (1.0, 1.0)                   | Range within which a random day for object spawning will be chosen.                              |
| despawnBetweenDays     | Vector2                       | (0.0, 0.0)                   | Range within which a random day for object despawning will be chosen.                            |
| spawnAmountBetween     | Vector2                       | (1, 1)                   | Range within which a random amount of objects to spawn will be chosen.                           |
| objectGroup            | List(ObjectGenerationChance) ([wiki](ObjectGenerationChance-Properties))  | null | List containing chances for different objects to be generated as part of the group.             |
