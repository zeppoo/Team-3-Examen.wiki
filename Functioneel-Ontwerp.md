![OnePager](https://github.com/user-attachments/assets/16e77892-2d67-41e0-b158-6db8aa433186)




## Spelverloop

Het spel begint met het scannen van een QR-code. Zodra je deze hebt gescand, kom je in de lobby terecht. Hier maken twee spelers zich klaar om te starten.

Aan het begin van het spel krijgt iedere speler een unieke rol:

- **Speler A** bestuurt de rijstroken en bepaalt op welke baan Speler B zich bevindt.
- **Speler B** speelt het ritmespel en voert de juiste input uit op basis van de symbolen.

Na elke ronde wisselen de rollen, zodat beide spelers afwisselend beide verantwoordelijkheden ervaren.

![Multiplayer Connection](https://github.com/user-attachments/assets/ee775b0d-4652-47ec-a4fd-ee700644d2eb)


## Gameplay

Het spel speelt zich af over drie rijstroken en maakt gebruik van dezelfde symbolen als in de huidige versie.

- Speler A bestuurt actief de positie van Speler B tussen de drie rijstroken.
- Speler B focust zich volledig op timing, ritme en correcte input.
- Symbolen bewegen over de rijstroken zodra het spel begint.
- De telefoon fungeert als controller:
  - Speler A wisselt tussen rijstroken
  - Speler B voert acties uit via ritmische input

Succes hangt af van goede coördinatie tussen rijstrookbesturing en ritmische precisie.

![Player movement](https://github.com/user-attachments/assets/508d9e57-3530-4338-9c33-cd3ecffc61f3)




## Samenwerking

Het spel draait volledig om samenwerking, communicatie en timing:

- Speler A moet strategisch bepalen welke rijstrook gebruikt wordt.
- Speler B moet nauwkeurig reageren op de symbolen binnen die rijstrook.
- Beide spelers moeten constant communiceren om fouten te voorkomen.
- Omdat de rollen na iedere ronde wisselen, moeten beide spelers beide onderdelen beheersen.

Goede samenwerking is essentieel om verder te komen.

## Progressie

Elke ronde wordt uitdagender:

- De snelheid en moeilijkheid nemen toe
- Timing wordt belangrijker
- Samenwerking wordt intensiever

Er is een win- en verliesmechanisme toegevoegd:

- Bij het missen van een vooraf bepaald aantal punten verschijnt een game-over-scherm
- Wanneer ronde 10 wordt bereikt, winnen de spelers het spel

Blijf gefocust, wissel effectief van rol en werk samen om alle rondes te overleven.

Om de scores bij te houden heb je de hypebar! De hype-balk is je score. Als deze 0 bereikt, is het spel voorbij. Als het maximum bereikt, explodeert het! Als u dit doet, wordt er een nieuwe coole animatie afgespeeld, die laat zien dat het goed met u gaat.
![HypeBar Score](https://github.com/user-attachments/assets/bae4c244-0e11-49c5-90f3-1a94a109c85d)

Bovendien geldt: hoe hoger je score, hoe meer opwinding je zult zien. De disco zal veel meer licht hebben en er zullen ook deeltjes voorbij flitsen. Je ziet de mensen dansen van opwinding. Je zult voelen hoe extreem de vibraties worden.
![HypeBarValue](https://github.com/user-attachments/assets/5490a03d-235d-4011-8935-640ab51e53a2)


## Game flowchart

```mermaid 
flowchart TD
    %% =========================
    %% Top Section
    %% =========================
    A([Start]) --> B[LobbyScreen]

    B --> C[A QR Code is generated]
    C --> D[Both players enter<br/>assigned different roles]
    D --> E[A brief pause]

    %% =========================
    %% Round Start
    %% =========================
    E --> F[Round Counter starts]
    E --> G[HypeBar starts half full]

    F --> H[Symbols start coming<br/>into both lanes]

    H --> I[Players work together<br/>to get everything on rhythm]

    %% =========================
    %% Input Check
    %% =========================
    G --> J{Correct Input?}
    I --> J

    J -- Yes --> K[Hype Bar goes up]
    J -- No --> L[Hype Bar goes down]

    %% =========================
    %% HypeBar State
    %% =========================
    K --> M{HypeBar empty?}
    L --> M

    M -- Yes --> N([Game Over])

    M -- No --> O[Hype Bar goes down]
    O --> P{Round 10 is finished?}

    %% =========================
    %% Continue / Replay Logic
    %% =========================
    P -- No --> H

    P -- Yes --> Q{Play Again?}

    Q -- Yes --> D
    Q -- No --> B
```