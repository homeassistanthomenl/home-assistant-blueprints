# Sluipverbruik-verklikker (Home Assistant-blueprint)

Zie aan het einde van de nacht of je huis meer stroom blijft verbruiken dan nodig, en wat dat sluipverbruik je per jaar ongeveer kost.

## Wat deze blueprint doet
- **Meet het basisverbruik in de nacht**: aan het einde van een nachtvenster, standaard om 05:00, leest de blueprint een statistiekhelper uit die het laagste of gemiddelde netvermogen van de afgelopen uren berekent.
- **Vergelijkt met een drempel**: is het sluipverbruik hoger dan de drempel, dan krijg je een melding.
- **Vergelijkt optioneel met normaal**: kies een sensor met het sluipverbruik dat voor jouw huis normaal is. Ligt het nachtverbruik meer dan een marge daarboven, dan krijg je een melding.
- **Schat de kosten per jaar**: het sluipverbruik × 8760 uur / 1000 × je stroomprijs per kWh, afgerond op centen en geschreven met een komma, bijvoorbeeld `€ 236,52`.
- **Watt of kilowatt**: de statistiekhelper mag in W of kW staan.
- **Beide tekens**: kies of een positieve waarde bij jouw sensor afname van het net betekent (meestal zo) of juist teruglevering. Een negatief verbruik, bijvoorbeeld door teruglevering in de nacht, telt als 0 W.
- **Optioneel elke nacht een melding**: ook als het sluipverbruik normaal is.
- **Meldingen**: naar één of meer telefoons of tablets, en/of als melding in Home Assistant.
- **Geen Marketplace nodig**: werkt op standaard Home Assistant (vanaf versie `2026.12.0`).

## Wat je vooraf nodig hebt
- Een P1-meter die in Home Assistant een sensor heeft voor het actuele netvermogen (vermogen van en naar het net), in W of kW.
- Een statistiekhelper die het laagste of gemiddelde vermogen in het nachtvenster berekent. Die maak je hieronder aan.
- *(Optioneel)* Een sensor met je normale sluipverbruik, bijvoorbeeld een tweede statistiekhelper.
- *(Optioneel)* De Companion App op je telefoon of tablet voor pushmeldingen.

## Stap 1: maak de statistiekhelper voor het nachtverbruik
Een blueprint kan zelf geen metingen van de afgelopen uren bewaren. Daarom gebruikt deze blueprint een statistiekhelper, die standaard in Home Assistant zit.

1. Ga naar **Instellingen → Apparaten en diensten → Helpers**.
2. Klik op **Maak helper aan** en kies **Statistieken**.
3. Geef een **Naam**, bijvoorbeeld `Nacht laagste vermogen`, en kies bij **Entiteit** de netvermogensensor van je P1-meter. Klik op **Verzenden**.
4. Kies bij **Statistisch kenmerk**:
   - **Minimale waarde** voor het laagste verbruik. Dit is meestal de beste maat voor sluipverbruik, omdat een koelkast of vriezer die even aanslaat het laagste punt niet verhoogt.
   - **Stapsgewijs gemiddelde** voor het gemiddelde verbruik over de tijd.
5. Vul bij **Maximale leeftijd** de lengte van je nachtvenster in, bijvoorbeeld `4:00:00` voor een venster van 01:00 tot 05:00.
6. Zet **Laatste meting behouden** aan. Dan houdt de helper de laatste waarde vast als je P1-meter een tijd niets nieuws doorgeeft.
7. Klik op **Verzenden**.

Kijk na een nacht of de helper aan het einde van het nachtvenster een waarde in watt laat zien. Staat hij op **Onbekend**, controleer dan of **Laatste meting behouden** aan staat.

## Stap 2 (optioneel): een normaal sluipverbruik
Je kunt op twee manieren een normaal sluipverbruik opgeven:
- **Een vaste waarde**: maak via **Instellingen → Apparaten en diensten → Helpers → Maak helper aan → Numeriek** een helper aan en zet die op het sluipverbruik dat je normaal vindt, bijvoorbeeld de waarde van een nacht waarin niets bijzonders aan stond.
- **Een tweede statistiekhelper**: maak zoals in stap 1 een statistiekhelper aan op dezelfde netvermogensensor, met **Mediaan** als statistisch kenmerk en een **Maximale leeftijd** van bijvoorbeeld 7 dagen (`168:00:00`). De mediaan wordt minder beïnvloed door pieken overdag dan het gemiddelde.

Let op: bij een sensor waarbij een positieve waarde teruglevering betekent, moet ook het normale sluipverbruik zo zijn opgeslagen. Een vaste waarde vul je dan negatief in, bijvoorbeeld `-100` voor 100 W.

## Installatie

### Via URL

Import-URL: https://github.com/homeassistanthomenl/home-assistant-blueprints/blob/main/blueprints/sluipverbruik-verklikker/sluipverbruik_verklikker.yaml

[![Open your Home Assistant instance and show the blueprint import dialog with a specific blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fhomeassistanthomenl%2Fhome-assistant-blueprints%2Fblob%2Fmain%2Fblueprints%2Fsluipverbruik-verklikker%2Fsluipverbruik_verklikker.yaml)

1. Ga naar **Instellingen → Automatiseringen en scènes → Blueprints**.
2. Klik op **Importeer blueprint**.
3. Plak de Import-URL hierboven in **URL van de blueprint** en klik op **Voorbeeld** *(via **Blueprintinhoud** kun je de code alleen-lezen bekijken)*.
4. Klik op **Importeer blueprint**.
5. Klik bij **Sluipverbruik-verklikker** op **Automatisering aanmaken**.

### Handmatig bestand plaatsen (lokaal)
1. Kopieer `sluipverbruik_verklikker.yaml` naar `blueprints/automation/home_assistant_home/` in je Home Assistant-configuratiemap.
2. Open of ververs **Instellingen → Automatiseringen en scènes → Blueprints** (een nieuw geplaatst bestand verschijnt direct zonder herstart).
3. Klik bij **Sluipverbruik-verklikker** op **Automatisering aanmaken**.

## Wat je voor jouw situatie moet instellen
1. **Statistiekhelper voor het nachtverbruik**: kies de helper uit stap 1.
2. **Wat berekent de statistiekhelper?**: **De laagste waarde** of **Het gemiddelde**. Dit bepaalt alleen de tekst van de melding.
3. **Wat betekent een positieve waarde?**: kijk overdag, als de zon niet schijnt, naar je netvermogensensor. Is de waarde dan positief, laat dan **Positief is afname van het net** staan.
4. **Nachtvenster**: kies het begin en het einde. De controle en de melding komen aan het einde van het venster, standaard `05:00`. Zorg dat de **Maximale leeftijd** van de statistiekhelper gelijk is aan de lengte van dit venster.
5. **Vergelijken met een vaste drempel**: standaard aan, met drempel `150 W`. Er komt een melding als het sluipverbruik hoger is dan de drempel.
6. **Normaal sluipverbruik (optioneel)**: kies de sensor of helper uit stap 2, en de **Marge boven normaal** (standaard `50 W`).
7. **Elke nacht een melding sturen**: optioneel.
8. *(Optioneel)* Klap **Kosten** open en vul je **Stroomprijs per kWh (€)** in, standaard `0,30`.
9. *(Optioneel)* Klap **Meldingen** open en kies een telefoon of tablet, of zet **Melding in Home Assistant tonen** aan.

## Beperkingen
- Een blueprint kan zelf geen verloop over de nacht bewaren. Daarom is de statistiekhelper nodig voor de meting.
- De statistiekhelper kijkt vanaf het einde van het nachtvenster terug over zijn **Maximale leeftijd**. Staat Home Assistant op dat moment uit, dan wordt die nacht overgeslagen.
- Het laagste verbruik is een goede aanwijzing, maar geen exacte meting van sluipverbruik. Staat er 's nachts iets aan dat de hele tijd stroom gebruikt, zoals een elektrische boiler of het laden van een auto, dan zie je dat terug in de waarde.
- Levert een thuisbatterij 's nachts terug, dan kan het laagste of gemiddelde vermogen lager uitvallen dan het echte verbruik van je huis.
- Bij een sensor waarbij een positieve waarde teruglevering betekent, kan de laagste waarde niet goed worden bepaald als er in het venster ook wordt teruggeleverd. Gebruik dan het gemiddelde alleen als er 's nachts nooit wordt teruggeleverd, of gebruik een sensor waarbij positief afname betekent.
- De kosten per jaar zijn een schatting: ze gaan ervan uit dat dit verbruik het hele jaar dag en nacht zo blijft, tegen één vaste prijs.
- Is de statistiekhelper `unavailable` of `unknown`, dan komt er geen melding. Is de sensor voor normaal sluipverbruik onbereikbaar, dan wordt alleen met de drempel vergeleken.
- Een melding in Home Assistant verdwijnt bij een herstart van Home Assistant vanzelf.
