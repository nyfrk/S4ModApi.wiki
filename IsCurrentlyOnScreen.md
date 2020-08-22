#  ISettlers4Api::IsCurrentlyOnScreen method

Checks whether a specified UI element of the game is currently visible on to the user.



## Syntax

```cpp
BOOL ISettlers4Api::IsCurrentlyOnScreen(
	S4_GUI_ENUM dwObject
);
```



## Parameters

`dwObject`

This parameter can be one of the following values.

| Value                                  | Meaning                                |
| :------------------------------------- | :------------------------------------- |
| **S4_SCREEN_MAINMENU**<br />1 | The main menu screen of the game. |
| **S4_SCREEN_TUTORIAL**<br />2 | The screen opened when clicking the tutorial button on the main menu. |
| **S4_SCREEN_ADDON**<br />3 | The screen opened when clicking the add on button on the main menu. |
| **S4_SCREEN_MISSIONCD**<br />4 | The screen opened when clicking the mission cd button on the main menu. |
| **S4_SCREEN_NEWWORLD**<br />5 | The screen opened when clicking the new world button on the main menu. |
| **S4_SCREEN_NEWWORLD2**<br />6 | |
| **S4_SCREEN_SINGLEPLAYER**<br />7 | The screen opened when clicking the singleplayer button on the main menu. |
| **S4_SCREEN_MULTIPLAYER**<br />8 | The screen opened when clicking the multiplayer button on the main menu. |
| **S4_SCREEN_LOADGAME**<br />9 | The screen opened when clicking the load game button on the main menu. |
| **S4_SCREEN_CREDITS**<br />10 | The screen opened when clicking the credits button on the main menu. |
| **S4_SCREEN_ADDON_TROJAN**<br />11 | The screen opened when clicking on the trojan campaign in the add on menu. |
| **S4_SCREEN_ADDON_ROMAN**<br />12 | The screen opened when clicking on the roman campaign in the add on menu. |
| **S4_SCREEN_ADDON_MAYAN**<br />13 | The screen opened when clicking on the mayan campaign in the add on menu. |
| **S4_SCREEN_ADDON_VIKING**<br />14 | The screen opened when clicking on the viking campaign in the add on menu. |
| **S4_SCREEN_ADDON_SETTLE**<br />15 | The screen opened when clicking on the settle campaign in the add on menu. |
| **S4_SCREEN_MISSIONCD_ROMAN**<br />16 | The screen opened when clicking on the roman campaign in the mission cd menu. |
| **S4_SCREEN_MISSIONCD_VIKING**<br />17 | The screen opened when clicking on the viking campaign in the mission cd menu. |
| **S4_SCREEN_MISSIONCD_MAYAN**<br />18 | The screen opened when clicking on the mayan campaign in the mission cd menu. |
| **S4_SCREEN_MISSIONCD_CONFL**<br />19 | The screen opened when clicking on the conflict campaign in the mission cd menu. |
| **S4_SCREEN_SINGLEPLAYER_CAMPAIGN**<br />20 | The screen opened when clicking on the three tribes campaign in the singleplayer menu. |
| **S4_SCREEN_SINGLEPLAYER_DARKTRIBE**<br />21 | The screen opened when clicking on the dark tribe campaign in the singleplayer menu. |
| **S4_SCREEN_SINGLEPLAYER_MAPSELECT_SINGLE**<br />22 | The screen opened when clicking on the map selection in the singleplayer menu. |
| **S4_SCREEN_SINGLEPLAYER_MAPSELECT_MULTI**<br />23 | The screen opened when clicking on the multiplayer maps filter in the singleplayer map selection menu. |
| **S4_SCREEN_SINGLEPLAYER_MAPSELECT_RANDOM**<br />24 | The screen opened when clicking on the random maps button in the singleplayer map selection menu. |
| **S4_SCREEN_SINGLEPLAYER_MAPSELECT_USER**<br />25 | The screen opened when clicking on the user maps filter in the singleplayer map selection menu. |
| **S4_SCREEN_SINGLEPLAYER_LOBBY**<br />26 | The screen opened when starting a singleplayer map. That is the list of the AI players and their starting positions. |
| **S4_SCREEN_MULTIPLAYER_MAPSELECT_MULTI**<br />27 | The screen opened when clicking on the multiplayer maps filter in the multiplayer map selection menu. |
| **S4_SCREEN_MULTIPLAYER_MAPSELECT_RANDOM**<br />28 | The screen opened when clicking on the random maps button in the multiplayer map selection menu. |
| **S4_SCREEN_MULTIPLAYER_MAPSELECT_USER**<br />29 | The screen opened when clicking on the user maps filter in the multiplayer map selection menu. |
| **S4_SCREEN_MULTIPLAYER_LOBBY**<br />30 | The screen opened when starting a multiplayer map. That is the list of the connected players, the AI players and their starting positions. It also has a chat area in that screen. |
| **S4_SCREEN_LOADGAME_CAMPAIGN**<br />31 | The screen opened when clicking the campaign filter in the load game menu. |
| **S4_SCREEN_LOADGAME_MAP**<br />32 | The screen opened when clicking the map filter in the load game menu. |
| **S4_SCREEN_LOADGAME_MULTIPLAYER**<br />33 | The screen opened when clicking the multiplayer filter in the load game menu. |
| **S4_SCREEN_AFTERGAME_SUMMARY**<br />34 | The screen opened when the player leaves a game. That shows the summary and stats of the game. |
| **S4_SCREEN_AFTERGAME_DETAILS**<br />35 | The screen that is opened when the player clicks on a players name in the aftergame summary screen. |
| **S4_SCREEN_INGAME**<br />36 | The screen when in game. That is if the player is not in any of the menu screens. |
| **S4_SCREEN_MISSION_DESCRIPTION**<br />37 | The screen that shows a mission description of a campaign map. User maps can have that too. If no description is available the game skips this screen. |
| **S4_MENU_EXTRAS_SAVE**<br />38 | The in-game save menu. That is opened when clicking the extras button in the top left corner. |
| **S4_MENU_EXTRAS_MISSION**<br />39 | The in-game mission description. That is opened when clicking the extras button in the top left corner and then choosing the 2nd sub menu. |
| **S4_MENU_EXTRAS_CHATSETTINGS**<br />40 | The in-game chat options. That is opened when clicking the extras button in the top left corner and then choosing the 3rd sub menu. |
| **S4_MENU_EXTRAS_QUIT**<br />41 | The in-game quit menu. That is opened when clicking the extras button in the top left corner and then choosing the 4th sub menu. |
| **S4_MENU_SETTINGS_GRAPHICS**<br />42 | The in-game graphics menu. That is opened when clicking the settings button in the top left corner and then choosing the 1st sub menu. It is empty in the history edition. |
| **S4_MENU_SETTINGS_AUDIO**<br />43 | The in-game audio menu. That is opened when clicking the settings button in the top left corner and then choosing the 2nd sub menu. |
| **S4_MENU_SETTINGS_GAME**<br />44 | The in-game game settings menu. That is opened when clicking the settings button in the top left corner and then choosing the 3rd sub menu. |
| **S4_MENU_SETTINGS_NOTIFICATIONS**<br />45 | The in-game game notification settings menu. That is opened when clicking the settings button in the top left corner and then choosing the 4th sub menu. |
| **S4_MENU_BUILDINGS_FOUNDATION**<br />46 | The 1st in-game building menu. |
| **S4_MENU_BUILDINGS_METAL**<br />47 | The 2nd in-game building menu. |
| **S4_MENU_BUILDINGS_FOOD**<br />48 | The 3rd in-game building menu. |
| **S4_MENU_BUILDINGS_MISC**<br />49 | The 4th in-game building menu. |
| **S4_MENU_BUILDINGS_MISC_DECOSUB**<br />50 | The deco objects sub menu of the 4th in-game building menu. |
| **S4_MENU_BUILDINGS_MILITARY**<br />51 | The 5th in-game building menu. |
| **S4_MENU_SETTLERS_SUMMARY**<br />52 | |
| **S4_MENU_SETTLERS_WORKERS**<br />53 | |
| **S4_MENU_SETTLERS_SPECIALISTS**<br />54 | |
| **S4_MENU_SETTLERS_SEARCH**<br />55 | |
| **S4_MENU_GOODS_SUMMARY**<br />56 | |
| **S4_MENU_GOODS_DISTRIBUTION**<br />57 | |
| **S4_MENU_GOODS_PRIORITY**<br />58 | |
| **S4_MENU_STATISTICS_WARRIORS**<br />59 | |
| **S4_MENU_STATISTICS_LAND**<br />60 | |
| **S4_MENU_STATISTICS_GOODS**<br />61 | |
| **S4_MENU_UNITSELECTION_DONKEY**<br />62 | The panel that is shown when a donkey is selected. |
| **S4_MENU_UNITSELECTION_MILITARY**<br />63 | The panel that is shown when military units are selected. |
| **S4_MENU_UNITSELECTION_SPECIALISTS**<br />64 | The panel that is shown when specialists are selected. |
| **S4_MENU_UNITSELECTION_VEHICLES**<br />65 | The panel that is shown when vehicles are selected. |
| **S4_MENU_UNITSELECTION_FERRY**<br />66 | The panel that is shown when a ferry is selected. |
| **S4_MENU_UNITSELECTION_TRADINGVEHICLE**<br />67 | The panel that is shown when a trading vehicle is selected. |
| **S4_MENU_UNITSELECTION_SUB_SPELLS**<br />68 | The sub menu that is shown for choosing a spell to cast. |
| **S4_MENU_UNITSELECTION_SUB_GROUPINGS**<br />69 | The sub menu that is shown for choosing selection group. |
| **S4_MENU_SELECTION_SUB_TRADE**<br />70 | The sub menu that is shown for choosing goods to trade with a trade vehicle. |
| **S4_MENU_SELECTION_SUB_BUILDVEHICLE**<br />71 | The sub menu that is shown when choosing a vehicle to build in the shipyard or vehicle manufacture. |
| **S4_MENU_SELECTION_SUB_BARRACKS**<br />72 | The sub menu of the barracks. |



## Return value

Returns **TRUE** if the specified UI element is visible, **FALSE** otherwise.



## Remarks

This method currently does not work for the gold edition of the game. This is considered a bug and pull requests that fix this are welcome.

Not every menu is yet added to the list. The list is expanding in the future. For example a enum value for checking whether the player is currently setting the work area of a building, weapon smith sub menus or a value for the selection panels of each building in the game.

Known bugs cause some of the options currently not working in an exclusive manner. For example S4_SCREEN_ADDON and S4_SCREEN_SINGLEPLAYER_MAPSELECT_RANDOM are equivalent. Some of the values are simply not yet implemented like S4_SCREEN_CREDITS. This is considered a bug and pull requests that fix these problems are welcome. Here is a list of the problematic values.

| Value                                   | Problem                                                      |
| --------------------------------------- | ------------------------------------------------------------ |
| S4_SCREEN_ADDON                         | equivalent to <br />S4_SCREEN_SINGLEPLAYER_MAPSELECT_RANDOM  |
| S4_SCREEN_MISSIONCD                     | equivalent to <br />S4_SCREEN_SINGLEPLAYER_MAPSELECT_USER,<br/>S4_SCREEN_SINGLEPLAYER_MAPSELECT_SINGLE, <br/>S4_SCREEN_SINGLEPLAYER_MAPSELECT_MULTI |
| S4_SCREEN_NEWWORLD                      | equivalent to<br />S4_SCREEN_NEWWORLD2                       |
| S4_SCREEN_NEWWORLD2                     | equivalent to<br />S4_SCREEN_NEWWORLD                        |
| S4_SCREEN_CREDITS                       | not yet implemented                                          |
| S4_SCREEN_SINGLEPLAYER_MAPSELECT_RANDOM | equivalent to <br />S4_SCREEN_ADDON                          |
| S4_SCREEN_SINGLEPLAYER_MAPSELECT_SINGLE | equivalent to <br />S4_SCREEN_SINGLEPLAYER_MAPSELECT_USER,<br/>S4_SCREEN_MISSIONCD, <br/>S4_SCREEN_SINGLEPLAYER_MAPSELECT_MULTI |
| S4_SCREEN_SINGLEPLAYER_MAPSELECT_MULTI  | equivalent to <br />S4_SCREEN_SINGLEPLAYER_MAPSELECT_USER,<br/>S4_SCREEN_MISSIONCD, <br/>S4_SCREEN_SINGLEPLAYER_MAPSELECT_SINGLE |
| S4_SCREEN_SINGLEPLAYER_MAPSELECT_USER   | equivalent to <br />S4_SCREEN_SINGLEPLAYER_MAPSELECT_MULTI,<br/>S4_SCREEN_MISSIONCD, <br/>S4_SCREEN_SINGLEPLAYER_MAPSELECT_SINGLE |
| S4_SCREEN_SINGLEPLAYER_LOBBY            | equivalent to<br />S4_SCREEN_MULTIPLAYER_LOBBY               |
| S4_SCREEN_MULTIPLAYER_MAPSELECT_MULTI   | equivalent to<br />S4_SCREEN_MULTIPLAYER_MAPSELECT_USER,<br />S4_SCREEN_MISSION_DESCRIPTION (only for mission cd descriptions) |
| S4_SCREEN_MULTIPLAYER_MAPSELECT_USER    | equivalent to<br />S4_SCREEN_MULTIPLAYER_MAPSELECT_MULTI,<br />S4_SCREEN_MISSION_DESCRIPTION (only for mission cd descriptions) |
| S4_SCREEN_MULTIPLAYER_LOBBY             | equivalent to<br />S4_SCREEN_SINGLEPLAYER_LOBBY              |
| S4_SCREEN_LOADGAME_CAMPAIGN             | equivalent to<br />S4_SCREEN_LOADGAME_MAP,<br />S4_SCREEN_LOADGAME_MULTIPLAYER |
| S4_SCREEN_LOADGAME_MAP                  | equivalent to<br />S4_SCREEN_LOADGAME_CAMPAIGN,<br />S4_SCREEN_LOADGAME_MULTIPLAYER |
| S4_SCREEN_LOADGAME_MULTIPLAYER          | equivalent to<br />S4_SCREEN_LOADGAME_MAP,<br />S4_SCREEN_LOADGAME_CAMPAIGN |
| S4_SCREEN_MISSION_DESCRIPTION           | Only when in mission cd descriptions this is equivalent to <br />S4_SCREEN_MULTIPLAYER_MAPSELECT_MULTI,<br />S4_SCREEN_MULTIPLAYER_MAPSELECT_USER |



## Requirements

|                       |                 |
| --------------------- | --------------- |
| **Minimum API Level** | 1               |
| **Target Edition**    | History Edition |
| **Header**            | S4ModApi.h  |
| **Library**           | S4ModApi.lib    |
| **DLL**               | S4ModApi.dll    |



## See also

[ISettlers4Api](ISettlers4Api)