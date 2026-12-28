# Waterlekkage-alarm (Home Assistant-blueprint)

Waarschuwt direct als een leksensor water ziet, sluit optioneel de watertoevoer af en herhaalt de waarschuwing zolang er water is.

## Wat deze blueprint doet
- **Meerdere leksensoren samen**: één automatisering bewaakt bijvoorbeeld de wasmachine, vaatwasser en cv-ketel, en noemt in de melding waar het water is.
- **Watertoevoer afsluiten (optioneel)**: sluit een klep of zet een schakelaar uit. Met een wachttijd kun je een vals alarm nog laten vervallen als alles binnen die tijd weer droog is.
- **Herhaalwaarschuwing**: zolang er water is, komt de waarschuwing terug, tot een ingesteld maximum.
- **Onbereikbare leksensor**: meldt als een leksensor te lang onbereikbaar is, omdat die dan geen lek meer kan melden.
- **Opruimen als alles droog is**: de Home Assistant-melding wordt pas gewist als alle bewaakte sensoren echt droog zijn. Een onbereikbare sensor telt niet als droog.
- **Na een herstart**: als er na een herstart van Home Assistant nog water is, krijg je opnieuw een waarschuwing.
- **Geen Marketplace nodig**: werkt op standaard Home Assistant (vanaf versie `2026.12.0`).

## Wat je vooraf nodig hebt
- Eén of meer leksensoren (`binary_sensor` met apparaatklasse vocht).
- *(Optioneel)* Een waterklep (`valve`) of een schakelaar die de toevoer dichtdraait als hij uitgaat.
- *(Optioneel)* De Companion App op je telefoon of tablet voor pushmeldingen.

## Installatie

### Via URL

Import-URL: https://github.com/homeassistanthomenl/home-assistant-blueprints/blob/main/blueprints/waterlekkage-alarm/waterlekkage_alarm.yaml

[![Open your Home Assistant instance and show the blueprint import dialog with a specific blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fhomeassistanthomenl%2Fhome-assistant-blueprints%2Fblob%2Fmain%2Fblueprints%2Fwaterlekkage-alarm%2Fwaterlekkage_alarm.yaml)

1. Ga naar **Instellingen → Automatiseringen en scènes → Blueprints**.
2. Klik op **Importeer blueprint**.
3. Plak de Import-URL hierboven in **URL van de blueprint** en klik op **Voorbeeld** *(via **Blueprintinhoud** kun je de code alleen-lezen bekijken)*.
4. Klik op **Importeer blueprint**.
5. Klik bij **Waterlekkage-alarm** op **Automatisering aanmaken**.

### Handmatig bestand plaatsen (lokaal)
1. Kopieer `waterlekkage_alarm.yaml` naar `blueprints/automation/home_assistant_home/` in je Home Assistant-configuratiemap.
2. Open of ververs **Instellingen → Automatiseringen en scènes → Blueprints** (een nieuw geplaatst bestand verschijnt direct zonder herstart).
3. Klik bij **Waterlekkage-alarm** op **Automatisering aanmaken**.

## Wat je voor jouw situatie moet instellen
1. **Leksensoren**: kies alle leksensoren die je samen wilt bewaken.
2. *(Optioneel)* Klap **Watertoevoer afsluiten** open, kies de klep of schakelaar en eventueel een wachttijd. Laat de wachttijd op `0` om direct af te sluiten.
3. *(Optioneel)* Klap **Herhaalwaarschuwing** open om het interval (standaard `15 minuten`) en het maximum aantal herhalingen (standaard `5`) aan te passen.
4. **Meldingen**: laat **Melding in Home Assistant tonen** aan, of kies één of meer telefoons of tablets.

## Beperkingen
- De watertoevoer wordt bij een lek dichtgezet, maar niet vanzelf weer geopend als alles droog is. Dat doe je zelf.
- Een schakelaar wordt uitgezet. Kies dus alleen een schakelaar die de toevoer dichtdraait als hij uitgaat.
- Als Home Assistant herstart terwijl er water is, stopt een lopende herhaalwaarschuwing. Na de herstart komt wel opnieuw een waarschuwing als er nog water is.
- Een melding in Home Assistant verdwijnt bij een herstart van Home Assistant vanzelf.
