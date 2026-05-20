# Game Development Document (GitHub Wiki)

---

# Sprint 1

Wij kregen de opdracht om een coöperatief spel te ontwikkelen dat een breed publiek aanspreekt. Het spel moet dus makkelijk te leren en te spelen zijn, zodat het voor iedereen toegankelijk is. Dit betekent dat het spel simpel, maar toch leuk moet zijn; we moeten een balans vinden tussen beide.

---

## Onderzoek naar (Netflix) spellen

Aan de hand van deze eisen zijn we meteen begonnen met brainstormen. Als eerste hebben we games via Netflix gespeeld. Deze waren competitief, maar dit gaf ons een goed idee van de mobiele controller en hoe party games op Netflix in elkaar gezet worden.

- Iedere speler heeft een eigen karakter of symbool; meestal met kleur.
- Knoppen zijn simpel en voor iedereen hetzelfde.
- Interactie zoals “draaien” werkt via touch input (anti-misclick design).
- Verbinden via QR-code.
- Lobby toont alle spelers + naamkeuze.
- Korte instructie voor gameplay start.
- Gameplay wordt soms gepauzeerd voor uitleg.

Bestaande games als inspiratie:
- Jackbox
- Overcooked

---

## Een game-idee verzinnen

### Eerste concept: coöperatieve typing game (Blood Typers geïnspireerd)

- Zombies met woorden erop.
- Samen één woord typen om zombie te verslaan.

Probleem:
- Te verwarrend (samen één woord typen).
- Individueel typen is niet coöperatief genoeg.

Conclusie: verder zoeken naar sequentie-gebaseerde coöp gameplay.

---

### Alternatieve ideeën

- Alien vertaler (symbolen vertalen)
- Boksring combo coöp systeem
- DJ discospel met symbolen invoeren

---

## Visuele stijl bepalen

Iedere artist maakt een moodboard/stijlbord.

Proces:
- Individuele boards maken
- Gezamenlijke review (artists + developers)
- Selectie van richting

---

## Concepten afronden en opdrachtgever

Doel eerste week:
- Snelle concept art maken
- Feedback ophalen

Te sturen:
- PDF game concept
- Visuele art ondersteuning
- Iteraties
- Onderbouwing keuzes

---

## Gameplay richting (na pitch)

Gekozen concept: DJ/disco sequence game

### Gameplay:
- Je bent DJ in club
- Samen symbolen invoeren
- Timing bepaalt hypebar
- Slechte performance = verlies publiek

---

## Verdere planning Sprint 1

- Concept art
- Asset lijst
- Prototype
- Feedback verwerken

---

## Concept art focus

- Artstyle
- Omgeving
- Karakters
- UI
- Player character
- Mobile UI

---

## Sprint 1 – Week 3/4

### Prioriteit assets
- Player character design + sheets
- Crowd character
- 3D blockout scene
- UI first version
- Prototype build

### Extra (indien tijd):
- Animaties
- Particles
- Rigging
- Texturing
- UI polish

---

## Sprint Review 1 (RETROSPECTIVE INCLUDED)

### Feedback

- Game basis is goed
- Concept moet coöperatiever
- Kan te veel solo speelbaar zijn

### Problemen

- Niet genoeg samenwerking
- UI te complex

### Oplossingen

- Meerdere lanes i.p.v. 1 bar
- Shared responsibility gameplay
- Symbolen per lane
- Hypebar als team score

### Retrospective (belangrijkste leerpunten)

- Meer focus op samenwerking nodig
- UI moet duidelijker en groter
- Game moet direct begrijpbaar zijn (no tutorial)
- Feedback moet direct voelbaar zijn
- Ritme + coöp moet sterker verbonden worden
- Meer playtesting nodig
- Presentatie beter oefenen

---

# Sprint 2

## Probleem na Sprint 1

- Te weinig echte coöp
- Spel voelde individueel
- Geen echte communicatie noodzaak

---

## Gameplay iteraties

### Ideeën

- Dubbele symbolen (2 spelers nodig)
- Ketting symbolen (doorgeven)
- Spam events (coöp timing)
- Asymmetrische info
- Vrije rolkeuze

---

## Definitief systeem: Lane systeem

### Concept

- Meerdere lanes
- Altijd 1 extra lane dan spelers
- Spelers kunnen wisselen
- Sommige lanes vereisen 2 spelers

### Gameplay effecten

- Forced samenwerking
- Snelle communicatie nodig
- Lane switch events
- Dynamische herpositionering

---

## Controller redesign

- Scratchpad behouden
- 1 knop i.p.v. 2
- Slider voor lane switching
- Swipe up/down voor movement
- Haptics + minimal UI focus

---

## UI concept Sprint 2

- DJ slider
- Scratch input pad
- Settings slider
- Kleur per speler
- Rumble feedback
- Lobby als menu

---

## Plan van aanpak Sprint 2

- Lane systeem uitwerken
- UI mockups
- Controller prototype
- Gameplay events testen
- Asset polish

---

## Sprint Review 2

### Feedback

- Art is sterk
- UI te klein
- Gameplay onduidelijk
- Lag probleem aanwezig
- Samenwerking nog zwak

### Problemen

- Geen echte afhankelijkheid tussen spelers
- Input timing issues door lag

### Oplossingen

- UI vergroten
- Lag compenseren (offset / timing buffer)
- Rollen scheiden (lane vs symbol timing)
- Meer coöperatieve afhankelijkheid

---

# Sprint 3

## Probleem

- Nog steeds onvoldoende echte communicatie
- Spel kan zonder overleg gespeeld worden

---

## Nieuwe gameplay richting

### Definitieve oplossing

- 1 speler beheert lanes
- 1 speler beheert symbol timing

Resultaat:
- Communicatie verplicht
- Geen solo speelbaar pad
- Sterke coöp afhankelijkheid

---

## UI verbeteringen

- Grote sequence bars
- Duidelijke symbolen
- Timer duidelijk zichtbaar
- Feedback scaling verbeterd

---

## Technische issues

- Lag fix / compensatie
- Input timing buffer
- Netwerk stabiliteit verbeteren

---

## Extra features Sprint 3

- Logo design
- Intro sequence
- Win/Lose conditions
- Camera movement door scene
- Crowd backside characters
- Player colors definitief

---

## Final Sprint Plan

- UI sequence bars finaliseren
- Win/Lose states
- Camera system
- Hypebar implementatie
- Particle effects
- Intro animatie
- Polish en bugfixes

---

# Sprint Notulen / Planning

## Sprint 1 Planning

### Week 1
- Gameplay research
- Controller research
- Thema onderzoek
- Ideeën pitchen
- Stijlborden maken
- Concept art eerste versie

### Week 2
- Asset lijst maken
- Stijl definitief maken
- UI concept art
- Environment design
- Character design
- DJ tafel design

### Week 3
- Player character afwerken
- Crowd characters
- 3D blockout
- UI prototype
- Eerste werkend prototype

### Week 4
- Animaties
- Particles
- 3D model character
- Rigging
- UI polish
- Sprint presentatie

---

## Sprint 2 Planning

### Week 5
- Feedback verwerken
- Nieuwe gameplay iteraties
- Lane systeem ontwerp
- Asset planning

### Week 6
- Prototype update
- UI rebuild
- Mobile controller update
- Scene polish
- Demo build

---

## Sprint 3 Planning

### Week 7
- UI overhaul
- Logo
- Intro
- Crowd uitbreiden
- Gameplay redesign

### Week 8
- Win/Lose system
- Camera system
- Gameplay finalization
- Bugfixing
- Documentation

### Week 9
- Final polish
- Presentation
- Playtesting
- Export build

---

# Retrospectives (VOLLEDIG)

## Sprint Review 1

- Game moet coöperatiever
- UI te complex
- Meer samenwerking nodig
- Feedback moet directer
- Geen tutorial nodig
- Game moet intuïtief zijn
- Meer playtesting
- Betere presentatie voorbereiding

---

## Sprint Review 2

- Art zeer sterk
- Gameplay onduidelijk
- UI te klein
- Lag probleem ernstig
- Samenwerking ontbreekt
- Rollen moeten gescheiden worden
- Camera moet dynamischer

---

## Sprint Review 3

- Gameplay moet communicatie forceren
- Rollenverdeling werkt beter
- UI moet duidelijker
- Lag moet gecompenseerd worden
- Win/lose essentieel
- Camera movement positief
- Intro en polish nodig

---

# Sprint 3 – Stand-ups & Stand-downs

## 17/03/2026
Stand-up:
- Start concepting
- Stijlgids
- GA document
- User tests
- CGI notulen

Stand-down:
- GA document
- Stijlgids
- User test vragen
- CGI feedback

---

## 18/03/2026
Stand-up:
- Game overleg
- Referentie games
- Stijl onderzoek
- Tech stack
- Mail opdrachtgever

Stand-down:
- Game concept afgerond
- Stijlborden
- GA document
- Network diagram
- Code conventions

---

## 19/03/2026
Stand-up:
- Prototype connectie
- Style research
- Symbol generator

Stand-down:
- Symbol generator
- Shader test
- Web app Vercel
- APK build
- Unity setup

---

## 20/03/2026
Stand-up:
- Mobile app
- WebSockets
- Environment art
- DJ tafel

Stand-down:
- Shader af
- UI mockups
- Character design
- Multiplayer connectie

---

## 23/03/2026
Stand-up:
- Shader tests
- Character art
- UI design

Stand-down:
- Input system
- Score system
- Crowd design
- DJ tafel model

---

## 24/03/2026
Stand-up:
- Documentation

Stand-down:
- Extra werkdag

---

## 25/04/2026
Stand-up:
- Animaties
- Bugs
- Shader work

Stand-down:
- Multiplayer fixes
- Crowd characters
- Pipeline updates

---

## 26/03/2026
Stand-up:
- UI lanes
- Character work
- Documentation

Stand-down:
- UI updated
- Hypebar concept
- Shader work
- Blockout scene

---

## 27/03/2026
Stand-up:
- Trello
- Prototype help
- UI work

Stand-down:
- Crowd finished
- Shader effects
- Lobby system

---

## 30/03/2026
Stand-up:
- UI refinement
- Animations
- Assets

Stand-down:
- UI system
- Speakers
- Sprite system
- Lighting

---

## 01/04/2026
Stand-up:
- Game fix
- Animations

Stand-down:
- Scene nearly done

---

## 02/04/2026
Stand-up:
- Hosting
- UI polish

Stand-down:
- Full gameplay working
- Animations fixed

---

## 07/04/2026
Stand-up:
- Presentation prep

Stand-down:
- Explosion anim

---

## 08/04/2026
Stand-up:
- Sprint prep

---

## 09/04/2026
Stand-up:
- Testing
- UI fixes

Stand-down:
- Presentation rehearsal

---

## 10/04/2026
Stand-up:
- Final prep

Stand-down:
- Sprint review 1

---

## 13/04/2026
Stand-up:
- GA docs
- UI update

Stand-down:
- Gameplay update
- Camera script
- Win condition

---

## 18/05/2026
Stand-up:
- Flowchart
- Camera script

Stand-down:
- Final gameplay polish

---

## 20/05/2026
Stand-up:
- Documentation
- Testing

---

## 21/05/2026
(No notes)

---

## 22/05/2026
Final sprint – delivery

---

# END DOCUMENT