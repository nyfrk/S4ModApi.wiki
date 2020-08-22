#  S4FrameProc callback function

An application-defined or library-defined callback function used with the [**ISettlers4Api::AddFrameListener**](AddFrameListener) method. The library calls this function whenever a frame is about to be rendered. You can use it to add custom render code e.g. for drawing overlays.

The **LPS4FRAMECALLBACK** type defines a pointer to this callback function. 



## Syntax

```cpp
HRESULT S4HCALL S4FrameProc(
	LPDIRECTDRAWSURFACE7 lpSurface, 
	INT32 iPillarboxWidth, 
	LPVOID lpReserved
);
```



## Parameters

`lpSurface`

A pointer to a [IDirectDrawSurface7](https://docs.microsoft.com/en-us/windows/win32/api/ddraw/nn-ddraw-idirectdrawsurface7) interface that is about to be presented to the user. 

`iPillarboxWidth`

If the frame is rendered for the history edition the game uses pillar boxing to keep the aspect in the main menus. This parameter is the width in pixels of these vertical bars at the sides. It is 0 while being ingame since the history edition fills the client area when rendering the map. It is always 0 for the gold edition. 

`lpReserved`

A parameter reserved for future use. Must be ignored.



## Return value

Always return 0. 



## Remarks

Please refer to the [direct draw documentation](https://docs.microsoft.com/en-us/windows/win32/api/ddraw/nn-ddraw-idirectdrawsurface7) on how to render onto the surface.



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

[ISettlers4Api::AddFrameListener](AddFrameListener)

[IDirectDrawSurface7](https://docs.microsoft.com/en-us/windows/win32/api/ddraw/nn-ddraw-idirectdrawsurface7)