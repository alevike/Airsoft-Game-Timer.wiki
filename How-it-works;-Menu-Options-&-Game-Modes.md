### Main Menu Overview
When the Airsoft Game Timer boots, you are presented with a main menu that allows you to select from several stand-alone and remote enabled game modes, as well as access utility and setup functions.

### Main Menu Items
**Search & Destroy**
Classic airsoft scenario where one team tries to plant and detonate a bomb, while the other defends and attempts to defuse it. Timer and wire cut logic are used.

**Sabotage**
Similar to Search & Destroy, but with different activation and defuse logic. Teams compete to sabotage or protect a target.

**Domination**
Teams compete to control a zone for the longest time. The timer tracks control changes and displays scores.

**Cut the Wire**
Players must cut the correct wire to defuse a bomb. The game uses multiple wire sensing pins to detect which wire is cut.

**Domination LoRa**
Online game mode using LoRa wireless communication to synchronize game state between multiple timer units.

**Domination History**
View historical results and scores from previous Domination games.

**Setup**
Access configuration options for game time, bomb time, arm time, sound, and password protection.

### Game Modes Detailed Description
**Search & Destroy**

_Objective:_ Attackers must plant a bomb and defenders must prevent detonation or defuse the bomb.

_Features:_
> * Timer for activation and detonation.
> * Keypad input for actions.
> * Visual and sound feedback via LCD and buzzer.


**Sabotage**

_Objective:_ Attackers attempt to sabotage a target, defenders try to stop them.

_Features:_

> * Similar to Search & Destroy, but with different activation/defuse logic.
> * Customizable arm and bomb times.

**Domination**

_Objective: _
Teams compete to control a zone for the longest cumulative time.

_Features:_
> * Zone control tracked via buttons or sensors.
> * Real-time score display.
> * Historical results available.


**Cut the Wire**

_Objective:_ 
Defuse the bomb by cutting the correct wire.

_Features:_

> * Multiple wire sensing pins (Wire1–Wire4, Common).
> * Random or preset wire selection.
> * Immediate feedback on success or failure.


**Domination LoRa**

_Objective:_ 
Same as Domination, but synchronized across multiple timer units using LoRa wireless.

_Features:_

* > LoRa module required.
* > Real-time communication between devices.


**Utility & Setup Menus**
> * _Game Time Setup:_ Set the duration for each game mode.
> * _Bomb Time Setup:_ Configure bomb activation and detonation times.
> * _Arm Time Setup:_ Set the time required to arm or disarm devices.
> * _Sound Settings:_ Enable or disable sound feedback.
> * _Password Protection:_ Set or change the password for menu access.
> * _NFC Setup:_ Configure NFC cards for player or team identification.
> * _LoRa Setup:_ Pair and reset LoRa modules for online game modes.
> * _Battery Info:_ View battery status (custom board only).
> * _Wire Setup:_ Configure which wires are used for defusing in Cut the Wire mode.

**Notes:**
Some menu options and game modes may be disabled or hidden depending on your hardware configuration.
For full details and customization, refer to the source code in the [src](vscode-file://vscode-app/c:/Users/ShopPC/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html) and [include](vscode-file://vscode-app/c:/Users/ShopPC/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html) folders.