# Zonwering met windbeveiliging (Home Assistant-blueprint)

Laat screens of rolluiken zakken als de zon op de gevel staat en het licht en warm genoeg is, en haal ze bij harde wind altijd omhoog.

## Wat deze blueprint doet
- **Zon op de gevel**: je stelt de richting van de gevel in en hoeveel graden links en rechts daarvan de zon meetelt. Ook de minimale zonhoogte is instelbaar.
- **Licht en temperatuur (optioneel)**: de zonwering zakt alleen als de lichtsterkte en de buitentemperatuur op of boven de ingestelde grens zijn.
- **Tijdvenster**: buiten de begin- en eindtijd gaat de zonwering niet omlaag.
- **Windbeveiliging (optioneel)**: bij wind op of boven de winddrempel gaat de zonwering omhoog, ook als je hem zelf hebt bediend en ook als de pauzeerschakelaar aan staat. Pas als de wind onder de veilige waarde zakt, mag hij weer omlaag.
- **Weer omhoog**: als de zonwering niet meer nodig is, gaat hij weer omhoog. Zet dit uit als hij 's avonds dicht moet blijven.
- **Minimale tijd tussen twee bewegingen**: voorkomt dat de zonwering steeds op en neer gaat. De windbeveiliging wacht hier niet op.
- **Pauzeerschakelaar (optioneel)**: zolang die aan staat, beweegt de automatisering de zonwering niet, behalve bij harde wind. Zet je de pauze uit, dan wordt de stand opnieuw bepaald.
- **Geen Marketplace nodig**: werkt op standaard Home Assistant (vanaf versie `2026.12.0`).

## Wat je vooraf nodig hebt
- Eén of meer screens of rolluiken (`cover`) die zakken om de zon tegen te houden.
- *(Optioneel)* Een lichtsterktesensor en/of een buitentemperatuursensor.
- *(Optioneel)* Een windsensor, bij voorkeur voor windstoten.
- *(Optioneel)* Een pauzeerschakelaar: maak eenvoudig een helper aan via **Instellingen → Apparaten en diensten → Helpers → Maak helper aan → Schakelaar**.

## Installatie

### Via URL

Import-URL: https://github.com/homeassistanthomenl/home-assistant-blueprints/blob/main/blueprints/zonwering-windbeveiliging/zonwering_windbeveiliging.yaml

[![Open your Home Assistant instance and show the blueprint import dialog with a specific blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fhomeassistanthomenl%2Fhome-assistant-blueprints%2Fblob%2Fmain%2Fblueprints%2Fzonwering-windbeveiliging%2Fzonwering_windbeveiliging.yaml)

1. Ga naar **Instellingen → Automatiseringen en scènes → Blueprints**.
2. Klik op **Importeer blueprint**.
3. Plak de Import-URL hierboven in **URL van de blueprint** en klik op **Voorbeeld** *(via **Blueprintinhoud** kun je de code alleen-lezen bekijken)*.
4. Klik op **Importeer blueprint**.
5. Klik bij **Zonwering met windbeveiliging** op **Automatisering aanmaken**.

### Handmatig bestand plaatsen (lokaal)
1. Kopieer `zonwering_windbeveiliging.yaml` naar `blueprints/automation/home_assistant_home/` in je Home Assistant-configuratiemap.
2. Open of ververs **Instellingen → Automatiseringen en scènes → Blueprints** (een nieuw geplaatst bestand verschijnt direct zonder herstart).
3. Klik bij **Zonwering met windbeveiliging** op **Automatisering aanmaken**.

## Wat je voor jouw situatie moet instellen
1. **Screens of rolluiken**: kies de zonwering van één gevel. Maak per gevel een aparte automatisering als de richtingen verschillen.
2. **Richting van de gevel (graden)**: `0` is noord, `90` oost, `180` zuid en `270` west.
3. **Hoeveel graden links en rechts van die richting telt de zon mee**: standaard `85`.
4. **Zonwering omlaag bij zonhoogte op of boven (graden)**: standaard `10`.
5. *(Optioneel)* Klap **Licht en temperatuur** open voor een lichtsterktesensor, een buitentemperatuursensor en het tijdvenster (standaard `08:00` tot `21:00`).
6. *(Optioneel)* Klap **Windbeveiliging** open, kies de windsensor en stel de winddrempel en de veilige waarde in. Gebruik dezelfde eenheid als je windsensor. Kies een lagere veilige waarde dan de winddrempel.
7. *(Optioneel)* Klap **Gedrag** open voor weer omhoog, de minimale tijd tussen twee bewegingen (standaard `15 minuten`) en een pauzeerschakelaar.

## Beperkingen
- De blueprint is bedoeld voor zonwering die omlaag gaat om de zon tegen te houden. Dicht betekent omlaag.
- Wijzigingen van licht, temperatuur en wind worden binnen ongeveer 5 seconden opgepakt, niet altijd op hetzelfde moment.
- Als een gekozen windsensor onbereikbaar is, beweegt de automatisering de zonwering niet.
- Een handmatig gezette stand kan bij de volgende controle weer worden aangepast, tenzij de pauzeerschakelaar aan staat. Harde wind gaat altijd voor.
