# Melding als apparaat klaar is (Home Assistant-blueprint)

Ontvang een duidelijke Nederlandse melding zodra je wasmachine, droger of vaatwasser klaar is — zonder valse meldingen tijdens korte pauzes en zonder ongewenste meldingen als je slaapt of niet thuis bent.

## Wat deze blueprint doet
- **Betrouwbare start- en einddetectie**: herkent pas een echte cyclus als het vermogen lang genoeg boven de startdrempel blijft, en meldt pas als het vermogen lang genoeg onder de einddrempel blijft. Start je een nieuwe wasbeurt terwijl een oude herinnering of wachttijd nog loopt, dan wordt automatisch de nieuwe cyclus gevolgd en wordt de oude Home Assistant-melding gewist.
- **Wachten tot thuiskomst (optioneel)**: is er niemand thuis wanneer het programma klaar is, dan bewaart Home Assistant de melding tot de eerste persoon thuiskomt.
- **Stille uren (optioneel)**: tijdens ingestelde stille uren wordt de melding uitgesteld tot het einde van de stille uren; herinneringen worden tijdens stille uren overgeslagen.
- **Bevestigingssensor en herinneringen (optioneel)**: koppel een deursensor op het apparaat of een schakelaar-helper. Wordt die geactiveerd tijdens het wachten op thuiskomst of tijdens stille uren, dan komt er daarna geen melding meer. Na de melding wist de bevestigingssensor de Home Assistant-melding automatisch (ook als herhalen uit staat) en stopt eventuele herinneringen direct.
- **Eenvoudige telefoonmelding zonder templates**: kies direct één of meer telefoons of tablets (Companion App) of andere notificatie-entiteiten.
- **Geen Marketplace nodig**: werkt op standaard Home Assistant (vanaf versie `2026.12.0`).

## Wat je vooraf nodig hebt
- Een slimme stekker met **vermogensmeting (Watt)** waarop het apparaat is aangesloten (een `sensor` met apparaatklasse vermogen).
- *(Optioneel)* De Home Assistant Companion App op je telefoon of tablet voor pushmeldingen.
- *(Optioneel)* Een deursensor op het apparaat of een zelfgemaakte helper (**Instellingen → Apparaten en diensten → Helpers → Maak helper aan → Schakelaar**) om de melding automatisch te bevestigen en op te ruimen.

## Installatie

### Via URL

Import-URL: https://github.com/homeassistanthomenl/home-assistant-blueprints/blob/main/blueprints/slimme-apparaat-klaar-melding/slimme_apparaat_klaar_melding.yaml

[![Open your Home Assistant instance and show the blueprint import dialog with a specific blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fhomeassistanthomenl%2Fhome-assistant-blueprints%2Fblob%2Fmain%2Fblueprints%2Fslimme-apparaat-klaar-melding%2Fslimme_apparaat_klaar_melding.yaml)

1. Ga naar **Instellingen → Automatiseringen en scènes → Blueprints**.
2. Klik op **Importeer blueprint**.
3. Plak de directe (raw) link naar `slimme_apparaat_klaar_melding.yaml` in **URL van de blueprint** en klik op **Voorbeeld** *(via **Blueprintinhoud** kun je de code alleen-lezen bekijken)*.
4. Klik op **Importeer blueprint**.
5. Klik bij **Melding als apparaat klaar is** op **Automatisering aanmaken**.

### Handmatig bestand plaatsen (lokaal)
1. Kopieer `slimme_apparaat_klaar_melding.yaml` naar `blueprints/automation/home_assistant_home/` in je Home Assistant-configuratiemap.
2. Open of ververs **Instellingen → Automatiseringen en scènes → Blueprints** (een nieuw geplaatst bestand verschijnt direct zonder herstart).
3. Klik bij **Melding als apparaat klaar is** op **Automatisering aanmaken**.

## Wat je voor jouw situatie moet instellen
1. **Naam van het apparaat**: bijvoorbeeld `Wasmachine`, `Droger` of `Vaatwasser`.
2. **Vermogenssensor (Watt)**: kies de vermogenssensor van je slimme stekker.
3. **Start- en einddrempel**: de standaardwaarden (`15 W` gedurende `1 minuut` om te starten; `5 W` gedurende `3 minuten` als einddrempel) werken voor de meeste wasmachines. Controleer bij een zuinige vaatwasser of warmtepompdroger eventueel in de grafiek van je stekker hoe laag het vermogen in stand-by zakt en hoe lang tussenpauzes duren.
4. **Telefoon of tablet voor meldingen**: kies één of meer telefoons/tablets.
5. *(Optioneel)* Klap **Stille uren en aanwezigheid** of **Herinnering en bevestiging** open om wachten op thuiskomst, stille uren, herhalingen (standaard elke `30 minuten`) of een bevestigingssensor in te stellen.
6. *(Optioneel, voor gevorderden)* Via **Extra acties → Actie toevoegen** (bijv. **Notificaties → Een notificatiebericht sturen** met **Titel** en **Bericht**) kun je `{{ melding_titel }}` en `{{ melding_bericht }}` gebruiken.

## Beperkingen
- Als Home Assistant herstart tijdens een draaiende cyclus of tijdens het wachten op thuiskomst of stille uren, wordt de lopende uitvoering afgebroken.
- Gebruik altijd een slimme stekker die geschikt is voor het maximale vermogen van je wasmachine of droger.
