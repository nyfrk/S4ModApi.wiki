#  ISettlers4Api interface

Applications use the methods of the ISettlers4Api interface to configure hooks to the Settlers 4 game to draw overlays, intercept user input or extend the game.



## Inheritance

The **ISettlers4Api** interface inherits from the [IUnknown](https://docs.microsoft.com/en-us/windows/desktop/api/unknwn/nn-unknwn-iunknown) interface. **ISettlers4Api** also has these types of members:

* [Methods](https://docs.microsoft.com/en-us/windows/win32/api/unknwn/nn-unknwn-iunknown#methods)



## Methods

The **ISettlers4Api** interface has these methods.

| Method                                                       | Description                                                  |
| ------------------------------------------------------------ | ------------------------------------------------------------ |
| **Misc**                                                     |                                                              |
| [ISettlers4Api::GetDebugData](GetDebugData)                  | Get data for debugging purposes.                             |
| [ISettlers4Api::GetLastError](GetLastError)                  | Get the last error of a API method for the calling thread.   |
| [ISettlers4Api::GetMD5OfModule](GetMD5OfModule)              | Compute the MD5 of a specified module.                       |
| [ISettlers4Api::IsEdition](IsEdition)                        | Get the edition of the game.                                 |
| **Hooks**                                                    |                                                              |
| [ISettlers4Api::RemoveListener](RemoveListener)              | Unregister a Listener. Call this method to remove a previously registered listener. |
| [ISettlers4Api::AddUIFrameListener](AddUIFrameListener)      | Register a frame listener whose callback will be called whenever a frame gets rendered while a certain UI element is visible to the user. Use this to extend existing in game menus. |
| [ISettlers4Api::AddFrameListener](AddFrameListener)          | Register a frame listener whose callback will be called whenever a frame get rendered. |
| [ISettlers4Api::AddMapInitListener](AddMapInitListener)      | Register a map initialization listener whose callback will be called whenever a map is loaded. |
| [ISettlers4Api::AddMouseListener](AddMouseListener)          | Register a mouse button listener whose callback will be called whenever mouse buttons or the mouse wheel is triggered. |
| [ISettlers4Api::AddSettlerSendListener](AddSettlerSendListener) | Register a settler send listener whose callback will be called whenever the player commands units. |
| [ISettlers4Api::AddTickListener](AddTickListener)            | Register a tick listener whose callback will be called whenever a tick is being processed. The game runs at 14 ticks per second (gamespeed 1x). |
| ISettlers4Api::AddLuaOpenListener                            | Register a listener whose callback will be called whenever the game calls its lua_open function. |
| ISettlers4Api::AddBltListener                                |                                                              |
| ISettlers4Api::AddEntityListener                             |                                                              |
| ISettlers4Api::AddGuiBltListener                             |                                                              |
| **UI**                                                       |                                                              |
| [ISettlers4Api::GetHwnd](GetHwnd)                            | Get the HWND of the game window.                             |
| [ISettlers4Api::GetHoveringUiElement](GetHoveringUiElement)  | Get the UI element that the cursor is currently hovering over. |
| [ISettlers4Api::IsCurrentlyOnScreen](IsCurrentlyOnScreen)    | Check whether a specified element is currently on screen.    |
| [ISettlers4Api::ShowMessageBox](ShowMessageBox)              | Show a in-game rendered message box.                         |
| [ISettlers4Api::CreateCustomUiElement](CreateCustomUiElement) | Add a in-game custom ui element to a specified menu or panel. |
| [ISettlers4Api::DestroyCustomUiElement](DestroyCustomUiElement) | Destroy a custom ui element or in-game rendered message box. |
| [ISettlers4Api::HideCustomUiElement](HideCustomUiElement)    | Hide a custom ui element or in-game rendered message box.    |
| [ISettlers4Api::ShowCustomUiElement](ShowCustomUiElement)    | Show a custom ui element or in-game rendered message box.    |
| **Remote player Actions**                                    |                                                              |
| [ISettlers4Api::SendWarriors](SendWarriors)                  | Create a movement command and append it to the event queue.  |
| [ISettlers4Api::BuildBuilding](BuildBuilding)                | Start a new construction site for a building.                |
| [ISettlers4Api::CrushBuilding](CrushBuilding)                | Destroy a building, regaining some of its resources.         |
| [ISettlers4Api::ToggleBuildingPriority](ToggleBuildingPriority) | Toggle the priority of a building being constructed.         |
| [ISettlers4Api::ToggleBuildingHalt](ToggleBuildingHalt)      | Pause or unpause the work of/on a building.                  |
| [ISettlers4Api::SetBuildingWorkarea](SetBuildingWorkarea)    | Change the work area of a building.                          |
| [ISettlers4Api::SetBuildingProduction](SetBuildingProduction) | Configure what goods a smith should produce.                 |
| [ISettlers4Api::SetBuildingProductionPercentMode](SetBuildingProductionPercentMode) | Change the production mode of a weapon smith.                |
| [ISettlers4Api::SetBuildingProductionPercentage](SetBuildingProductionPercentage) | Change the production percentage of a weapon smith.          |
| [ISettlers4Api::CastSpell](CastSpell)                        | Let a priest cast a spell.                                   |
| [ISettlers4Api::GarrisonWarriors](GarrisonWarriors)          | Move nearby units into a guard tower.                        |
| [ISettlers4Api::UnGarrisonWarriors](UnGarrisonWarriors)      | Eject units from guard towers.                               |
| [ISettlers4Api::ChangeGoodDistribution](ChangeGoodDistribution) | Change the distribution percentage of goods.                 |
| [ISettlers4Api::ChangeGoodPriority](ChangeGoodPriority)      | Change the transportation priority of goods.                 |
| [ISettlers4Api::RecruitWarriors](RecruitWarriors)            | Recruit warriors or specialists.                             |
| [ISettlers4Api::SetTradingRoute](SetTradingRoute)            | Set the destination market or harbor for a market or harbor. |
| [ISettlers4Api::TradeGood](TradeGood)                        | Configure what goods are traded by a harbor or market.       |
| [ISettlers4Api::StoreGood](StoreGood)                        | Configure what goods a storage shall store.                  |
| **Local Player**                                             |                                                              |
| [ISettlers4Api::IsObjectOfType](IsObjectOfType)              | Check whether a object in the world is of a certain type.    |
| [ISettlers4Api::ClearSelection](ClearSelection)              | Clear the current selection.                                 |
| [ISettlers4Api::GetSelection](GetSelection)                  | Get the current selection.                                   |
| [ISettlers4Api::RemoveSelection](RemoveSelection)            | Remove units from the current selection.                     |
| [ISettlers4Api::SetMaxSelection](SetMaxSelection)            | Set the maximum amount of settlers the player can select.    |
| [ISettlers4Api::GetMaxSelection](GetMaxSelection)            | Get the maximum amount of settlers the player can select.    |
| [ISettlers4Api::StartBuildingPlacement](StartBuildingPlacement) | Start the placement of a new building.                       |
| [ISettlers4Api::RevealWorldMap](RevealWorldMap)              | Remove the fog of war.                                       |
| [ISettlers4Api::SetZoom](SetZoom)                            | Change the zoom level.                                       |
| [ISettlers4Api::ShowTextMessage](ShowTextMessage)            | Show a message in the bottom left notification box.          |
| [ISettlers4Api::GetPlayerTribe](GetPlayerTribe)              | Get the tribe of a player.                                   |
| [ISettlers4Api::GetLocalPlayer](GetLocalPlayer)              | Get the identifier of the local player.                      |
| **Scripting**                                                | *Functions derived from lua scripting engine*                |
| [ISettlers4Api::SettlersAdd](SettlersAdd)                    | Spawn settlers.                                              |
| [ISettlers4Api::SetWorldCursor](SetWorldCursor)              | Set the world cursor to a specific location.                 |
| [ISettlers4Api::DeleteWorldCursor](DeleteWorldCursor)        | Remove the world cursor.                                     |
| ISettlers4Api::BuildingsAdd                                  |                                                              |
| ISettlers4Api::BuildingsAmount                               |                                                              |
| ISettlers4Api::BuildingsCrush                                |                                                              |
| ISettlers4Api::BuildingsDelete                               |                                                              |
| ISettlers4Api::BuildingsExistsBuildingInArea                 |                                                              |
| ISettlers4Api::BuildingsGetFirstBuilding                     |                                                              |
| ISettlers4Api::BuildingsGetInhabitantAmount                  |                                                              |
| ISettlers4Api::BuildingsGetTarget                            |                                                              |
| ISettlers4Api::BuildingsIsSelected                           |                                                              |
| ISettlers4Api::DarkTribeAddManakopter                        |                                                              |
| ISettlers4Api::DarkTribeFlyTo                                |                                                              |
| ISettlers4Api::AIActivate                                    |                                                              |
| ISettlers4Api::MakeDark                                      |                                                              |
| ISettlers4Api::MakeGreen                                     |                                                              |
| ISettlers4Api::EffectsAdd                                    |                                                              |
| ISettlers4Api::ArePlayerAreasConnected                       |                                                              |
| ISettlers4Api::GameDefaultGameEndCheck                       |                                                              |
| ISettlers4Api::DisableLastNPlayersInStatistic                |                                                              |
| ISettlers4Api::EnableLandExploredCheck                       |                                                              |
| ISettlers4Api::FindAnyUnit                                   |                                                              |
| ISettlers4Api::GetAmountOfTreesInArea                        |                                                              |
| ISettlers4Api::GetDifficulty                                 |                                                              |
| ISettlers4Api::GetNumberOfSquaresWithDarkLand                |                                                              |
| ISettlers4Api::GetOffenceFightingStrength                    |                                                              |
| ISettlers4Api::HasPlayerLost                                 |                                                              |
| ISettlers4Api::IsAlmostAllLandExplored                       |                                                              |
| ISettlers4Api::IsAreaDarkLand                                |                                                              |
| ISettlers4Api::IsAreaGreen                                   |                                                              |
| ISettlers4Api::IsAreaOwned                                   |                                                              |
| ISettlers4Api::GetNumberOfPlayers                            |                                                              |
| ISettlers4Api::GetPlayerTribe                                |                                                              |
| ISettlers4Api::ResetFogging                                  |                                                              |
| ISettlers4Api::SetAlliesDontRevealFog                        |                                                              |
| ISettlers4Api::SetFightingStrength                           |                                                              |
| ISettlers4Api::ShowClock                                     |                                                              |
| ISettlers4Api::Time                                          |                                                              |
| ISettlers4Api::GoodsAddPileEx                                |                                                              |
| ISettlers4Api::GoodsAmount                                   |                                                              |
| ISettlers4Api::GoodsDelete                                   |                                                              |
| ISettlers4Api::GoodsGetAmountInArea                          |                                                              |
| ISettlers4Api::MagicCastSpell                                |                                                              |
| ISettlers4Api::MagicIncreaseMana                             |                                                              |
| ISettlers4Api::MapAddDecoObject                              |                                                              |
| ISettlers4Api::MapDeleteDecoObject                           |                                                              |
| ISettlers4Api::MapSize                                       |                                                              |
| ISettlers4Api::MapPointIsOnScreen                            |                                                              |
| ISettlers4Api::MapSetScreenPos                               |                                                              |
| ISettlers4Api::SettlersAddToFerry                            |                                                              |
| ISettlers4Api::SettlersAmount                                |                                                              |
| ISettlers4Api::SettlersAmountInArea                          |                                                              |
| ISettlers4Api::SettlersIsSelected                            |                                                              |
| ISettlers4Api::SettlersKillSelectableSettlers                |                                                              |
| ISettlers4Api::SettlersProductionAmount                      |                                                              |
| ISettlers4Api::SettlersSetHealthInArea                       |                                                              |
| ISettlers4Api::StatisticBuildingsCaptured                    |                                                              |
| ISettlers4Api::StatisticGoodsProduced                        |                                                              |
| ISettlers4Api::StatisticLandOwnedByPlayer                    |                                                              |
| ISettlers4Api::StatisticManaCollected                        |                                                              |
| ISettlers4Api::StatisticMushroomFarmsDestroyed               |                                                              |
| ISettlers4Api::StatisticServantsFreed                        |                                                              |
| ISettlers4Api::StatisticSpellsCast                           |                                                              |
| ISettlers4Api::StatisticUnitsDestroyed                       |                                                              |
| ISettlers4Api::ClearMarker                                   |                                                              |
| ISettlers4Api::PressButton                                   |                                                              |
| ISettlers4Api::SelectNextBuilding                            |                                                              |
| ISettlers4Api::SetMarker                                     |                                                              |
| ISettlers4Api::VehiclesAdd                                   |                                                              |
| ISettlers4Api::VehiclesAddWheelerToFerry                     |                                                              |
| ISettlers4Api::VehiclesAmount                                |                                                              |
| ISettlers4Api::VehiclesAmountInArea                          |                                                              |
| ISettlers4Api::VehiclesGetFerryCargoInArea                   |                                                              |
| ISettlers4Api::VehiclesGetHealth                             |                                                              |
| ISettlers4Api::VehiclesIsSelected                            |                                                              |
| ISettlers4Api::VehiclesKill                                  |                                                              |
| ISettlers4Api::SetGround                                     |                                                              |
| **Entity**                                                   |                                                              |
| ISettlers4Api::EntityGetClass                                |                                                              |
| ISettlers4Api::EntityGetPosition                             |                                                              |
| ISettlers4Api::EntitygGetDirection                           |                                                              |
| ISettlers4Api::EntityGetHealth                               |                                                              |
| ISettlers4Api::EntityGetMaxHealth                            |                                                              |
| ISettlers4Api::EntityGetTribe                                |                                                              |
| ISettlers4Api::EntityTreeGetType                             |                                                              |
| ISettlers4Api::EntityPileGetType                             |                                                              |
| ISettlers4Api::EntityDecoGetType                             |                                                              |
| ISettlers4Api::EntityPileGetAmount                           |                                                              |
| ISettlers4Api::EntitySettlerGetType                          |                                                              |
| ISettlers4Api::EntityVehicleGetType                          |                                                              |
| ISettlers4Api::EntityAnimalGetType                           |                                                              |
| ISettlers4Api::EntityBuildingGetType                         |                                                              |
| ISettlers4Api::EntityStoneGetLevel                           |                                                              |
| ISettlers4Api::EntityGetRole                                 |                                                              |
| ISettlers4Api::EntitygGetRoleClass                           |                                                              |
| ISettlers4Api::EntitygGetOwner                               |                                                              |
| **Landscape**                                                |                                                              |
| ISettlers4Api::LandscapeGetHeight                            |                                                              |
| ISettlers4Api::LandscapeGetType                              |                                                              |
| ISettlers4Api::LandscapeIsPond                               |                                                              |
| ISettlers4Api::LandscapeIsDarkLand                           |                                                              |
| ISettlers4Api::LandscapeIsDarkLandBorder                     |                                                              |
| ISettlers4Api::LandscapeGetFogOfWar                          |                                                              |
| ISettlers4Api::LandscapeIsFoundingStone                      |                                                              |
| ISettlers4Api::LandscapeGetResource                          |                                                              |
| ISettlers4Api::LandscapeSetResource                          |                                                              |
| ISettlers4Api::LandscapeGetObject                            |                                                              |
| ISettlers4Api::LandscapeGetOwner                             |                                                              |




## Remarks

The **ISettlers4Api** interface is obtained by calling [S4ApiCreate](S4ApiCreate) the function. 

This interface, like all COM interfaces, inherits the [IUnknown](https://docs.microsoft.com/en-us/windows/win32/api/unknwn/nn-unknwn-iunknown#methods) interface methods.

The LPSETTLERS4API type is defined as pointer to the **ISettlers4Api** interface.

```cpp

typedef interface ISettlers4Api  *LPSETTLERS4API;

```



## Requirements

|                       |                |
| --------------------- | -------------- |
| **Minimum API Level** | 1              |
| **Target Edition**    | Any            |
| **Header**            | S4ModApi.h |
| **Library**           | S4ModApi.lib   |
| **DLL**               | S4ModApi.dll   |



## See also

 [S4ApiCreate](S4ApiCreate)