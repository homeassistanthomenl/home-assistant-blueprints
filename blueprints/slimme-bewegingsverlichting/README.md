# Bewegingsverlichting met nachtstand (Home Assistant-blueprint)

Laat je verlichting automatisch meebewegen met aanwezigheid, lichtsterkte en het tijdstip van de dag — zonder dat het licht ongewenst uitgaat tijdens bezoek of een filmavond.

## Wat deze blueprint doet
- **Werkt direct met alle lampen**: standaard worden helderheid, kleurtemperatuur en overgangstijd niet meegestuurd (`0`), zodat zowel eenvoudige aan/uit-lampen als dimbare lampen direct foutloos werken.
- **Slimme lichtsterkte- of donker-voorwaarde (optioneel)**: schakelt alleen in onder een zelfgekozen lux-waarde of na zonsondergang. Staat de lamp al aan, dan verlengt nieuwe beweging de timer wél — ook als je eigen lamp de lux-sensor tijdelijk hoger laat meten.
- **Dagstand en nachtstand (optioneel)**: gebruik voor dimbare lampen overdag helder licht en 's nachts automatisch zachter, warmer licht (helderheid en kleurtemperatuur in Kelvin).
- **Handmatige blokkeerschakelaar (optioneel)**: koppel een schakelaar of helper (bijv. `Filmavond` of `Bezoek`). Zolang die aan staat, laat de automatisering het licht met rust. Zet je de blokkeerschakelaar aan tijdens de dim-voorwaarschuwing, dan springt het licht direct terug naar de vorige helderheid. Gaat de blokkeerschakelaar weer uit terwijl het licht nog aan is en er geen beweging is, dan gaat het licht na de uitlooptijd alsnog netjes uit (en een uitgeschakelde lamp gaat er nooit door aan).
- **Slimme dim-voorwaarschuwing (optioneel)**: dimt alleen lampen die nog aan staan kort voordat ze uitgaan. Zet iemand de lampen tijdens de uitlooptijd handmatig uit, dan doet de automatisering niets meer. Als de helderheid op `0` staat en de dim-voorwaarschuwing staat aan, gebruikt de automatisering automatisch `100%` helderheid zodat de lamp bij nieuwe beweging of een volgende cyclus niet gedimd blijft.
- **Herstart-opvang**: als Home Assistant herstart terwijl het licht aan staat en de blokkeerschakelaar uit is, schakelt de automatisering het licht na de normale uitlooptijd (zonder beweging) alsnog netjes uit.
- **Geen Marketplace nodig**: werkt op standaard Home Assistant (vanaf versie `2026.12.0`).

## Wat je vooraf nodig hebt
- Eén of meer bewegings-, bezettings- of aanwezigheidssensoren (`binary_sensor`).
- Eén of meer slimme lampen of lichtgroepen (`light`).
- *(Optioneel)* Een lichtsterktesensor (`sensor` in lux).
- *(Optioneel)* Een blokkeerschakelaar: maak eenvoudig een helper aan via **Instellingen → Apparaten en diensten → Helpers → Maak helper aan → Schakelaar**.

## Installatie

### Via URL

Import-URL: https://github.com/homeassistanthomenl/home-assistant-blueprints/blob/main/blueprints/slimme-bewegingsverlichting/slimme_bewegingsverlichting.yaml

[![Open your Home Assistant instance and show the blueprint import dialog with a specific blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fhomeassistanthomenl%2Fhome-assistant-blueprints%2Fblob%2Fmain%2Fblueprints%2Fslimme-bewegingsverlichting%2Fslimme_bewegingsverlichting.yaml)

1. Ga naar **Instellingen → Automatiseringen en scènes → Blueprints**.
2. Klik op **Importeer blueprint**.
3. Plak de directe (raw) link naar `slimme_bewegingsverlichting.yaml` in **URL van de blueprint** en klik op **Voorbeeld** *(via **Blueprintinhoud** kun je de code alleen-lezen bekijken)*.
4. Klik op **Importeer blueprint**.
5. Klik bij **Bewegingsverlichting met nachtstand** op **Automatisering aanmaken**.

### Handmatig bestand plaatsen (lokaal)
1. Kopieer `slimme_bewegingsverlichting.yaml` naar `blueprints/automation/home_assistant_home/` in je Home Assistant-configuratiemap.
2. Open of ververs **Instellingen → Automatiseringen en scènes → Blueprints** (een nieuw geplaatst bestand verschijnt direct zonder herstart).
3. Klik bij **Bewegingsverlichting met nachtstand** op **Automatisering aanmaken**.

## Wat je voor jouw situatie moet instellen
1. **Bewegings- of aanwezigheidssensoren**: kies de sensor(en) in de ruimte.
2. **Lampen**: kies één of meer lampen of een lichtgroep.
3. **Uitlooptijd na laatste beweging**: standaard `2 minuten`.
4. *(Optioneel)* Klap **Lichtsterkte en donker-voorwaarde**, **Dagstand en nachtstand** of **Handmatige blokkering en voorwaarschuwing** open om extra functies in te stellen.

## Beperkingen
- Dim-voorwaarschuwing en kleurtemperatuur werken alleen op lampen die helderheid of kleurtemperatuur ondersteunen.
- Als een lamp handmatig (zonder blokkeerschakelaar) wordt aangezet en er daarna beweging wordt gezien of Home Assistant herstart, schakelt de automatisering de lamp na de uitlooptijd uit; gebruik de blokkeerschakelaar om een lamp blijvend aan te houden.
