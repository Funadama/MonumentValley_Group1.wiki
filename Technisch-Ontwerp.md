Voor het technisch ontwerp van de mechanics beschrijven we hoe de functionaliteit technisch wordt opgebouwd. We werken de systemen, logica, afhankelijkheden en benodigde componenten uit, zodat duidelijk is hoe de mechanic geïmplementeerd moet worden. Dit dient als richtlijn voor de development.

## Grid System
* The system works with grid nodes placed on a grid of 100 units. Every node has a list of nodes it can travel to. For the node rotation, only the up vector is used: the other rotation values are ignored and calculated at the player level to determine walking direction.

<img width="400" src="https://github.com/user-attachments/assets/3968ff6e-ad87-4aee-ba9f-423da94c19cf" />

* To link nodes, we created an editor utility to quickly connect them.
* It works by selecting the nodes you want connected, then adding them to a <position–node> map.
* After that, it loops through the map, adding X and Y offset positions and checking if any of the new positions exist in the map. If so, it adds those positions to the array.
* It also checks the first connection, if it's already connected, it removes the connections instead.

<img width="500" src="https://github.com/user-attachments/assets/2072798f-7e7a-4465-8d57-cb48c5f2f434" />
<img width="250" src="https://github.com/user-attachments/assets/2ad0cfee-aa2a-4009-8dd3-db902406d5a7" />

## Player Movement
The player movement works by first calculating a path. It determines the node the player is currently standing on and sets the end node as the target. Using the node connections, it finds the complete path to the target node. The pathfinding uses the [A* algorithm](https://www.datacamp.com/tutorial/a-star-algorithm).  

When the player receives the path, a tick timer starts that moves the player step by step toward the end position.  
Each time the player steps on a node:
* They are attached to that node.  
* The system checks if the next node in the path is still valid, ensuring the level hasn’t changed.  
* A teleport check is performed to handle doors and illusions, if the distance is greater than the combined size of two nodes, the player is teleported instead.

<img width="500" src="https://github.com/user-attachments/assets/66bfe930-0f5b-415d-9d85-d5a9411fd007" />
<img width="250" src="https://github.com/user-attachments/assets/d0c4f397-5555-4091-b88c-4fcf6000b080" />

## MovableActor
The MovableActor is an actor that the player can interact with and drag left/right or up/down depending on how it is configured.

In the actor's config, you can specify the direction, and what the snap is. (Default == 100).

<img width="400" src="https://github.com/user-attachments/assets/d059f4c4-c09f-4732-894a-97e114bd603c" />

[Used Math](https://www.mathworks.com/matlabcentral/answers/1568718-how-can-i-rotate-vectors-so-they-are-in-a-plane-defined-by-its-normal-vector)

<img Height="250" src="https://github.com/user-attachments/assets/ffcada03-79ef-404c-91be-74e54fcc5a8e" />
<img Height="250" src="https://github.com/user-attachments/assets/839fedd6-2b22-42e4-bde0-b7166873fd45" />

## RotatableActor
The RotatableActor is an actor that the player can interact with and rotate around a specified axis (Roll, Pitch, or Yaw).

In the config, you can adjust which axis the actor rotates around and how many degrees each step is, which is the angle the actor snaps back to when it is released.

<img width="400" src="https://github.com/user-attachments/assets/4e22982a-6084-47bb-8bf0-f8415f6694ab" />

* The Rotator work by

<img Height="250" src="https://github.com/user-attachments/assets/f646d5ea-6ea8-4e75-85dd-37f7119220d1" />
<img Height="250" src="https://github.com/user-attachments/assets/76b4bd72-523f-448c-8feb-e1e89ac48e5d" />

## Button
De button heeft een component die een array bijhoudt van actors die moeten reageren. Wanneer de speler de trigger activeert, roept de button die component aan. De component loopt door alle actors in de array, controleert of ze een bepaalde interface hebben, en activeert die interface-functie. Zo kunnen verschillende actors (zoals een deur, lamp of platform) elk op hun eigen manier reageren zonder dat de button weet wat voor type actor het is.

<img width="400" src="https://github.com/user-attachments/assets/f6ffd428-3c73-489f-a2da-663918c76967" />

Omdat de logica in een component zit, kan je die op meerdere triggering objects zetten (zoals meerdere knoppen of hendels). Elke trigger kan zijn eigen array van actors hebben, maar gebruikt dezelfde herbruikbare logica. Daardoor is het systeem modulair, flexibel en makkelijk uitbreidbaar zonder harde koppelingen of casts.

## Deur/Portal
De speler kan door de deur/Portal lopen en wordt geteleporteerd naar de andere deur die aan de originele deur/Portal gekoppeld is. De deur/Portal heeft ook de component om andere actors te activeren, waardoor er een event kan worden getriggerd wanneer de speler erdoorheen loopt.
