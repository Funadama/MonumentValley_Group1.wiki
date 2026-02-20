Voor het technisch ontwerp van de mechanics beschrijven we hoe de functionaliteit technisch wordt opgebouwd. We werken de systemen, logica, afhankelijkheden en benodigde componenten uit, zodat duidelijk is hoe de mechanic geïmplementeerd moet worden. Dit dient als richtlijn voor de development.

## Button
De button heeft een component die een array bijhoudt van actors die moeten reageren. Wanneer de speler de trigger activeert, roept de button die component aan. De component loopt door alle actors in de array, controleert of ze een bepaalde interface hebben, en activeert die interface-functie. Zo kunnen verschillende actors (zoals een deur, lamp of platform) elk op hun eigen manier reageren zonder dat de button weet wat voor type actor het is.

Omdat de logica in een component zit, kan je die op meerdere triggering objects zetten (zoals meerdere knoppen of hendels). Elke trigger kan zijn eigen array van actors hebben, maar gebruikt dezelfde herbruikbare logica. Daardoor is het systeem modulair, flexibel en makkelijk uitbreidbaar zonder harde koppelingen of casts.

## Deur/Portal
De speler kan door de deur/Portal lopen en wordt geteleporteerd naar de andere deur die aan de originele deur/Portal gekoppeld is. De deur/Portal heeft ook de component om andere actors te activeren, waardoor er een event kan worden getriggerd wanneer de speler erdoorheen loopt.

<h2>MovableActor</h2>
De MovableActor is een actor waarmee de speler kan interacteren en naar links/rechts of boven/onder kan slepen afhankelijk van hoe het ingesteld staat. <br><br>

Visual sheet:
<img alt="VS_MovableObject" src="https://github.com/user-attachments/assets/f700ef0f-cffe-45b9-b6cd-82d4913d425b" />


<h4>Gebruikte bronnen voor vector wiskunde</h4>
[Link naar Forum Post](https://www.mathworks.com/matlabcentral/answers/1568718-how-can-i-rotate-vectors-so-they-are-in-a-plane-defined-by-its-normal-vector)