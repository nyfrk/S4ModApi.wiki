#  ISettlers4Api::RecruitVehicle method

Let a building start or stop recruiting vehicles. See [ISettlers4Api::RecruitWarriors](RecruitWarriors) if you want to recruit settlers.



## Syntax

```cpp
BOOL ISettlers4Api::RecruitVehicle(
	DWORD building, 
	S4_VEHICLE_ENUM unit, 
	INT amount,
	DWORD player,
);
```



## Parameters

`building`

The index of the building in the settler pool that will recruit the warriors. The building must be owned by the specified player and it must be a building that can recruit the desired units. See the remarks section on what buildings and units are supported by this function.

`unit`

Depending on the building specified in the *building* parameter, this can be one of the following values. See [S4_VEHICLE_ENUM](S4_VEHICLE_ENUM) for a complete list of vehicles.

| Value                              | Building Type |
| ---------------------------------- | ------------ |
| **S4_VEHICLE_WARSHIP**<br />0x01      | Shipyard     |
| **S4_VEHICLE_FERRY**<br />0x02        | Shipyard     |
| **S4_VEHICLE_TRANSPORTSHIP**<br />0x03 | Shipyard |
| **S4_VEHICLE_WARMACHINE**<br />0x04   | Vehicle Hall |
| **S4_VEHICLE_CART**<br />0x05 | Vehicle Hall |
| **S4_VEHICLE_FOUNDATION_CART**<br />0x06 | Vehicle Hall |

`amount`

The amount of units that you want to queue for recruitment. This value is besides some exceptions additive. You can pass negative values to reduce the amount of units in the queue. The game does only use the following values.

| Value | Description                                                  |
| ----- | ------------------------------------------------------------ |
| -5    | Subtract five unit from the queue.                           |
| -1    | Subtract one unit from the queue.                            |
| 0     | Clears the queue. This will stop the building from producing further units. |
| 1     | Add one unit to the queue.                                   |
| 5     | Add five units to the queue.                                 |
| 100   | The game will interpret this as infinity and will never decrease the queue. |

`player`

The player who issues the command. Use 0 (zero) to issue this event as the local player.



## Return value

If this method could append the event successfully it will return **TRUE**. If an error occurred it will return **FALSE**.



## Remarks

*none*



## Requirements

|                       |                |
| --------------------- | -------------- |
| **Minimum API Level** | 2             |
| **Target Edition**    | Any |
| **Header**            | S4ModApi.h |
| **Library**           | S4ModApi.lib   |
| **DLL**               | S4ModApi.dll   |



## See also

[ISettlers4Api](ISettlers4Api)

[ISettlers4Api::RecruitWarriors](RecruitWarriors)