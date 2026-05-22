# Game Productie Pipeline

---

## Team

| Persoon | Rol |
|---------|-----|
| **Safwan** | Lead dev|
| **Rein** | Git master · Product Owner |
| **Marinus** | Scrum master |
| **Dylan** | Lead Artist · 3D omgevingen & props |
| **Shannon** | 2D & UI assets |
| **Nico** | Character assets |
| **Roy** | VFX & effect animaties |

---

## Art Pipeline

### 1. User Story
Spelersdoelen worden vastgelegd als user stories om alle ontwerpkeuzes te verankeren. Deze bepalen de asset list en de scope, voordat er iets gemaakt wordt.

### 2. Asset List
Alles wat gemaakt moet worden, afgeleid uit de user stories:

- 3D assets (omgeving, props)
- 2D / UI assets
- Characters
- Animaties
- VFX
- Audio *(optioneel)*

### 3. Concept Art *(iteratief)*
Alle assets beginnen hier, ongeacht het type.

1. Eerste ontwerpen worden gemaakt
2. Feedback verzamelen binnen het team
3. Iteraties uitvoeren totdat het goedgekeurd is

**Output:** Definitief ontwerp per asset

---

## Productie — Parallelle Tracks

### 3D Assets — Omgeving & Props · *Dylan*

1. Modelen in Maya / Blender
2. Texturen maken
3. Export naar Unity
4. Implementatie in scene

**Verantwoordelijkheden:**
- Maakt en levert alle 3D assets
- Bouwt scenes op in Unity
- Implementeert art assets in de game
- Kwaliteitscontrole als lead artist

---

### 2D & UI Assets · *Shannon*

1. Ontwerp UI / 2D elementen
2. Export als PNG / SVG
3. Integratie in Unity Canvas / UI systeem

**Verantwoordelijkheden:**
- Maakt en levert alle 2D en UI assets
- Unity Canvas integratie

---

### Character Assets · *Nico*

1. Modelen in Maya
2. Rigging — skelet & controls toevoegen
3. Texturing — materials & texture maps
4. Export naar Unity character map
5. Animaties aanleveren per character

**Bestandsstructuur per character:**
```
/CharacterNaam/
├── Model
├── Rig
├── Textures
├── Animations
└── Prefab
```

**Verantwoordelijkheden:**
- Volledige character pipeline: model → rig → textures → animaties

---

### VFX & Effect Animaties · *Roy*

1. Effect animaties maken
2. Spritesheets genereren
3. Importeren in Unity
4. Implementeren via Particle Systems / shaders

**Verantwoordelijkheden:**
- Maakt effect animaties en levert spritesheets
- VFX implementatie in Unity

---

## Unity Integratie

Alle tracks komen hier samen.

| Taak | Detail |
|------|--------|
| Assets importeren | Alle 3D, 2D, character, VFX assets |
| Prefabs aanmaken | Herbruikbare game objecten |
| Scenes opbouwen | Omgevingen samenstellen |
| Animaties koppelen | Animator controllers, state machines, blend trees |
| Scripts koppelen | Beweging, states, events (voetstappen, treffers) |
| VFX koppelen | Particle systems aan animatie events |
| UI interactie | Canvas, input, feedback |

---

## Polish & Testing *(iteratief)*

Herhalen totdat de kwaliteit voldoet.

**Polish**
- Visuele verbeteringen
- UX verfijning
- Performance optimalisatie

**Testing**
- Bugcontrole
- Gameplay review
- Stijlconsistentie controleren

> Lead Artist (Dylan) keurt de implementatie, visuele consistentie en performance goed.

---

## Klaar

Asset is correct · getest · gepolijst.

---
---

## Development Pipeline

### 9.1 Team Bespreking & Taakverdeling

Kickoff met het hele team voordat er begonnen wordt.

- Bepalen wat er gedaan moet worden
- Rollen en eigenaarschap verdelen
- Prioriteiten stellen
- Scope vaststellen

**Output:** Duidelijke taakverdeling + projectscope

---

### 9.2 User Stories

Spelersdoelen vertalen naar concrete development taken.

Schrijf als: *"Als speler wil ik [X] zodat [Y]."*

**Voorbeelden:**
- Als speler wil ik kunnen bewegen zodat ik de wereld kan verkennen
- Als speler wil ik duidelijke UI feedback zodat ik begrijp wat er gebeurt

---

### 9.3 Planning & Voorbereiding

Ideeën omzetten in een concreet plan voordat er code geschreven wordt.

1. Planning op papier / document uitwerken
2. Systems en mechanics uitschrijven
3. Wireframes en flowcharts maken
4. Technische haalbaarheid controleren

**Output:** Development roadmap

---

### 9.4 Brainstorm

Creatieve en technische oplossingen verkennen voordat er beslissingen genomen worden.

- Gameplay ideeën
- Mechanica
- UX flow
- Designoplossingen
- Technische aanpak
- Risico's in kaart brengen

**Doel:** De beste richting bepalen voordat de productie begint.

---

### 9.5 Prototype

Een eerste versie bouwen om te bewijzen dat het concept daadwerkelijk werkt.

**Uitgangspunt: functionaliteit boven afwerking.** Snel itereren — problemen vroeg ontdekken.

- Core gameplay testen
- Systems valideren
- Technische haalbaarheid bewijzen
- Snel itereren

---

### 9.6 Testing & User Testing

Zodra het prototype werkt, grondig testen.

| Type | Focus |
|------|-------|
| Interne tests | Werkt het technisch? |
| Gameplay tests | Voelt het goed aan? |
| Bugtesting | Wat gaat er kapot? |
| User testing | Begrijpt de speler het? |

---

### 9.7 Feedback Verzamelen

Input ophalen bij alle betrokkenen na het testen.

**Bronnen:** teamleden · leads · testers · gebruikers

**Aandachtspunten:** gameplay · bugs · UX · performance · designkeuzes

**Output:** Geprioriteerde lijst met verbeterpunten

---

### 9.8 Updates & Iteraties *(herhalen indien nodig)*

Feedback systematisch verwerken.

1. Problemen analyseren
2. Features verbeteren
3. Bugs oplossen
4. User experience aanpassen
5. Opnieuw testen

> Deze cyclus herhaalt zich totdat de kwaliteit voldoet. Daarna volgt de Polish fase.

---

### 9.9 Polish

De laatste ronde waarin alles verfijnd wordt.

- Visuele polish
- UX verbeteringen
- Performance optimalisatie
- Bug fixing
- Stijlconsistentie
- Stabiliteit

**Doel:** Een stabiel, gebruiksvriendelijk en volledig afgewerkt product dat klaar is om te lanceren.

---

