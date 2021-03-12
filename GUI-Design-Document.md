# GUI Design Document

## Index

1. [Objective](https://github.com/MagiX7/Project-II/wiki/GUI-Design-Document#objective)
2. [Main menu](https://github.com/MagiX7/Project-II/wiki/GUI-Design-Document#main-menu)
3. [In-Game Interface](https://github.com/MagiX7/Project-II/wiki/GUI-Design-Document#in-game-interface-hud)
4. [Pause menu](https://github.com/MagiX7/Project-II/wiki/GUI-Design-Document#pause-menu)
5. [Victory and defeat](https://github.com/MagiX7/Project-II/wiki/GUI-Design-Document#victory-and-defeat-screen)

## Objective

The objective of this document is to explain and show the UI design and concepts for our new RPG game. With the objective to be as clear as possible in this document, it will be displayed multiple flow diagrams and UI concepts.

## Main menu

The main menu it will present the player with the following options: 

* **New Game**: It will start a new game from the beginning. In case there’s an existing game before, the moment the player saves the game, it will overwrite the previous one. 

* **Continue**: It will allow the player to continue the game from the last saved record. 

* **Options**: Redirects the player to the options menu, where he/she can change game attributes from the following options: 

  * **Fullscreen**: It will choose if he/she wants fullscreen on the game, being the other option windowed. 

  * **Music audio volume**: modifies the music volume. 

  * **FX audio volume**: modifies the FX volume.  

  * **VSync**: synchronize the frame rate of the game with the refreshing rate of the monitor to avoid tearing (desynchronization 
    between the game camera and the monitor). Usually, it caps the framerate to 60 FPS. 

  * **Button remapping**: this option will display a box with all the commands and its respective buttons on keyboard and gamepad, 
    and it will allow to change the key o button used for that command. 

  * **Back**: The player will return to the main menu. 

* **Credits**: The player will be send to the credits of the game, where there are the licenses of the assets used and the creators of the game. 

* **Exit**: It will pop a where ask for a confirmation from the player, after confirm the game will close.

_Concept of the main menu_

![](https://github.com/MagiX7/Project-II/blob/master/docs/Wiki%20Files/GUI%20Document/main_menu_concept.png)

_Main menu workflow_

![](https://github.com/MagiX7/Project-II/blob/master/docs/Wiki%20Files/GUI%20Document/main_menu_workflow.png)

## In-Game Interface (HUD)

Thinking of the HUD, we will have two types, exploration HUD and in-battle HUD:

**Exploration HUD:**

* **Inventory menu**: clicking a key, the game will display a box where show the items saved by the player, the characters items 
equipped on them and it will be the place where we can equip our characters with clothes or weapons that the player will get fighting. 

* **Map**: clicking a key, the game will present a box where show the map explored by the player, when the player discovers new parts of the map they will reveal on the map, we will use fog of war mechanic to do this.

**In-Battle HUD**:

* **Health and Skill Points Bar**: It will be a box where are numerous rectangles which show the health and Skill points, accompanied by their respective number (actual points/maximum points), of every character. 

* **Actions in battle**: It will be a box with multiple options: 

  * **Attack**: the character will attack with a default attack 

  * **Skill**: every character will have different set of skills; the box will show the different options for skills and a back button to go back to the actions in battle options.

  *  **Defense**: the character with take a defensive position and will receive less damage from the enemy.
  
  * **Object**: the player can choose, between his items, which one will use, every item have diferents actions, like healing, more damage/defense, etc.

* **Arrow Pointing character**: there are two arrows, one that shows the player with which character will do the action is choosing, and other that shows on which enemy is going to do the action. 

_Concept of the HUD_

![](https://github.com/MagiX7/Project-II/blob/master/docs/Wiki%20Files/GUI%20Document/battle_concept.png)

_HUD workflow_

![](https://github.com/MagiX7/Project-II/blob/master/docs/Wiki%20Files/GUI%20Document/battle_workflow.png)

## Pause menu

The pause menu, appearing when the player clicks the pause key, it will show options similar to the main menu. It will display on the middle of the screen on a box titled PAUSE and some rectangles containing the different options to choose. It will be the following ones: 

* **Resume game**: This option will close the pause menu and the gameplay will continue. 

* **Save/Load**: This option will display a box which will ask the player if wants to save/overwrite the game file or load the existing one, if there’s one. 

* **Options**: It will redirect to the options menu where the player can change game attributes like fullscreen, audio volume, vsync, button remapping, and go back to pause menu. 

* **Return to main menu**: the option will send the player to the main menu of the game. 

* **Exit game**: this option will close the game 

_Concept of the pause menu_

![](https://github.com/MagiX7/Project-II/blob/master/docs/Wiki%20Files/GUI%20Document/pause_menu_concept.png)

_Pause menu workflow_

![](https://github.com/MagiX7/Project-II/blob/master/docs/Wiki%20Files/GUI%20Document/pause_menu_workflow.png)

## Victory and defeat screen

Depending on the result of the battle it will appear different screens: 

**Both**

* **Victory or Defeat title**: it shows, big and clear, if you win or lose. 

**Victory**

* **Experience gained**: It will be a box where are a bar for every character, which shows how many experience the character gained in that battle, and if he/she complete that bar, it will show that he/she level up. 

* **Items obtained**: It will be a rectangle where it shows the items (clothes, weapons, rings, potions, etc) obtained by winning the battle. 

**Defeat**

It will show two rectangles with different options: 

* **Continue**: when click this option the player will appear on the last saved point of the game. 

* **Return to Title**: this option will send the player to the main menu, and when the player come back to play, he/she will appear on the last saved point of the game.

_Concept of the victory and defeat screen_

![](https://github.com/MagiX7/Project-II/blob/master/docs/Wiki%20Files/GUI%20Document/win_lose_screen_concept.png)

_Victory and defeat screen workflow_

![](https://github.com/MagiX7/Project-II/blob/master/docs/Wiki%20Files/GUI%20Document/win_lose_screen_workflow.png)

[Return to index](https://github.com/MagiX7/Project-II/wiki/GUI-Design-Document#index)

[Return Home](https://github.com/MagiX7/Project-II/wiki)