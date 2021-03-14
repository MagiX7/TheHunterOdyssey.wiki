## Index

- [Game Pillars](https://github.com/MagiX7/Project-II/wiki/Game-Design-Document#game-pillars)
- [Narrative Structure](https://github.com/MagiX7/Project-II/wiki/Game-Design-Document#narrative-structure)
- [Controls](https://github.com/MagiX7/Project-II/wiki/Game-Design-Document#controls)
  - [Keyboard](https://github.com/MagiX7/Project-II/wiki/Game-Design-Document#keyboard)
  - [Controls with Xbox gamepad](https://github.com/MagiX7/Project-II/wiki/Game-Design-Document#controls-with-xbox-gamepad)
- [Gameplay Features](https://github.com/MagiX7/Project-II/wiki/Game-Design-Document#gameplay-features)
- [Maps](https://github.com/MagiX7/Project-II/wiki/Game-Design-Document#maps)
- [Enemies](https://github.com/MagiX7/Project-II/wiki/Game-Design-Document#enemies)
- [Artificial Intelligence](https://github.com/MagiX7/Project-II/wiki/Game-Design-Document#artificial-intelligence)
- [Items stats](https://github.com/MagiX7/Project-II/wiki/Game-Design-Document#items-stats)
  - [Stats](https://github.com/MagiX7/Project-II/wiki/Game-Design-Document#stats)
  - [Effects](https://github.com/MagiX7/Project-II/wiki/Game-Design-Document#effects)
  - [Equipment](https://github.com/MagiX7/Project-II/wiki/Game-Design-Document#equipment)
  - [Items](https://github.com/MagiX7/Project-II/wiki/Game-Design-Document#items)
  - [Key Items](https://github.com/MagiX7/Project-II/wiki/Game-Design-Document#key-items)
- [Quests and puzzles](https://github.com/MagiX7/Project-II/wiki/Game-Design-Document#quests-and-puzzles)
***

## Game Pillars

- Turn-based combat

- Puzzles

- Narrative

## Narrative Structure

- ORIENTATION (BEGINNING):

The protagonist is a bounty hunter who arrives in a town after hearing the news that paralyzed the kingdom, the prince was kidnapped by an ancient monster and is holding him in the dungeons, the king has made it known throughout the kingdom that he who frees his son will have the greatest reward ever seen in history, the protagonist is willing to put his life in danger to complete the mission and be the richest man in the known world.

- COMPLICATION AND EVENTS (MIDDLE):

The protagonist, after preparing in the town, goes to the great dungeon, but on the way he is stopped by a group of people made up of a thief and two magicians, in the conversation they comment that hundreds of people have tried to complete the mission without success. and that none of them has returned alive, they also tell him that his team is missing a warrior and they offer him to join the team, at which point the protagonist must decide whether to accept or not.

- RESOLUTION (ENDING):

When they are ready, the protagonists will enter the dungeon together to fulfill their mission and they will realize that they have been trapped, in order to reach the final show they must complete various puzzles, missions, defeat enemies that are in the dungeon, get keys and go unlocking new areas to reach the final monster, and save the prince.

## Controls

### Keyboard

In Game:

- [W] Move Forward

- [A] Move Left

- [D] Move Right

- [ESC] Open Menu

- [E] Open Inventory

In Menu - inventory - combat:

- [Left Click] Interact with objects and the UI buttons

### Controls with Xbox gamepad:

In Game:

- [Left Joystick] Move the player

- [Y] Open Inventory

- [Start Button] Open Menu

In Menu - inventory - combat:

- [A] accept

- [B] Decline or go back

- [Left Joystick and pad] Move the selection 

## Gameplay Features

- Turn-based combat system

- Puzzles

- Inventory system

## Maps

The village is were the game starts, it has some important locations like the INN, where the player can recover their life and magic points, the shop, where the player can buy new items fot the battle, and the bar where the player will meet the thief and will join the team. In this area will be some NPCs and their houses wich you can talk and explore for getting new items.

![](https://github.com/MagiX7/Project-II/blob/master/docs/Wiki%20Files/Game%20Design%20Document/village.png)

The graveyard is the connection between the village and the dungeon, there are some graves and you can explore them to get new items.

![](https://github.com/MagiX7/Project-II/blob/master/docs/Wiki%20Files/Game%20Design%20Document/graveyard.png)

The start of the game will be on the village but the main area of the game is the dungeon, this area is like a big puzzle itself, it is designed to be explored so the player will advance by collecting key items in order to reach the final boss of the game.
The dungeon map is below, as you can see there are different main areas that can be unlocked by collecting the key items needed. The diagram shows how all the doors and key items are connected, the door and the key are related by their colour so you can see wich door will be unlocked by witch key item.

![](https://github.com/MagiX7/Project-II/blob/master/docs/Wiki%20Files/Game%20Design%20Document/map.png)

## Enemies

These are some of the enemies the player will find on the dungeon. All the enemies of the game will have defined stats and their artificial intelligence wich will be explained later. The first two enemies will be bosses of the game, they are the golem and the executioner, the golem will have a high amount of life and the executioner will cast the spell death randomly killing some of the allies.
The other two enemies will be present as random encounters on the dungeon, the floating skull will deal magic damage while the flying eye will deal physical damage.

![](https://github.com/MagiX7/Project-II/blob/master/docs/Wiki%20Files/Game%20Design%20Document/enemies.png)

## Artificial Intelligence

Of the four types of artificial intelligence that exist, we will use the most basic of all, the state machine, that is, we will assign the NPCs a defined state to perform certain actions if a series of conditions are met and depending on the characteristics of each enemy to be defined below. In the game there will be 3 enemies that the player must defeat plus the final boss. These are the characteristics of each enemy.

- First enemy:

This first enemy will have very high life points and a very small ability to do damage with his attacks, that is, his attacks do little damage. In this case, artificial intelligence will have to make its decisions prioritizing attacks over all other actions, bearing in mind that the decisions to protect itself or to try to dodge the player's attacks will have a lot of life, and in this case its decisions they will be based mainly on attacking and trying to do as much damage as possible.

- Second enemy:

The second enemy will be the opposite of the previous one in this case it will have few life points, but a very powerful attack, in this way the AI ​​will make its decisions prioritizing the defenses of the player's attack and attacking from time to time doing a lot of damage to the player, This enemy will give more value to the decisions to defend himself because he has little life, and will give less importance to the attacks because theirs are very powerful, all this will vary according to the life of the enemy and the player, because if the player has little life the attack will be prioritized to defeat him.

- Third enemy:

In this case the enemy will be balanced in terms of defense and attack but will be very agile dodging the player's attacks, the AI ​​of this enemy will focus on dodging attacks and making quick attacks on the player, having this agility the AI ​​will give it more importance to the actions of dodging and moving through the terrain and will make fewer decisions of attack or defense, always subject to variations according to the state of the player's life.

- Final boss:

The final boss will be a combination of all the previous ones, it will have many life points, a very powerful attack and a lot of agility, in this case the AI ​​will not have preferences over any action because the enemy is very equipped with defense and attack, it will only have preferences according to his own state or that of the player, if the enemy is about to die it will prioritize the defense and if the AI ​​detects that the player is about to die it will prioritize the attack.

## Items Stats

### Stats

- Defense

- Magic

- Strenght

- Agility

### Effects

| Effect | Sprite | Description |
| ---- |  ------ |----------- |
| Poison | ![](https://github.com/MagiX7/Project-II/blob/master/docs/Wiki%20Files/Game%20Design%20Document/poison.png) | The character life drops each turn |
| Silence | ![](https://github.com/MagiX7/Project-II/blob/master/docs/Wiki%20Files/Game%20Design%20Document/silence.png) | Impossibility to cast spells |
| Death | ![](https://github.com/MagiX7/Project-II/blob/master/docs/Wiki%20Files/Game%20Design%20Document/death.png) | Small amount of % to instakill |
| Slow | ![](https://github.com/MagiX7/Project-II/blob/master/docs/Wiki%20Files/Game%20Design%20Document/slow.png) | Decreases characters agility |
| Sleep | ![](https://github.com/MagiX7/Project-II/blob/master/docs/Wiki%20Files/Game%20Design%20Document/sleep.png) | The character loses 3 turns (unless it gets hit) |
| Reven | ![](https://github.com/MagiX7/Project-II/blob/master/docs/Wiki%20Files/Game%20Design%20Document/reven.png) | The character act on his own for 5 turns |

### Equipment

| Equipment | Sprite | Description |
| ---- | ------ | ----------- |
| Knight Helmet | ![](https://github.com/MagiX7/Project-II/blob/master/docs/Wiki%20Files/Game%20Design%20Document/knight_helmet.png) | +3% Str / +5% Def / -2% Ag / -6% Mag |
| Thief Cap | ![](https://github.com/MagiX7/Project-II/blob/master/docs/Wiki%20Files/Game%20Design%20Document/thief_cap.png) | +2% Str / +6% Ag / -4% Def / -4% Mag |
| Wizard Cap | ![](https://github.com/MagiX7/Project-II/blob/master/docs/Wiki%20Files/Game%20Design%20Document/wizard_cap.png) | +5% Mag / +3% Ag / -2% Def / -6% Str |
| Healer Cap | ![](https://github.com/MagiX7/Project-II/blob/master/docs/Wiki%20Files/Game%20Design%20Document/healer_cap.png) | +4% Str / +3% Def / -3% Ag / +4% Mag |
| Knight Armour | ![](https://github.com/MagiX7/Project-II/blob/master/docs/Wiki%20Files/Game%20Design%20Document/knight_armour.png) | +10% Str / +15% Def / -20% Ag / -10% Mag |
| Thief Breastplate | ![](https://github.com/MagiX7/Project-II/blob/master/docs/Wiki%20Files/Game%20Design%20Document/thief_breastplate.png) | +5% Str / +25% Ag / -10% Def / -15% Mag |
| Wizard Coat | ![](https://github.com/MagiX7/Project-II/blob/master/docs/Wiki%20Files/Game%20Design%20Document/wizard_coat.png) | +20% Mag / +10% Ag / -5% Def / -15% Str |
| Healer Coat | ![](https://github.com/MagiX7/Project-II/blob/master/docs/Wiki%20Files/Game%20Design%20Document/healer_coat.png) | -20% Str / +15% Def / -10% Ag / +20 Mag |
| Knight Boots | ![](https://github.com/MagiX7/Project-II/blob/master/docs/Wiki%20Files/Game%20Design%20Document/knight_boots.png) | +1% Str / +1.5% Def / -2% Ag / -1% Mag |
| Thief Boots | ![](https://github.com/MagiX7/Project-II/blob/master/docs/Wiki%20Files/Game%20Design%20Document/thief_boots.png) | +0.5% Str / +2.5% Ag / -1% Def / -1.5% Mag |
| Wizard Boots | ![](https://github.com/MagiX7/Project-II/blob/master/docs/Wiki%20Files/Game%20Design%20Document/wizard_boots.png) | +2% Mag / +1% Ag / -0.5% Def / -1.5% Str |
| Healer Boots | ![](https://github.com/MagiX7/Project-II/blob/master/docs/Wiki%20Files/Game%20Design%20Document/healer_boots.png) | -2% Str / +1.5% Def / -1% Ag / +2 Mag |
| Elden Ring | ![](https://github.com/MagiX7/Project-II/blob/master/docs/Wiki%20Files/Game%20Design%20Document/elden_ring.png) | +25% Str / +25% Def / +25% Ag / +25% Mag |
| God Ring | ![](https://github.com/MagiX7/Project-II/blob/master/docs/Wiki%20Files/Game%20Design%20Document/god_ring.png) | Revives you once time each battle |
| Hefesto Ring | ![](https://github.com/MagiX7/Project-II/blob/master/docs/Wiki%20Files/Game%20Design%20Document/hefesto_ring.png) | Gives you immunity to fire |
| Leviathan Ring | ![](https://github.com/MagiX7/Project-II/blob/master/docs/Wiki%20Files/Game%20Design%20Document/leviathan_ring.png) | Gives you immunity to water |
| Boreas Ring | ![](https://github.com/MagiX7/Project-II/blob/master/docs/Wiki%20Files/Game%20Design%20Document/boreas_ring.png) | Gives you immunity to ice |
| Kuchau Ring | ![](https://github.com/MagiX7/Project-II/blob/master/docs/Wiki%20Files/Game%20Design%20Document/kuchau_ring.png) | Gives you immunity to lightning |
| Copper Sword | ![](https://github.com/MagiX7/Project-II/blob/master/docs/Wiki%20Files/Game%20Design%20Document/copper_sword.png) | 100 damage points |
| Iron Sword | ![](https://github.com/MagiX7/Project-II/blob/master/docs/Wiki%20Files/Game%20Design%20Document/iron_sword.png) | 150 damage points |
| God Sword | ![](https://github.com/MagiX7/Project-II/blob/master/docs/Wiki%20Files/Game%20Design%20Document/god_sword.png) | 200 damage points |
| Short Knife | ![](https://github.com/MagiX7/Project-II/blob/master/docs/Wiki%20Files/Game%20Design%20Document/short_knife.png) | 80 damage points |
| Silver Knife | ![](https://github.com/MagiX7/Project-II/blob/master/docs/Wiki%20Files/Game%20Design%20Document/silver_knife.png) | 120 damage points |
| Diamond Knife | ![](https://github.com/MagiX7/Project-II/blob/master/docs/Wiki%20Files/Game%20Design%20Document/diamond_knife.png) | 160 damage points |
| Wood Staff | ![](https://github.com/MagiX7/Project-II/blob/master/docs/Wiki%20Files/Game%20Design%20Document/wood_staff.png) | 100 magical points |
| Metal Staff | ![](https://github.com/MagiX7/Project-II/blob/master/docs/Wiki%20Files/Game%20Design%20Document/iron_staff.png) | 150 magical points |
| Dragon Staff | ![](https://github.com/MagiX7/Project-II/blob/master/docs/Wiki%20Files/Game%20Design%20Document/dragon_staff.png) | 200 magical points |
| Wood Wand | ![](https://github.com/MagiX7/Project-II/blob/master/docs/Wiki%20Files/Game%20Design%20Document/wood_wand.png) | 100 magical points |
| Thunder Wand | ![](https://github.com/MagiX7/Project-II/blob/master/docs/Wiki%20Files/Game%20Design%20Document/thunder_wand.png) | 150 magical points |
| Fairy Wand | ![](https://github.com/MagiX7/Project-II/blob/master/docs/Wiki%20Files/Game%20Design%20Document/fairy_wand.png) | 200 magical points |

### Items

| Item | Sprite | Description |
| ---- | ------ | ----------- |
| Potion | ![](https://github.com/MagiX7/Project-II/blob/master/docs/Wiki%20Files/Game%20Design%20Document/potion.png) | Restores a small amount of life |
| Ultra Potion | ![](https://github.com/MagiX7/Project-II/blob/master/docs/Wiki%20Files/Game%20Design%20Document/ultra_potion.png) | Restores a considerable amount of life |
| Omni Potion | ![](https://github.com/MagiX7/Project-II/blob/master/docs/Wiki%20Files/Game%20Design%20Document/omni_potion.png) | Restores all life to all team members |
| Fairy Tear | ![](https://github.com/MagiX7/Project-II/blob/master/docs/Wiki%20Files/Game%20Design%20Document/fairy_tear.png) | Restores a small amount of mana |
| Fairy Wing | ![](https://github.com/MagiX7/Project-II/blob/master/docs/Wiki%20Files/Game%20Design%20Document/fairy_wing.png) | Restores a considerable amount of mana |
| Fairy in a bottle | ![](https://github.com/MagiX7/Project-II/blob/master/docs/Wiki%20Files/Game%20Design%20Document/fairy_in_a_bottle.png) | Restore all mana to all team members |
| Elixir of Gods | ![](https://github.com/MagiX7/Project-II/blob/master/docs/Wiki%20Files/Game%20Design%20Document/elixir_of_gods.png) | Restores all life and mana to all team members |
| God Hand | ![](https://github.com/MagiX7/Project-II/blob/master/docs/Wiki%20Files/Game%20Design%20Document/god_hand.png) | Revive a fallen ally |
| Alcohol | ![](https://github.com/MagiX7/Project-II/blob/master/docs/Wiki%20Files/Game%20Design%20Document/alcohol.png) | Increments the character strength but lowers the defense |
| Hermes feet | ![](https://github.com/MagiX7/Project-II/blob/master/docs/Wiki%20Files/Game%20Design%20Document/hermes_feet.png) | Increments the ally agility |
| Antidote | ![](https://github.com/MagiX7/Project-II/blob/master/docs/Wiki%20Files/Game%20Design%20Document/antidote.png) | Neutralizes poison effect |
| Lira | ![](https://github.com/MagiX7/Project-II/blob/master/docs/Wiki%20Files/Game%20Design%20Document/lira.png) | Neutralizes silence effect |
| Horn | ![](https://github.com/MagiX7/Project-II/blob/master/docs/Wiki%20Files/Game%20Design%20Document/horn.png) | Wakes up one character |
| Straitjacket | ![](https://github.com/MagiX7/Project-II/blob/master/docs/Wiki%20Files/Game%20Design%20Document/straitjacket.png) | Cures Reven |

### Key Items

| Key Item | Sprite | Description |
| ---- | ------ | ----------- |
| Red Key | ![](https://github.com/MagiX7/Project-II/blob/master/docs/Wiki%20Files/Game%20Design%20Document/red_key_item.png) | Opens the north Final Boss area |
| Blue Key | ![](https://github.com/MagiX7/Project-II/blob/master/docs/Wiki%20Files/Game%20Design%20Document/blue_key_item.png) | Opens the east side area |
| Yellow Key | ![](https://github.com/MagiX7/Project-II/blob/master/docs/Wiki%20Files/Game%20Design%20Document/yellow_key_item.png) | Opens the west side area |
| Green Key | ![](https://github.com/MagiX7/Project-II/blob/master/docs/Wiki%20Files/Game%20Design%20Document/green_key_item.png) | Opens the First Boss room |
| Rusty Key | ![](https://github.com/MagiX7/Project-II/blob/master/docs/Wiki%20Files/Game%20Design%20Document/rusty_key_item.png) | Opens the chest room |
| Heavy Rock | ![](https://github.com/MagiX7/Project-II/blob/master/docs/Wiki%20Files/Game%20Design%20Document/heavy_rock.png) | It can be used by putting it on a plate |
| Orb Fragment x2 | ![](https://github.com/MagiX7/Project-II/blob/master/docs/Wiki%20Files/Game%20Design%20Document/orb_fragment.png) | Combined with the others parts gives access to the separated room |
| Orb Power x2 | ![](https://github.com/MagiX7/Project-II/blob/master/docs/Wiki%20Files/Game%20Design%20Document/orb_power.png) | Combined with the others parts gives access to the separated room |

## Quests and Puzzles

There will be three main puzzles on the game.

The first one is the mirror room where you will be controlling two characters at the same time, one is you and the other is your mirror side, wich will be moving the opposite side of your character. The objective is to reach the end of the room and get the key objects to advance on the game. Here is the puzzle diagram:

![](https://github.com/MagiX7/Project-II/blob/master/docs/Wiki%20Files/Game%20Design%20Document/puzzle_2.png)

The second one is the ice block room, in this one you will need to think your movements in order to reach the X with the ice block, the problem is that the ice block don't stop unless it reach a rock, so the player will need to think his actions for completing this puzzle. Here is the puzzle diagram:

![](https://github.com/MagiX7/Project-II/blob/master/docs/Wiki%20Files/Game%20Design%20Document/puzzle_1.png)

The last one is a puzzle integrated on the map, the objective is find the key item "Heavy Rock" so the player can use it by putting it on a pressure plate so the puzzle can be completed with the player staying on the other pressure plate. Here is the puzzle diagram:

![](https://github.com/MagiX7/Project-II/blob/master/docs/Wiki%20Files/Game%20Design%20Document/puzzle_3.PNG)

[Return to index](https://github.com/MagiX7/Project-II/wiki/Game-Design-Document#index)

[Return Home](https://github.com/MagiX7/Project-II/wiki)

