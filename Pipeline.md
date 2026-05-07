# Pipeline Overzicht (Uitgebreid)

## 1. User Story
Het proces begint met een **user story** waarin de wensen en doelen van de gebruiker worden vastgelegd.

## 2. Asset List
Op basis hiervan wordt een **asset list** gemaakt met alle benodigde assets:
- 3D assets
- 2D/UI assets
- Characters
- Animaties
- Effects (VFX)
- Audio (optioneel)

---

## 3. Concept Art (Iteratief)
Alle assets starten met **concept art**:
- Eerste ontwerpen worden gemaakt
- Feedback wordt verzameld
- Iteraties worden uitgevoerd

➡️ Output: **Final Design**

---

## 4. Productie per Asset Type

### 4.1 3D Assets (Environment/Props) — *Dylan*
**Pipeline:**
1. Modelen (bijv. in Maya/Blender)
2. Texturen maken
3. Export naar Unity
4. Implementatie in scene

**Verantwoordelijkheden:**
- Dylan maakt en levert 3D assets
- Dylan bouwt scenes op in Unity
- Dylan implementeert art assets in de game

---

### 4.2 2D & UI Assets — *Shannon*
**Pipeline:**
1. Ontwerp UI / 2D elementen
2. Export (PNG/SVG/etc.)
3. Implementatie in Unity UI system

**Verantwoordelijkheden:**
- Shannon maakt en levert alle 2D en UI assets
- Integratie in Unity (Canvas/UI)

---

### 4.3 Character Assets — *Nico*
**Pipeline (voorbeeld uitgebreid):**
1. **Modeling (Maya)**  
   → Character model wordt gemaakt  
2. **Rigging (Maya)**  
   → Skelet + controls toevoegen  
3. **Texturing**  
   → Materials & textures maken  
4. **Export naar Unity**  
   → In de juiste **character map** plaatsen  
5. **Per character structuur:**
/CharacterNaam/
├── Model
├── Rig
├── Textures
├── Animations
└── Prefab

**Verantwoordelijkheden:**
- Nico maakt en levert complete character assets:
- Model
- Rig
- Textures
- Animaties

---

### 4.4 Animaties (Characters & Effects)

**Character Animaties Pipeline:**
1. Model wordt gemaakt (bijv. Maya)
2. Rigging wordt toegevoegd
3. Animaties worden gemaakt
4. Export naar Unity
5. Animator Controller instellen
6. Koppeling met scripts (bijv. movement, states)

**Extra stappen:**
- Integratie met gameplay scripts
- State machines instellen
- Blend trees (indien nodig)

---

### 4.5 VFX / Effect Animaties — *Roy*
**Pipeline:**
1. Effect animaties maken
2. Spritesheets genereren
3. Importeren in Unity
4. Implementeren (Particle Systems / shaders)

**Verantwoordelijkheden:**
- Roy maakt effect animaties
- Roy levert spritesheets
- Implementatie van effecten in Unity

---

## 5. Implementatie (Unity)

Alle assets komen samen in Unity:

### Taken:
- Importeren van assets
- Prefabs maken
- Scenes opbouwen
- Animaties koppelen
- Scripts koppelen

### Denk aan:
- Animatie controllers
- Events (bijv. footsteps, hits)
- VFX koppeling aan animaties
- UI interactie

---

## 6. Polish & Testing (Iteratief)

Iteratieve fase:
- **Polish:** visuele verbeteringen
- **Testing:** bugs en gameplay checken

Herhalen totdat:
➡️ Kwaliteit voldoet

---

## 7. Validatie / Controle

**Lead Artist (Dylan):**
- Controleert:
- Of assets correct zijn geïmplementeerd
- Of stijl consistent is
- Of performance goed is

---

## 8. Done
Wanneer alles:
- Correct werkt
- Getest is
- Gepolijst is


## 9. Development Pipeline (Iteratief)

### 9.1 Team Discussie & Taakverdeling
Het development proces begint met een gezamenlijke bespreking met het hele team.

**Doelen:**
- Bespreken wat er moet gebeuren
- Features en requirements bepalen
- Rollen verdelen
- Beslissen wie wat ontwerpt
- Prioriteiten stellen

**Output:**  
Duidelijke taakverdeling + project scope

---

### 9.2 User Stories
Na de eerste bespreking worden user stories opgesteld om functionaliteiten en gebruikersdoelen concreet te maken.

**Doel:**
- Features vertalen naar development taken
- Gebruikersbehoeften definiëren
- Scope structureren
- Prioriteiten bepalen

**Voorbeelden:**
- Als speler wil ik kunnen bewegen zodat ik de wereld kan verkennen  
- Als speler wil ik duidelijke UI feedback zodat ik informatie begrijp  

---

### 9.3 Planning & Voorbereiding
Alle ideeën worden vervolgens uitgewerkt in een concreet plan.

**Pipeline:**
1. Planning op papier uitwerken  
2. Systems en mechanics uitschrijven  
3. Wireframes / flowcharts maken  
4. Technische haalbaarheid controleren  

**Output:**  
Development roadmap

---

### 9.4 Brainstorm Fase
In deze fase worden creatieve en technische oplossingen onderzocht.

**Focus:**
- Gameplay ideeën
- Mechanica
- UX flow
- Design oplossingen
- Technische aanpak
- Mogelijke risico’s

**Doel:**  
De beste richting bepalen vóór productie

---

### 9.5 Prototype Ontwikkeling
Een eerste prototype wordt gebouwd om te controleren of het concept daadwerkelijk werkt.

**Doelen:**
- Core gameplay testen
- Functionaliteit controleren
- Systems valideren
- Technische haalbaarheid bewijzen

**Belangrijk:**
- Functionaliteit boven afwerking
- Snel itereren
- Problemen vroeg ontdekken

---

### 9.6 Testing & User Testing
Wanneer het prototype werkt, volgt testing.

**Soorten tests:**
- Interne tests
- Gameplay tests
- Bug testing
- User testing (indien nodig)

**Doel:**
- Werkt het technisch?
- Begrijpt de gebruiker het?
- Is de feature effectief?
- Zijn er problemen?

---

### 9.7 Feedback Verzamelen
Na testing wordt feedback verzameld van alle relevante partijen.

**Bronnen:**
- Teamleden
- Leads
- Testers
- Gebruikers

**Focus:**
- Gameplay
- Bugs
- UX
- Performance
- Design keuzes

**Output:**  
Lijst met verbeterpunten

---

### 9.8 Updates & Iteraties
Op basis van feedback worden aanpassingen gedaan.

**Pipeline:**
1. Problemen analyseren  
2. Features verbeteren  
3. Bugs oplossen  
4. User experience aanpassen  
5. Opnieuw testen  

**Belangrijk:**  
Dit proces kan meerdere keren worden herhaald totdat de kwaliteit voldoet.

---

### 9.9 Polish
In de laatste fase wordt alles verfijnd.

**Focus:**
- Visual polish
- UX verbeteringen
- Performance optimalisatie
- Bug fixing
- Consistentie binnen projectstijl

**Doel:**  
Een stabiel, gebruiksvriendelijk en afgewerkt eindproduct opleveren