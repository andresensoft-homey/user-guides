<!-- Diese Seite wird automatisch übernommen, bitte nicht hier ändern. -->

[‹ Alle handleidingen](../README.nl.md)

# Zendure Classic voor Homey – Handleiding

🌐 [Deutsch](README.md) · [English](README.en.md) · **Nederlands** · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md)

<img src="bilder/icon-app.png" alt="App-symbool van Zendure Classic: witte hub op groen" width="96">

**Versie 2.0.4** · Stand december 2026 · [App in de Homey App Store](https://homey.app/a/com.andresensoft.zendureclassic/) · [Vragen op het forum](https://community.homey.app/t/160523)

Met de app **Zendure Classic** verbind je oudere Zendure-apparaten met Homey Pro: vooral de **SolarFlow Hub 1200** en **Hub 2000**, en ook de **AIO 2400** en **Ace 1500**. Je ziet zonnevermogen, batterij en levering, kunt flows maken en als je wilt enkele instellingen van de hub vanuit Homey wijzigen.

> 🔁 **Gebruik je nog de oude app "Zendure Classic Legacy"** (grijs symbool)? Die blijft werken, verhuizen is aan te raden, maar niet verplicht. Hoe dat gaat en waarin de apps verschillen, staat in [hoofdstuk 11](#11-verhuizen-van-de-oude-app).

> ℹ️ **Let op:** De app is onofficieel en niet van Zendure. Hij is getest met de SolarFlow Hub 2000 en de batterij AB2000. Hub 1200, AIO 2400 en Ace 1500 worden ondersteund, maar zijn niet getest. Voor nieuwere apparaten (Hyper 2000, SolarFlow 800 tot 4000) is er de officiële app **"Zendure"** in de Homey App Store.

## Inhoud

1. [Vereisten](#1-vereisten)
2. [Installatie](#2-installatie)
3. [Cloud Key invullen](#3-cloud-key-invullen)
4. [Apparaten toevoegen](#4-apparaten-toevoegen)
5. [Wat de apparaten tonen](#5-wat-de-apparaten-tonen)
6. ["Alleen weergave" en bediening](#6-alleen-weergave-en-bediening)
7. [Flowkaarten](#7-flowkaarten)
8. [Widgets voor het dashboard](#8-widgets-voor-het-dashboard)
9. [Homey Energy](#9-homey-energy)
10. [App-instellingen en diagnose](#10-app-instellingen-en-diagnose)
11. [Verhuizen van de oude app](#11-verhuizen-van-de-oude-app)
12. [Veelgestelde vragen en fouten](#12-veelgestelde-vragen-en-fouten)
13. [Nieuw in de laatste versies](#13-nieuw-in-de-laatste-versies)

**Snelle hulp:** [Cloud Key vinden](#3-cloud-key-invullen) · [Verhuizen van de oude app](#11-verhuizen-van-de-oude-app) · [Bediening inschakelen](#6-alleen-weergave-en-bediening) · [Foutmelding opzoeken](#12-veelgestelde-vragen-en-fouten)

Je kunt op de afbeeldingen tikken om ze groter te zien.

## 1. Vereisten

- **Homey Pro** met Homey-versie 12.3.0 of nieuwer.
- Je Zendure-apparaat is ingesteld in de **Zendure-app** en online.
- De **Authorization Cloud Key** uit de Zendure-app ([hoofdstuk 3](#3-cloud-key-invullen)).
- De app maakt verbinding via de **Zendure Cloud**. Homey heeft dus internet nodig, niet hetzelfde netwerk als de hub.

> ⚠️ **Belangrijk:** Zendure staat per account maar **één** zo’n cloudverbinding tegelijk toe. Gebruik je de Cloud Key al in Home Assistant, ioBroker of een andere Homey-app, dan verbreken de verbindingen elkaar. Gebruik de key maar op één plek.

[↑ Naar inhoud](#inhoud)

## 2. Installatie

1. Open de pagina in de Homey App Store: https://homey.app/a/com.andresensoft.zendureclassic/
2. Tik op **Installeren** en kies je Homey.

> 🔁 **Gebruik je nog de oude app "Zendure Classic Legacy"?** Lees dan eerst [hoofdstuk 11](#11-verhuizen-van-de-oude-app) voordat je de apparaten toevoegt. In dat geval hoef je de Cloud Key niet opnieuw in te vullen.

Je herkent de app aan het groene symbool helemaal boven aan deze pagina. Het grijze hoort bij de oude app.

De app is er in het Duits, Engels, Nederlands, Frans, Italiaans en Spaans. Hij gebruikt de taal van je Homey.

[↑ Naar inhoud](#inhoud)

## 3. Cloud Key invullen

1. Open de **Zendure-app** op je telefoon en meld je aan met het account waarin je apparaten zijn ingesteld.
2. Ga naar **Profiel** en tik op **Authorization Cloud Key**.
3. Kopieer de getoonde key **volledig**.
4. In de Homey-app: **Apps → Zendure Classic → Instellingen**. Zolang er nog geen key is opgeslagen, staan daar de uitleg en het veld **"Authorization Cloud Key"**.
5. Plak de key in het veld en tik op **Opslaan**.

Na ongeveer 15 seconden staat bovenaan in de kaart **"Zendure Cloud"** de tekst **"Verbonden via Zendure Cloud"** met een groen vinkje. Daaronder zie je onder **"Apparaten in het Zendure-account"** de gevonden apparaten. De key wijzig je later via de regel **"Zendure Cloud Key"**.

<img src="bilder/nl/settings.png" alt="Instellingenpagina: verbinding met de Zendure Cloud en apparaten in het account" width="320">

> ⚠️ Behandel de Cloud Key als een wachtwoord. Hiermee zijn de gegevens van je apparaten op te vragen. De app stuurt hem alleen versleuteld en alleen naar servers van Zendure.

De app toont alleen apparaten die hij ondersteunt. Meters, stekkers en nieuwere SolarFlow-apparaten in hetzelfde account verbergt hij.

[↑ Naar inhoud](#inhoud)

## 4. Apparaten toevoegen

1. Tik in de Homey-app op **Apparaten → +** en kies **Zendure Classic**.
2. Kies het apparaattype en voeg het apparaat toe:
    - **Zendure Zonnepanelen** voor de zonnewaarden
    - **Zendure Batterij** voor de batterij
3. Voeg voor elk Zendure-apparaat **beide** toe. De volgorde maakt niet uit.

Heb je meerdere Zendure-apparaten of heeft je apparaat in de Zendure-app een eigen naam, dan krijgen de Homey-apparaten die naam, bijv. "Balkon Zonnepanelen" en "Balkon Batterij". De voorgestelde naam komt in de taal die in Homey is ingesteld.

| Symbool | Apparaat |
|---|---|
| <img src="bilder/icon-solar.png" alt="Symbool van het apparaat Zendure Zonnepanelen" width="48"> | **Zendure Zonnepanelen** |
| <img src="bilder/icon-battery.png" alt="Symbool van het apparaat Zendure Batterij" width="48"> | **Zendure Batterij** |

[↑ Naar inhoud](#inhoud)

## 5. Wat de apparaten tonen

**Zendure Zonnepanelen:**

- **Zonnevermogen** totaal
- **PV-ingang 1 en 2.** Meldt je apparaat meer ingangen, dan verschijnen die automatisch.
- **Zonne-opbrengst vandaag** (begint om middernacht bij 0) en **zonne-opbrengst totaal**
- **Levering aan huis:** wat de hub op dit moment aan de omvormer of het huis levert

**Zendure Batterij:**

- **Laadniveau** in procent
- **Batterijvermogen:** positief bij laden, negatief bij ontladen
- **Batterijstatus:** laden, ontladen of stand-by
- **Batterijtemperatuur** (warmste cel)
- **Hoogste en laagste celspanning** en **celspanningsverschil.** Een klein verschil betekent dat de cellen goed in balans zijn.
- **Batterijgezondheid** (als het apparaat die meldt). Bij meerdere batterijen telt de zwakste.
- **Bij ontlaadgrens:** wat de hub doet als de batterij leeg is (stand-by of uitschakelen)
- **Geladen energie** en **ontladen energie**
- **Energieplan:** het plan dat in de Zendure-app is ingesteld, bijv. Smart-CT, Afstemming of Schema
- **Laadlimiet, ontlaadlimiet, bypass, bypass terugzetten, pieptoon:** de huidige instellingen van de hub. Ze verschijnen zodra de hub ze meldt.
- **Laden van het net** en **noodstroom,** als je apparaat dat heeft

**Beide apparaten:**

- **Verbindingswaarschuwing** (vanaf versie 2.0.3): gaat aan als er 15 minuten lang geen gegevens kwamen en met het volgende bericht weer uit. Schakelt de hub zich ’s nachts bij een lege batterij uit, dan komt de waarschuwing ook.

De waarden komen van de Zendure Cloud. De hub meldt wijzigingen meestal binnen een paar seconden. Daarnaast vraagt de app elke minuut alle waarden op.

### Symbolen in het apparaat

Naast Homey’s eigen symbolen voor vermogen, energie, laadniveau, temperatuur en spanning gebruikt de app deze symbolen:

| Symbool | Waarde |
|---|---|
| <img src="bilder/symbol-state.png" alt="Symbool Status" width="32"> | Batterijstatus, Bij ontlaadgrens |
| <img src="bilder/symbol-cells.png" alt="Symbool Cellen" width="32"> | Celspanningsverschil, Batterijgezondheid |
| <img src="bilder/symbol-limit.png" alt="Symbool Limiet" width="32"> | Laadlimiet, Ontlaadlimiet |
| <img src="bilder/symbol-bypass.png" alt="Symbool Bypass" width="32"> | Bypass, Bypass terugzetten |
| <img src="bilder/symbol-bell.png" alt="Symbool Bel" width="32"> | Pieptoon |
| <img src="bilder/symbol-mode.png" alt="Symbool Energieplan" width="32"> | Energieplan |

[↑ Naar inhoud](#inhoud)

## 6. "Alleen weergave" en bediening

Voorlopig zijn alleen de **SolarFlow Hub 1200** en **Hub 2000** te bedienen. Bij de AIO 2400 en Ace 1500 toont de app alleen waarden.

Elk batterijapparaat begint in de modus **"Alleen weergave"**. Homey toont dan alleen waarden en wijzigt niets. Zo kan er niets per ongeluk worden versteld.

**Bediening inschakelen:**

1. Open het apparaat **Zendure Batterij** en tik op het **tandwiel (instellingen)**.
2. Zet onder **"Bediening"** de optie **"Alleen weergave"** uit.
3. Vergrendel zo nodig afzonderlijke instellingen: haal het vinkje weg bij bijv. **"Bypass bedienen"**.

Daarna verschijnen in het apparaat schuifregelaars, keuzelijsten en schakelaars voor de vrijgegeven instellingen. De Flow-acties werken dan ook.

- **Laadlimiet** (70–100 %): Tot dit niveau laadt de hub de batterij.
- **Ontlaadlimiet** (0–50 %): Tot dit niveau ontlaadt de hub de batterij.
- **Bypass** (automatisch / altijd uit / altijd aan): Bypass stuurt zonnestroom langs de batterij direct naar de omvormer.
- **Bypass terugzetten** (aan / uit): Zet de bypass de volgende dag weer op automatisch nadat je hem handmatig hebt geschakeld.
- **Pieptoon** (aan / uit): pieptoon van de hub

**Goed om te weten:**

- De hub slaat deze instellingen **permanent** op. Wijzig ze daarom alleen af en toe, niet elke minuut. De app staat per instelling hoogstens één wijziging per minuut toe.
- Na elke wijziging wacht de app tot de hub die bevestigt (tot 20 seconden). Pas dan toont Homey de nieuwe waarde.
- Staat een apparaat op "Alleen weergave" of is een instelling vergrendeld, dan weigert de app elk commando, of het nu van het apparaat of uit een flow komt.

> ℹ️ **Vast vermogen en energieplan** kun je vanuit Homey bewust **niet** instellen. Bij Smart-CT stuurt de Zendure Cloud de hub zelf om de paar seconden een nieuw vermogen en zou elke waarde uit Homey meteen worden overschreven. Het energieplan stel je in de Zendure-app in. Homey toont het en kan er in flows op reageren.

[↑ Naar inhoud](#inhoud)

## 7. Flowkaarten

Alle kaarten van de app horen bij het apparaat **Zendure Batterij**. Voor meetwaarden zoals vermogen of temperatuur en voor de verbindingswaarschuwing zijn er Homey’s **standaardkaarten**, bijv. "Het vermogen is veranderd". Die gelden voor beide apparaten.

**Als …**

- Batterijstatus is gewijzigd (met status)
- Energieplan is gewijzigd (met energieplan)

**En …**

- Batterij is / is niet in toestand Laden, Ontladen of Stand-by
- Energieplan is / is niet Smart-CT, Afstemming, Schema, Batterijprioriteit, Stroomprijs of Geen plan

**Dan …**

- Laadlimiet instellen op X %
- Ontlaadlimiet instellen op X %
- Bypass instellen op automatisch / altijd uit / altijd aan
- Bypass automatisch terugzetten: aan/uit
- Pieptoon aan-/uitzetten

De Dan-kaarten werken alleen als "Alleen weergave" uit staat en de betreffende instelling is vrijgegeven ([hoofdstuk 6](#6-alleen-weergave-en-bediening)).

**Voorbeeld "Reserve bij noodweer":** Als er een weerwaarschuwing komt (bijv. uit een weer-app) → Dan *Ontlaadlimiet instellen op 40 %*. Later met een tweede flow weer terug naar je normale waarde.

**Voorbeeld "Melding bij ander plan":** Als *Energieplan is gewijzigd* → Dan *Melding sturen* met de tag *Energieplan*.

**Voorbeeld "Geen gegevens meer":** Als de *verbindingswaarschuwing* van Zendure Batterij aangaat (Homey’s standaardkaart) → Dan *Melding sturen*.

[↑ Naar inhoud](#inhoud)

## 8. Widgets voor het dashboard

Bij elke widget kies je in de instellingen het **apparaat**. Leeg of **"Alle apparaten (samen)"** telt alle Zendure-apparaten op. De afbeeldingen tonen voorbeeldgegevens.

**Zendure Energiestroom**: zon, batterij en huis met stroomrichting. Met de optie "PV-ingangen en batterijdetails tonen" ook de ingangen, temperatuur en batterijgezondheid.

<img src="bilder/nl/widget-energieflow.png" alt="Widget Energiestroom" width="320">

**Zendure Batterij**: laadniveau als ring, laden of ontladen met vermogen, batterijgezondheid en temperatuur.

<img src="bilder/nl/widget-akku.png" alt="Widget Batterij" width="320">

**Zendure Dagverloop**: zon, huis en batterij over de dag in stappen van 5 minuten, daaronder het laadniveau. Tik of beweeg eroverheen om de waarden op een bepaald tijdstip te zien.

<img src="bilder/nl/widget-verlauf.png" alt="Widget Dagverloop" width="320">

**Zendure Dagbalans**: energie van vandaag in kWh: zon, naar huis, batterij geladen en ontladen, plus het aandeel van de batterij in de huisstroom.

<img src="bilder/nl/widget-bilanz.png" alt="Widget Dagbalans" width="320">

**Zendure PV-ingangen**: vermogen per ingang met dagopbrengst en aandeel, bij meerdere apparaten per apparaat.

<img src="bilder/nl/widget-solar.png" alt="Widget PV-ingangen" width="320">

De dagwaarden beginnen om middernacht (tijdzone van je Homey) opnieuw. De app berekent ze zelf uit het vermogen. Ze kunnen daarom iets afwijken van de waarden in de Zendure-app. Terwijl Homey opnieuw start of er geen gegevens binnenkomen, telt de app niet mee.

[↑ Naar inhoud](#inhoud)

## 9. Homey Energy

- **Zendure Zonnepanelen** verschijnt in Homey Energy als **zonnepanelen** met vermogen en opbrengst.
- **Zendure Batterij** verschijnt als **thuisbatterij** met laadniveau, laad- en ontlaadvermogen en geladen en ontladen energie.

[↑ Naar inhoud](#inhoud)

## 10. App-instellingen en diagnose

Onder **Apps → Zendure Classic → Instellingen** vind je een overzicht:

- **Zendure Cloud:** verbinding met de Zendure Cloud, laatste bericht en aantal berichten. Een groen vinkje betekent verbonden, een rood uitroepteken toont een fout met de reden.
- **Apparaten in het Zendure-account:** per apparaat een kaart met naam, model en rechts het tijdstip van het laatste bericht. "Gegevens verouderd" betekent dat er al meer dan een uur niets is binnengekomen. Tik erop om de pagina van het apparaat te openen met serienummer, aantal berichten en volledige rapporten, plus de bedieningscommando’s en het laatste bericht van alleen dit apparaat.
- **Zendure Cloud Key:** uitleg en veld voor de key
- **Bedieningscommando’s:** instellingen die Homey naar je apparaten stuurde en wijzigingen vanuit de Zendure-app, telkens met tijdstip en bron
- **Laatste bericht:** de waarden die het laatst van de hub zijn ontvangen
- **Verhuizing van Zendure Classic Legacy:** verschijnt helemaal bovenaan zolang de oude app nog is geïnstalleerd ([hoofdstuk 11](#11-verhuizen-van-de-oude-app))

Met de knop linksboven of de teruggebaar ga je één niveau terug. De pagina volgt de lichte of donkere modus van je telefoon.

**Bij problemen:**

1. Roep het probleem opnieuw op.
2. Stuur vanaf de app-pagina een **diagnoserapport** en beschrijf kort wat er gebeurde.
3. Vragen en feedback zijn ook welkom op het **Homey-forum**: Duits https://community.homey.app/t/160740, Engels https://community.homey.app/t/160523

[↑ Naar inhoud](#inhoud)

## 11. Verhuizen van de oude app

Sinds versie 2.0 is Zendure Classic een nieuwe app in de App Store. De oude app heet **"Zendure Classic Legacy"** en heeft een grijs symbool. Die blijft werken zolang hij wordt gebruikt, maar krijgt geen nieuwe functies meer. Verhuizen is daarom **aan te raden, maar niet verplicht**.

**Dit neemt de nieuwe app over:** Cloud Key, namen van de apparaten, "Alleen weergave" en de vrijgegeven instellingen, meterstanden en dagwaarden.

**Dit gaat niet automatisch:** Flows en dashboardwidgets zet je met de hand om, want Homey laat apps die niet wijzigen. De geschiedenis (Insights) en de waarden in Homey Energy beginnen bij het nieuwe apparaat opnieuw.

### Zo verhuis je

1. **Oude app bijwerken.** Die heeft minstens versie 1.1.9 nodig, anders kan hij de verbinding niet overdragen.
2. **Nieuwe app installeren.** Die wacht zolang de oude app nog met de Zendure Cloud is verbonden.
3. **Oude apparaten hernoemen** (tip), bijv. naar "Zendure Batterij oud". Dan houd je oud en nieuw in flows makkelijk uit elkaar.
4. **Apparaten opnieuw toevoegen:** **Apparaten → + → Zendure Classic**, dan Zendure Batterij of Zendure Zonnepanelen. De apparaten van de oude app staan bovenaan de lijst. Met het eerste apparaat neemt de nieuwe app de verbinding over. De oude app toont vanaf dan geen waarden meer.
5. **Flows omzetten:** Open elke flow met een oud Zendure-apparaat en kies de kaart van het nieuwe apparaat. Zet ook tags zoals het vermogen opnieuw in.
6. **Dashboards omzetten:** Voeg de widget opnieuw toe, kies het apparaat en verwijder de oude widget.
7. **Oude app verwijderen** als alles werkt. Flows die nog oude apparaten gebruiken, toont Homey daarna als defect.

De stand zie je in de app-instellingen onder **"Verhuizing van Zendure Classic Legacy"**, bijv. "Overgenomen: 3 van 4 apparaten".

<img src="bilder/nl/move.png" alt="Verhuispagina in de app-instellingen met de drie stappen" width="320">

> ⚠️ Flows met de oude apparaten werken vanaf stap 4 niet meer. Trek wat tijd uit voor het omzetten en doe stap 4 tot en met 6 het liefst direct na elkaar.

### Als je bij de oude app blijft

De oude app (versie 1.1.9) heeft dezelfde apparaten, Flowkaarten en widgets, deze handleiding geldt dus ook daarvoor. In de app-instellingen heet hij "Zendure Classic Legacy" en is hij grijs. Deze verbeteringen zijn er alleen in de nieuwe app:

- Verbindingswaarschuwing na 15 minuten zonder gegevens
- Meters en dagwaarden blijven staan als er geen gegevens binnenkomen
- betrouwbaarder opnieuw verbinden, vooral met meerdere hubs
- strengere controle van de Cloud Key

Nieuwe gebruikers vinden de oude app niet meer in de App Store.

[↑ Naar inhoud](#inhoud)

## 12. Veelgestelde vragen en fouten

Tik op een vraag of melding om het antwoord te zien.

<details>
<summary><b><i>Cloud Key ontbreekt …</i></b></summary>

Vul de key uit de Zendure-app in ([hoofdstuk 3](#3-cloud-key-invullen)).

</details>

<details>
<summary><b><i>Ongeldige Cloud Key …</i></b></summary>

Kopieer de key nog eens **volledig** en plak hem in het veld.

</details>

<details>
<summary><b><i>De Cloud Key verwijst naar een onbekende server … en is niet verzonden.</i></b></summary>

Kopieer de key nog eens **volledig** uit de Zendure-app. Blijft de melding staan, noem dan de getoonde servernaam op het [forum](https://community.homey.app/t/160523), maar nooit de key zelf.

</details>

<details>
<summary><b><i>Geen passend apparaat gevonden bij deze Cloud Key …</i></b></summary>

Gebruik de key van het account waarin het apparaat is ingesteld. Nieuwere Zendure-apparaten worden ondersteund door de officiële Zendure-app.

</details>

<details>
<summary><b><i>Toegang geweigerd (Not authorized) · nieuwe poging om …</i></b></summary>

Meestal gebruikt een ander systeem dezelfde key, bijv. Home Assistant, ioBroker of een tweede Homey-app. Verbreek daar de verbinding. De app probeert het na 10 minuten opnieuw. Sla je de key in de app-instellingen nog eens op, dan probeert hij het meteen.

</details>

<details>
<summary><b><i>Wacht op de verhuizing: Zendure Classic Legacy is nog verbonden.</i></b></summary>

De oude app houdt de verbinding nog vast. Voeg je apparaten toe in de nieuwe app, dan neemt die de verbinding over ([hoofdstuk 11](#11-verhuizen-van-de-oude-app)).

</details>

<details>
<summary><b><i>De oude app Zendure Classic … maar kan de verbinding niet overdragen</i></b></summary>

Werk de oude app bij naar versie 1.1.9 of nieuwer of verwijder hem.

</details>

<details>
<summary><b><i>De oude app heeft de verbinding niet overgedragen. Over een minuut opnieuw.</i></b></summary>

Wacht even, de app probeert het elke minuut opnieuw. Tik anders in de app-instellingen onder "Verhuizing van Zendure Classic Legacy" op **"Verbinding nu overnemen"**.

</details>

<details>
<summary><b>De oude apparaten tonen geen waarden meer</b></summary>

De nieuwe app heeft de verbinding overgenomen. Dat hoort zo. Heb je de nieuwe app weer verwijderd, dan kun je in de oude app op **"Verbinding terughalen"** tikken.

</details>

<details>
<summary><b><i>Zendure-server niet bereikbaar …</i></b></summary>

Controleer de internetverbinding van Homey. De app probeert het automatisch opnieuw.

</details>

<details>
<summary><b><i>Geen Zendure-apparaten gevonden …</i> bij het toevoegen</b></summary>

Vul eerst de Cloud Key in en wacht tot "Verbonden" verschijnt.

</details>

<details>
<summary><b>Apparaat "niet beschikbaar": <i>Wachten op gegevens van het Zendure-apparaat …</i></b></summary>

Is de hub online in de Zendure-app? Na het verbinden kan het tot een minuut duren.

</details>

<details>
<summary><b>Waarschuwing <i>Geen verbinding met de Zendure Cloud …</i></b></summary>

De getoonde waarden zijn mogelijk verouderd. Bekijk de fout in de app-instellingen.

</details>

<details>
<summary><b>Waarschuwing <i>Al meer dan een uur geen bericht van dit apparaat.</i></b></summary>

De hub is offline, bijv. zonder wifi. Controleer het in de Zendure-app.

</details>

<details>
<summary><b><i>Bediening vergrendeld: zet "Alleen weergave" uit in de apparaatinstellingen.</i></b></summary>

Zie [hoofdstuk 6](#6-alleen-weergave-en-bediening).

</details>

<details>
<summary><b><i>"…" is vergrendeld in de apparaatinstellingen.</i></b></summary>

Zet in de apparaatinstellingen het vinkje bij deze instelling.

</details>

<details>
<summary><b><i>Bediening is voorlopig alleen beschikbaar voor de SolarFlow Hub 1200/2000 …</i></b></summary>

Van de AIO 2400 en Ace 1500 kun je alleen waarden bekijken.

</details>

<details>
<summary><b><i>Te snel achter elkaar – probeer het over … s opnieuw.</i></b></summary>

Per instelling is één wijziging per minuut mogelijk.

</details>

<details>
<summary><b><i>De hub heeft de wijziging niet bevestigd.</i></b></summary>

Kijk in de Zendure-app of de wijziging is aangekomen. Is de hub online?

</details>

<details>
<summary><b>Ik wil een vast vermogen of nulteruglevering</b></summary>

Dat regelt de hub zelf: stel in de Zendure-app het energieplan Smart-CT in met een meter, bijv. een Shelly. Vanuit Homey kan dat niet ([hoofdstuk 6](#6-alleen-weergave-en-bediening)).

</details>

<details>
<summary><b>De verbindingswaarschuwing gaat ’s nachts aan</b></summary>

De hub schakelt zich bij een lege batterij uit en stuurt dan niets meer. Of je hub bij een lege batterij uitschakelt of op stand-by gaat, staat in het apparaat onder "Bij ontlaadgrens".

</details>

<details>
<summary><b>Dagwaarden wijken af van de Zendure-app</b></summary>

De app berekent ze zelf uit het vermogen. Kleine afwijkingen zijn normaal. Ontbreekt er een periode, dan was Homey in die tijd niet verbonden.

</details>

<details>
<summary><b>Twee dezelfde apparaten in het Zendure-account</b></summary>

In de app-instellingen onder "Apparaten in het Zendure-account" zie je naam en model. Kies bij het toevoegen het juiste apparaat.

</details>

Niets gevonden dat past? Zo stuur je een diagnoserapport: [hoofdstuk 10](#10-app-instellingen-en-diagnose).

[↑ Naar inhoud](#inhoud)

## 13. Nieuw in de laatste versies

- **2.0.4:** De Cloud Key wordt altijd versleuteld en alleen naar servers van Zendure gestuurd. Verwijst een key naar een onbekende server, dan laat de app dat weten.
- **2.0.3:** Verbindingswaarschuwing na 15 minuten zonder gegevens. Meters en dagwaarden lopen zonder gegevens niet meer door. Betrouwbaarder opnieuw verbinden, en bij meerdere hubs toont een apparaat niet meer de waarden van een ander.
- **2.0.2:** Nieuwe apparaten krijgen een naam in de taal van je Homey.
- **2.0.0:** Nieuwe app in de App Store met verhuizing van de oude ([hoofdstuk 11](#11-verhuizen-van-de-oude-app)).

[↑ Naar inhoud](#inhoud)

[‹ Alle handleidingen](../README.nl.md)
