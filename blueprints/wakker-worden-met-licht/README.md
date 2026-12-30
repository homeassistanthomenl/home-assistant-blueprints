# Wakker worden met licht (Home Assistant-blueprint)

Laat het slaapkamerlicht langzaam aangaan vóór je wekker afgaat, zodat je wakker wordt met licht in plaats van alleen met geluid.

## Wat deze blueprint doet
- **Start vóór de wekker**: een instelbaar aantal minuten vóór de volgende wekker gaat het licht aan. Het startpunt is de sensor **Volgende wekker** van de Home Assistant Companion-app op een Android-telefoon.
- **Langzaam opbouwen**: het licht gaat in stappen van de starthelderheid naar de eindhelderheid. De tijd die nog over is tot de wekker wordt over de stappen verdeeld, zodat het licht op de wekkertijd op volle sterkte is.
- **Van warm naar koel (optioneel)**: bij lampen die de kleurtemperatuur kunnen aanpassen, gaat de kleur mee van warm naar koel.
- **Gewone aan-uitlampen**: een lamp zonder helderheid gaat bij de start gewoon aan.
- **Zelf stoppen**: zet je het licht tijdens de opbouw zelf uit, dan stopt de opbouw en blijft het licht uit.
- **Wekker verandert of vervalt**: wordt de wekker tijdens de opbouw verzet of uitgezet, dan stopt de opbouw. Een wekker die vóór de start wordt verzet, verschuift het startmoment mee. Is er geen wekker, dan start er niets.
- **Dagen van de week (optioneel)**: kies op welke dagen het weklicht werkt. Het gaat om de dag waarop de wekker afgaat.
- **Overslaan als niemand thuis is (optioneel)**.
- **Alternatief voor de iPhone**: een helper **Datum en/of tijd** of een vaste wektijd.
- **Geen Marketplace nodig**: werkt op standaard Home Assistant (vanaf versie `2026.12.0`).

## Android en iPhone
- **Android**: de Companion-app heeft de sensor **Volgende wekker** (`sensor.<telefoon>_next_alarm`). Die geeft het tijdstip van de eerstvolgende wekker door en is `unavailable` als er geen wekker staat. De sensor moet in de app aan staan. In de instellingen van de sensor kun je eventueel kiezen van welke apps de wekker telt.
- **iPhone**: de Companion-app op iOS geeft de volgende wekker niet door aan Home Assistant. Gebruik daarom een van deze alternatieven:
  - **Vaste wektijd**: vul een vaste tijd in. Die geldt dan elke gekozen dag.
  - **Helper Datum en/of tijd**: maak een helper aan via **Instellingen → Apparaten en diensten → Helpers → Maak helper aan → Datum en/of tijd** en kies **Tijd**. Met de app **Opdrachten** (Shortcuts) op de iPhone kun je die helper op de gewenste wektijd zetten, bijvoorbeeld met een persoonlijke automatisering in Opdrachten die een actie uitvoert om Home Assistant aan te roepen. Hoe betrouwbaar zo'n automatisering op de achtergrond start, hangt af van iOS.

Heeft de sensor een geldige tijd, dan gaat die voor. Anders geldt de helper, en anders de vaste wektijd.

## Wat je vooraf nodig hebt
- Een of meer lampen in de slaapkamer. Dimbaar is het mooist; een aan-uitlamp werkt ook.
- Op Android: de Companion-app met de sensor **Volgende wekker**.
- Op de iPhone: een vaste wektijd of een helper **Datum en/of tijd**.

## Installatie

### Via URL

Import-URL: https://github.com/homeassistanthomenl/home-assistant-blueprints/blob/main/blueprints/wakker-worden-met-licht/wakker_worden_met_licht.yaml

[![Open your Home Assistant instance and show the blueprint import dialog with a specific blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fhomeassistanthomenl%2Fhome-assistant-blueprints%2Fblob%2Fmain%2Fblueprints%2Fwakker-worden-met-licht%2Fwakker_worden_met_licht.yaml)

1. Ga naar **Instellingen → Automatiseringen en scènes → Blueprints**.
2. Klik op **Importeer blueprint**.
3. Plak de Import-URL hierboven in **URL van de blueprint** en klik op **Voorbeeld** *(via **Blueprintinhoud** kun je de code alleen-lezen bekijken)*.
4. Klik op **Importeer blueprint**.
5. Klik bij **Wakker worden met licht** op **Automatisering aanmaken**.

### Handmatig bestand plaatsen (lokaal)
1. Kopieer `wakker_worden_met_licht.yaml` naar `blueprints/automation/home_assistant_home/` in je Home Assistant-configuratiemap.
2. Open of ververs **Instellingen → Automatiseringen en scènes → Blueprints** (een nieuw geplaatst bestand verschijnt direct zonder herstart).
3. Klik bij **Wakker worden met licht** op **Automatisering aanmaken**.

## Wat je voor jouw situatie moet instellen
1. **Sensor 'Volgende wekker' (Android)**: kies de sensor van je telefoon. Laat leeg als je een helper of vaste tijd gebruikt.
2. **Helper 'Datum en/of tijd' (optioneel)** en **Vaste wektijd (optioneel)**: alleen nodig als je de sensor niet gebruikt.
3. **Hoeveel minuten vóór de wekker begint het licht**: standaard `30 min`.
4. **Slaapkamerlampen**: kies de lampen.
5. **Helderheid bij de start (%)**, **Helderheid aan het einde (%)** en **Aantal stappen**: standaard `1 %`, `100 %` en `20`.
6. **Kleur van warm naar koel laten gaan**: zet dit aan als je lampen dat kunnen, en kies de kleurtemperaturen (standaard `2200 K` en `4500 K`).
7. *(Optioneel)* Klap **Dagen en aanwezigheid** open en kies de dagen, of zet **Overslaan als niemand thuis is** aan.

## Beperkingen
- Home Assistant controleert een sjabloon met een tijd ongeveer één keer per minuut. Het licht kan daardoor tot ongeveer een minuut na het berekende startmoment beginnen. De opbouw verdeelt dan de tijd die nog over is, zodat het licht toch rond de wekkertijd op volle sterkte is.
- De sensor **Volgende wekker** geeft alleen de eerstvolgende wekker van de telefoon. Een andere app die eerder een alarm plant, kan daardoor als wekker gelden. Beperk de sensor dan in de Companion-app tot je wekker-app.
- Wordt de wekker tijdens de opbouw verzet, dan stopt de opbouw. Ligt het nieuwe startmoment dan al in het verleden, dan begint de opbouw niet opnieuw.
- Wordt de automatisering opnieuw geladen of Home Assistant herstart terwijl de opbouw al bezig is, dan stopt de opbouw. Ligt het startmoment dan al in het verleden, dan begint hij niet opnieuw.
- Een lamp die tijdens de opbouw uitvalt (`unavailable`), wordt niet als uitgezet gezien.
- Zet je het licht tijdens de opbouw zelf op een andere helderheid zonder het uit te zetten, dan gaat de opbouw verder met de volgende stap.
