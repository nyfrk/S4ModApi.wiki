#  ISettlers4Api::CrushBuilding method

Crush a building. This is the same event that players can issue by clicking the bomb icon in the side panel to crush a building.



## Syntax

```cpp
BOOL ISettlers4Api::CrushBuilding(
	DWORD building, 
	DWORD player
);
```



## Parameters

`building`

The index of the building to destroy. The player should own this building.

`player`

The player who issues the command. Use 0 (zero) to issue this event as the local player.



## Return value

If this method could append the event successfully it will return **TRUE**. If an error occurred it will return **FALSE**.



## Remarks

The corresponding network event id of the command is ID 5002.



## Requirements

|                       |                |
| --------------------- | -------------- |
| **Minimum API Level** | 1              |
| **Target Edition**    | Any            |
| **Header**            | S4ModApi.h |
| **Library**           | S4ModApi.lib   |
| **DLL**               | S4ModApi.dll   |



## See also

[ISettlers4Api](ISettlers4Api)

[ISettlers4Api::StartBuildingPlacement](StartBuildingPlacement)

[ISettlers4Api::BuildBuilding](BuildBuilding)