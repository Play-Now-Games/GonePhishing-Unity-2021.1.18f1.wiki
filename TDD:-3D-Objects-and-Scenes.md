# 3D Objects and Scenes

## 3D assets

* Interactables:
    * Computer
    * Notepad
    * Newspaper
    * Poster
    * Thank You Card
    * Brochure
    * Deck of Cards
    * Giftcard
* Non-interactables:
    * Desk
    * Walls
    * Window
    * Fan
    * Speakers
    * Clock
    * Dice
    * Medal
    * Phone
    * Mouse
    * Mug
    * Stickynotes

## Scenes

### InitalMenu
InitalMenu is the first scene opened on loading the game. 

The first time this scene is loaded a sequence of splash screens are presented to the player: the PlayNowGames logo, a disclaimer, and a content warning. The player is then shown an opening menu with a single button to start the game (load the MondayJames scene). The player is immediately presented with this opening menu on subsequent loadings of this scene.

### MondayJames
MondayJames is the primary scene it contains all the 3D assets and it is where all the gameplay takes place.

The main gameplay loop of going though emails and determining whether or not they are phishing emails is accessed by clicking on the computer.

When the scene loads the computer screen is black and the game timer does not increment until the first time the player clicks on the computer, this gives the player time to explore the scene. Many objects in the scene can be clicked on to bring them closer to the camera allowing the player to examine them, the player can return to the normal view by clicking on anything other than the object they are examining.


***

Technical Design Document:
* [Introduction](https://github.com/Play-Now-Games/GonePhishing-Unity-2021.1.18f1/wiki/Technical-Design-Document---Introduction)
* [Features](https://github.com/Play-Now-Games/GonePhishing-Unity-2021.1.18f1/wiki/TDD:-Features)
* [Technical Goals and Risks](https://github.com/Play-Now-Games/GonePhishing-Unity-2021.1.18f1/wiki/TDD:-Technical-Goals-and-Risks)
* [Code Style Guidelines](https://github.com/Play-Now-Games/GonePhishing-Unity-2021.1.18f1/wiki/TDD:-Code-Style-Guidelines)
* [Choice of Game Engine](https://github.com/Play-Now-Games/GonePhishing-Unity-2021.1.18f1/wiki/TDD:-Choice-of-Game-Engine)
* [Version Control](https://github.com/Play-Now-Games/GonePhishing-Unity-2021.1.18f1/wiki/TDD:-Version-Control)
* 3D Objects and Scenes (this page)
* [Game Logic](https://github.com/Play-Now-Games/GonePhishing-Unity-2021.1.18f1/wiki/TDD:-Game-Logic)
* [Audio and Visual Specifications](https://github.com/Play-Now-Games/GonePhishing-Unity-2021.1.18f1/wiki/TDD:-Audio-and-Visual-Specifications)
* [Target Platform and Hardware Requirements](https://github.com/Play-Now-Games/GonePhishing-Unity-2021.1.18f1/wiki/TDD:-Target-Platform-and-Hardware-Requirements)