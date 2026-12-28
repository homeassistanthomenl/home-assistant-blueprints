# Kliko-herinnering (Home Assistant-blueprint)

Herinnert je eraan de kliko of container buiten te zetten, op de avond ervoor en optioneel ook op de ophaaldag zelf.

## Wat deze blueprint doet
- **Vaste ophaaldagen of een afvalkalender**: kies zelf de dagen, elke week of om de week, of gebruik een kalender met een afspraak op elke ophaaldag.
- **Naam in de melding**: bij een kalender wordt de naam van de afspraak genoemd, bijvoorbeeld GFT of papier.
- **Avondherinnering en herinnering op de ophaaldag**: de avondherinnering staat standaard aan, de herinnering op de ophaaldag zelf staat standaard uit.
- **Schakelaar 'Kliko staat buiten' (optioneel)**: staat die aan, dan wordt de herinnering op de ophaaldag overgeslagen. De blueprint zet de schakelaar daarna weer uit.
- **Alleen als er iemand thuis is (optioneel)**: sla de herinnering over als iedereen weg is.
- **Geen Marketplace nodig**: werkt op standaard Home Assistant (vanaf versie `2026.12.0`).

## Wat je vooraf nodig hebt
- De ophaaldagen van je kliko, of een afvalkalender (`calendar`).
- *(Optioneel)* Een schakelaar of helper 'Kliko staat buiten': maak eenvoudig een helper aan via **Instellingen → Apparaten en diensten → Helpers → Maak helper aan → Schakelaar**.
- *(Optioneel)* De Companion App op je telefoon of tablet voor pushmeldingen.

## Installatie

### Via URL

Import-URL: https://github.com/homeassistanthomenl/home-assistant-blueprints/blob/main/blueprints/kliko-herinnering/kliko_herinnering.yaml

[![Open your Home Assistant instance and show the blueprint import dialog with a specific blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fhomeassistanthomenl%2Fhome-assistant-blueprints%2Fblob%2Fmain%2Fblueprints%2Fkliko-herinnering%2Fkliko_herinnering.yaml)

1. Ga naar **Instellingen → Automatiseringen en scènes → Blueprints**.
2. Klik op **Importeer blueprint**.
3. Plak de Import-URL hierboven in **URL van de blueprint** en klik op **Voorbeeld** *(via **Blueprintinhoud** kun je de code alleen-lezen bekijken)*.
4. Klik op **Importeer blueprint**.
5. Klik bij **Kliko-herinnering** op **Automatisering aanmaken**.

### Handmatig bestand plaatsen (lokaal)
1. Kopieer `kliko_herinnering.yaml` naar `blueprints/automation/home_assistant_home/` in je Home Assistant-configuratiemap.
2. Open of ververs **Instellingen → Automatiseringen en scènes → Blueprints** (een nieuw geplaatst bestand verschijnt direct zonder herstart).
3. Klik bij **Kliko-herinnering** op **Automatisering aanmaken**.

## Wat je voor jouw situatie moet instellen
1. **Naam van de kliko**: bijvoorbeeld `GFT-kliko`.
2. **Ophaaldagen**: kies de dag waarop de kliko wordt geleegd. Dit wordt genegeerd als je een kalender kiest.
3. **Hoe vaak**: elke week of om de week. Bij om de week vul je een **Peildatum** in: een datum waarop de kliko is of wordt opgehaald.
4. *(Optioneel)* **Afvalkalender**.
5. **Tijden**: de avondherinnering staat standaard op `19:30`. Zet de herinnering op de ophaaldag aan als je die ook wilt (standaard `07:00`).
6. *(Optioneel)* Een schakelaar 'Kliko staat buiten', en of je alleen herinnerd wilt worden als er iemand thuis is.
7. **Meldingen**: een melding in Home Assistant en/of een telefoon of tablet.

## Beperkingen
- Een knop (`input_button`) kun je niet gebruiken als 'Kliko staat buiten'. Gebruik een schakelaar of een helper van het type schakelaar.
- Feestdagen en verschoven ophaaldagen worden bij vaste ophaaldagen niet vanzelf meegenomen. Gebruik dan een afvalkalender.
- Een melding in Home Assistant verdwijnt bij een herstart van Home Assistant vanzelf.
