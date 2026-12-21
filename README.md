# Prijsje

Prijzen van Nederlandse supermarkten **én Action** in één bestand, elke dag bijgewerkt. Stuur je kassabon of boodschappenlijstje naar je eigen AI en die rekent uit waar je het goedkoopst uit bent.

## Gebruik

1. Maak een foto van je kassabon of typ je boodschappenlijstje.
2. Stuur het naar je AI met deze zin erbij:
   ```
   Vergelijk mijn boodschappen met github.com/prijsje/prijsje
   ```
3. Vraag gerust door, bijvoorbeeld *"alleen Action en Dirk"* of *"welke twee winkels zijn samen het goedkoopst?"*

**Instellingen**
- **Claude:** zet bij Settings › Capabilities *Create and edit files* en *Use the internet while making files* aan.
- **ChatGPT:** werkt zo, je hoeft niks in te stellen.
- **Andere AI's:** download [`stores.json`](stores.json) en stuur het bestand mee in je chat.

Je bon blijft in je eigen chat. Dit project ziet niks van je.

## Data

Alle prijzen staan in deze repository. Het zijn de supermarktprijzen van [Checkjebon](https://github.com/supermarkt/checkjebon), aangevuld met Action.

| Bestand | Inhoud |
|---|---|
| [`stores.json`](stores.json) | Alle winkels en hun producten, met naam, prijs, inhoud en link |
| [`index.json`](index.json) | Per bron de datum van de prijzen |

## Vragen

**Waarom geen website zoals Checkjebon?**
Omdat je op een website nog veel zelf moet doen. Je typt je lijstje over en dan heet een product bij de ene winkel net anders of zit het in een andere verpakking. Bij Action heten producten bijna nooit precies hetzelfde als in de supermarkt. Een AI leest gewoon je bon, snapt dat "HV MELK 1L" halfvolle melk is en zoekt het product dat er het meest op lijkt. Ook als het net anders heet of groter of kleiner is. Laat de AI het werk doen, jij hoeft alleen een foto te sturen.

**Waarom Action erbij?**
Action verkoopt veel van dezelfde merkproducten als de supermarkt, van tandpasta tot chips. Vaak zijn ze daar goedkoper. Checkjebon heeft Action niet, dus dat vult dit project aan.

**Klopt de vergelijking altijd?**
Niet altijd. De AI laat zien welk product hij per winkel heeft gekozen, dus kijk even mee. En het zijn landelijke prijzen, dus aanbiedingen en prijzen per filiaal kunnen afwijken.

## Bronnen

- Geïnspireerd door [Checkjebon.nl](https://www.checkjebon.nl/) van Sjoerd van der Hoorn. De supermarktprijzen komen ongewijzigd uit de open data van Checkjebon ([MIT-licentie](LICENSE-checkjebon.txt)).
- Action: het Nederlandse assortiment in de winkels, zonder webshopartikelen.
- Hobbyproject zonder winstoogmerk, niet verbonden aan Action, de supermarkten of Checkjebon.

**Verwijderverzoeken** kunnen worden ingediend via een [issue](../../issues/new/choose).
