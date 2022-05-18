# Version Control

The version control for this project is done in this github repository.

## Branching

![Diagram that displays the relationship between the main branch, the staging branch, and feature branches.](https://raw.githubusercontent.com/DiosMussolinos/GonePhishing-Unity-2021.1.18f1/main/NON-CODE%20RELATED/Documents/Technical%20Design%20Document/branching-diagram.png)

The main branch is a stable branch, where the game is built.  It is updated with new changes from staging after major bugs have been found and fixed.

The staging branch is where new features are combined, and where any bugs that arise from this can be identified and fixed.

When a new feature needs to be added to the game, a new feature branch should be created, based on staging, so that it can be developed in isolation.  Once a feature is complete, its branch is merged into staging, and then deleted.

## Sharing scene files

Unity scene files cannot always be merged easily - for example, if one branch modifies an object in the scene, while another branch deletes that object.  So, scenes should never be directly modified by feature branches.  Instead, feature branches should create their own duplicate versions of a scene.  Then, during process of merging a feature branch back into staging, the duplicate scene is deleted, and the necessary are recreated manually in the original scene.  This avoids potential merge conflicts and allows better collaboration.

## Sharing binary files

Binary files, such as images and audio, cannot be merged.  Before editing any binary files, it should be made clear to the team that you will be changing these files, e.g. through Jira.  Only one team member should have ownership of a given binary file at a time.

***

Technical Design Document:
* [Introduction](https://github.com/Play-Now-Games/GonePhishing-Unity-2021.1.18f1/wiki/Technical-Design-Document---Introduction)
* [Features](https://github.com/Play-Now-Games/GonePhishing-Unity-2021.1.18f1/wiki/TDD:-Features)
* [Technical Goals and Risks](https://github.com/Play-Now-Games/GonePhishing-Unity-2021.1.18f1/wiki/TDD:-Technical-Goals-and-Risks)
* [Code Style Guidelines](https://github.com/Play-Now-Games/GonePhishing-Unity-2021.1.18f1/wiki/TDD:-Code-Style-Guidelines)
* [Choice of Game Engine](https://github.com/Play-Now-Games/GonePhishing-Unity-2021.1.18f1/wiki/TDD:-Choice-of-Game-Engine)
* Version Control (this page)
* [3D Objects and Scenes](https://github.com/Play-Now-Games/GonePhishing-Unity-2021.1.18f1/wiki/TDD:-3D-Objects-and-Scenes)
* [Game Logic](https://github.com/Play-Now-Games/GonePhishing-Unity-2021.1.18f1/wiki/TDD:-Game-Logic)
* [Audio and Visual Specifications](https://github.com/Play-Now-Games/GonePhishing-Unity-2021.1.18f1/wiki/TDD:-Audio-and-Visual-Specifications)
* [Target Platform and Hardware Requirements](https://github.com/Play-Now-Games/GonePhishing-Unity-2021.1.18f1/wiki/TDD:-Target-Platform-and-Hardware-Requirements)