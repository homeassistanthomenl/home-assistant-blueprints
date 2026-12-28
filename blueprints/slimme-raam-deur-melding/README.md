# Raam- en deurmelding (Home Assistant-blueprint)

Voorkom warmteverlies en openstaande ramen of deuren bij vertrek met één overzichtelijke Nederlandstalige blueprint.

## Wat deze blueprint doet
- **Meerdere ramen en deuren samen bewaken**: kies één of meer contact- of deursensoren in één automatisering.
- **Directe melding bij vertrek**: verlaat iedereen het huis (`zone.home` wordt `0`) terwijl een raam of deur nog open staat, dan krijg je direct een waarschuwing — ook als er al een gewone open-melding loopt, ook tijdens stille uren en ongeacht de buitentemperatuur.
- **Buitentemperatuurfilter (optioneel)**: koppel een buitentemperatuursensor zodat je op warme dagen geen gewone open-melding krijgt, maar bij kou wél.
- **Stille uren (optioneel)**: stelt de eerste gewone open-melding uit tot het einde van de stille uren; herhaalherinneringen worden tijdens stille uren overgeslagen (niet uitgesteld). *(De waarschuwing bij vertrek komt altijd direct door.)*
- **Betrouwbare sluitcontrole en opruiming**: een sensor met status `unavailable` geldt nooit als gesloten. Zodra alle bewaakte ramen en deuren weer echt dicht (`off`) zijn, wordt de Home Assistant-melding automatisch opgeruimd — ook na een lange open periode (bijvoorbeeld langer dan 24 uur).
- **Geen Marketplace nodig**: werkt op standaard Home Assistant (vanaf versie `2026.12.0`).

## Wat je vooraf nodig hebt
- Eén of meer raam-, deur-, opening- of garagedeursensoren (`binary_sensor`).
- *(Optioneel)* Werkende aanwezigheidsdetectie (`zone.home`) voor directe meldingen bij vertrek.
- *(Optioneel)* Een buitentemperatuursensor (`sensor` met temperatuur).
- *(Optioneel)* De Companion App op je telefoon of tablet voor pushmeldingen.

## Installatie

### Via URL

Import-URL: https://github.com/homeassistanthomenl/home-assistant-blueprints/blob/main/blueprints/slimme-raam-deur-melding/slimme_raam_deur_melding.yaml

[![Open your Home Assistant instance and show the blueprint import dialog with a specific blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fhomeassistanthomenl%2Fhome-assistant-blueprints%2Fblob%2Fmain%2Fblueprints%2Fslimme-raam-deur-melding%2Fslimme_raam_deur_melding.yaml)

1. Ga naar **Instellingen → Automatiseringen en scènes → Blueprints**.
2. Klik op **Importeer blueprint**.
3. Plak de directe (raw) link naar `slimme_raam_deur_melding.yaml` in **URL van de blueprint** en klik op **Voorbeeld** *(via **Blueprintinhoud** kun je de code alleen-lezen bekijken)*.
4. Klik op **Importeer blueprint**.
5. Klik bij **Raam- en deurmelding** op **Automatisering aanmaken**.

### Handmatig bestand plaatsen (lokaal)
1. Kopieer `slimme_raam_deur_melding.yaml` naar `blueprints/automation/home_assistant_home/` in je Home Assistant-configuratiemap.
2. Open of ververs **Instellingen → Automatiseringen en scènes → Blueprints** (een nieuw geplaatst bestand verschijnt direct zonder herstart).
3. Klik bij **Raam- en deurmelding** op **Automatisering aanmaken**.

## Wat je voor jouw situatie moet instellen
1. **Raam- en deursensoren**: kies alle ramen en/of deuren die je samen wilt bewaken.
2. **Wachttijd voordat een melding komt**: standaard `15 minuten`.
3. **Telefoon of tablet voor meldingen**: kies één of meer telefoons/tablets.
4. *(Optioneel)* Klap **Buitentemperatuur en stille uren** of **Herhaalherinnering** open om een temperatuurgrens, stille uren of periodieke herinneringen (standaard elke `30 minuten`) in te stellen.

## Beperkingen
- Als Home Assistant herstart terwijl een raam of deur al open staat, worden lopende herhaalherinneringen onderbroken (en Home Assistant-meldingen in het meldingenpaneel verdwijnen bij een herstart vanzelf).
- Als één sensor tijdelijk `unavailable` is, wacht de blueprint met opruimen tot alle bewaakte sensoren weer echt `off` melden.
