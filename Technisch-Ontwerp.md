Voor het technisch ontwerp van de mechanics beschrijven we hoe de functionaliteit technisch wordt opgebouwd. We werken de systemen, logica, afhankelijkheden en benodigde componenten uit, zodat duidelijk is hoe de mechanic geïmplementeerd moet worden. Dit dient als richtlijn voor de development.

## Grid System
* The system works with grid nodes placed on a grid of 100 units. Every node has a `map<Node, lock (int)>` it can travel to. Because there can be multiple interactors that change whether the node should be connected, a `lock (int)` is used. If the value is `0`, the nodes are connected: each lock increases the value by `1`.

<img width="400" src="https://github.com/user-attachments/assets/7917c502-d389-4d47-8773-063e3b06db27" />

* For node rotation, only the **up vector** is used. The other rotation values are ignored and are calculated at the player level to determine the walking direction.
<img width="400" src="https://github.com/user-attachments/assets/988ee2b3-2122-4d6f-bc2e-09081a21204d" />

[Code](https://github.com/Funadama/MonumentValley_Group1/wiki/Codebase#bp_gridpoint)
## GridEditor
* To link nodes, we created an editor utility to quickly connect them.
* It works by selecting the nodes you want connected, then adding them to a <position–node> map.
* After that, it loops through the map, adding X and Y offset positions and checking if any of the new positions exist in the map. If so, it adds those positions to the array.
* It also checks the first connection, if it's already connected, it removes the connections instead.

<img width="500" src="https://github.com/user-attachments/assets/2072798f-7e7a-4465-8d57-cb48c5f2f434" />
<img width="250" src="https://github.com/user-attachments/assets/2ad0cfee-aa2a-4009-8dd3-db902406d5a7" />

[Code](https://github.com/Funadama/MonumentValley_Group1/wiki/Codebase#eub_grideditor)
## Player Movement
The player movement works by first calculating a path. It determines the node the player is currently standing on and sets the end node as the target. Using the node connections, it finds the complete path to the target node. The pathfinding uses the [A* algorithm](https://www.datacamp.com/tutorial/a-star-algorithm).  

When the player receives the path, a tick timer starts that moves the player step by step toward the end position.  
Each time the player steps on a node:
* They are attached to that node.  
* The system checks if the next node in the path is still valid, ensuring the level hasn’t changed.  
* A teleport check is performed to handle doors and illusions, if the distance is greater than the combined size of two nodes, the player is teleported instead.

<img width="500" src="https://github.com/user-attachments/assets/66bfe930-0f5b-415d-9d85-d5a9411fd007" />
<img width="250" src="https://github.com/user-attachments/assets/d0c4f397-5555-4091-b88c-4fcf6000b080" />

[Code](https://github.com/Funadama/MonumentValley_Group1/wiki/Codebase#bp_player)
## MovableActor 
The MovableActor has 3 different phases of execution,
OnTouhched, TouchOngoing and TouchReleased.

### OnTouched
Caches the Original position of the input, which it will use to figure out how much the actor should be moved relative to it's anchor. 


### TouchOngoing
Calculates the position of the input on a plane with the normal depending on the axis the object should move on. Then rotates that vector onto a 2d plane so the original 3D vector can be used as a 2D vector without losing accuracy. And finally uses the distance of the original input and the current position on the set axis to move the actor along it.

### TouchReleased
When released, it finds the closest value to the current move value that is an increment of a set value, this is the snap size specified earlier, and uses a timeline to smoothly set the location to that value. After the timeline finishes, the actor can be interacted with again.

[Used Math](https://www.mathworks.com/matlabcentral/answers/1568718-how-can-i-rotate-vectors-so-they-are-in-a-plane-defined-by-its-normal-vector)

<img Height="250" src="https://github.com/user-attachments/assets/ffcada03-79ef-404c-91be-74e54fcc5a8e" />
<img Height="250" src="https://github.com/user-attachments/assets/839fedd6-2b22-42e4-bde0-b7166873fd45" />

[Code](https://github.com/Funadama/MonumentValley_Group1/wiki/Codebase#bp_movableactor)
## RotatableActor
The RotatableActor is an actor that the player can interact with and rotate around a specified axis (Roll, Pitch, or Yaw).

In the config, you can adjust which axis the actor rotates around and how many degrees each step is, which is the angle the actor snaps back to when it is released.

<img width="400" src="https://github.com/user-attachments/assets/4e22982a-6084-47bb-8bf0-f8415f6694ab" />

The RotatableActor works basically the same as the MovableActor input-wise, it has 3 stages for interaction. OnTouched, TouchOngoing and TouchReleased.

### OnTouched
When interacted with, Caches the current rotation value as the start rotation

### TouchOngoing
Projects the cursor position on a plane relative to the actor, getting what is essentially a 2d vector that is used to calculate the angle it and the actor's Right vector. 
Because unreal engine uses a rotation method that automatically snaps from 180 to -180, we use a check to invert the angle value if the vector has a negative Y value relative to the actor, which fixes the issue of actors rotating backwards instead of finishing a full rotation.

### TouchReleased
When released, it finds the closest value to the current move value that is an increment of a set value, this is the snap angle specified earlier, and uses a timeline to smoothly set the rotation to that value. After the timeline finishes, the actor can be interacted with again.

<img Height="250" src="https://github.com/user-attachments/assets/f646d5ea-6ea8-4e75-85dd-37f7119220d1" />
<img Height="250" src="https://github.com/user-attachments/assets/76b4bd72-523f-448c-8feb-e1e89ac48e5d" />

[Code](https://github.com/Funadama/MonumentValley_Group1/wiki/Codebase#bp_rotatableactor)
## Button
De button is een child van BP_GridPoint, die een functie override wanneer de player erop staat. Daarna stuurt de button een interface event naar een configureerbare array van actors.

<img width="400" src="https://github.com/user-attachments/assets/f6ffd428-3c73-489f-a2da-663918c76967" />

Omdat de logica in een component zit, kun je die op meerdere triggering objects zetten (zoals meerdere knoppen of hendels). Elke trigger kan zijn eigen array van actors hebben, maar gebruikt dezelfde herbruikbare logica. Daardoor is het systeem modulair, flexibel en makkelijk uitbreidbaar zonder harde koppelingen of casts.

[Code](https://github.com/Funadama/MonumentValley_Group1/wiki/Codebase#bp_button)
## Code Animator

De Code Animator is gemaakt om makkelijk animaties met code te maken en om de tile links te verwijderen en toe te voegen wanneer de animatie start en eindigt.

<img width="300" src="https://github.com/user-attachments/assets/749af0d8-af37-42b4-b164-902eabd204d7" />

- In de config heb je de end transform, waar hij naartoe lerpt.
- In de config heb je een speed float, deze wordt in en uit gesmoothed.
- In de config heb je start/end tile links om tile links te verwijderen en toe te voegen.
- Hij werkt met de interface van de button.

Hij werkt door eerst de beginlocatie op te slaan. Wanneer hij een TimeLine start die naar de eindtransform lerpt.

<img Height="250" src="https://github.com/user-attachments/assets/ba2b73e7-34ee-4b33-9d07-2e6e8beb2110" />
<img Height="250" src="https://github.com/user-attachments/assets/0e88ea2f-366c-491d-914f-e5ff77b48a65" />

[Code](https://github.com/Funadama/MonumentValley_Group1/wiki/Codebase#bp_codeanimator)
## Deur/Portal
Omdat de player alle logica heeft voor teleporten om illusies te laten werken, hoeven we hier niks extra’s voor te coderen. Hoe de code voor de player werkt: bij elk grid point kijkt hij naar de volgende, en als de distance groter is dan 2 grid tiles, teleporteert de player.