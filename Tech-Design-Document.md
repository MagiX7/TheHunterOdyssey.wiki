## Index

- 1 [Game overview](https://github.com/MagiX7/Project-II/wiki/Tech-Design-Document#1-game-overview)
  - 1.1 [Game summary](https://github.com/MagiX7/Project-II/wiki/Tech-Design-Document#11-game-summary)
  - 1.2 [Platform target](https://github.com/MagiX7/Project-II/wiki/Tech-Design-Document#12-platform-target)
- 2 [Development overview](https://github.com/MagiX7/Project-II/wiki/Tech-Design-Document#2-development-overview)
  - 2.1 [Development team](https://github.com/MagiX7/Project-II/wiki/Tech-Design-Document#21-development-team)
  - 2.2 [Development environment](https://github.com/MagiX7/Project-II/wiki/Tech-Design-Document#22-development-environment)
  - 2.3 [Github branching](https://github.com/MagiX7/Project-II/wiki/Tech-Design-Document#23-github-branching)
- 3 [Technical features](https://github.com/MagiX7/Project-II/wiki/Tech-Design-Document#3-technical-features)
  - 3.1 [Technical requirements](https://github.com/MagiX7/Project-II/wiki/Tech-Design-Document#31-technical-requirements)
  - 3.2 [Module architecture](https://github.com/MagiX7/Project-II/wiki/Tech-Design-Document#32-module-architecture)
  - 3.3 [Game flow](https://github.com/MagiX7/Project-II/wiki/Tech-Design-Document#33-game-flow)
  - 3.4 [Graphics](https://github.com/MagiX7/Project-II/wiki/Tech-Design-Document#34-graphics)
  - 3.5 [Audio](https://github.com/MagiX7/Project-II/wiki/Tech-Design-Document#35-audio)
  - 3.6 [Artificial intelligence](https://github.com/MagiX7/Project-II/wiki/Tech-Design-Document#36-artificial-intelligence)
  - 3.7 [Physics](https://github.com/MagiX7/Project-II/wiki/Tech-Design-Document#37-physics)
  - 3.8 [Data management](https://github.com/MagiX7/Project-II/wiki/Tech-Design-Document#38-data-management)
- 4 [Naming conventions](https://github.com/MagiX7/Project-II/wiki/Tech-Design-Document#4-naming-conventions)
  - 4.1 [Code](https://github.com/MagiX7/Project-II/wiki/Tech-Design-Document#41-code)
  - 4.2 [Files and directories](https://github.com/MagiX7/Project-II/wiki/Tech-Design-Document#42-files-and-directories)
- 5 [Technical risk](https://github.com/MagiX7/Project-II/wiki/Tech-Design-Document#5-files-and-directories)
- 6 [External libraries](https://github.com/MagiX7/Project-II/wiki/Tech-Design-Document#6-external-libraries)
  - 6.1 [EASTL](https://github.com/MagiX7/Project-II/wiki/Tech-Design-Document#61-eastl)
  - 6.2 [SDL](https://github.com/MagiX7/Project-II/wiki/Tech-Design-Document#62-sdl)
  - 6.3 [PhysFS](https://github.com/MagiX7/Project-II/wiki/Tech-Design-Document#63-physfs)
  - 6.4 [Optick](https://github.com/MagiX7/Project-II/wiki/Tech-Design-Document#64-optick)
    - 6.4.1 [How to use](https://github.com/MagiX7/Project-II/wiki/Tech-Design-Document#641-how-to-use)
***

## 1. Game overview

### 1.1 Game summary
The Hunter Odyssey is our RPG turn-based video game based on the roots of the genre. In that experience, you are a bounty hunter who has heard rumors about the prince from the most important region of the country, who is supposedly kidnapped by a majestuous monster. So, you decide to visit that famous place, with the objective of discovering all the secrets around this case.

### 1.2 Platform target
The Hunter Odyssey will be released exclusively on PC. The game will let the players play with Keyboard, and also with Gamepad. The minimum requirements of your PC to play at 60 fps with a resolution of 1280x720 pixels are the next ones:

| Hardware | Requirements |
|--|--|
| CPU | Intel i3 6300U, 3.7GHz |
| GPU | Integrated |
| RAM | 512MB |
| Free disk space | 1GB |
| SO | Windows 10 |

## 2. Development overview
### 2.1 Development team
- David Jesús González: Is the Lead of the group, he will work a little on all the different aspects of the development. But over all, he will code.
- Adrián Aroca: He will be QA and coder. But actually, he will help all the teammates when they need some help.
- Oriol Bernal: Is the main artist of the game. He is the one who will take the art decisions.
- Carlos Megía: Is the audio designer of the game, he will choose the soundtrack of the different areas of the game, the sound effects, and the ui effects on the menu and character dialogue.
- David Lira: Is the designer of the game, he will create the map, items and their stats, characters abilities, puzzles design, etc.
- Unai Díaz: He will be the manager, and he will also write the story of the game in collaboration with the other teammates.
- Lucas Pérez: He will be coder and he will also design the UI collaborating with the main artist.

### 2.2 Development environment
This video game will be developed in C++, using the external libraries EASTL, SDL and PhysFS.

#### Software development
We will use Visual Studio Enterprise 2019 v16.7.5 (Coding and Building) Tiled (Design), Photoshop (Art), and Google Drive Docs (Documentation).

#### Hardware development
| Hardware | Requirements |
|----------|--------------|
| CPU | 1.8GHz or faster processor |
| GPU | - |
| RAM | 2GB(minimum) - 8GB(recommended) |
| Free disk space |  |
| SO | Windows 7, 8.1, 10 |

### 2.3 Github branching
We will have 3 different types of branches, the development one, the bug fixes one, and the master one.

The development branch will be the biggest branch, it will be used for creating new features in the game and all the development related pushes. This branch can be divided when implementing different features at the same time.

The bug fixes branch will be exclusively for the bugs fixes of the game and it will be more used before the master branch release.

The master branch will be where all the game releases will be, before any release we will check if all of the features work as expected, all the important bugs are fixed and more importantly, there are no crashes.

![](https://github.com/MagiX7/Project-II/blob/master/docs/Wiki%20Files/Tech%20Design%20Document/tech_design_document_001.png)

## 3. Technical features
### 3.1 Technical requirements
- RPG Turn-Based combat
- Enemies AI
- Animations
- Particles system
- Pathfinding
- Dialogues system

### 3.2 Module architecture
The Module Architecture we’ll follow is the following one…
First of all, we have a main Module, called App, that will let us manage all the others Modules, that are childs of the module App, and they are the next ones:

- Scene Manager: This one will manage all the different scenes from the game and all his elements of each scene (Create Entities, Play Music/FX, etc...).
- Collision: The Module Collisions will be in charge of managing when an entity collides with the ground, a wall, with other entities, etc...
- Audio: In this case, it will manage all the Audio of our videogame, will let us load audio files, play multiple music and fx, change the volume, etc...
- Particles: The module Particles will manage all the particles we will use. Here is where the particles will be created and managed.
- EntityManager: Here will be defined all the different entities (player, enemies, objects, etc...), and also will manage all of them, like updating all of the entities, drawing them, etc...
- Textures: This module will let us load, draw and manage all kinds of textures.
- Gui Manager: This one will be in charge of creating and managing all the gui elements of the videogame (Sliders, Buttons, Checkboxes, etc...) 
- Pathfinding: This module will be the one that calculates the possible paths for the entities to travel through the map to the specific locations.
- Input: The module Input is one of the most important modules. It’ll let us be able to manage all the input received in the mouse, keyboard, and also gamepad. We’ll decide the keys and buttons that make each action, and the module will receive the input and manage it in order to give an output.
- Window: The module Window just creates a Window where the game will be rendered. After creating it, we could rename the window, set the window resolution and enable/disable full screen.
- Render: The module render is the module that creates a 2D rendering context, this is what helps us see all the elements of the game, such as the player, the enemies, objects, maps, etc...

### 3.3 Game flow
Scheme of a simple Game Loop

![](https://github.com/MagiX7/Project-II/blob/master/docs/Wiki%20Files/Tech%20Design%20Document/tech_design_document_022.PNG)

### 3.4 Graphics
Our game will be executed at 1280x720 pixels of resolution, and the tiles we’re going to use have a size of 16x16. The camera we are using is the “Top-Down” seen in perspective. The Top-Down camera consists on seeing the scene over the characters, but with some perspective. The visual style of the game is Pixel Art.

### 3.5 Audio
The game audio will have 2 channels to display 2 different layers of audio, one for background music (playing music all the time) and the other for all type of audio effects. The format files will be _.ogg_ for background and _.wav_ for FX. The audio style of the game will be medieval and fantasy.

### 3.6 Artificial intelligence
Of the four types of artificial intelligence that exist, we will use the most basic of all, the state machine, that is to say, we will assign the NPCs a defined state to perform certain actions and if a series of conditions are met, the state and actions will change. In battles, artificial intelligence will take into account the life of the player and the enemy and will choose one attack or another depending on whether it should win the battle or if it should lose it.

### 3.7 Physics
This game won’t have complex physics. It won’t be physics based on forces, the physics we’re going to implement are just colliders. The colliders we’ll implement are the next ones:
  - Colliders of the limits of the world (interior and exterior).
  - Colliders of the playable characters.
  - Colliders of the items the player can take.
  - Colliders for some puzzles

### 3.8 Data management
Our team will use XML documents to save and load all the information required. The game will save information when the player wants to do it (before battles or entering dungeons). The game will load also when the player requests it.

## 4. Naming conventions

### 4.1 Code
The game application is written in english using C++ language. To have a clear and consistent code, the workers must follow the next guidelines (the same we used in Development of Videogames):
  - Variables (Local and Global)
    - Use camelCase
    - Do not use underscore to separate words
    
    ![](https://github.com/MagiX7/Project-II/blob/master/docs/Wiki%20Files/Tech%20Design%20Document/tech_design_document_002.png)
  - Constants
    - Use camelCase
    - Do not use underscore to separate words
  - Pointers
    - MyType* pointer
    - Use TitleCase

    ![](https://github.com/MagiX7/Project-II/blob/master/docs/Wiki%20Files/Tech%20Design%20Document/tech_design_document_003.png)
  - float values
    - Always x.xf

    ![](https://github.com/MagiX7/Project-II/blob/master/docs/Wiki%20Files/Tech%20Design%20Document/tech_design_document_004.png)
  - Operator *
    - value1 * value2

    ![](https://github.com/MagiX7/Project-II/blob/master/docs/Wiki%20Files/Tech%20Design%20Document/tech_design_document_005.png)
  - Operator /
    - value1 / value2

    ![](https://github.com/MagiX7/Project-II/blob/master/docs/Wiki%20Files/Tech%20Design%20Document/tech_design_document_006.png)
  - Operator +
    - value1 + value2

    ![](https://github.com/MagiX7/Project-II/blob/master/docs/Wiki%20Files/Tech%20Design%20Document/tech_design_document_007.png)
  - Operator -
    - value1 - value2

    ![](https://github.com/MagiX7/Project-II/blob/master/docs/Wiki%20Files/Tech%20Design%20Document/tech_design_document_008.png)
  - Enum
    - Use TitleCase

    ![](https://github.com/MagiX7/Project-II/blob/master/docs/Wiki%20Files/Tech%20Design%20Document/tech_design_document_009.png)
  - Enum members
    - Use ALL_CAPS

    ![](https://github.com/MagiX7/Project-II/blob/master/docs/Wiki%20Files/Tech%20Design%20Document/tech_design_document_010.png)
  - Methods/Functions
    - Use UpperCamelCase
    - Do not use underscore to separate words.

    ![](https://github.com/MagiX7/Project-II/blob/master/docs/Wiki%20Files/Tech%20Design%20Document/tech_design_document_011.png)
  - Classes
    - Use UpperCamelCase
    - Do not use underscore to separate words.

    ![](https://github.com/MagiX7/Project-II/blob/master/docs/Wiki%20Files/Tech%20Design%20Document/tech_design_document_012.png)
  - Ternary operator
    - condition ? result1 : result2

    ![](https://github.com/MagiX7/Project-II/blob/master/docs/Wiki%20Files/Tech%20Design%20Document/tech_design_document_019.png)
  - Commenting
    - If you need to comment code, make sure it’s easily understandable for other coworkers.
  - Adding new files for classes
    - To create new files, you need to create its respective header and the source file where you will include all the definitions for your class. This 
    files must be stored inside the folder "Source".

    ![](https://github.com/MagiX7/Project-II/blob/master/docs/Wiki%20Files/Tech%20Design%20Document/tech_design_document_013.png)
  - Tabs/Spaces
    - We will use tabs to do the separation, instead of spaces.
  - Brackets
    - When defining a function, brackets have to be at the same level.

    ![](https://github.com/MagiX7/Project-II/blob/master/docs/Wiki%20Files/Tech%20Design%20Document/tech_design_document_014.png)
  - TODOs
    - If you need to warn your co-workers that something needs to be done, put a comment and include the word TODO, followed by the description of the 
    code that needs to be done/fixed.

    ![](https://github.com/MagiX7/Project-II/blob/master/docs/Wiki%20Files/Tech%20Design%20Document/tech_design_document_015.png)
    - Do not use #pragma comment to link libraries, instead, use the external dependencies and link them there.
    - Macros, which are used with the #DEFINE, must be in capital letters, and for the macros you can use the underscore to separate them.

    ![](https://github.com/MagiX7/Project-II/blob/master/docs/Wiki%20Files/Tech%20Design%20Document/tech_design_document_016.png)

### 4.2 Files and directories
-Directories have to be named using TitleCase.

-Files, instead, have to be named using snake_case.

-Do not use any space and/or special character in the files or directories.

-Use descriptive names for the files. Reading the name of the file should be enough to understand what it is.

![](https://github.com/MagiX7/Project-II/blob/master/docs/Wiki%20Files/Tech%20Design%20Document/tech_design_document_017.png)

#### XML
-Elements, attributes and entities should be in camelCase in case you do not need to access stuff that has a different naming convention.

-Elements must start with a letter or an underscore.

![](https://github.com/MagiX7/Project-II/blob/master/docs/Wiki%20Files/Tech%20Design%20Document/tech_design_document_018.png)

#### UML

## 5. Technical risk
- We never developed a RPG video game.
- We are using a new library for us, called EASTL (data management) and PhysFs (abstract access to archives), that may give us some knowledge problems. 
- Multiple scene management.
- GamePad implementation.
- Controls remapping.
- IA for the enemies during the battles
- Dialogues systems
- Let the player changing in real time between different playable characters
- Make that our teammate follow us by using pathfinding.

## 6. External libraries

### 6.1 EASTL
EASTL is the Electronic Arts standard template library. It includes containers, algorithms and iterators for development. This library has high performance. 

To visit the EASTL official website, click [**here**](https://eastl.docsforge.com/master/getting-started/).

To download the EASTL library, click [**here**](https://github.com/electronicarts/EASTL).

### 6.2 SDL
SDL is a library designed to provide low level access to audio, keyboard, mouse, joystick and graphics hardware via OpenGL and direct3D. 

To visit the official website of SDL, click [**here**](https://www.libsdl.org/).

![](https://github.com/MagiX7/Project-II/blob/master/docs/Wiki%20Files/Tech%20Design%20Document/tech_design_document_021.png)

### 6.3 PhysFS
PhysFS is a library designed for decrypt files(.ZIP, .7Z, .ISO, .GRP, .PAK, .HOG, .MVL, .WAD, .VDF, .SLB). 

To visit the official website of PhysFS, click [**here**](https://icculus.org/physfs/).

### 6.4 Optick
Optick is a super-lightweight C++ profiler for games. It provides access for all the necessary tools required for efficient performance analysis and optimization: instrumentation, switch-contexts, sampling, GPU counters. 

![](https://github.com/MagiX7/Project-II/blob/master/docs/Wiki%20Files/Tech%20Design%20Document/tech_design_document_020.png)

#### 6.4.1 How to use

First of all, we will need to download the last release from Optick's github [here](https://github.com/bombomby/optick/releases)

After the code is in our project, we need to include the file named "optick.h": `#include "optick.h`. After that, we are all set to start.

![](https://github.com/MagiX7/Project-II/blob/master/docs/Wiki%20Files/Tech%20Design%20Document/tech_design_document_027.png)

To mark our main loop, we are going to use `OPTICK_FRAME("Main Loop")`.

![](https://github.com/MagiX7/Project-II/blob/master/docs/Wiki%20Files/Tech%20Design%20Document/tech_design_document_023.PNG)

If we want to see how much time a function took, we will use `OPTICK_EVENT()` or `OPTICK_EVENT("My Function")` at the beginning of it.

![](https://github.com/MagiX7/Project-II/blob/master/docs/Wiki%20Files/Tech%20Design%20Document/tech_design_document_024.png)

Alternatively we can also write `OPTICK_CATEGORY("Name", Optick::Category::(category))`.

![](https://github.com/MagiX7/Project-II/blob/master/docs/Wiki%20Files/Tech%20Design%20Document/tech_design_document_025.png)

In case we want to declare a new thread with Optick, we will be using `OPTICK_THREAD("My Thread")`.

![](https://github.com/MagiX7/Project-II/blob/master/docs/Wiki%20Files/Tech%20Design%20Document/tech_design_document_026.png)

To visit the official website of Optick, click [**here**](https://optick.dev/).


[Return to index](https://github.com/MagiX7/Project-II/wiki/Tech-Design-Document#index)

[Return Home](https://github.com/MagiX7/Project-II/wiki)