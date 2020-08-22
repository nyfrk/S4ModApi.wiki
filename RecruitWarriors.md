#  ISettlers4Api::RecruitWarriors method

Let a building start or stop recruiting warriors. 



## Syntax

```cpp
BOOL ISettlers4Api::RecruitWarriors(
	DWORD building, 
	S4_SETTLER_TYPE_ENUM unit, 
	INT amount
);
```



## Parameters

`building`

The index of the building in the settler pool that will recruit the warriors. The building must be owned by the local player and it must be a building that can recruit the desired units. See the remarks section on what buildings and units are supported by this function.

`unit`

Depending on the building specified in the *building* parameter, this can be one of the following values.

| Value                              | Building Type |
| ---------------------------------- | ------------ |
| **S4_SETTLER_WARSHIP**<br />0x01      | Shipyard     |
| **S4_SETTLER_FERRY**<br />0x02        | Shipyard     |
| **S4_SETTLER_WARMACHINE**<br />0x04   | Vehicle Hall |
| **S4_SETTLER_TRADING_CART**<br />0x05 | Vehicle Hall |
| **S4_SETTLER_DARK_WARRIOR**<br />0x1D | Dark Temple  |
| **S4_SETTLER_SWORDMAN_LV1**<br />0x1D | Barracks     |
| **S4_SETTLER_SWORDMAN_LV2**<br />0x1E | Barracks     |
| **S4_SETTLER_SWORDMAN_LV3**<br />0x1F | Barracks     |
| **S4_SETTLER_DARK_THROWER**<br />0x20 | Dark Temple  |
| **S4_SETTLER_BOWMAN_LV1**<br />0x20 | Barracks     |
| **S4_SETTLER_BOWMAN_LV2**<br />0x21 | Barracks     |
| **S4_SETTLER_BOWMAN_LV3**<br />0x22 | Barracks     |
| **S4_SETTLER_MEDIC_LV1**<br />0x23 | Barracks (Roman)    |
| **S4_SETTLER_MEDIC_LV2**<br />0x24 | Barracks (Roman)     |
| **S4_SETTLER_MEDIC_LV3**<br />0x25 | Barracks (Roman)     |
| **S4_SETTLER_AXEMAN_LV1**<br />0x26 | Barracks (Viking)    |
| **S4_SETTLER_AXEMAN_LV2**<br />0x27 | Barracks (Viking)     |
| **S4_SETTLER_AXEMAN_LV3**<br />0x28 | Barracks (Viking)     |
| **S4_SETTLER_BLOWMAN_LV1**<br />0x29 | Barracks (Maya)    |
| **S4_SETTLER_BLOWMAN_LV2**<br />0x2A | Barracks (Maya)     |
| **S4_SETTLER_BLOWMAN_LV3**<br />0x2B | Barracks (Maya)     |
| **S4_SETTLER_SQUAD_LEADER**<br />0x2C | Barracks     |
| **S4_SETTLER_SABOTEUR**<br />0x2E | *building* parameter is ignored |
| **S4_SETTLER_PIONEER**<br />0x2F | *building* parameter is ignored |
| **S4_SETTLER_THIEF**<br />0x30 | *building* parameter is ignored |
| **S4_SETTLER_GEOLOGIST**<br />0x31 | *building* parameter is ignored |
| **S4_SETTLER_GARDENER**<br />0x32 | *building* parameter is ignored |
| **S4_SETTLER_BACKPACK_LV1**<br />0x3D | Barracks (Troyan)    |
| **S4_SETTLER_BACKPACK_LV2**<br />0x3E | Barracks (Troyan)     |
| **S4_SETTLER_BACKPACK_LV3**<br />0x3F | Barracks (Troyan)     |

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



## Return value

If this method could append the event successfully it will return **TRUE**. If an error occurred it will return **FALSE**.



## Remarks

The corresponding network event id for the barracks and dark temple recruitment is ID 5047.

Currently the following building types and units are supported.

| Recruitable Units            | Building    |
| ---------------------------- | ----------- |
| Swordman (Lv1 to 3)          | Barracks    |
| Bowman (Lv1 to 3)            | Barracks    |
| Medic (Lv1 to 3) (Roman)     | Barracks    |
| Axeman (Lv1 to 3) (Viking)   | Barracks    |
| Blowman (Lv1 to 3) (Maya)    | Barracks    |
| Backpack (Lv1 to 3) (Trojan) | Barracks    |
| Squad Leader                 | Barracks    |
| Dark Warrior (Dark Tribe)    | Dark Temple |
| Acid Thrower (Dark Tribe)    | Dark Temple |



The following building types and units will be supported in the future.

| Recruitable Units          | Building / Unit                                              |
| -------------------------- | ------------------------------------------------------------ |
| Warmachine                 | Vehicle Hall                                                 |
| Trading Cart               | Vehicle Hall                                                 |
| Warship                    | Shipyard                                                     |
| Ferry                      | Shipyard                                                     |
| Warship                    | Shipyard                                                     |
| Saboteur                   |                                                              |
| Pioneer                    |                                                              |
| Thief                      |                                                              |
| Geologist                  |                                                              |
| Gardener                   |                                                              |
| Settler                    | Saboteur<br />Pioneer<br />Thief<br />Geologist<br />Gardener |
| Dark Gardener (Dark Tribe) |                                                              |
| Dark Shaman (Dark Tribe)   |                                                              |
| Manacopter (Dark Tribe)    |                                                              |



## Requirements

|                       |                |
| --------------------- | -------------- |
| **Minimum API Level** | 1              |
| **Target Edition**    | History Edition |
| **Header**            | S4ModApi.h |
| **Library**           | S4ModApi.lib   |
| **DLL**               | S4ModApi.dll   |



## See also

[ISettlers4Api](ISettlers4Api)