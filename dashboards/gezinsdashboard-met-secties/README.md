# Gezinsdashboard met Secties (Home Assistant-dashboard)

Een overzichtelijk gezinsdashboard met alleen ingebouwde kaarten, dat je in één keer plakt en daarna aanpast aan je eigen huis.

Auteur: Home Assistant Home

## Wat dit dashboard doet
- **Secties per taak**: wie is er thuis, lampen en klimaat, weer, agenda, boodschappen en taken.
- **Sectie "Let op"**: verschijnt alleen als er iets aandacht vraagt, bijvoorbeeld een deur of raam dat openstaat, een lekkage, een batterij onder de 20% of post in de brievenbus. Binnen die sectie zie je alleen de meldingen die op dat moment gelden.
- **Alleen ingebouwde kaarten**: je hebt geen kaarten uit de Marketplace nodig.
- **Geschikt voor telefoon en tablet**: de Secties-indeling past zich aan het scherm aan, bijvoorbeeld op een tablet in de keuken of gang.
- **Makkelijk aan te passen**: vervang de voorbeeld-entiteiten door je eigen entiteiten in de YAML of via de visuele editor.

## Wat je vooraf nodig hebt
- Home Assistant (getest met versie `2026.12.3`).
- Voor de lijsten: de ingebouwde **Boodschappenlijst** (`todo.shopping_list`) en eventueel een **Lokale to-dolijst** voor taken.
- *(Optioneel)* Een agenda, bijvoorbeeld de **Lokale agenda**, en een weerintegratie.
- *(Optioneel)* Deur-, raam- en leksensoren, batterijsensoren en een brievenbussensor voor de sectie **Let op**.

## Installatie
Open [gezinsdashboard_met_secties.yaml](gezinsdashboard_met_secties.yaml) en kopieer de volledige inhoud. Je kunt het bestand ook openen via deze directe (raw) link:

https://raw.githubusercontent.com/homeassistanthomenl/home-assistant-blueprints/main/dashboards/gezinsdashboard-met-secties/gezinsdashboard_met_secties.yaml

1. Ga naar **Instellingen → Dashboards** en klik op **Dashboard toevoegen**.
2. Kies **Leeg nieuw dashboard**, geef het een titel, bijvoorbeeld `Gezin`, en klik op **Aanmaken**.
3. Open het nieuwe dashboard en klik rechtsboven op het potlood (**Wijzig dashboard**).
4. Open rechtsboven het menu met de drie puntjes (**Dashboardmenu openen**) en kies **Ruwe configuratie-editor**.
5. Verwijder de bestaande inhoud, plak de volledige inhoud van `gezinsdashboard_met_secties.yaml` en klik op **Opslaan**.
6. Klik op **Klaar**.

## Voorbeeld-entiteiten vervangen door je eigen entiteiten
Het dashboard gebruikt voorbeeld-entiteiten. **Vervang deze door de entiteits-ID's van je eigen apparaten, personen en lijsten**, zoals in de tabel hieronder staat. Je eigen entiteiten en hun entiteits-ID's vind je in Home Assistant onder **Instellingen → Apparaten en diensten → Entiteiten**. Pas ook de namen achter `name:` aan als je andere namen op het dashboard wilt zien.

Zolang een entiteit niet bestaat, toont de kaart een waarschuwing zoals `Entiteit niet gevonden`. Vervang de entiteiten in de **Ruwe configuratie-editor**, of klik in de visuele editor op een kaart en kies daar je eigen entiteit.

| Voorbeeld-entiteit | Sectie | Vervang door |
|---|---|---|
| `binary_sensor.voordeur` | Let op | Je voordeursensor (aan = open) |
| `binary_sensor.raam_woonkamer` | Let op | Een raamsensor (aan = open) |
| `binary_sensor.achterdeur` | Let op | Je achterdeursensor (aan = open) |
| `binary_sensor.leksensor_keuken` | Let op | Een leksensor (aan = water) |
| `sensor.voordeur_batterij` | Let op | Een batterijsensor (percentage) |
| `sensor.rookmelder_batterij` | Let op | Een batterijsensor (percentage) |
| `binary_sensor.brievenbus` | Let op | Een brievenbussensor (aan = er ligt post) |
| `person.voorbeeld_1` en `person.voorbeeld_2` | Wie is er thuis | De personen in je huis |
| `zone.home` | Wie is er thuis | Meestal laten staan: telt hoeveel personen thuis zijn |
| `light.woonkamer`, `light.keuken`, `light.gang` | Lampen | Je eigen lampen |
| `climate.woonkamer` | Lampen (Klimaat) | Je thermostaat |
| `weather.thuis` | Weer | Je weerentiteit |
| `calendar.gezin` | Agenda | Je gezinsagenda |
| `todo.shopping_list` | Boodschappen | De Boodschappenlijst, of een andere lijst |
| `todo.taken` | Boodschappen (Taken) | Je takenlijst |

Let op: elke entiteit in de sectie **Let op** staat **drie keer** in het YAML-bestand:

1. Bij de zichtbaarheid (`visibility:`) van de hele sectie **Let op**.
2. Bij de kaart zelf (`entity:`).
3. Bij de zichtbaarheid (`visibility:`) van die kaart.

Vervang de entiteit op alle drie de plekken. Zoek in de **Ruwe configuratie-editor** bijvoorbeeld op `binary_sensor.voordeur` en vervang elke vermelding door je eigen entiteits-ID. Pas je een kaart aan in de visuele editor, controleer dan ook het tabblad **Zichtbaarheid** van die kaart en van de sectie **Let op**.

Heb je een onderdeel niet, bijvoorbeeld geen brievenbussensor? Verwijder dan de kaart én de bijbehorende voorwaarde uit de zichtbaarheid van de sectie **Let op**. Een ontbrekende entiteit in de zichtbaarheid laat de sectie niet verschijnen, maar een ontbrekende entiteit op een kaart geeft een waarschuwing.

## Aanpassen
- **Meer personen of lampen**: kopieer een tegel (`type: tile`) en pas de entiteit en de naam aan.
- **Meer sensoren in Let op**: kopieer een tegel (`type: tile`) uit deze sectie en pas de entiteit, de naam en de zichtbaarheid van de tegel aan. Voeg ook een bijbehorende voorwaarde toe aan de zichtbaarheid van de hele sectie **Let op**.
- **Andere grens voor batterijen**: pas `below: 20` aan, zowel bij de zichtbaarheid van de sectie **Let op** als bij de zichtbaarheid van de betreffende batterijkaart.
- **Volgorde van de secties**: verplaats een sectie in de YAML, of sleep hem in de visuele editor.

## Beperkingen
- Het dashboard toont alleen informatie en bedient lampen en de thermostaat. Het stuurt zelf geen meldingen.
- De sectie **Let op** werkt met de voorbeeld-entiteiten. Gebruik je andere soorten sensoren, bijvoorbeeld een sensor die `open` meldt in plaats van `on`, dan moet je de voorwaarde aanpassen.
- Een batterijsensor die geen percentage geeft, werkt niet met de grens van 20%.
- Kaarten van entiteiten die niet bestaan, tonen een waarschuwing totdat je ze vervangt of verwijdert.
