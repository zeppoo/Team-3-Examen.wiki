# Unity Sessielevenscyclus — Systeemflow Documentatie

## Overzicht
Dit systeem beschrijft de volledige levenscyclus van een Unity-gebaseerde game of applicatie: vanaf het opstarten, via authenticatie en lobbybeheer, tot aan de gameplay-loop en het beëindigen van een sessie.

Het combineert:

- Unity Client
- Cloud-infrastructuur (bijv. Cloudflare)
- Webdiensten (bijv. Vercel)
- Mobiele authenticatie via QR-code
- Game state management

---

# Fase 1 — Unity Starten
Wanneer de Unity-applicatie wordt gestart:

- Unity initialiseert de kernsystemen.
- De client maakt verbinding met backendservers (Cloudflare / remote infrastructuur).
- Configuraties, sessiegegevens of benodigde resources worden opgehaald.
- Het systeem controleert of alle services beschikbaar zijn.
- Daarna gaat de gebruiker naar de lobbyfase.

## Belangrijke Componenten:
- Unity Client
- Cloudflare / Backend
- Startup Services

---

# Fase 2 — Lobby Modus
In de lobby wacht de gebruiker op authenticatie of sessie-initialisatie.

## Proces:
- De lobbyinterface wordt geladen.
- Een QR-code wordt gegenereerd of weergegeven.
- De gebruiker scant deze QR-code met een mobiel apparaat.
- Het mobiele apparaat koppelt aan de sessie of account.
- Authenticatie wordt gevalideerd via backendservices.

## Doel:
Een veilige koppeling tussen speler, apparaat en actieve sessie.

## Betrokken Componenten:
- Unity Lobby
- QR-code Systeem
- Mobiele Telefoon
- Sessiebeheer Backend

---

# Fase 3 — Sessiekoppeling & Service Integratie
Na succesvolle authenticatie:

- Mobiel apparaat stuurt verificatiegegevens door.
- Backend verwerkt sessie-informatie.
- Vercel/webservices kunnen dashboards, API-routes of gebruikersdata leveren.
- Unity ontvangt bevestiging.
- De gamesessie wordt voorbereid.

## Resultaat:
De gebruiker gaat van Lobby Mode naar de actieve Game Loop.

---

# Fase 4 — Game Loop
Dit is de actieve gameplayfase.

## Mogelijke Activiteiten:
- Gameplay logica uitvoeren
- Netwerksynchronisatie
- Multiplayer events
- Data-uitwisseling met externe services
- Statusupdates

## Systeemrol:
De game blijft in deze loop totdat een eindconditie wordt bereikt.

### Voorbeelden van eindcondities:
- Match voltooid
- Gebruiker stopt
- Timeout
- Foutstatus

---

# Fase 5 — EndGame
Wanneer de gameplay eindigt:

- Resultaten worden verwerkt
- Scores of sessiedata worden opgeslagen
- Backend wordt bijgewerkt
- Resources worden vrijgegeven
- De gebruiker verlaat de actieve sessie

---

# Fase 6 — Return Loop naar Lobby
Na EndGame:

- De gebruiker keert terug naar Lobby Mode
- Een nieuwe sessie kan gestart worden
- QR-authenticatie kan opnieuw plaatsvinden
- Het systeem ondersteunt herhaalbare sessies

---

# Samenvattende Flow

Start Unity  
→ Verbinden met Cloud Services  
→ Lobby Mode  
→ QR Scan via Mobiel  
→ Authenticatie  
→ Sessiebevestiging  
→ Game Loop  
→ EndGame  
→ Terug naar Lobby

---

# UML / Architectuur Interpretatie

## Externe Services:
- Cloudflare = Backend / Edge infrastructuur
- Vercel = Web/API laag
- Mobiel = Authenticatie interface
- QR = Verbindingsbrug

## Kernstatussen:
- Start
- Lobby
- Gameplay
- EndGame
- Restart Loop

---

# Design Doelen
- Modulaire sessiestart
- Externe authenticatie
- Herbruikbare gameplay-loop
- Schaalbare cloudintegratie
- Veilige apparaatkoppeling

---

<img width="1419" height="868" alt="image" src="https://github.com/user-attachments/assets/52235bd3-7c22-4eb4-b72d-0de18b207a64" />

<img width="660" height="426" alt="image" src="https://github.com/user-attachments/assets/4bbe7b2e-33b1-42f7-9e55-4b69842a8a38" />

