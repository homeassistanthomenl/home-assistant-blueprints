# Slim Huis Gezondheidscheck (Home Assistant Blueprint)

Een eenvoudige, volledig Nederlandstalige Home Assistant-blueprint die op een vast moment controleert of je slimme huis nog gezond draait:

- **Batterijcontrole**: vindt automatisch alle batterijsensoren onder je drempelwaarde, gesplitst in **Kritieke batterijen** (standaard ≤ 10%) en **Bijna lege batterijen** (standaard ≤ 20%), gesorteerd van laagste naar hoogste percentage. Werkt ook voor sensoren die alleen een batterijwaarschuwing geven. Heeft een apparaat beide sensoren, dan wordt het maar één keer gemeld.
- **Geen telefoons in de batterijlijst**: batterijen van telefoons en tablets uit de Companion App worden standaard overgeslagen (met een optie om ze wel mee te nemen).
- **Offline apparaten gegroepeerd per apparaat**: signaleert optioneel apparaten en sensoren die niet bereikbaar zijn. Meerdere offline sensoren van hetzelfde apparaat worden samengevoegd tot één regel met de apparaatnaam; losse sensoren zonder apparaat blijven apart staan. Verborgen entiteiten en restanten van verwijderde integraties (`restored`) worden automatisch overgeslagen.
- **Eén gebundelde melding zonder spam**: toont standaard één overzichtelijke melding in Home Assistant (en ruimt die automatisch weer op zodra alles gezond is) en kan het overzicht met één klik als platte tekst (zonder opmaaktekens) naar één of meer telefoons of tablets sturen.
- **Geen Marketplace nodig**: werkt op standaard Home Assistant (vanaf versie `2026.12.0`, getest op `2026.12.3`).

## Installatie

### Optie 1: Importeren via URL

Import-URL: https://github.com/homeassistanthomenl/home-assistant-blueprints/blob/main/blueprints/slim-huis-gezondheidscheck/slim_huis_gezondheidscheck.yaml

[![Open your Home Assistant instance and show the blueprint import dialog with a specific blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fhomeassistanthomenl%2Fhome-assistant-blueprints%2Fblob%2Fmain%2Fblueprints%2Fslim-huis-gezondheidscheck%2Fslim_huis_gezondheidscheck.yaml)

1. Ga in Home Assistant naar **Instellingen → Automatiseringen en scènes → Blueprints**.
2. Klik op **Importeer blueprint**.
3. Plak de directe (raw) link naar `slim_huis_gezondheidscheck.yaml` in het veld **URL van de blueprint** en klik op **Voorbeeld**.
4. *(Optioneel)* Klap **Blueprintinhoud** open om de YAML te bekijken (dit veld is alleen-lezen; direct YAML plakken kan in Home Assistant 2026.12 niet via het importvenster).
5. Klik op **Importeer blueprint**.
6. Klik bij **Slim Huis Gezondheidscheck** op **Automatisering aanmaken**.

### Optie 2: Handmatig bestand plaatsen (lokaal)
1. Kopieer `slim_huis_gezondheidscheck.yaml` naar de map `blueprints/automation/home_assistant_home/` in je Home Assistant-configuratiemap (bijvoorbeeld via File Editor, Studio Code Server of Samba).
2. Ga naar **Instellingen → Automatiseringen en scènes → Blueprints** (of ververs die pagina in je browser). Een nieuw geplaatst `.yaml`-bestand wordt automatisch ingelezen zodra je de pagina **Blueprints** opent — een herstart is niet nodig. *(Alleen als je een al geladen blueprintbestand op schijf achteraf aanpast, moet je Home Assistant herstarten of je automatiseringen herladen.)*
3. Klik bij **Slim Huis Gezondheidscheck** op **Automatisering aanmaken**.

## Instellen in 1 minuut

1. **Planning en aanwezigheid**: kies het controletijdstip (standaard `09:00`), de dagen van de week en of de melding alleen mag komen als er iemand thuis is.
2. **Batterijcontrole**: pas eventueel de waarschuwingsdrempel (`20%`) en kritieke drempel (`10%`) aan. Telefoons en tablets uit de Companion App worden standaard overgeslagen; zet **Telefoons en tablets (Companion App) meenemen** aan als je die wel wilt controleren.
3. **Offline apparaten en sensoren** *(optioneel, ingeklapt)*: kies welke soorten apparaten je wilt bewaken en of je ook een onbekende status (`unknown`) wilt meenemen.
4. **Uitsluitingen** *(optioneel, ingeklapt)*: sluit losse entiteiten uit of kies één of meer Home Assistant-labels onder **Uitgesloten labels**.
5. **Meldingen en acties**:
   - **Melding in Home Assistant tonen** staat standaard aan.
   - **Telefoon of tablet voor meldingen**: kies hier direct één of meer telefoons/tablets (Companion App) of andere notificatie-entiteiten. De blueprint verstuurt titel en bericht automatisch als platte tekst zonder markdown-sterretjes.
   - **Extra acties (voor gevorderden)**: wil je daarnaast nog iets anders doen (bijv. een spraakmelding of eigen actie)? Klik op **Actie toevoegen** (bijvoorbeeld **Notificaties → Een notificatiebericht sturen** met de velden **Titel** en **Bericht**) en gebruik de variabelen hieronder.

## Beschikbare variabelen voor Extra acties

- `{{ rapport_titel }}` — korte Nederlandse titel met het aantal aandachtspunten (of "alles in orde")
- `{{ rapport_bericht }}` — overzicht met Markdown-opmaak (voor Home Assistant-meldingen)
- `{{ rapport_bericht_plat }}` — overzicht als platte tekst zonder opmaaktekens (voor pushmeldingen of spraak)
- `{{ heeft_problemen }}` — `true` of `false`
- `{{ totaal_problemen }}` — totaal aantal gevonden aandachtspunten
- `{{ aantal_kritieke_batterijen }}`, `{{ aantal_lage_batterijen }}`, `{{ aantal_binaire_batterijen }}`, `{{ aantal_offline }}`

## Voorbeeld van een telefoonmelding (platte tekst)

```text
Slim Huis Gezondheidscheck: 4 aandachtspunten

Kritieke batterijen (<= 10%)
- Voordeurslot Batterij (7%)

Bijna lege batterijen (<= 20%)
- Woonkamer Thermostaat Batterij (16%)

Batterijwaarschuwing
- Badkamer Watersensor Batterij (batterij bijna leeg)

Offline of onbereikbaar (1)
- Schuur Multisensor (offline)
```
