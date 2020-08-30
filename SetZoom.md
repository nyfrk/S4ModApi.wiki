#  ISettlers4Api::SetZoom method

Set the current zoom factor. 



## Syntax

```cpp
BOOL ISettlers4Api::SetZoom(
	DWORD zoomFactor
);
```



## Parameters

`zoomFactor`

A value in the range of 1..99 with 1 setting the camera far away and 99 setting it very close. 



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

[ISettlers4Api::GetZoom](GetZoom)

[Tutorial.SetZoom (s4.muffinmar.io)](https://s4.muffinmar.io/scripts/?id=Tutorial_SetZoom#Tutorial_SetZoom)

