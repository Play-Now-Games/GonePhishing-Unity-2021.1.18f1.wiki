# Game Logic

This page details various systems that implement the gameplay.

## 3D environment

The top game object in the main unity scene is the Character/Camera, which has a standard unity camera component and most of the core gameplay scripts.

### Camera
The Camera controls are managed through the FirstPersonController script. The state of the player is tracked with a state enum with possible states that include free camera, locked camera, and states for transitioning between those states.

The default state is free camera. When in free camera, the camera can be swivelled to look left or right either by hovering the mouse near the edge of the game window or (on mobile) by pressing on the edge of the game window. The maximum amount of swivel, the swivel speed, and the size of the portion of the screen that allows you to swivel the camera are all parameterised and settable in the inspector. 

### Interactable Objects
The FirstPersonController (FPC) script also manages clicks on interactable objects. Every interactable 3D object has a component that is derived from the Interactable class. Making use of the ClickManager class (see below) the FPC script checks for full (click _and_ release) clicks on objects with an Interactable script component and calls their public virtual "OnClick" function.

The FPC script has a public "PointCameraAt" function (that all implemented OnClick functions call) that starts a transition to the locked camera state and starts to lerp the camera to a position derived from a given transform and offset value.

There are two scripts derived from Interactable used. Examinable, objects with this script component lerp to a settable "held" position when clicked. Computer, which unlocks interactions with the computer canvas when clicked.

### ClickManager
The ClickManager class has a single function, GetClicks. GetClicks takes every touch that began or ended this frame and any mouse left-click events that occurred this frame and returns them as a list of the Click struct where each item contains a position and phase (begin or end). This allows code that makes use of the ClickManager class to treat mouse clicks and touch clicks interchangeably.

## Computer and emails

### Email Client
The computer screen shows a taskbar and an email client that fills the rest of the screen. This is implemented as a world space canvas.

The email client has two tabs, inbox and archive, that can be switched between by clicking the buttons in the top left of the computer screen. Below these buttons is a scrollable list of emails that the player can click on to make them appear on the right side of the client. When in the inbox tab, two buttons (answer and ignore) light up below the email display when an email is selected. When the player clicks either button a brief animation and a feedback sound is played and the selected email is removed from the list. 

If the player selects the wrong button for an email an additional email is generated and added to the list. Once the inbox is empty the game ends.

The emails in the archive tab are fully constructed by the designers and act purely as hints. Emails in the inbox tab are generated at runtime (see below).

### Email Scriptable Object
Emails are represented with scriptable objects that each contain the following:
* Unique ID
* Logo
* Sender
* Sender address
* Title
* Greeting line
* Email body
* Signoff line
* "IsPhishing" boolean
* Difficulty level

### Email Generation System
The EmailGenerator script contains an array of EmailGenerator_Scriptable (EGS) objects that represent poential sources for emails and contain the code for assembling the emails themselves. 

The script has a GenerateEmail function that take whether the generated email should be phishing or real, and if phishing at what level of difficulty. The function then selects a random EGS object that can generate an email of that type, calls its GenerateEmail function and returns the result.

### Email Generator Scriptable Object
Each EmailGenerator_Scriptable (EGS) contains many arrays of potential email components for emails purporting to come from a given source. There are four types of emails that can be generated: real, easy difficulty phishing, medium difficulty phishing, and hard difficult phishing (from here on simply: real, easy, medium, and hard).

When an email is generated first an email body and associated title (stored together as a struct) of the appropriate type is randomly selected. By default no body will be selected more than once but there is a boolean that allows designers to make generators that can select the same body multiple times. Each other component is then selected at random from the relevant array with some components (greeting line, signoff line, and logo) having a small chance to select from an adjacent difficulty level for phishing emails.

There is an optional system designers can make use of where they can use #firstName, #lastName, #title, and #senderName in the text of greeting lines, signoff lines, and bodies and they will be replaced with the relevant component selected at generation.

The designer does not need to fill in name options (first name, last name, title, sender name, sender address) for every type of email, as long as the real versions and the hard sender address are filled in the generator will just default to the next available “less fake” option (easy → medium → hard → real).

Full list of inspector-modifiable values:
* Unique generator ID
* (Real/Hard) First name, last name, title, sender name, sender address.
* Hard sender addresses
* (Medium) First names, last names, titles, sender names, sender addresses.
* (Easy) First names, last names, titles, sender names, sender addresses.
* Real/Hard logo
* Medium logo
* Easy Logo
* Real/Hard greeting lines
* Medium greeting lines
* Easy greeting lines
* "ReuseBodies" boolean
* Real email body + title
* Hard email body + title
* Medium email body + title
* Easy email body + title
* Real/Hard signoff lines
* Medium signoff lines
* Easy signoff lines
* Percent chances of:
  * Medium components in hard emails
  * Hard components in medium emails
  * Easy components in medium emails
  * Medium components in easy emails

## Score and time

### Score System

### Day Timer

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