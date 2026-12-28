# Alles uit bij vertrek (Home Assistant-blueprint)

Zet lampen, schakelaars, ventilatoren en mediaspelers uit zodra iedereen weg is, en zet optioneel de thermostaat lager.

## Wat deze blueprint doet
- **Wacht even na vertrek**: pas als iedereen de ingestelde tijd weg is, wordt er iets uitgezet. Een korte hapering in de aanwezigheidsdetectie zet dus niets uit.
- **Kiest wat er uit moet**: lampen, schakelaars (bijvoorbeeld slimme stekkers), ventilatoren en mediaspelers, ook via een ruimte, apparaat of label. Uitzonderingen blijven aan.
- **Zet de thermostaat alleen lager**: staat de thermostaat al op de vertrektemperatuur of lager, of staat hij uit, dan verandert er niets.
- **Pauzeerschakelaar (optioneel)**: zolang die aan staat, bijvoorbeeld bij een huisdier of logees, gebeurt er bij vertrek niets.
- **Melding met wat er is uitgezet**: standaard alleen als er echt iets is uitgezet of aangepast.
- **Geen Marketplace nodig**: werkt op standaard Home Assistant (vanaf versie `2026.12.0`).

## Wat je vooraf nodig hebt
- Aanwezigheidsdetectie via `zone.home` of een persoon (`person`).
- De lampen, schakelaars, ventilatoren of mediaspelers die uit moeten, en/of een thermostaat (`climate`).
- *(Optioneel)* Een pauzeerschakelaar: maak eenvoudig een helper aan via **Instellingen → Apparaten en diensten → Helpers → Maak helper aan → Schakelaar**.
- *(Optioneel)* De Companion App op je telefoon of tablet voor pushmeldingen.

## Installatie

### Via URL

Import-URL: https://github.com/homeassistanthomenl/home-assistant-blueprints/blob/main/blueprints/alles-uit-bij-vertrek/alles_uit_bij_vertrek.yaml

[![Open your Home Assistant instance and show the blueprint import dialog with a specific blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fhomeassistanthomenl%2Fhome-assistant-blueprints%2Fblob%2Fmain%2Fblueprints%2Falles-uit-bij-vertrek%2Falles_uit_bij_vertrek.yaml)

1. Ga naar **Instellingen → Automatiseringen en scènes → Blueprints**.
2. Klik op **Importeer blueprint**.
3. Plak de Import-URL hierboven in **URL van de blueprint** en klik op **Voorbeeld** *(via **Blueprintinhoud** kun je de code alleen-lezen bekijken)*.
4. Klik op **Importeer blueprint**.
5. Klik bij **Alles uit bij vertrek** op **Automatisering aanmaken**.

### Handmatig bestand plaatsen (lokaal)
1. Kopieer `alles_uit_bij_vertrek.yaml` naar `blueprints/automation/home_assistant_home/` in je Home Assistant-configuratiemap.
2. Open of ververs **Instellingen → Automatiseringen en scènes → Blueprints** (een nieuw geplaatst bestand verschijnt direct zonder herstart).
3. Klik bij **Alles uit bij vertrek** op **Automatisering aanmaken**.

## Wat je voor jouw situatie moet instellen
1. **Aanwezigheid (zone of persoon)**: laat `zone.home` staan als iedereen meetelt. Kies één persoon als alleen diens vertrek telt.
2. **Wachttijd na vertrek**: standaard `5 minuten`.
3. **Apparaten die uit moeten**: kies de apparaten, ruimtes of labels. Laat dit leeg als je alleen de thermostaat wilt aanpassen.
4. **Uitzonderingen (niet uitzetten)**: apparaten die aan moeten blijven.
5. *(Optioneel)* Klap **Thermostaat bij vertrek** open en kies de thermostaat en de temperatuur bij vertrek (standaard `15 °C`).
6. *(Optioneel)* Klap **Pauze en meldingen** open voor een pauzeerschakelaar, een melding in Home Assistant of een telefoon of tablet.

## Beperkingen
- De blueprint zet apparaten uit, maar zet ze bij thuiskomst niet vanzelf weer aan.
- Een mediaspeler in stand-by wordt niet als aan gezien en blijft ongemoeid.
- Als de aanwezigheid `unavailable` of `unknown` wordt, geldt dat niet als vertrek.
- Een melding in Home Assistant verdwijnt bij een herstart van Home Assistant vanzelf.
