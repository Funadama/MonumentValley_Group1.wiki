# ChatGTP TEMP DATA

# Functioneel Ontwerp — Monument Valley

> **Project:** Monument Valley (prototype / speelbaar level-set)
>
> **Doel:** Beschrijven van alle functionele eisen, gebruikersflows, UI-componenten en acceptatiecriteria zodat ontwikkelaars en ontwerpers het spel kunnen bouwen.

---

## 1. Samenvatting / Doel

Monument Valley is een singleplayer puzzel-avonturenspel dat draait om het manipuleren van architecturale elementen en perspectief om een personage (de Player) door levels te laten navigeren. Dit document beschrijft de functionele scope van een eerste release (MVP) met focus op: 5-8 levels, core gameplay mechanics (rotatie, verschuiving, teleport), UI voor start/pauze/level select, en basic audio/visual assets.

## 2. Scope (in-scope / out-of-scope)

**In-scope (MVP):**

1. Spelercontroller (tap/click of toetsen) en camera gedrag.
2. Interactieve elementen: roterende platforms, schuifbare blokken, deuren/portalen, bewegende paden.
3. Puzzel logica: triggers, condities, timers.
4. Level manager: laden, saven (laatste checkpoint), level select scherm.
5. UI: Startscherm, HUD (level naam, stappen/acties teller), pauzemenu met terug naar hoofdmenu.
6. Geluidseffecten & eenvoudige achtergrondmuziek.
7. Toegankelijkheid: eenvoudige input mapping (touch/keyboard).

**Out-of-scope (MVP):**

* Multiplayer, level-editor, microtransacties, uitgebreide analytics.

## 3. Doelgroep / Gebruikersrollen

* **Speler (Primary user):** speelt puzzels; verwacht intuïtieve controls en visuele aanwijzingen.
* **Tester / QA:** valideert levels volgens acceptance criteria.
* **Ontwikkelaar:** implementeert mechanics volgens specificaties.

## 4. Gameplay & Mechanics

### 4.1 Spelerbeweging

* Input: touch (tap), muisklik, toetsen (WASD / pijltjestoetsen).
* De speler beweegt per tile/segment. Elke actie is discreet (geen vrije beweging).

**Gedrag:**

* Tap op aangrenzende tile beweegt speler daarheen indien pad vrij.
* Wanneer player op trigger tile staat, activeert trigger onmiddellijk.

### 4.2 Interactieve objecten

* **Roteerbaar platform**: kan in 90° stappen roteren. Rotatie verandert welke tiles toegankelijk zijn.
* **Schuifbaar blok**: kan horizontaal/verticaal verplaatst worden. Blokken blokkeren beweging.
* **Portaal/Deur**: teleport tussen twee punten; kan vergrendeld zijn tot aan actieve conditie.
* **Trap / oplopende paden**: enkel toegankelijk vanaf een bepaalde kant.

### 4.3 Puzzel logica

* Triggers: schakelaars die states togglen.
* Condities: logische checks (AND, OR, NOT) op triggers voor het openen van paden.
* Tijdgebaseerde elementen: optie om bewegende platforms met cycles te hebben.

### 4.4 Level afgewerkt

* Voorwaarde: Player bereikt het 'Exit' tile.
* Bij voltooiing: toon score / sterwaardering en mogelijkheid om verder te gaan naar volgend level of terug naar level select.

## 5. UI / UX

### 5.1 Startscherm

* Knoppen: Start Game, Level Select, Settings, Credits.

### 5.2 HUD (in-game)

* Links boven: Level naam / progressie.
* Rechts boven: Acties teller (aantal moves), pauze knop.

### 5.3 Pauzemenu

* Resume, Restart Level, Level Select, Settings, Main Menu.

### 5.4 Level Select

* Grid met level thumbnails, completion states (locked/unlocked, sterren).
* Toon snel info: naam, best time, aantal sterren.

## 6. Niet-functionele eisen

* **Performance:** 60 FPS op target devices (desktop + moderne mobiel). Indien niet haalbaar, 30 FPS acceptable.
* **Opslag:** Save data per speler (last completed level, level progress) max 100 KB.
* **Security:** Geen gevoelige data. Opslag lokaal (player prefs / lokaal bestand).
* **Internationale ondersteuning:** NL / EN (tekst externiseerbaar via resource files).

## 7. Data & Bestandsformaten

* Level-configs in JSON (voorbeeld hieronder).
* Savefile: JSON met progressie en settings.

```json
{
  "levelId": "mv_lvl_01",
  "name": "The First Spire",
  "tiles": [
    {"x":0, "y":0, "type":"floor"},
    {"x":1, "y":0, "type":"floor"}
  ],
  "entities": [
    {"type":"player","x":0,"y":0},
    {"type":"rotator","x":2,"y":1,"rotation":0},
    {"type":"portal","id":"p1","targetId":"p2","x":4,"y":4}
  ],
  "triggers": [
    {"id":"t1","x":1,"y":2,"action":"toggle","target":"p1"}
  ]
}
```

## 8. Voorbeeld UI component — JSON structuur

```json
{
  "ui": {
    "startMenu": {
      "buttons": ["start","level_select","settings","credits"]
    },
    "hud": {
      "showLevelName": true,
      "showMoveCounter": true
    }
  }
}
```

## 9. Acceptatiecriteria / Testgevallen

**AC-01 Level laden** — Wanneer speler start level 1, level assets en config laden binnen 2 seconden (desktop) en level start op begintoestand.

**AC-02 Movement** — Tap op aangrenzende tile verplaatst speler één tile; niet-aangrenzende taps worden genegeerd.

**AC-03 Rotatie** — Een roterend platform roteert 90° per interactie en verandert colliders / bereikbaarheid.

**AC-04 Save/Load** — Progressie wordt bewaard bij verlaten van het spel en hersteld bij herstart.

**AC-05 UI** — Pauze-knop opent menu en de gameplay stopt (alles pauzeert).

## 10. Wireframes / Screenshots (tekstueel beschrijving)

* **Startscreen:** centraal logo, knoppen onder elkaar, subtiele parallax achtergrond.
* **In-game HUD:** transparante balk bovenaan met level naam links en pauzeknop rechts.

## 11. Assetregels (wat mag / mag niet)

**Toegestane assets:**

* Eigen gemaakte 3D/2D assets, Open-source assets met correcte licentie.

**Niet-toegestane assets:**

* Directe kopieën van originele Monument Valley art of herkenbare assets uit die game.

## 12. Logging / Telemetrie

* Optioneel in MVP: basis events voor level start, level complete, en crash reporting.

## 13. Implementatie-aantekeningen voor devs

* Gebruik component-based architecture (Entity-Component-System is aanbevolen).
* Scheid presentation (UI) van game logic (puzzel engine).
* Maak level parser die JSON-configs omzet naar runtime objecten.

## 14. Milestones / Deliverables (MVP)

1. Core movement & camera — Demo.
2. 3 playable levels with basic puzzles — Playtestable build.
3. UI flow (Start, Pause, Level Select) — Integrated.
4. Save/load + settings — Polished.

---

### Bijlagen: Voorbeeld level config (copy/paste)

```json
{
  "levelId": "mv_mvp_01",
  "name": "Introductie Toren",
  "size": {"width": 7, "height": 7},
  "playerStart": {"x": 1, "y": 5},
  "tiles": [],
  "entities": [
    {"type": "floor", "x": 1, "y": 5},
    {"type": "floor", "x": 2, "y": 5},
    {"type": "rotator", "x": 3, "y": 5, "state": 0},
    {"type": "exit", "x": 6, "y": 1}
  ],
  "triggers": [],
  "metadata": {"timeLimit": 0, "par": 10}
}
```

---

*Einde Functioneel Ontwerp (MVP).*
*Voor aanpassingen (extra mechanics, accessibility features of platform targets) kun je opmerkingen sturen; ik pas het document aan.*
