# Game Design Document – Valley of Monument

## 1. Game Overview [↑](https://github.com/Funadama/MonumentValley_Group1/wiki/Functioneel-Ontwerp)
**Titel:** Valley of Monument  
**Genre:** Puzzle / Adventure  
**Platform:** Mobile  
**Doelgroep:** Spelers 10+, liefhebbers van puzzels, visueel design en ontspannende gameplay  

**Game Concept:**  
De speler navigeert een karakter door surrealistische 3D-omgevingen vol optische illusies en onmogelijke architectuur. Levels bevatten puzzels die opgelost worden door perspectief-manipulatie en interactie met objecten zoals schuifbare platforms, draaikranen en knoppen.  

**Core Gameplay Loop:**  
1. Verken het level vanuit een isometrisch perspectief  
2. Observeer objecten en puzzel-elementen  
3. Interactie met objecten om routes te creëren  
4. Bereik het einde van het level  
5. Ontvang visuele en auditieve feedback  

Concept Art:

<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/564f916d-a7e3-4c49-bba5-8321530248cc" />

---
## 2. Art & Style Guidelines [↑](https://github.com/Funadama/MonumentValley_Group1/wiki/Functioneel-Ontwerp)

De visuele stijl van Valley of Monument is gebaseerd op minimalistische architectuur en geometrische composities. De wereld moet surrealistisch aanvoelen, maar tegelijk helder en overzichtelijk blijven. De speler mag nooit visueel overweldigd worden.

De vormen in de game zijn strak en symmetrisch. We gebruiken veel geometrische figuren zoals driehoeken, cirkels en rechthoeken. Trappen, bogen en platforms vormen samen architecturale constructies die optische illusies mogelijk maken. Alles heeft een duidelijke structuur en balans.

<img width="275" height="347" alt="image" src="https://github.com/user-attachments/assets/71874ed7-918e-4052-960c-0f40c57d305a" />

De kleuren zijn zacht en harmonieus. Denk aan pastelkleuren, warme beige- en zandtinten met subtiele gouden of bronzen accenten. Felle of verzadigde kleuren worden vermeden. Kleur wordt functioneel ingezet, bijvoorbeeld om interactieve objecten licht te benadrukken.

Animaties zijn langzaam en vloeiend. Rotaties en bewegingen moeten duidelijk leesbaar zijn en mogen nooit abrupt aanvoelen. De overgang tussen staten (bijvoorbeeld wanneer een platform draait) moet natuurlijk en elegant verlopen.

Ook de UI volgt dezelfde stijlrichtlijnen. Er worden dunne lijnen, geometrische kaders en minimalistische iconen gebruikt. De interface mag de sfeer van de game niet verstoren, maar moet deze juist versterken.

<img width="473" height="371" alt="image" src="https://github.com/user-attachments/assets/f670108c-6ed1-4654-adec-60c225623f1f" />

## 3. Gameplay Mechanics [↑](https://github.com/Funadama/MonumentValley_Group1/wiki/Functioneel-Ontwerp)

### 3.1 Navigatie
- **Beweging:** Tik op een locatie om het karakter daarheen te laten lopen  
- **Padfinding:** Het bewegingspad wordt automatisch berekend langs toegankelijke routes  
- **Dynamisch Level:** Levels passen zich aan afhankelijk van acties van de speler  

Example:

<img width="400" src="https://github.com/user-attachments/assets/e2bf958d-7771-43aa-a1ee-3f09e2bac7ea" />

---

### 3.2 Interacties [↑](https://github.com/Funadama/MonumentValley_Group1/wiki/Functioneel-Ontwerp)
**Interactieve Objecten:**  

1. **Draaien**  
   - Draai platforms om nieuwe paden te openen  
   - Visualisatie: rotatie-animatie van platform  

2. **Schuiven**  
   - Verplaats blokken of platforms om paden te maken  
   - Objecten reageren direct op aanraking  

Example:

<img width="400" src="https://github.com/user-attachments/assets/7331bf42-740c-4f5a-9694-d637c0da0a8b" />

3. **Runes**  
   - Clickable on screen to unlock
   - Reveals new paths the player can take

Example:

<img width="400" src="https://github.com/user-attachments/assets/83bf0d3a-e2ae-4e45-aa80-1e9120c6df30" />

---

## 4 Level Design [↑](https://github.com/Funadama/MonumentValley_Group1/wiki/Functioneel-Ontwerp)
- Levels zijn opgebouwd uit meerdere puzzel-elementen  
- Optische illusies  
- Progressie van eenvoudig naar complex: introductie van nieuwe mechanieken per level  
<img width="470" height="477" alt="image" src="https://github.com/user-attachments/assets/03e0c0e5-a5e7-4b74-84c4-242b56148fd6" />


---

## 5 Visuele en Auditieve Feedback [↑](https://github.com/Funadama/MonumentValley_Group1/wiki/Functioneel-Ontwerp)
- **Visueel:** Animaties bij beweging, interacties en leveltransformaties  
- **Audio:** Geluidseffecten voor interacties en levelcompletion  
- **Sfeer:** Achtergrondmuziek versterkt de visuele ervaring  

<img width="300" alt="image" src="https://github.com/user-attachments/assets/cbb4d368-7be6-4a7c-a35f-167505dd7db3" />


https://github.com/user-attachments/assets/cb45f737-a77b-4e64-b5b7-9294ebb44978

---

## 6. User Interface (UI) [↑](https://github.com/Funadama/MonumentValley_Group1/wiki/Functioneel-Ontwerp)

De User Interface ondersteunt de gameplay zonder de speler af te leiden van de omgeving. Het doel van de UI is om duidelijk, minimalistisch en intuïtief te zijn. De interface moet logisch aanvoelen en visueel aansluiten bij de architecturale stijl van de game.

**HomeMenu**

Het HomeMenu is het eerste scherm dat de speler ziet bij het opstarten van de game. Hier kan de speler het spel starten. De opbouw van dit scherm moet eenvoudig en overzichtelijk zijn, zodat de speler meteen begrijpt waar hij moet klikken.

Het design van het menu volgt dezelfde visuele stijl als de game: strakke lijnen, geometrische vormen en rustige kleuren. De knoppen zijn duidelijk zichtbaar, maar niet te dominant. Het menu moet professioneel en rustig aanvoelen.

**Pauze Menu**

Tijdens het spelen kan de speler het spel pauzeren. Het Pauze menu verschijnt als een semi-transparante overlay boven het level. Dit zorgt ervoor dat de speler nog steeds de spelomgeving ziet, maar duidelijk merkt dat het spel tijdelijk is gestopt.

In dit menu kan de speler verder spelen, het level opnieuw starten of teruggaan naar het hoofdmenu. De vormgeving blijft minimalistisch en consistent met de rest van de game. De nadruk ligt op leesbaarheid en gebruiksgemak.

**Loading Screen**

Het Loading Screen wordt gebruikt tussen levels of bij het laden van een nieuwe scène. Dit scherm zorgt voor een vloeiende overgang zonder de speler uit de sfeer te halen.

De animatie moet subtiel en rustig zijn, bijvoorbeeld een langzaam bewegend geometrisch element dat past bij de architectuur van de game. Het doel is om wachttijd aangenaam te maken en de visuele stijl consistent te houden.

**Concept Art:**

<img width="813" height="275" alt="image" src="https://github.com/user-attachments/assets/afe9aabe-99bd-4c6a-ab8f-dad61ce9009e" />

<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/7baf3079-a505-4eb6-b406-5a1a09669c58" />