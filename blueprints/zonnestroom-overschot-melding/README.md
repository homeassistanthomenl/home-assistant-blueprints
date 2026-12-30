# Zonnestroomoverschot-melding (Home Assistant-blueprint)

Krijg een melding als je zonnepanelen een tijd lang meer stroom terugleveren dan een gekozen drempel, zodat je bijvoorbeeld de vaatwasser of de droger op zonnestroom kunt laten draaien.

## Wat deze blueprint doet
- **Meldt een overschot**: als je P1-meter een ingestelde tijd lang meer dan de drempel teruglevert aan het net, krijg je een melding met hoeveel er ongeveer wordt teruggeleverd.
- **Geen melding bij een korte piek**: de teruglevering moet de hele ingestelde tijd boven de drempel blijven. Zakt hij tussendoor, dan begint de tijd opnieuw.
- **Maximaal één melding per dag of per periode**: standaard krijg je één melding per kalenderdag. Je kunt ook kiezen voor één melding per ingestelde periode, bijvoorbeeld per 6 uur.
- **Onthoudt dit na een herstart**: de blueprint kijkt naar het tijdstip waarop de automatisering voor het laatst een melding gaf. Home Assistant bewaart dat tijdstip, ook na een herstart.
- **Optioneel tijdvenster**: meld alleen tussen twee tijdstippen, bijvoorbeeld tussen 10:00 en 17:00. Een tijdvenster mag ook over middernacht lopen.
- **Watt of kilowatt**: de sensor mag in W of kW staan. De drempel vul je altijd in watt in.
- **Beide tekens**: kies of een positieve waarde bij jouw sensor afname van het net betekent (meestal zo) of juist teruglevering.
- **Optioneel een aparte terugleveringssensor**: als je P1-meter de teruglevering als eigen sensor doorgeeft.
- **Meldingen**: naar één of meer telefoons of tablets, en/of als melding in Home Assistant.
- **Geen Marketplace nodig**: werkt op standaard Home Assistant (vanaf versie `2026.12.0`).

## Wat je vooraf nodig hebt
- Een P1-meter die in Home Assistant een sensor heeft voor het actuele netvermogen (vermogen van en naar het net), of een aparte sensor voor de teruglevering.
- *(Optioneel)* De Companion App op je telefoon of tablet voor pushmeldingen.

## Installatie

### Via URL

Import-URL: https://github.com/homeassistanthomenl/home-assistant-blueprints/blob/main/blueprints/zonnestroom-overschot-melding/zonnestroom_overschot_melding.yaml

[![Open your Home Assistant instance and show the blueprint import dialog with a specific blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fhomeassistanthomenl%2Fhome-assistant-blueprints%2Fblob%2Fmain%2Fblueprints%2Fzonnestroom-overschot-melding%2Fzonnestroom_overschot_melding.yaml)

1. Ga naar **Instellingen → Automatiseringen en scènes → Blueprints**.
2. Klik op **Importeer blueprint**.
3. Plak de Import-URL hierboven in **URL van de blueprint** en klik op **Voorbeeld** *(via **Blueprintinhoud** kun je de code alleen-lezen bekijken)*.
4. Klik op **Importeer blueprint**.
5. Klik bij **Zonnestroomoverschot-melding** op **Automatisering aanmaken**.

### Handmatig bestand plaatsen (lokaal)
1. Kopieer `zonnestroom_overschot_melding.yaml` naar `blueprints/automation/home_assistant_home/` in je Home Assistant-configuratiemap.
2. Open of ververs **Instellingen → Automatiseringen en scènes → Blueprints** (een nieuw geplaatst bestand verschijnt direct zonder herstart).
3. Klik bij **Zonnestroomoverschot-melding** op **Automatisering aanmaken**.

## Wat je voor jouw situatie moet instellen
1. **Netvermogensensor**: kies de sensor van je P1-meter die het actuele vermogen van en naar het net laat zien.
2. **Wat betekent een positieve waarde?**: kijk op een zonnig moment in Home Assistant naar je netvermogensensor. Is de waarde dan negatief, laat dan **Positief is afname van het net** staan. Is de waarde positief, kies dan **Positief is teruglevering aan het net**.
3. **Aparte terugleveringssensor (optioneel)**: alleen invullen als je P1-meter een eigen sensor voor teruglevering heeft die 0 is zolang je stroom afneemt. Die sensor gaat dan voor.
4. **Drempel voor teruglevering (W)**: standaard `1000 W`. Kies een waarde die past bij het apparaat dat je wilt starten.
5. **Minimale duur van het overschot**: standaard `10 minuten`.
6. Klap **Hoe vaak een melding** open:
   - **Maximaal één melding**: **Eén keer per dag** (standaard) of **Eén keer per ingestelde periode**.
   - **Periode tussen twee meldingen**: standaard `6 uur`, alleen bij 'per ingestelde periode'.
   - **Alleen melden binnen een tijdvenster**: zet dit aan en kies het begin en het einde.
7. *(Optioneel)* Klap **Meldingen** open en kies een telefoon of tablet, zet **Melding in Home Assistant tonen** aan, of pas de tekst aan van de apparaten die je kunt starten.

## Hoe het maximum per dag of periode werkt
De blueprint gebruikt het tijdstip **Laatst geactiveerd** van de automatisering zelf. Dat tijdstip verandert alleen als de automatisering echt een melding stuurt. Een overschot dat wordt tegengehouden omdat er vandaag al een melding was, verandert het dus niet. Home Assistant bewaart dit tijdstip en zet het na een herstart of na het herladen van automatiseringen terug. Je hoeft daarom geen helper aan te maken.

Houd er rekening mee dat het tijdstip ook verandert als je de automatisering zelf start met **Uitvoeren**. Doe je dat, dan telt dat als een melding voor die dag of periode.

## Beperkingen
- De blueprint kijkt alleen naar de actuele teruglevering. Hij voorspelt niet hoeveel zon er nog komt en start zelf geen apparaten.
- Blijft de teruglevering onafgebroken boven de drempel, dan komt er geen nieuwe melding, ook niet als de volgende dag of periode al begonnen is. Er komt pas weer een melding als de teruglevering eerst onder de drempel zakt en daarna opnieuw lang genoeg erboven komt.
- Begint het tijdvenster terwijl er al lang genoeg wordt teruggeleverd, dan wacht de blueprint daarna nog de ingestelde minimale duur voordat hij meldt.
- Na een herstart van Home Assistant begint de minimale duur opnieuw te tellen. Is er dan nog steeds overschot, dan komt de melding dus pas na de ingestelde duur.
- Is de sensor `unavailable` of `unknown`, dan komt er geen melding.
- Een melding in Home Assistant verdwijnt bij een herstart van Home Assistant vanzelf.
- Heb je ook een energieplanner die op basis van teruglevering adviseert, gebruik dan niet allebei voor hetzelfde apparaat, anders krijg je dubbele adviezen.
