# Vorstwaarschuwing (Home Assistant-blueprint)

Waarschuwt als het buiten vriest of bijna vriest, zodat je de buitenkraan, planten of de auto op tijd kunt beschermen.

## Wat deze blueprint doet
- **Waarschuwing bij gemeten vorst**: als de buitentemperatuur de ingestelde tijd op of onder de grens blijft. Standaard is dat `0 °C`.
- **Weersverwachting (optioneel)**: op een vast tijdstip kijkt de blueprint vooruit en waarschuwt al als er vorst wordt verwacht.
- **Geen herhaalde meldingen bij schommelingen**: pas als de temperatuur boven de ruimere opklaringsgrens komt, geldt de vorstperiode als voorbij.
- **Dagelijkse herinnering (optioneel)**: zolang het blijft vriezen, kun je elke dag opnieuw een herinnering krijgen.
- **Vorst voorbij (optioneel)**: een bericht als het niet meer vriest. De Home Assistant-melding wordt dan gewist.
- **Geen Marketplace nodig**: werkt op standaard Home Assistant (vanaf versie `2026.12.0`).

## Wat je vooraf nodig hebt
- Een buitentemperatuursensor (`sensor` met apparaatklasse temperatuur) en/of een weerentiteit (`weather`) met een uurverwachting.
- *(Optioneel)* De Companion App op je telefoon of tablet voor pushmeldingen.

## Installatie

### Via URL

Import-URL: https://github.com/homeassistanthomenl/home-assistant-blueprints/blob/main/blueprints/vorstwaarschuwing/vorstwaarschuwing.yaml

[![Open your Home Assistant instance and show the blueprint import dialog with a specific blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fhomeassistanthomenl%2Fhome-assistant-blueprints%2Fblob%2Fmain%2Fblueprints%2Fvorstwaarschuwing%2Fvorstwaarschuwing.yaml)

1. Ga naar **Instellingen → Automatiseringen en scènes → Blueprints**.
2. Klik op **Importeer blueprint**.
3. Plak de Import-URL hierboven in **URL van de blueprint** en klik op **Voorbeeld** *(via **Blueprintinhoud** kun je de code alleen-lezen bekijken)*.
4. Klik op **Importeer blueprint**.
5. Klik bij **Vorstwaarschuwing** op **Automatisering aanmaken**.

### Handmatig bestand plaatsen (lokaal)
1. Kopieer `vorstwaarschuwing.yaml` naar `blueprints/automation/home_assistant_home/` in je Home Assistant-configuratiemap.
2. Open of ververs **Instellingen → Automatiseringen en scènes → Blueprints** (een nieuw geplaatst bestand verschijnt direct zonder herstart).
3. Klik bij **Vorstwaarschuwing** op **Automatisering aanmaken**.

## Wat je voor jouw situatie moet instellen
1. **Buitentemperatuursensor**: kies je buitensensor. Zonder sensor werkt alleen de weersverwachting.
2. **Waarschuwen bij temperatuur op of onder (°C)**: standaard `0`.
3. **Temperatuur moet zo lang laag zijn**: standaard `15 minuten`.
4. **Vorst voorbij als temperatuur boven (°C)**: standaard `2`. Kies een hogere waarde dan de waarschuwingsgrens.
5. *(Optioneel)* Klap **Weersverwachting** open, kies de weerentiteit, hoeveel uur je vooruit wilt kijken (standaard `12`) en het tijdstip van de dagelijkse controle (standaard `18:00`).
6. *(Optioneel)* Klap **Herinnering en einde van de vorst** open voor de dagelijkse herinnering en het bericht als de vorst voorbij is.
7. **Meldingen**: een melding in Home Assistant en/of een telefoon of tablet.

## Beperkingen
- De dagelijkse herinnering werkt alleen als je een buitentemperatuursensor hebt gekozen.
- Als Home Assistant herstart tijdens een vorstperiode, wordt de lopende bewaking onderbroken. Een melding in Home Assistant verdwijnt bij een herstart vanzelf.
- De verwachting wordt alleen op het ingestelde controletijdstip bekeken, niet de hele dag door.
