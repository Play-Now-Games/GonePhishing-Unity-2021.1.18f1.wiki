# Code Style Guidelines

Guidelines for keeping a consistent code style across the project.

## Naming

Classes should be named in Pascal case, e.g. `MyClass`.

Public member variables should be named in camel case, e.g. `myMemberVariable`.  Private member variables should follow the same convention but should begin with an underscore, e.g. `_myPrivateVariable`.

Properties should be named in Pascal case.

## Attributes

If a script is intended to appear in the Unity editor's inspector window as a component of a GameObject, attributes should be used to improve the usability of the script for game designers.

Tooltip attributes should be used and written in a way that gives a user guidance on what a variable does and how it should be set.

If a variable is intended to be set from the inspector window but is otherwise used in code like a private variable, it should be declared private and given a SerializeField attribute.

If a variable is not intended to ever be set from the inspector window, but is otherwise treated in code like a public variable, it is preferred for the variable to be accessed through a property (e.g. by the AutoProperty syntax `public int MyInt { get; set; }`), rather than using the HideInInspector attribute.

## Regions

`#region` and `#endregion` should be used to break large blocks of code into sections.  Each region should have a brief descriptive label of no more than a few words.

***

Technical Design Document:
* [Introduction](https://github.com/Play-Now-Games/GonePhishing-Unity-2021.1.18f1/wiki/Technical-Design-Document---Introduction)
* [Features](https://github.com/Play-Now-Games/GonePhishing-Unity-2021.1.18f1/wiki/TDD:-Features)
* [Technical Goals and Risks](https://github.com/Play-Now-Games/GonePhishing-Unity-2021.1.18f1/wiki/TDD:-Technical-Goals-and-Risks)
* Code Style Guidelines (this page)
* [Choice of Game Engine](https://github.com/Play-Now-Games/GonePhishing-Unity-2021.1.18f1/wiki/TDD:-Choice-of-Game-Engine)
* [Version Control](https://github.com/Play-Now-Games/GonePhishing-Unity-2021.1.18f1/wiki/TDD:-Version-Control)
* [3D Objects and Scenes](https://github.com/Play-Now-Games/GonePhishing-Unity-2021.1.18f1/wiki/TDD:-3D-Objects-and-Scenes)
* [Game Logic](https://github.com/Play-Now-Games/GonePhishing-Unity-2021.1.18f1/wiki/TDD:-Game-Logic)
* [Audio and Visual Specifications](https://github.com/Play-Now-Games/GonePhishing-Unity-2021.1.18f1/wiki/TDD:-Audio-and-Visual-Specifications)
* [Target Platform and Hardware Requirements](https://github.com/Play-Now-Games/GonePhishing-Unity-2021.1.18f1/wiki/TDD:-Target-Platform-and-Hardware-Requirements)