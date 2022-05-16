# Game Logic

This page details various systems that implement the gameplay.

## 3D environment

The top game object in the main unity scene is the Character/Camera which has a standard unity camera component and most of the core gameplay scripts.

### Camera
The Camera controls are managed through the FirstPersonController script. The state of the player is tracked with a state enum with possible states that include free camera, locked camera, and states for transitioning between those states.

The default state is free camera. When in free camera the camera can be swivelled to look left or right either by hovering the mouse near the edge of the game window or (on mobile) by pressing on the edge of the game window. The maximum amount of swivel, the swivel speed, and the size of the portion of the screen that allows you to swivel the camera are all parameterised and settable in the inspector. 

### Interactable Objects
The FirstPersonController (FPC) script also manages clicks on interactable objects. Every interactable 3D object has a component that is derived from the Interactable class. Making use of the ClickManager class (see below) the FPC script checks for full (click _and_ release) clicks on objects with an Interactable script component and calls their public virtual "OnClick" function.

The FPC script has a public "PointCameraAt" function (that all implemented OnClick functions call) that starts a transition to the locked camera state and starts to lerp the camera to a position derived from a given transform and offset value.

There are two scripts derived from Interactable used. Examinable, objects with this script component lerp to a settable "held" position when clicked. Computer, which unlocks interactions with the computer canvas when clicked.

### ClickManager
The ClickManager class has a single function, GetClicks. GetClicks takes every touch that began or ended this frame and any mouse left-click events that occurred this frame and returns them as a list of the Click struct where each item contains a position and phase (begin or end). This allows code that makes use of the ClickManager class to treat mouse clicks and touch clicks interchangeably.

## Computer and emails

How the computer screen can be interacted with, details of emails and email generation.

## Score and time

How the time is displayed and how it can be adjusted by the game designer, how the score system works, how gameplay ends.

***

Technical Design Document:
* [Introduction](https://github.com/Play-Now-Games/GonePhishing-Unity-2021.1.18f1/wiki/Technical-Design-Document---Introduction)
* [Features](https://github.com/Play-Now-Games/GonePhishing-Unity-2021.1.18f1/wiki/TDD:-Features)
* [Technical Goals and Risks](https://github.com/Play-Now-Games/GonePhishing-Unity-2021.1.18f1/wiki/TDD:-Technical-Goals-and-Risks)
* [Code Style Guidelines](https://github.com/Play-Now-Games/GonePhishing-Unity-2021.1.18f1/wiki/TDD:-Code-Style-Guidelines)
* [Choice of Game Engine](https://github.com/Play-Now-Games/GonePhishing-Unity-2021.1.18f1/wiki/TDD:-Choice-of-Game-Engine)
* [Version Control](https://github.com/Play-Now-Games/GonePhishing-Unity-2021.1.18f1/wiki/TDD:-Version-Control)
* [3D Objects and Scenes](https://github.com/Play-Now-Games/GonePhishing-Unity-2021.1.18f1/wiki/TDD:-3D-Objects-and-Scenes)
* Game Logic (this page)
* [Audio and Visual Specifications](https://github.com/Play-Now-Games/GonePhishing-Unity-2021.1.18f1/wiki/TDD:-Audio-and-Visual-Specifications)
* [Target Platform and Hardware Requirements](https://github.com/Play-Now-Games/GonePhishing-Unity-2021.1.18f1/wiki/TDD:-Target-Platform-and-Hardware-Requirements)