# Technical Goals and Risks

## Goals

Technical goals of the project.

### WebGL target platform

The game should be fully playable within a web browser on desktop and mobile devices.

### Procedural generation

The game should include a procedural generation system to allow game designers to provide content that can be used to generate a variety of emails.

## Risks

### WebGL target platform

Desktop and mobile have very different input devices so the game must be designed in a way that accommodates both a mouse and keyboard and a touchscreen.

Mobile devices come in a very wide spectrum of specifications and so the game's performance is a major concern on weaker devices.

WebGL support for mobile devices is in an experimental state in Unity 2021.  Some aspects of the game, e.g. file types and compression, may need to be adjusted to accommodate for what WebGL mobile is able to support.

### Procedural generation

Care should be taken to ensure that the procedural generation of content does not impact too greatly on performance, either framerate or memory.

***

Technical Design Document:
* [Introduction](https://github.com/Play-Now-Games/GonePhishing-Unity-2021.1.18f1/wiki/Technical-Design-Document---Introduction)
* [Features](https://github.com/Play-Now-Games/GonePhishing-Unity-2021.1.18f1/wiki/TDD:-Features)
* Technical Goals and Risks (this page)
* [Code Style Guidelines](https://github.com/Play-Now-Games/GonePhishing-Unity-2021.1.18f1/wiki/TDD:-Code-Style-Guidelines)
* [Choice of Game Engine](https://github.com/Play-Now-Games/GonePhishing-Unity-2021.1.18f1/wiki/TDD:-Choice-of-Game-Engine)
* [Version Control](https://github.com/Play-Now-Games/GonePhishing-Unity-2021.1.18f1/wiki/TDD:-Version-Control)
* [3D Objects and Scenes](https://github.com/Play-Now-Games/GonePhishing-Unity-2021.1.18f1/wiki/TDD:-3D-Objects-and-Scenes)
* [Game Logic](https://github.com/Play-Now-Games/GonePhishing-Unity-2021.1.18f1/wiki/TDD:-Game-Logic)
* [Audio and Visual Specifications](https://github.com/Play-Now-Games/GonePhishing-Unity-2021.1.18f1/wiki/TDD:-Audio-and-Visual-Specifications)
* [Target Platform and Hardware Requirements](https://github.com/Play-Now-Games/GonePhishing-Unity-2021.1.18f1/wiki/TDD:-Target-Platform-and-Hardware-Requirements)