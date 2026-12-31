<!-- Diese Seite wird automatisch übernommen, bitte nicht hier ändern. -->

[‹ Alle handleidingen](../README.nl.md)

# Levensteken voor Homey – Handleiding

🌐 [Deutsch](README.md) · [English](README.en.md) · **Nederlands** · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Svenska](README.sv.md) · [Norsk](README.no.md) · [Dansk](README.da.md)


<img src="bilder/large.png" alt="Handen vervangen de batterij van een raamcontact" width="500">

**Versie 0.6.2** · Stand december 2026 · [App in de Homey App Store](https://homey.app/a/com.andresensoft.signoflife/) · [Vragen op het forum](https://community.homey.app/t/164267)

**Levensteken** laat je weten wanneer een apparaat stilvalt, niet meer bereikbaar is of een lege batterij krijgt. Een raamcontact met een lege batterij meldt zich namelijk niet af, het zwijgt gewoon. De app leert voor elk apparaat hoe lang het normaal stil is en meldt zich pas als het ongewoon lang duurt.

De app leest alleen. Hij schakelt niets, verandert geen instellingen van je apparaten en voegt zelf geen apparaten toe. Alle gegevens blijven op je Homey.

> ℹ️ In de App Store staat versie 0.5.1. De vakantiemodus en al het andere dat in [hoofdstuk 14](#14-nieuw-in-de-laatste-versies) vanaf 0.5.2 staat, zit al in de [testversie](https://homey.app/a/com.andresensoft.signoflife/test/) en komt later in de store.

## Inhoud

1. [Vereisten](#1-vereisten)
2. [Installatie](#2-installatie)
3. [Eerste stappen](#3-eerste-stappen)
4. [Wat wordt gemeld](#4-wat-wordt-gemeld)
5. [Meldingen](#5-meldingen)
6. [Overzicht en apparaten](#6-overzicht-en-apparaten)
7. [Batterijen](#7-batterijen)
8. [Vakantiemodus](#8-vakantiemodus)
9. [Logboek](#9-logboek)
10. [Flow-kaarten](#10-flow-kaarten)
11. [Widgets voor het dashboard](#11-widgets-voor-het-dashboard)
12. [Alle instellingen](#12-alle-instellingen)
13. [Veelgestelde vragen en fouten](#13-veelgestelde-vragen-en-fouten)
14. [Nieuw in de laatste versies](#14-nieuw-in-de-laatste-versies)

**Snelle hulp:** [Er komt geen push](#push-naar-de-telefoon) · [Vals alarm bij een apparaat](#13-veelgestelde-vragen-en-fouten) · [Wat te doen vóór de vakantie?](#8-vakantiemodus) · [Batterijtype invullen](#7-batterijen)

Je kunt op de afbeeldingen tikken om ze groter te zien.

## 1. Vereisten

- **Homey Pro** met Homey-versie 12.4.5 of nieuwer.
- Internet alleen voor de voorstellen voor batterijtypes ([hoofdstuk 7](#7-batterijen)).

[↑ Naar inhoud](#inhoud)

## 2. Installatie

1. Open de pagina in de Homey App Store: https://homey.app/a/com.andresensoft.signoflife/
2. Tik op **Installeren** en kies je Homey.

Je herkent de app aan dit symbool:

<img src="bilder/icon-app.png" alt="App-symbool van Levensteken: een huis met een hartslaglijn" width="72">

Homey vraagt om toestemming voor toegang tot alle apparaten. Zonder die toestemming kan de app niet zien wanneer een apparaat zich voor het laatst heeft gemeld.

De app is er in het Duits, Engels, Nederlands, Frans, Italiaans, Spaans, Zweeds, Noors en Deens. Hij gebruikt de taal van je Homey.

[↑ Naar inhoud](#inhoud)

## 3. Eerste stappen

Je stelt alles in op de instellingenpagina: **Meer → Apps → Levensteken → Instellingen**.

1. **Apparaten kiezen:** Tik op het overzicht op **Apparaten kiezen** en vink de apparaten aan. Met **Alle** neem je een hele kamer. Alles wordt meteen opgeslagen.
2. **Testbericht sturen:** Op het overzicht staat de vraag "Komen de meldingen op je telefoon?". Tik op **Testbericht sturen** en beantwoord de vraag daarna met **Eén ervan**, **Beide** of **Geen** ([hoofdstuk 5](#5-meldingen)).
3. **Twee weken wachten:** In de leerfase kan "meldt zich niet" een vals alarm zijn. De app wijst je daarop met een geel kader.

<img src="bilder/nl/auswaehlen.png" alt="Apparaten kiezen: lijst per kamer met vinkjes" width="320">

> 💡 **Goed geschikt** zijn apparaten met een batterij en apparaten die soms stilvallen. Apparaten die je later aan Homey toevoegt, neemt de app vanzelf op als ze een batterij hebben. Dat verander je onder **Instellingen → Apparaatselectie**.

[↑ Naar inhoud](#inhoud)

## 4. Wat wordt gemeld

| Geval | Betekenis |
|---|---|
| **Meldt zich niet** | Het apparaat heeft langer dan gebruikelijk niets gestuurd. |
| **Niet bereikbaar** | Homey of de app van het apparaat meldt het als niet bereikbaar, en wel langer dan 30 minuten. |
| **Batterij bijna leeg** | Het niveau ligt onder 20 %. De melding eindigt pas 10 punten boven de drempel. |
| **Batterij waarschijnlijk leeg** | Het apparaat meldt zich niet meer of is niet bereikbaar, en de batterij was al zwak (30 % of minder). Vervang dus eerst de batterij. |
| **Probleem opgelost** | Het apparaat werkt weer. |
| **Batterij vervangen** | Het niveau is minstens 30 punten gestegen en 3 uur zo gebleven, of je hebt de vervanging vastgelegd (telt meteen). Beide samen geven maar één melding. |

### Zo leert de app

- De grens is de **langste pauze van de laatste 30 dagen maal 2**. Voorbeeld: was een sensor hooguit 5 uur stil, dan meldt de app hem na 10 uur.
- **Eén enkele ongewoon lange pauze** telt hooguit twee keer zo zwaar als de op één na langste. Volledig telt die pas als hij nog eens voorkomt.
- **Sensoren die regelmatig melden,** leren 7 dagen. Tot dan meldt de app ze na 24 uur stilte. De geleerde grens ligt tussen 1 uur en 7 dagen.
- **Apparaten die alleen bij gebruik melden** (lampen, stopcontacten, knoppen, rolluiken, camera's, raam- en deurcontacten, pure bewegingssensoren), leren 14 dagen. Tot dan meldt de app ze op zijn vroegst na 7 dagen, geteld vanaf het begin van de bewaking. De geleerde grens ligt tussen 2 en 30 dagen. Meldt zo'n apparaat zich aantoonbaar regelmatig, bijv. een stopcontact met elke minuut een meetwaarde, dan is een grens vanaf 12 uur genoeg.
- **Rook-, water- en gasmelders** en andere melders zonder meetwaarden leren 7 dagen. Tot dan gelden ook voor hen 7 dagen vanaf het begin van de bewaking. De geleerde grens is hooguit 30 dagen.
- **Uitval leert de app niet als normale pauze:** een lege batterij, een onbereikbaar of gepauzeerd apparaat en tijd waarin Homey of de app uit was. Was Homey langer uit, dan meldt de app daarom niet meteen alle apparaten als stil. Omgekeerd telt een korte uitval na een herstart niet als levensteken.
- Staan er in de Homey-geschiedenis (Insights) al waarden van minstens 7 dagen, dan gebruikt de app die tot het einde van de leerfase als richtwaarde, voor de zekerheid maal 3.
- **Gelijke apparaten:** Heb je al gelijke apparaten die zijn geleerd, dan neemt een nieuw apparaat zijn eerste grens van hen over.
- **Vakantie herkennen:** Is er langer dan 24 uur niemand thuis, dan telt die tijd niet mee bij apparaten die alleen bij gebruik melden. Meldingen over hen wachten tot je terug bent. Daarvoor moet in Homey de aanwezigheid van personen zijn ingesteld. Zonder aanwezigheid gebruik je de **vakantiemodus** ([hoofdstuk 8](#8-vakantiemodus)).
- **Zigbee:** Hier telt ook "laatst gezien" in het Zigbee-netwerk als levensteken.
- Sommige apparaten sturen Homey nooit waarden, bijv. sommige rookmelders via een cloud. Bij hen staat "geen waarden", en de app controleert alleen of ze bereikbaar zijn.

### Gezamenlijke uitval

Valt een zekering, een router of de cloud van een fabrikant uit, dan zijn meerdere apparaten tegelijk stil. De app herkent dat vanzelf, er valt niets in te stellen.

- **Eerder gemeld:** Worden minstens drie apparaten die zich normaal regelmatig melden tegelijk stil en horen ze bij dezelfde app of dezelfde kamer, dan komt de melding na ongeveer 2 uur en niet pas bij de grens van elk apparaat.
- **Eén melding in plaats van vele,** met alle namen en de vermoedelijke oorzaak.
- **Niet geleerd:** De tijd van de uitval telt niet als normale pauze.
- **Ook verder gebundeld:** hetzelfde geval bij meerdere apparaten rond dezelfde tijd, herinneringen, de meldingen na de rusttijd en "Probleem opgelost". Bij "Probleem opgelost" wacht de app tot 10 minuten op de andere apparaten.

**Zo ziet een gezamenlijke melding eruit:**

> 🔕 4 apparaten melden zich niet  
> Stopcontact werkbank, Stopcontact lader, Stopcontact licht, Stopcontact pomp  
> Waarschijnlijk een gemeenschappelijke oorzaak: Garage · Shelly. Stil sinds 2 uur.

[↑ Naar inhoud](#inhoud)

## 5. Meldingen

In het tabblad **Meldingen** vink je per geval aan welke kanalen worden gebruikt.

<img src="bilder/nl/meldungen.png" alt="Tabblad Meldingen: tabel met vinkjes per geval en kanaal" width="320">

- **Tijdlijn**: melding in de tijdlijn van Homey, desgewenst met push. *Standaard: aan, behalve bij "Probleem opgelost".*
- **Flow**: start je Flows met de kaarten van de app. *Standaard: aan.*
- **Overzicht**: het geval telt mee in het overzichtsbericht. *Standaard: aangevinkt, het overzichtsbericht zelf staat uit.*
- **Herinnering**: het geval wordt herhaald gemeld. *Standaard: aangevinkt, de herinnering zelf staat uit.*

### Push naar de telefoon

Homey laat apps niet zelf pushberichten sturen. Er zijn twee manieren.

> ⚠️ **Belangrijk:** Gebruik per geval maar **één** manier, anders komt de melding dubbel.

**Manier A: tijdlijn met push (zonder Flow)**

1. Vink in de tabel de kolom **"Tijdl."** aan voor de gewenste gevallen.
2. Zet in de Homey-app **Meer → Instellingen → Tijdlijn → Levensteken → Pushmelding** aan. Dat stelt elke gebruiker zelf in.

**Manier B: Flow (ontvangers zelf kiezen)**

1. Vink in de tabel de kolom **"Flow"** aan voor de gewenste gevallen.
2. Maak een Flow: **Als** Levensteken *Een pushbericht is klaar*, **Dan** Homey *Een pushbericht sturen*.
3. Kies de ontvangers en voeg als tekst alleen de tag **Tekst** in. Die noemt al apparaat, type en kamer.

Eén Flow is genoeg voor alle gevallen. Tik daarna op **Testbericht sturen**. De app stuurt één melding via de tijdlijn en één via de Flow en vraagt wat er is aangekomen:

<p>
<img src="bilder/nl/test-1.png" alt="Hint met de knop Testbericht sturen" width="320">
<img src="bilder/nl/test-2.png" alt="Vraag na de test: Eén ervan, Beide of Geen" width="320">
</p>

### Overzichtsbericht, herinnering en rusttijd

Alle drie staan standaard uit. Tik op de regel om ze in te stellen.

- **Overzichtsbericht:** elke dag of elke week één melding met alle openstaande problemen en een **boodschappenlijst voor batterijen**. Het komt alleen als er iets te doen is. **Nu maken** stuurt het meteen.
- **Herinnering:** herhaalt een melding zolang het probleem bestaat, bijv. om de 3 dagen en hooguit 5 keer. Bevestigde problemen en gepauzeerde apparaten worden niet herhaald.
- **Rusttijd:** Push en tijdlijn wachten tot het einde, bijv. van 22:00 tot 7:00 uur. Daarna komt per geval één melding met alle apparaten. Is een probleem dan al voorbij, dan komt er niets. Meldingen zoals "Probleem opgelost" vervallen in die tijd. Je overige Flows starten gewoon meteen.

Staat de vakantiemodus aan, dan staat ook dat in het overzichtsbericht, met de apparaten die niet op stilte worden gecontroleerd.

[↑ Naar inhoud](#inhoud)

## 6. Overzicht en apparaten

<p>
<img src="bilder/nl/uebersicht.png" alt="Tabblad Overzicht: openstaande problemen, statistiek en batterijen" width="320">
<img src="bilder/nl/geraete.png" alt="Tabblad Apparaten: bewaakte apparaten per kamer" width="320">
</p>

Het **overzicht** toont bovenaan wat aandacht nodig heeft. Daaronder staan statistiek en batterijen: storingen, gemiddelde duur tot de oplossing, "Onruststokers" en de batterijen die je de komende 30 dagen nodig hebt. **Nu controleren** start meteen een controle.

In het tabblad **Apparaten** zoek, filter, sorteer en groepeer je de bewaakte apparaten, bijv. op kamer of batterijniveau. De aanduidingen rechts betekenen: **Stil** (meldt zich niet), **Offline** (niet bereikbaar), **Leeg?** (batterij waarschijnlijk leeg), een percentage (batterijniveau).

### Pagina van een apparaat

<img src="bilder/nl/geraet.png" alt="Pagina van een apparaat met levensteken, batterij en bediening" width="320">

- **Levensteken:** wanneer het apparaat zich voor het laatst heeft gemeld, hoeveel van de toegestane tijd verbruikt is, tot wanneer het zich moet melden en waarom.
- **Batterij:** niveau, verloop, type en een voorspelling hoe lang ze nog meegaat.
- **Bediening:**
    - **Bevestigen:** Je weet ervan. Je krijgt geen herinnering meer aan het probleem en het ontbreekt in het overzichtsbericht. In de app blijft het zichtbaar tot het is opgelost.
    - **Pauzeren:** voor 1 dag, 1 week, 1 maand of 3 maanden, bijv. als het apparaat met opzet uit staat.
    - **Batterij vervangen:** voor het geval de app de vervanging niet zelf heeft gemerkt.
    - **Bewaken:** zet de bewaking aan of uit.
- **Eigen waarden voor dit apparaat:** eigen grens voor "meldt zich niet", eigen batterijdrempel, gedrag tijdens de vakantie en meer. Een leeg veld neemt de algemene waarde.

[↑ Naar inhoud](#inhoud)

## 7. Batterijen

- **Niveau:** komt van het apparaat. Sommige apparaten sturen geen percentage, maar alleen een alarm. Dan telt het alarm.
- **Voorspelling:** Bij het begin van de bewaking leest de app het batterijverloop uit Homey Insights (tot 6 maanden). Ontbreekt dat, dan heeft hij ongeveer twee weken nodig.
- **Vervanging:** Springt het niveau omhoog, dan wacht de app 3 uur. Pas als het hoog blijft, geldt de batterij als vervangen. Een korte dip, bijv. door kou, is dus geen vervanging.
- **Type:** Bijna geen enkel apparaat meldt zijn batterijtype zelf. De app gebruikt in deze volgorde: jouw waarde bij het apparaat, jouw waarde voor het model, een treffer in de communitylijst **Battery Notes** (wordt wekelijks geladen) en de opgave van de app van het apparaat.
- **Type vastleggen:** **Instellingen → Batterijtypes**. Een waarde geldt voor alle gelijke apparaten. Het type staat dan in de meldingen en op de boodschappenlijst.
- **Apps die veel verschillende apparaten samenbrengen** (bijv. Zigbee2MQTT): De app onderscheidt ze naar model. Noemt de app van het apparaat geen model, dan geldt een waarde voor alle apparaten van dezelfde soort, bijv. voor al zijn raamcontacten. Op de pagina van een apparaat staat **Voor alle gelijke apparaten** dan eerst uit.
- **Thuisbatterijen, auto's, robotstofzuigers en dergelijke** worden voortdurend opgeladen. Bij hen meldt de app noch "Batterij bijna leeg" noch "Batterij vervangen". Wil je toch gewaarschuwd worden, vul dan op de pagina van het apparaat onder **Eigen waarden** bij "Batterij bijna leeg onder" een waarde in.

[↑ Naar inhoud](#inhoud)

## 8. Vakantiemodus

Tijdens je vakantie blijven knoppen, raam- en deurcontacten of bewegingssensoren vaak wekenlang stil, omdat niemand ze gebruikt. De vakantiemodus voorkomt daarvoor valse meldingen. Hij is er vanaf versie 0.6.0.

<img src="bilder/nl/urlaub.png" alt="Vakantiemodus in de instellingen met schakelaar en schakelend apparaat" width="360">

- **Apparaten die alleen bij gebruik melden** (bijv. knoppen, raam- en deurcontacten, pure bewegingssensoren, lampen): "Meldt zich niet" rust.
- **Apparaten die regelmatig melden** (bijv. thermostaten, temperatuursensoren) en rook-, water- en gasmelders: blijven volledig bewaakt.
- **"Batterij bijna leeg" en "Niet bereikbaar"**: lopen voor alle apparaten door.
- **"Batterij waarschijnlijk leeg"**: komt bij uitgezonderde apparaten alleen als ze niet bereikbaar zijn.

### In- en uitschakelen

Er zijn drie manieren. Wat het laatst is geschakeld, geldt.

- **Met de hand:** **Instellingen → Vakantiemodus**.
- **Met een Flow:** Dan-kaart *Vakantiemodus: aan* of *uit*.
- **Met een apparaat, zonder Flow:** Kies onder **Apparaat dat de vakantiemodus schakelt** bijvoorbeeld je virtuele vakantieschakelaar. Zet je die aan, dan begint de vakantiemodus, zet je hem uit, dan eindigt die. De app leest de schakelaar alleen en zet hem nooit om.

Bij het in- en uitschakelen schrijft de app een melding in de tijdlijn, ook tijdens de rusttijd. Sinds wanneer de modus loopt en welke apparaten zijn uitgezonderd, tonen het overzicht, het overzichtsbericht en de widget **Levensteken-status**.

### Na de vakantie

- Bij de uitgezonderde apparaten begint de tijd opnieuw. Ze gelden dus niet meteen als stil.
- Van de vakantietijd leert de app bij hen niets. Wat hij eerder heeft geleerd, blijft.
- Was een apparaat al vóór de vakantie als stil gemeld, dan blijft het probleem bestaan tot het zich weer meldt.

### Per apparaat vastleggen

Op de pagina van een apparaat staat onder **Eigen waarden** **Tijdens vakantie blijven bewaken**: *automatisch*, *ja* of *nee*. Tussen haakjes zie je wat automatisch voor dit apparaat oplevert. Kies bijvoorbeeld *ja* voor een bewegingssensor waar ook tijdens de vakantie iemand langskomt. De keuze geldt ook voor "Vakantie herkennen".

> ℹ️ **Verschil met "Vakantie herkennen":** Dat werkt vanzelf via de aanwezigheid in Homey en grijpt pas na 24 uur in. De vakantiemodus schakel je zelf, hij geldt meteen. Beide gaan samen.

[↑ Naar inhoud](#inhoud)

## 9. Logboek

<img src="bilder/nl/verlauf.png" alt="Tabblad Logboek: meldingenlijst met tijd en letters" width="320">

Het **logboek** is een meldingenlijst zoals bij een industriële installatie. Elke regel heeft een letter:

| Teken | Betekenis |
|---|---|
| **K** | komt: Er is een probleem gevonden. "open" betekent dat het nog bestaat. |
| **G** | gaat: Het probleem is weg, met de duur. |
| **Q** | bevestigd |
| **M** | melding verzonden, tegengehouden (rusttijd) of mislukt |
| **B** | bediening: gepauzeerd, hervat, "Batterij vervangen" of vakantiemodus aan en uit |
| **I** | info: korte uitval of lange afwezigheid, niet gemeld. Uitval van veel apparaten, bijv. na een herstart, staat in één regel. |

De regels blijven 30 dagen bewaard, hooguit 500.

[↑ Naar inhoud](#inhoud)

## 10. Flow-kaarten

**Als …**

- Probleem gevonden: [Oorzaak] bij [Apparaat]
- Probleem opgelost: [Oorzaak] bij [Apparaat]
- Batterij vervangen bij [Apparaat]
- Batterij van [Apparaat] is over hooguit [Aantal] dagen leeg
- Het overzichtsbericht is klaar
- Een pushbericht is klaar

**En …**

- [Apparaat] heeft een probleem: [Oorzaak]
- Minstens [Aantal] apparaten hebben een probleem: [Oorzaak]
- Bewaking van [Apparaat] is gepauzeerd
- Vakantiemodus staat aan

**Dan …**

- Probleem van [Apparaat] bevestigen
- Batterijvervanging voor [Apparaat] vastleggen
- Overzichtsbericht nu maken
- [Apparaat] [Aantal] dagen pauzeren
- Bewaking van [Apparaat] hervatten
- Apparaten nu controleren
- Vakantiemodus: [aan/uit]

Als apparaat kun je in de Als-kaarten ook **Elk bewaakt apparaat** kiezen. De kaarten leveren tags zoals apparaat, kamer, probleem, batterijniveau en batterijtype.

"Batterij van [Apparaat] is over hooguit [Aantal] dagen leeg" start per batterij maar één keer, ook als de voorspelling schommelt.

Vallen meerdere apparaten samen uit, dan starten "Probleem gevonden" en "Probleem opgelost" voor elk apparaat. "Een pushbericht is klaar" start één keer per melding. "Batterij vervangen" start zodra de vervanging vaststaat, dus na 3 uur of meteen nadat je die hebt vastgelegd.

> ⚠️ **Belangrijk:** "Probleem gevonden", "Probleem opgelost", "Batterij vervangen" en "Een pushbericht is klaar" starten alleen bij gevallen die onder **Meldingen** een vinkje bij **Flow** hebben. "Het overzichtsbericht is klaar" heeft de schakelaar **Flow activeren** in het overzichtsbericht nodig.

**Voorbeeld "Waterlekkagesensor":** Als *Probleem gevonden: elk probleem bij Watersensor kelder* → Dan luidspreker: *"De watersensor in de kelder heeft hulp nodig"*.

**Voorbeeld "Boodschappen":** Als *Het overzichtsbericht is klaar* → Dan notitie of e-mail met de tag *Boodschappenlijst*.

**Voorbeeld "Verbouwing":** Als een schakelaar aan is → Dan *Bewegingssensor gang 14 dagen pauzeren*.

**Voorbeeld "Tijdens de vakantie de buren inlichten":** Als *Probleem gevonden: elk probleem bij Watersensor kelder*, En *Vakantiemodus staat aan* → Dan e-mail aan de buren.

[↑ Naar inhoud](#inhoud)

## 11. Widgets voor het dashboard

Er zijn vijf widgets. Er valt niets in te stellen. De afbeeldingen tonen voorbeeldgegevens.

**Apparaten met probleem**: alle openstaande problemen met oorzaak en kamer.

<img src="bilder/nl/widget-problems.png" alt="Widget Apparaten met probleem" width="320">

**Levensteken-status**: aantal problemen, in orde, gepauzeerd, bevestigd, plus de vakantiemodus zolang die aan staat.

<img src="bilder/nl/widget-status.png" alt="Widget Levensteken-status" width="320">

**Batterijen bijna leeg**: apparaten op voorspelling, de krapste eerst.

<img src="bilder/nl/widget-forecast.png" alt="Widget Batterijen bijna leeg" width="320">

**Laatst gemeld**: hoe lang apparaten al stil zijn en hoeveel van de grens verbruikt is.

<img src="bilder/nl/widget-silence.png" alt="Widget Laatst gemeld" width="320">

**Kamers**: per kamer of alles in orde is.

<img src="bilder/nl/widget-rooms.png" alt="Widget Kamers" width="320">

[↑ Naar inhoud](#inhoud)

## 12. Alle instellingen

Na de dubbele punt staat de standaardwaarde.

### Nieuwe apparaten

- **Nieuwe apparaten automatisch bewaken:** aan. Apparaten die je later aan Homey toevoegt.
- **Alleen apparaten met batterij:** aan. Geldt voor automatisch opgenomen apparaten.
- **Nieuwe apparaten in gekozen kamers automatisch bewaken:** uit. Alleen kamers die je als geheel hebt aangezet.

### Herkenning

- **Standaard: meldt zich niet na:** 24 uur. Geldt voor sensoren met meetwaarden tot ze zijn geleerd.
- **Gebruikelijk interval leren:** aan. Eigen grens per apparaat.
- **Batterij bijna leeg onder:** 20 %. Drempel voor de waarschuwing.
- **Niet bereikbaar telt na:** 30 minuten. Voorkomt meldingen bij korte uitval.

### Vakantie

- **Vakantie herkennen:** aan. Zie [hoofdstuk 4](#4-wat-wordt-gemeld).
- **Vakantiemodus:** uit. Zie [hoofdstuk 8](#8-vakantiemodus).
- **Apparaat dat de vakantiemodus schakelt:** geen. Een apparaat met aan/uit, bijv. een virtuele schakelaar.

### Geavanceerd

- **Factor voor de geleerde grens:** 2. Hoger = later, maar minder valse alarmen.
- **Geleerde grens minstens / hooguit:** 1 uur / 7 dagen. Voor sensoren. Het maximum geldt ook voor lampen, knoppen en dergelijke tot ze zijn geleerd.
- **Leerfase voor sensoren:** 7 dagen. Apparaten die alleen bij gebruik melden, leren altijd 14 dagen.
- **Meldt zich niet en batterij onder:** 30 %. Vanaf hier heet het "Batterij waarschijnlijk leeg".
- **Afwezigheid telt als lang vanaf:** 24 uur. Voor "Vakantie herkennen".
- **Wachttijd na het starten:** 5 minuten. Geen meldingen zolang Homey opstart.
- **Logboek schrijven:** uit. Alleen voor het zoeken naar fouten.

<details>
<summary>Afbeelding van de instellingenpagina tonen</summary>

<img src="bilder/nl/einstellungen.png" alt="Tabblad Instellingen met apparaatselectie, herkenning en vakantiemodus" width="320">

</details>

De ronde knop **"?"** rechtsboven opent de **Help** met alle uitleg om uit te klappen.

[↑ Naar inhoud](#inhoud)

## 13. Veelgestelde vragen en fouten

Tik op een vraag om het antwoord te zien.

<details>
<summary><b>Er komt geen push</b></summary>

Stel onder **Meldingen → Push naar de telefoon** een van de twee manieren in en stuur een testbericht ([hoofdstuk 5](#5-meldingen)).

</details>

<details>
<summary><b>Meldingen komen dubbel</b></summary>

Bij dit geval zijn de tijdlijn met push en Flow aangevinkt. Haal een van beide vinkjes weg.

</details>

<details>
<summary><b>"Levensteken" ontbreekt in de tijdlijninstellingen van Homey</b></summary>

Het verschijnt pas na de eerste melding. Tik één keer op **Testbericht sturen**.

</details>

<details>
<summary><b>Een apparaat geldt als "meldt zich niet", maar werkt wel</b></summary>

Het verandert zelden. Vul op de pagina van het apparaat onder **Eigen waarden** een langere tijd in of pauzeer het.

</details>

<details>
<summary><b>Tijdens de vakantie gelden knoppen of raamcontacten als stil</b></summary>

Zet de **vakantiemodus** aan ([hoofdstuk 8](#8-vakantiemodus)).

</details>

<details>
<summary><b>Een apparaat wordt ondanks de vakantiemodus als stil gemeld</b></summary>

Het meldt zich normaal regelmatig, daarom blijft het bewaakt. Kies op de pagina van het apparaat onder **Eigen waarden** bij **Tijdens vakantie blijven bewaken** *nee*.

</details>

<details>
<summary><b>Melding met "Leert dit apparaat nog tot …, vals alarm mogelijk"</b></summary>

Het apparaat is nieuw. De grens wordt in de komende dagen nauwkeuriger.

</details>

<details>
<summary><b>Een apparaat toont geen percentage</b></summary>

Het stuurt alleen een batterijalarm. Dan telt alleen dat.

</details>

<details>
<summary><b>Een thuisbatterij of robotstofzuiger met lege accu wordt niet gemeld</b></summary>

Dat is de bedoeling, omdat deze apparaten voortdurend worden opgeladen. Met een eigen waarde bij het apparaat meldt de app ze wel ([hoofdstuk 7](#7-batterijen)).

</details>

<details>
<summary><b>"Batterij vervangen" komt niet meteen</b></summary>

De app wacht 3 uur of het nieuwe niveau blijft. Op de pagina van het apparaat kun je de vervanging ook meteen vastleggen.

</details>

<details>
<summary><b>Geen voorspelling</b></summary>

Er is nog te weinig verloop, of het apparaat meldt het niveau alleen in grove stappen.

</details>

<details>
<summary><b>Op de boodschappenlijst staat "type onbekend"</b></summary>

Leg onder **Instellingen → Batterijtypes** het type voor het model vast.

</details>

<details>
<summary><b>Direct na een herstart komt er niets</b></summary>

In de eerste 5 minuten meldt de app geen nieuwe problemen.

</details>

<details>
<summary><b>Een Flow met "Probleem gevonden" start niet</b></summary>

Zet onder **Meldingen** het vinkje bij **Flow** voor dit geval en controleer of het apparaat wordt bewaakt.

</details>

<details>
<summary><b><i>Levensteken start nog …</i></b></summary>

Wacht een paar minuten en probeer het opnieuw.

</details>

**Bij problemen:** zet onder **Instellingen → Geavanceerd** het logboek aan (bevat apparaatnamen), laat het probleem opnieuw optreden en stuur op de pagina van de app een **diagnoserapport**. Vragen en reacties zijn welkom op het Homey-forum: https://community.homey.app/t/164267

[↑ Naar inhoud](#inhoud)

## 14. Nieuw in de laatste versies

- **0.6.2:** Een crash van 0.6.1 ongeveer tien minuten na de start is opgelost.
- **0.6.1:** De app gebruikt minder geheugen. Bediening en meldingen zijn gelijk gebleven.
- **0.6.0:** De [vakantiemodus](#8-vakantiemodus) is nieuw. Apparaten uit apps zoals Zigbee2MQTT worden naar model onderscheiden.
- **0.5.3:** Vallen meerdere apparaten samen uit, dan komt er één melding in plaats van vele. Een herstart van Homey telt niet meer als levensteken.
- **0.5.2:** Uitval wordt niet meer als normale pauze geleerd.

[↑ Naar inhoud](#inhoud)

[‹ Alle handleidingen](../README.nl.md)
