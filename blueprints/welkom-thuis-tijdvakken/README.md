# Welkom thuis met tijdvakken (Home Assistant-blueprint)

Begroet je als je thuiskomt, en doet per tijdvak (ochtend, middag, avond en nacht) iets anders. Optioneel gaat de radio zacht aan voor een huisdier als iedereen weg is.

## Wat deze blueprint doet
- **Reageert op thuiskomen**: de automatisering start zodra één van de gekozen personen thuiskomt. Gaat een persoon van `unavailable` of `unknown` naar thuis, bijvoorbeeld als een telefoon weer verbinding maakt, dan telt dat niet als thuiskomen.
- **Eerste of iedereen**: kies of alleen de eerste die thuiskomt de acties start (iedereen was eerst weg), of iedereen die thuiskomt.
- **Vier tijdvakken**: ochtend, middag, avond en nacht, elk met een eigen begin- en eindtijd. Een tijdvak mag over middernacht lopen, zoals de nacht van 23:00 tot 06:00.
- **Per tijdvak je eigen acties**: lampen met een helderheid, een scène, muziek of radio op een mediaspeler, een melding naar je telefoon en je eigen extra acties. Een tijdvak waarin je niets kiest, doet niets.
- **Alleen als het donker is (optioneel)**: de lampen van de tijdvakken gaan dan alleen aan als de zon onder de horizon is, of als een optionele lichtsensor onder de gekozen grens zit.
- **Huisdierenstand (optioneel)**: als iedereen weg is, gaat na een wachttijd de radio aan op een gekozen speaker, met een gekozen zender en een zacht volume. Optioneel gaat de radio na een maximale tijd weer uit. Komt er iemand thuis, dan gaat de huisdierenradio eerst uit en volgt daarna de gewone welkomstactie.
- **Huisdierenstand na een herstart**: start Home Assistant opnieuw terwijl iedereen weg is, dan kijkt de blueprint hoe lang iedereen al weg is. Is de wachttijd nog niet voorbij, dan wacht hij de rest. Speelde de radio al, dan blijft hij spelen en loopt de maximale tijd door.
- **Geen Marketplace nodig**: werkt op standaard Home Assistant (vanaf versie `2026.12.0`).

## Wat je vooraf nodig hebt
- Eén of meer personen (`person`) met aanwezigheidsdetectie, bijvoorbeeld via de Companion App.
- De lampen, scènes of mediaspelers die je wilt gebruiken.
- *(Optioneel)* Een lichtsensor (`sensor` met lichtsterkte in lx).
- *(Optioneel)* De Companion App op je telefoon of tablet voor pushmeldingen.
- *(Optioneel, voor de huisdierenstand)* Een speaker en een zender. Met de ingebouwde integratie **Radio Browser** kun je een zender kiezen via de mediabrowser.

## Installatie

### Via URL

Import-URL: https://github.com/homeassistanthomenl/home-assistant-blueprints/blob/main/blueprints/welkom-thuis-tijdvakken/welkom_thuis_tijdvakken.yaml

[![Open your Home Assistant instance and show the blueprint import dialog with a specific blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fhomeassistanthomenl%2Fhome-assistant-blueprints%2Fblob%2Fmain%2Fblueprints%2Fwelkom-thuis-tijdvakken%2Fwelkom_thuis_tijdvakken.yaml)

1. Ga naar **Instellingen → Automatiseringen en scènes → Blueprints**.
2. Klik op **Importeer blueprint**.
3. Plak de Import-URL hierboven in **URL van de blueprint** en klik op **Voorbeeld** *(via **Blueprintinhoud** kun je de code alleen-lezen bekijken)*.
4. Klik op **Importeer blueprint**.
5. Klik bij **Welkom thuis met tijdvakken** op **Automatisering aanmaken**.

### Handmatig bestand plaatsen (lokaal)
1. Kopieer `welkom_thuis_tijdvakken.yaml` naar `blueprints/automation/home_assistant_home/` in je Home Assistant-configuratiemap.
2. Open of ververs **Instellingen → Automatiseringen en scènes → Blueprints** (een nieuw geplaatst bestand verschijnt direct zonder herstart).
3. Klik bij **Welkom thuis met tijdvakken** op **Automatisering aanmaken**.

## Wat je voor jouw situatie moet instellen
1. **Personen**: kies de personen van wie de thuiskomst telt.
2. **Wanneer starten de welkomstacties**: **Alleen de eerste die thuiskomt** (standaard) of **Iedereen die thuiskomt**.
3. *(Optioneel)* Klap **Tijdvakken** open en pas de begin- en eindtijden aan. Standaard: ochtend 06:00–12:00, middag 12:00–18:00, avond 18:00–23:00 en nacht 23:00–06:00. Zijn begin- en eindtijd gelijk, dan wordt dat tijdvak niet gebruikt. Overlappen twee tijdvakken, dan geldt het eerste in de volgorde ochtend, middag, avond, nacht.
4. Klap de tijdvakken open die je wilt gebruiken en kies per tijdvak wat er moet gebeuren. Voorbeelden:
   - **Ochtend** en **Middag**: muziek of radio op een mediaspeler, of een melding zoals `Welkom thuis, {{ thuiskomer }}!`.
   - **Avond**: lampen op 70% of een scène.
   - **Nacht**: alleen een gedimd ganglampje, bijvoorbeeld op 15%.
5. *(Optioneel)* Klap **Alleen als het donker is** open, zet **Lampen alleen aanzetten als het donker is** aan en kies eventueel een lichtsensor en de grens (standaard `50 lx`).
6. *(Optioneel)* Klap **Huisdierenstand (optioneel)** open:
   - **Speaker voor de huisdierenradio (optioneel)**: kies de speaker. Laat dit leeg als je de huisdierenstand niet gebruikt.
   - **Zender of media**: bijvoorbeeld een rustige zender via Radio Browser, zoals `media-source://radio_browser/` met daarachter het nummer van de zender, of de directe stream-URL van een zender.
   - **Zacht volume (%)**: standaard `15 %`.
   - **Wachttijd nadat iedereen weg is**: standaard `10 minuten`.
   - **Maximale tijd dat de radio aan blijft**: laat op 0 staan om de radio aan te laten tot iemand thuiskomt.

In de tekst van een melding en in je eigen acties kun je `{{ thuiskomer }}` gebruiken voor de naam van wie thuiskomt.

### Let op bij 'Alles uit bij vertrek'
Gebruik je ook de blueprint **Alles uit bij vertrek**, kies de speaker voor het huisdier daar dan **niet** bij de mediaspelers die uit moeten. Anders zet 'Alles uit bij vertrek' de huisdierenradio uit zodra iedereen weg is.

## Beperkingen
- Een tijdvak loopt van de begintijd tot de eindtijd. Op precies de eindtijd geldt al het volgende tijdvak.
- Valt een thuiskomst buiten alle tijdvakken, dan gebeurt er niets.
- Komen twee personen precies tegelijk thuis terwijl iedereen weg was, dan kan bij **Alleen de eerste die thuiskomt** de controle voor allebei zien dat de ander al thuis is. Dan start er geen welkomstactie.
- De huisdierenstand kijkt of alle gekozen personen `not_home` zijn. Is een persoon `unavailable` of `unknown`, dan start de huisdierenradio niet.
- Bij thuiskomst zet de blueprint de huisdierenradio uit als de speaker dan aan het spelen is. Speelde je op die speaker zelf iets anders terwijl iedereen weg was, dan gaat dat ook uit.
- Na een herstart van Home Assistant bepaalt de blueprint hoe lang iedereen weg is aan de hand van het tijdstip waarop de personen voor het laatst van status veranderden. Kan Home Assistant dat tijdstip niet terugzetten, dan begint de wachttijd opnieuw.
- Worden de automatiseringen opnieuw geladen terwijl iedereen al weg is, dan start de huisdierenradio pas weer bij het volgende vertrek of de volgende herstart.
- Een lamp die geen helderheid ondersteunt, gaat gewoon aan.
