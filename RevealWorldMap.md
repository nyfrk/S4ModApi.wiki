#  ISettlers4Api::RevealWorldMap method

Reveals the world map. This is usually done when the player wins a map.



## Syntax

```cpp
BOOL ISettlers4Api::RevealWorldMap(
	BOOL enable
);
```



## Parameters

`enable`

If this is **TRUE** all fog of war will be removed. If you specify **FALSE** the fog of war will be reapplied. Note that you must call [ISettlers4Api::ResetFogging](ResetFogging) to make all terrain not visible to the player completely black again.



## Return value

If this method could execute successfully it will return **TRUE**. If an error occurred it will return **FALSE**.



## Remarks

none



## Requirements

|                       |                |
| --------------------- | -------------- |
| **Minimum API Level** | 1              |
| **Target Edition**    | HistoryEdition<br />MD5: C13883CBD796C614365AB2D670EAD561 |
| **Header**            | S4ModApi.h |
| **Library**           | S4ModApi.lib   |
| **DLL**               | S4ModApi.dll   |



## See also

[ISettlers4Api](ISettlers4Api)

[ISettlers4Api::ResetFogging](ResetFogging)

[Tutorial.RWM (s4.muffinmar.io)](https://s4.muffinmar.io/scripts/?id=Tutorial_RWM#Tutorial_RWM)

