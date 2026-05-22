# Game Development Document

---

## Inhoudsopgave

1. [Sprint Planning](#sprint-planning)
2. [Onderzoek & Conceptontwikkeling](#onderzoek--conceptontwikkeling)
3. [Gameplay Iteraties](#gameplay-iteraties)
4. [Art & Visuele Stijl](#art--visuele-stijl)
5. [Techniek & UI](#techniek--ui)
6. [Sprint Reviews](#sprint-reviews)
7. [Retrospectives](#retrospectives)

---

# Sprint Planning

## Sprint 1

### Week 1
- Gameplay research
- Controller research
- Thema onderzoek
- Ideeën pitchen
- Stijlborden maken
- Eerste versie concept art

### Week 2
- Asset lijst opstellen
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

## Sprint 2

### Week 5
- Feedback verwerken
- Nieuwe gameplay iteraties uitwerken
- Lane systeem ontwerpen
- Asset planning bijwerken

### Week 6
- Prototype updaten
- UI herbouwen
- Mobile controller updaten
- Scene polish
- Demo build klaarzetten

---

## Sprint 3

### Week 7
- UI overhaul
- Logo ontwerpen
- Intro sequence maken
- Crowd uitbreiden
- Gameplay redesign doorvoeren

### Week 8
- Win/Lose systeem implementeren
- Camera systeem bouwen
- Gameplay finaliseren
- Bugfixing
- Documentatie bijwerken

### Week 9
- Eindpolish
- Presentatie voorbereiden
- Playtesting
- Exportbuild klaarmaken

---

# Onderzoek & Conceptontwikkeling

## Opdracht

Wij kregen de opdracht om een coöperatief spel te ontwikkelen dat een breed publiek aanspreekt. Het spel moet makkelijk te leren en te spelen zijn, zodat het voor iedereen toegankelijk is. Dit betekent dat het spel simpel maar toch leuk moet zijn — een balans vinden tussen beide is de kernuitdaging.

---

## Onderzoek naar bestaande (Netflix) spellen

Als eerste stap hebben we party games via Netflix gespeeld. Deze waren competitief van aard, maar gaven een goed beeld van hoe mobiele controllers werken en hoe party games op Netflix zijn opgebouwd.

**Observaties:**
- Iedere speler heeft een eigen karakter of symbool, meestal onderscheiden door kleur
- Knoppen zijn simpel en voor iedereen identiek
- Interacties zoals draaien werken via touch input met anti-misclick design
- Verbinden via QR-code
- Lobby toont alle spelers inclusief naamkeuze
- Korte instructie voorafgaand aan de gameplay
- Gameplay wordt soms gepauzeerd voor extra uitleg

**Inspiratiebronnen:**
- Jackbox
- Overcooked

---

## Conceptontwikkeling

### Eerste concept: coöperatieve typing game *(Blood Typers geïnspireerd)*

Zombies met woorden erop; spelers typen samen één woord om een zombie te verslaan.

**Problemen:**
- Te verwarrend — samen één woord typen werkt niet intuïtief
- Individueel typen voelt niet coöperatief genoeg

**Conclusie:** Verdergaan met sequentie-gebaseerde coöperatieve gameplay.

---

### Alternatieve ideeën

- Alien vertaler — symbolen vertalen naar invoer
- Boksring combo systeem — coöperatieve combos uitvoeren
- DJ discospel — symbolen invoeren op muziek

---

### Gekozen concept: DJ/disco sequence game

Na de pitch is gekozen voor het DJ-concept.

**Gameplay:**
- Spelers zijn samen DJ in een club
- Symbolen samen en op tijd invoeren
- Timing bepaalt de hypebar
- Slechte performance zorgt ervoor dat het publiek afhaakt

---

## Concepten afronden en opdrachtgever

**Doel eerste week:**
- Snelle concept art maken
- Vroeg feedback ophalen

**Op te leveren aan opdrachtgever:**
- PDF game concept
- Visuele art ter ondersteuning
- Iteraties
- Onderbouwing van keuzes

---

# Gameplay Iteraties

## Sprint 1 — Uitgangspunt

Het basisontwerp bestond uit één gedeelde balk waarop spelers symbolen invoerden. Na de sprint review bleek dat het spel te goed solo speelbaar was en te weinig echte samenwerking vereiste.

---

## Sprint 2 — Lane systeem

### Probleem na Sprint 1
- Te weinig echte coöperatie
- Spel voelde individueel
- Geen echte communicatienoodzaak

### Ideeën onderzocht
- Dubbele symbolen — twee spelers nodig voor één invoer
- Ketting symbolen — doorgeven aan de volgende speler
- Spam events — coöperatieve timing vereist
- Asymmetrische informatie — iedere speler ziet iets anders
- Vrije rolkeuze

### Definitief systeem: lanes

- Meerdere lanes actief tegelijk
- Altijd één lane meer dan het aantal spelers
- Spelers kunnen van lane wisselen
- Sommige lanes vereisen twee spelers tegelijk

**Effect:**
- Samenwerking wordt afgedwongen
- Snelle communicatie is noodzakelijk
- Lane switch events zorgen voor dynamiek
- Voortdurende herpositionering houdt het spel actief

---

## Sprint 3 — Rolsplitsing

### Probleem na Sprint 2
- Spelers konden nog steeds zonder overleg spelen
- Geen echte wederzijdse afhankelijkheid

### Definitieve oplossing

- Eén speler beheert de lanes
- Eén speler beheert de symbol timing

**Effect:**
- Communicatie is verplicht
- Er is geen solo speelbaar pad meer
- Sterke coöperatieve afhankelijkheid

---

# Art & Visuele Stijl

## Stijlbepaling (Sprint 1)

Iedere artist maakt een eigen moodboard.

**Proces:**
1. Individuele stijlborden maken
2. Gezamenlijke review met artists en developers
3. Selectie van de gekozen richting

---

## Concept art focus

- Artstyle vastleggen
- Omgeving
- Karakters
- UI
- Player character
- Mobile UI

---

## Prioriteit assets per sprint

### Sprint 1
- Player character design + character sheets
- Crowd character
- 3D blockout van de scene
- UI eerste versie
- Prototype build

**Extra indien tijd beschikbaar:**
- Animaties
- Particles
- Rigging
- Texturing
- UI polish

### Sprint 2
- Scene polish
- UI herbouw
- Mobile controller redesign

### Sprint 3
- Logo design
- Intro sequence
- Crowd backside characters
- Player colors definitief vastleggen
- Eindpolish

---

# Techniek & UI

## Controller ontwerp

### Sprint 1 — Uitgangspunt
- Verbinden via QR-code
- Simpele knoppen, gelijk voor alle spelers
- Touch input voor interacties

### Sprint 2 — Redesign
- Scratchpad behouden
- Teruggebracht van 2 knoppen naar 1
- Slider voor lane switching
- Swipe omhoog/omlaag voor beweging
- Haptic feedback
- Minimale UI focus

---

## UI ontwerp per sprint

### Sprint 1
- Eerste UI concept
- Eenvoudige knopindeling
- Lobby met spelersnamen

### Sprint 2
- DJ slider
- Scratch input pad
- Settings slider
- Kleur per speler
- Rumble feedback
- Lobby als hoofdmenu

### Sprint 3
- Grote sequence bars
- Duidelijke symbolen
- Timer goed zichtbaar
- Feedback scaling verbeterd
- Win/Lose states

---

## Technische problemen en oplossingen

| Probleem | Oplossing |
|----------|-----------|
| Lag bij input | Timing buffer / offset compensatie |
| Input timing issues | Netwerk stabiliteit verbeteren |
| Onduidelijke feedback | Feedback scaling aanpassen |
| Solo speelbaar | Rollen scheiden per speler |

---

## Extra features (Sprint 3)

- Intro animatie
- Win/Lose condities
- Camera beweging door de scene
- Particle effects
- Eindpolish en bugfixes

---

# Sprint Reviews

## Sprint Retrospective 1

**Positief:**
- Gamebasis is solide
- Concept heeft potentie

**Feedback:**
- Concept moet coöperatiever
- Kan te goed solo gespeeld worden
- UI te complex

**Problemen:**
- Onvoldoende samenwerking
- Te weinig onderlinge afhankelijkheid

**Oplossingen:**
- Meerdere lanes in plaats van één balk
- Gedeelde verantwoordelijkheid in gameplay
- Symbolen per lane verdelen
- Hypebar als teamscore

---

## Sprint Retrospective 2

**Positief:**
- Art is sterk

**Feedback:**
- UI te klein
- Gameplay onduidelijk voor nieuwe spelers
- Lagproblemen aanwezig
- Samenwerking nog zwak

**Problemen:**
- Geen echte afhankelijkheid tussen spelers
- Input timing issues door lag

**Oplossingen:**
- UI vergroten
- Lag compenseren via offset en timing buffer
- Rollen scheiden: lanes vs. symbol timing
- Coöperatieve afhankelijkheid verder versterken

---

## Sprint Retrospective 3

**Positief:**
- Rollenverdeling werkt beter
- Camera movement positief ontvangen

**Feedback:**
- Gameplay moet communicatie nog sterker afdwingen
- UI moet duidelijker
- Lag moet volledig gecompenseerd worden
- Win/Lose condities zijn essentieel
- Intro en eindpolish nog nodig

---

# Sprint Feedback/Review

## Sprint 1 Feedback

- Meer focus op samenwerking noodzakelijk
- UI moet duidelijker en groter
- Spel moet direct begrijpbaar zijn — geen tutorial
- Feedback moet direct voelbaar zijn
- Ritme en coöp moeten sterker met elkaar verbonden worden
- Meer playtesting inplannen
- Presentatie beter oefenen

---

## Sprint 2 Feedback

- Art is van hoog niveau — dit vasthouden
- Gameplay is nog onduidelijk voor buitenstaanders
- UI te klein op mobiel
- Lagprobleem is serieus en moet prioriteit krijgen
- Samenwerking ontbreekt nog te veel
- Rollen moeten duidelijk gescheiden worden
- Camera mag dynamischer

---

## Sprint 3 Feedback

- Rollenverdeling is een duidelijke verbetering
- Communicatie tussen spelers is nu meer vereist
- UI moet nog consistenter en leesbaarder
- Lag compensatie moet volledig werken voor eindoplevering
- Win/Lose systeem is essentieel voor gevoel van voltooiing
- Camera movement goed ontvangen, doorzetten
- Intro en algehele polish zijn de laatste grote stappen
