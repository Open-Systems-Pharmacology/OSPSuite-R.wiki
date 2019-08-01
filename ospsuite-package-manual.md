This document describes the functionality of the toolbox and provides information about its usage.

## Entities
- Simulation
- Container
- Parameter
- 

## Paths
Accessing entities is performed by providing the **path** to it. The general syntax is

`entity <- getXXX(path = pathToEntity, container = parentContainer)`

where `pathToEntity` is a vector of strings of path elements, e.g. `c("Organism", "Kidney", "Intracellular", "Volume")`, and `parentContainer` is the container within the model structure the path is *relative* to. In most cases, `parentContainer` is the `simulation` object created by calling `loadSimulation(pkmlSimulationFile)`.

Generic paths can be constructed by using the wildcard symbols `*` and `**`. `*` means "exactly one occurrence of any element". A path `c("Organism", "*", "Intracellular", "Volume")` will return the parameters `Volume` of all organs with exactly one path element before `Intracellular` - e.g. `Organism|Kidney|Intracellular|Volume`, `Organism|Bone|Intracellular|Volume`, but **not** `Organism|Liver|Pericentral|Intracellular|Volume` or `Organism|SmallIntestine|Mucosa|Duodenum|Intracellular|Volume`.

The symbol `**` means "zero or more occurences of any element".  A path `c("Organism", "**", "Intracellular", "Volume")` will return the parameters `Volume` of all organs, including e.g. `Organism|Liver|Pericentral|Intracellular|Volume`.

Note that the path `c("Organism", "Kidney", "*", "Intracellular", "Volume")` will return no parameters in the standard models, as there are no containers between `Kidney` and `Intracellular`. In contrast, `c("Organism", "Kidney", "**", "Intracellular", "Volume")` is a valid path.