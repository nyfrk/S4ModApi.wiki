#  ISettlers4Api::EntityGetClass method

Returns the class enum of an entity with a specified ID.



## Syntax

```cpp
S4_ENTITY_ENUM ISettlers4Api::EntityGetClass(
	WORD entity
);
```



## Parameters

`entity`

This id of the entity that represents the entity in the entity pool. 



## Return value

Returns one of the following values.

| Value                         |
| :---------------------------- |
| **S4_ENTITY_UNKNOWN**<br />0  |
| **S4_ENTITY_BUILDING**<br />1 |
| **S4_ENTITY_PILE**<br />2     |
| **S4_ENTITY_SETTLER**<br />3     |
| **S4_ENTITY_LANDANIMAL**<br />4     |
| **S4_ENTITY_CART**<br />5     |
| **S4_ENTITY_CATAPULT_MAYA**<br />6     |
| **S4_ENTITY_CATAPULT_TROJAN**<br />7     |
| **S4_ENTITY_CATAPULT_ROMAN**<br />8     |
| **S4_ENTITY_CATAPULT_VIKING**<br />9     |
| **S4_ENTITY_FERRY**<br />10     |
| **S4_ENTITY_TRANSPORTSHIP**<br />11     |
| **S4_ENTITY_WARSHIP_MAYA**<br />12     |
| **S4_ENTITY_WARSHIP_TROJAN**<br />13     |
| **S4_ENTITY_WARSHIP_ROMAN**<br />14     |
| **S4_ENTITY_WARSHIP_VIKING**<br />15     |
| **S4_ENTITY_MANAKOPTER**<br />16     |
| **S4_ENTITY_DECO**<br />17     |
| **S4_ENTITY_HIVE**<br />18     |
| **S4_ENTITY_MUSHROOM**<br />19     |
| **S4_ENTITY_PLANT**<br />20     |
| **S4_ENTITY_SHADOW_HERB**<br />21     |
| **S4_ENTITY_STONE**<br />22     |
| **S4_ENTITY_TREE**<br />23     |



## Remarks

*none*



## Requirements

|                       |                 |
| --------------------- | --------------- |
| **Minimum API Level** | 2          |
| **Target Edition**    | Any |
| **Header**            | S4ModApi.h  |
| **Library**           | S4ModApi.lib    |
| **DLL**               | S4ModApi.dll    |



## See also

[ISettlers4Api](ISettlers4Api)