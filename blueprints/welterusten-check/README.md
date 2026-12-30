# Welterusten-check (Home Assistant-blueprint)

Zeg welterusten en laat Home Assistant de lampen en mediaspelers uitzetten en vertellen welke ramen of deuren nog openstaan en welke sloten niet op slot zijn.

## Wat deze blueprint doet
- **Drie manieren om te starten**: met een knop, vanuit een script of dashboard, of met een spraakzin zoals `welterusten` of `slaap lekker`.
- **Zet uit wat uit moet**: de gekozen lampen en mediaspelers.
- **Controleert ramen, deuren en sloten**: en meldt wat er nog open is of niet op slot is.
- **Natuurlijk Nederlands**: met kloppend enkelvoud en meervoud, bijvoorbeeld `Keukenraam staat nog open.` en `Keukenraam en Achterdeur staan nog open.`
- **Alles dicht**: dan hoor je `Alles is dicht. Welterusten!`
- **Niet bereikbaar is niet dicht**: een sensor of slot dat `unavailable` of `unknown` is, wordt apart genoemd, bijvoorbeeld `Van Keukenraam kan ik de status niet controleren.`
- **Melden**: via een speaker (met een spraak-entiteit), via je telefoon of tablet, en/of als melding in Home Assistant. Start je met een spraakzin, dan antwoordt Assist ook met de uitkomst.
- **Sloten dichtdoen (optioneel)**: sloten die niet op slot zijn, worden dichtgedaan. Na een korte wachttijd controleert de blueprint opnieuw en meldt hij welke sloten nog niet op slot zijn.
- **Thermostaat (optioneel)**: zet de thermostaat op de nachttemperatuur.
- **Geen Marketplace nodig**: werkt op standaard Home Assistant (vanaf versie `2026.12.0`).

## De drie manieren om te starten
1. **Knop**: kies bij **Knoppen (optioneel)** een helper-knop, een knop-entiteit of de gebeurtenis-entiteit van een draadloze knop. Een helper-knop maak je aan via **Instellingen → Apparaten en diensten → Helpers → Maak helper aan → Knop**. Die kun je daarna als knop op een dashboard zetten.
2. **Script of dashboard**: start de automatisering met de actie **Automatisering starten** (`automation.trigger`). Die actie kun je in een script zetten of aan een knop op een dashboard koppelen.
3. **Spraak**: laat **Starten met een spraakzin** aan staan. Zeg of typ dan via Assist `welterusten` of `slaap lekker`. Je kunt eigen zinnen toevoegen. Schrijf ze zonder leestekens.

## Wat je vooraf nodig hebt
- Raam- en deursensoren (`binary_sensor`) en/of sloten (`lock`).
- *(Optioneel)* Lampen en mediaspelers die uit moeten.
- *(Optioneel)* Een speaker en een spraak-entiteit (`tts`) om de uitkomst uit te spreken.
- *(Optioneel)* De Companion App op je telefoon of tablet voor meldingen.
- *(Optioneel)* Assist voor de spraakzinnen.

## Installatie

### Via URL

Import-URL: https://github.com/homeassistanthomenl/home-assistant-blueprints/blob/main/blueprints/welterusten-check/welterusten_check.yaml

[![Open your Home Assistant instance and show the blueprint import dialog with a specific blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fhomeassistanthomenl%2Fhome-assistant-blueprints%2Fblob%2Fmain%2Fblueprints%2Fwelterusten-check%2Fwelterusten_check.yaml)

1. Ga naar **Instellingen → Automatiseringen en scènes → Blueprints**.
2. Klik op **Importeer blueprint**.
3. Plak de Import-URL hierboven in **URL van de blueprint** en klik op **Voorbeeld** *(via **Blueprintinhoud** kun je de code alleen-lezen bekijken)*.
4. Klik op **Importeer blueprint**.
5. Klik bij **Welterusten-check** op **Automatisering aanmaken**.

### Handmatig bestand plaatsen (lokaal)
1. Kopieer `welterusten_check.yaml` naar `blueprints/automation/home_assistant_home/` in je Home Assistant-configuratiemap.
2. Open of ververs **Instellingen → Automatiseringen en scènes → Blueprints** (een nieuw geplaatst bestand verschijnt direct zonder herstart).
3. Klik bij **Welterusten-check** op **Automatisering aanmaken**.

## Wat je voor jouw situatie moet instellen
1. **Knoppen (optioneel)**: kies de knoppen waarmee je de check start. Laat leeg als je alleen spraak of een script gebruikt.
2. **Starten met een spraakzin** en **Spraakzinnen**: standaard aan, met `welterusten` en `slaap lekker`.
3. **Lampen (optioneel)** en **Mediaspelers (optioneel)**: wat er uit moet.
4. **Ramen en deuren (optioneel)** en **Sloten (optioneel)**: wat er gecontroleerd wordt.
5. **Sloten dichtdoen en daarna controleren**: optioneel, met een wachttijd (standaard `10 seconden`).
6. **Spraak-entiteit (optioneel)** en **Speakers (optioneel)**: allebei nodig om de uitkomst uit te spreken. Met **Volume van de speakers bij het uitspreken (optioneel, %)** kun je het volume aanpassen.
7. **Telefoon of tablet voor meldingen** en **Melding in Home Assistant tonen**.
8. *(Optioneel)* Klap **Thermostaat (optioneel)** open en kies de thermostaat en de nachttemperatuur (standaard `16 °C`).

De zinnen gebruiken de naam van de sensor of het slot. Wil je `Het keukenraam staat nog open.` horen, geef de sensor dan de naam `Het keukenraam`.

## Beperkingen
- De namen komen uit Home Assistant. Staat er geen lidwoord in de naam, dan begint de zin met de naam zelf, bijvoorbeeld `Keukenraam staat nog open.`
- Alleen raam- en deursensoren (`binary_sensor`) worden als opening gecontroleerd. Een raam of deur die als `cover` in Home Assistant staat, wordt niet meegenomen.
- Een slot dat bezig is met openen of sluiten, of dat vastzit, telt als niet op slot.
- Start je de check met spraak en laat je de uitkomst ook op dezelfde speaker uitspreken, dan kun je de uitkomst twee keer horen. Kies dan één van de twee.
- De spraak-entiteit spreekt in de taal die daar is ingesteld. Kies een spraakdienst die Nederlands ondersteunt.
- Een melding in Home Assistant verdwijnt bij een herstart van Home Assistant vanzelf.
