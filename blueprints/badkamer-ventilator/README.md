# Badkamerventilator op luchtvochtigheid (Home Assistant-blueprint)

Zet de badkamerventilator aan als het vochtig wordt, bijvoorbeeld tijdens het douchen, en weer uit als de lucht droog genoeg is.

## Wat deze blueprint doet
- **Aan boven de startdrempel**: standaard boven `70%` luchtvochtigheid.
- **Uit op of onder de stopdrempel**: standaard op of onder `60%`, zodat de ventilator niet steeds aan en uit gaat.
- **Minimale draaitijd, nalooptijd en maximale draaitijd**: de ventilator draait niet maar heel even, loopt na als de lucht droog is, en gaat uit als hij te lang draait. Wordt de lucht tijdens de nalooptijd weer vochtig, dan begint de nalooptijd opnieuw zodra de lucht weer droog is.
- **Vergelijking met een andere ruimte (optioneel)**: met een tweede luchtvochtigheidssensor, bijvoorbeeld op de gang, start de ventilator pas als de badkamer duidelijk vochtiger is.
- **Zelf aangezet blijft aan**: een ventilator die al draaide toen de lucht vochtig werd, wordt niet door de blueprint uitgezet.
- **Na een herstart**: een ventilator die na een herstart van Home Assistant nog draait, wordt later alsnog uitgezet.
- **Geen Marketplace nodig**: werkt op standaard Home Assistant (vanaf versie `2026.12.0`).

## Wat je vooraf nodig hebt
- Een luchtvochtigheidssensor in de badkamer (`sensor` met apparaatklasse luchtvochtigheid).
- Een ventilator (`fan`) of een schakelaar of slimme stekker waar de ventilator op zit.
- *(Optioneel)* Een luchtvochtigheidssensor in een andere ruimte.

## Installatie

### Via URL

Import-URL: https://github.com/homeassistanthomenl/home-assistant-blueprints/blob/main/blueprints/badkamer-ventilator/badkamer_ventilator.yaml

[![Open your Home Assistant instance and show the blueprint import dialog with a specific blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fhomeassistanthomenl%2Fhome-assistant-blueprints%2Fblob%2Fmain%2Fblueprints%2Fbadkamer-ventilator%2Fbadkamer_ventilator.yaml)

1. Ga naar **Instellingen → Automatiseringen en scènes → Blueprints**.
2. Klik op **Importeer blueprint**.
3. Plak de Import-URL hierboven in **URL van de blueprint** en klik op **Voorbeeld** *(via **Blueprintinhoud** kun je de code alleen-lezen bekijken)*.
4. Klik op **Importeer blueprint**.
5. Klik bij **Badkamerventilator op luchtvochtigheid** op **Automatisering aanmaken**.

### Handmatig bestand plaatsen (lokaal)
1. Kopieer `badkamer_ventilator.yaml` naar `blueprints/automation/home_assistant_home/` in je Home Assistant-configuratiemap.
2. Open of ververs **Instellingen → Automatiseringen en scènes → Blueprints** (een nieuw geplaatst bestand verschijnt direct zonder herstart).
3. Klik bij **Badkamerventilator op luchtvochtigheid** op **Automatisering aanmaken**.

## Wat je voor jouw situatie moet instellen
1. **Luchtvochtigheidssensor in de badkamer** en **Ventilator**.
2. **Aanzetten boven luchtvochtigheid (%)**: standaard `70`.
3. **Uitzetten op of onder luchtvochtigheid (%)**: standaard `60`. Kies een lagere waarde dan de startdrempel.
4. *(Optioneel)* Een luchtvochtigheidssensor in een andere ruimte en het minimale verschil (standaard `10` procentpunt).
5. *(Optioneel)* Klap **Tijden** open voor de minimale draaitijd (standaard `5 minuten`), de nalooptijd (standaard `10 minuten`) en de maximale draaitijd (standaard `60 minuten`).

## Beperkingen
- Na de maximale draaitijd gaat de ventilator uit, ook als de lucht nog vochtig is. Hij gaat pas weer aan als de luchtvochtigheid eerst onder de startdrempel is gezakt en daarna weer erboven komt.
- Na een herstart van Home Assistant kan de blueprint niet zien of jij de ventilator zelf had aangezet. Een ventilator die dan nog draait, wordt later uitgezet.
- Als de luchtvochtigheidssensor in de badkamer onbereikbaar wordt, start de ventilator niet vanzelf.
