<!-- Diese Seite wird automatisch übernommen, bitte nicht hier ändern. -->

[‹ Alle handleidingen](../README.nl.md)

# Dagritme voor Homey – Handleiding

🌐 [Deutsch](README.md) · [English](README.en.md) · **Nederlands** · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Svenska](README.sv.md) · [Norsk](README.no.md) · [Dansk](README.da.md)

<img src="bilder/icon-app.png" alt="App-symbool van Dagritme: balken en klok op oranje" width="96">

**Versie 2.1.0** · Stand december 2026 · [App in de Homey App Store](https://homey.app/a/com.andresensoft.dailyrhythm/) · [Vragen op het forum](https://community.homey.app/t/161782)

**Dagritme** leert wanneer er bij jou elke dag iets gebeurt, bijvoorbeeld wanneer je thuiskomt of opstaat, en start je flows ruim op tijd vooraf.

> ℹ️ In de App Store staat versie 2.0.3. Alles met de toevoeging **"vanaf versie 2.1.0"** zit al in de [testversie](https://homey.app/a/com.andresensoft.dailyrhythm/test/) en komt later in de store.

> 🔁 **Gebruik je nog de oude app "Dagritme Legacy"** (grijs symbool)? De nieuwe neemt je gebeurtenissen en alles wat is geleerd over. Hoe dat gaat, staat in [hoofdstuk 12](#12-verhuizen-van-de-oude-app).

## Inhoud

1. [Waar de app voor is](#1-waar-de-app-voor-is)
2. [Installatie](#2-installatie)
3. [Gebeurtenis toevoegen](#3-gebeurtenis-toevoegen)
4. [Gebeurtenissen melden](#4-gebeurtenissen-melden)
5. [Zo leert de app](#5-zo-leert-de-app)
6. [Instellingen van een gebeurtenis](#6-instellingen-van-een-gebeurtenis)
7. [Flowkaarten](#7-flowkaarten)
8. [Voorbeelden](#8-voorbeelden)
9. [Vakantie, vrije dagen en uitzonderingen](#9-vakantie-vrije-dagen-en-uitzonderingen)
10. [Instellingenpagina van de app](#10-instellingenpagina-van-de-app)
11. [Widgets voor het dashboard](#11-widgets-voor-het-dashboard)
12. [Verhuizen van de oude app](#12-verhuizen-van-de-oude-app)
13. [Veelgestelde vragen](#13-veelgestelde-vragen)
14. [Nieuw in de laatste versies](#14-nieuw-in-de-laatste-versies)

**Snelle hulp:** [Gebeurtenis toevoegen](#3-gebeurtenis-toevoegen) · [Voorverwarmen](#8-voorbeelden) · [Vakantie en vrije dagen](#9-vakantie-vrije-dagen-en-uitzonderingen) · [Verhuizen van de oude app](#12-verhuizen-van-de-oude-app) · [Veelgestelde vragen](#13-veelgestelde-vragen)

Je kunt op de afbeeldingen tikken om ze groter te zien.

## 1. Waar de app voor is

Veel dingen gebeuren elke dag rond dezelfde tijd: je komt thuis, staat op, gaat naar bed. Dagritme leert wanneer zulke gebeurtenissen op elke weekdag meestal plaatsvinden en start je flows ruim op tijd vooraf. Blijft een gebeurtenis uit, dan start hij ook daarvoor een flow.

Voorbeelden:

- **Aankomst:** De vloerverwarming begint twee uur eerder met voorverwarmen.
- **Opstaan:** Het warme water of de handdoekradiator is op tijd klaar.
- **Naar bed:** Het licht wordt gedimd, de slaapkamer gelucht.

De app bedient zelf geen apparaten. Hij levert alleen de voorspelling. Wat er dan gebeurt, bepaal je in je flows. Op het dashboard laten widgets zien wat er vandaag aankomt ([hoofdstuk 11](#11-widgets-voor-het-dashboard)). Alle gegevens blijven op je Homey.

[↑ Naar inhoud](#inhoud)

## 2. Installatie

Je hebt een **Homey Pro** met Homey 12.4.5 of nieuwer nodig.

1. Open de pagina in de Homey App Store: https://homey.app/a/com.andresensoft.dailyrhythm/
2. Tik op **Installeren** en kies je Homey.

Homey toont bij de installatie een machtiging voor de oude app Dagritme. Daarmee haalt de nieuwe app bij het verhuizen je gegevens op. Meer mag hij niet.

Een apparaat heb je niet nodig. Vanaf versie 2.1.0 kun je als je wilt twee schakelaars voor vakantie en vrije dagen toevoegen ([hoofdstuk 9](#9-vakantie-vrije-dagen-en-uitzonderingen)).

De app is er in het Duits, Engels, Nederlands, Frans, Italiaans, Spaans, Zweeds, Noors en Deens. Hij gebruikt de taal van je Homey, en bij andere talen Engels.

[↑ Naar inhoud](#inhoud)

## 3. Gebeurtenis toevoegen

1. Open in de Homey-app **Meer → Apps → Dagritme → Instellingen** en tik op **Gebeurtenis toevoegen**.
2. Kies een **sjabloon** (zie hieronder).
3. Geef een **naam** op, bijv. "Aankomst" of "Aankomst Alex", en tik op **Aanmaken**.

Je kunt zoveel gebeurtenissen toevoegen als je wilt, bijv. één per persoon.

| Sjabloon | Standaardinstelling |
|---|---|
| **Aankomst** | Toestand: aan = thuis, uit = weg. Lang "uit" geldt als vakantie. |
| **Opstaan** | Moment: eerste melding tussen 4:00 en 12:00 |
| **Naar bed** | Moment: laatste melding tussen 19:00 en 4:00 |
| **Eigen gebeurtenis als moment** | eerste melding van de dag |
| **Eigen gebeurtenis met toestand aan/uit** | zoals Aankomst, maar zonder vakantie |

Het verschil tussen toestand en moment staat in [hoofdstuk 4](#4-gebeurtenissen-melden).

[↑ Naar inhoud](#inhoud)

## 4. Gebeurtenissen melden

De app weet alleen wat je hem meldt. Voor elke soort gebeurtenis is er een Flow-actie:

### Toestand aan/uit

De actie heet **Toestand van … melden: aan / uit**. Voorbeeld Aankomst:

| Als … | Dan … |
|---|---|
| Voordeur is van het slot gedaan | Toestand van Aankomst melden: **aan** |
| Voordeur is op slot gedaan | Toestand van Aankomst melden: **uit** |

De gebeurtenis vindt plaats als de toestand na een minimale pauze (standaard 2 uur "uit") naar "aan" gaat en minstens de bevestigingstijd (standaard 5 minuten) zo blijft. De deur kort van het slot doen bij het weggaan en korte ommetjes tellen dus niet.

### Moment

De actie heet **… melden**. Voorbeeld Opstaan:

| Als … | Dan … |
|---|---|
| Slaapkamerlamp is aangezet | Opstaan melden |

Per dag telt de **eerste** of de **laatste** melding in het tijdvenster. Meldingen met minder dan 10 minuten ertussen tellen als één. Een bewegingsmelder die voortdurend meldt, is dus geen probleem.

> 💡 Hoe betrouwbaarder de melding, hoe beter de voorspelling. Deurslot, lichtschakelaar of bewegingsmelder zijn goed geschikt.

[↑ Naar inhoud](#inhoud)

## 5. Zo leert de app

- **Voorspelling:** De app neemt de laatste 4 gelijke weekdagen, bijv. de laatste 4 maandagen, en bepaalt de mediaan. Eén uitschieter verschuift die nauwelijks.
- **Vergelijkbare weekdagen:** Ligt de gebruikelijke tijd van andere weekdagen binnen dezelfde marge, dan tellen die dagen voor de helft mee, bijv. di t/m vr voor maandag. Eén ongewone dag weegt dan minder zwaar. In de weektabel staat dan bijv. "met di, wo". Weekdagen met een eigen tijd, zoals het weekend, blijven apart. Uitzetten kan onder "Geavanceerd" ([hoofdstuk 6](#6-instellingen-van-een-gebeurtenis)).
- **Zekerheid:** het deel van deze dagen waarop de gebeurtenis binnen ±30 minuten rond de verwachte tijd plaatsvond. Dagen zonder de gebeurtenis (bijv. thuiswerken bij "Aankomst") tellen negatief mee.
- **Leerfase:** Een weekdag heeft 3 treffers nodig voor een eigen voorspelling. Tot die tijd gebruikt de app alle werkdagen (ma–vr) of het weekend samen en toont hij "Voorlopig", met halve zekerheid. Na ongeveer 3 weken heeft elke weekdag een eigen voorspelling.
- **Geen vast patroon:** Vindt een gebeurtenis op een weekdag nooit of zelden plaats, dan voorspelt de app voor die dag niets.
- **Daggrens:** Voor de statistiek begint een dag om 4:00 uur. 0:30 uur hoort dus nog bij de avond ervoor.
- **Volgende gebeurtenis:** De triggers kijken altijd naar de volgende verwachte keer. Is de gebeurtenis vandaag klaar of uitgebleven, dan geldt meteen de voorspelling voor morgen. Daarom werkt een aanlooptijd ook over middernacht en 4:00 heen.

### Rusttijd (alleen bij toestand)

Doe je de deur ’s nachts ook van binnen op slot, zet dan bij de gebeurtenis "Aankomst" **"Uit" in de rusttijd telt niet als pauze** aan en stel de rusttijd in (standaard 22:00–06:00).

- De deur op slot doen in de rusttijd geldt dan als nachtrust. Openen in de ochtend is geen aankomst.
- Kom je in de rusttijd thuis en doe je de deur meteen van binnen op slot, dan telt dat als aankomst.
- Ga je vroeg de deur uit, bijv. om 5:30, dan toont de app eerst "nachtrust". Duurt "uit" tot 3 uur na het einde van de rusttijd, dan telt het achteraf als weggaan.

[↑ Naar inhoud](#inhoud)

## 6. Instellingen van een gebeurtenis

Tik op de instellingenpagina van de app op een gebeurtenis, ga naar beneden naar **Instellingen**, wijzig de waarden en tik op **Opslaan**. Wijzigingen werken ook met terugwerkende kracht: de app beoordeelt alle opgeslagen meldingen opnieuw.

**Voor alle gebeurtenissen**

- **Voorspelling op deze dagen** (standaard: alle dagen): knoppen ma t/m zo. Op uitgezette dagen is er geen voorspelling en zijn er geen triggers, leren gaat wel door. Er moet minstens één dag gekozen zijn.
- **Minimale zekerheid voor triggers** (50 %): Daaronder gaat de trigger "voor / na de verwachte tijd" niet af.

**Alleen bij toestand aan/uit**

- **Bevestigingstijd** (5 min): zo lang moet "aan" duren.
- **Minimale pauze** (2 h): zo lang moet het daarvoor "uit" zijn geweest.

**Alleen bij moment**

- **Tijdvenster van / tot** (afhankelijk van het sjabloon): Alleen meldingen daarbinnen tellen. 4:00 tot 4:00 is de hele dag.
- **Welke melding telt** (eerste of laatste): de eerste bijv. voor opstaan, de laatste voor naar bed.

### Geavanceerd

Velden die je minder vaak nodig hebt, zijn ingeklapt. Naast "Geavanceerd" zie je "standaard" of "aangepast (n)", en met een knop zet je ze terug op de waarden van het sjabloon.

- **Aantal gelijke weekdagen** (4): 3 tot 8, zie [hoofdstuk 5](#5-zo-leert-de-app).
- **Minimaal aantal treffers** (3): vanaf wanneer een weekdag een eigen voorspelling krijgt.
- **Marge** (30 min): ± rond de verwachte tijd. Zo lang geldt een "voor"-trigger nog als op tijd.
- **Vergelijkbare weekdagen meenemen** (aan): zie [hoofdstuk 5](#5-zo-leert-de-app).

Alleen bij toestand:

- **"Uit" in de rusttijd telt niet als pauze** (uit) en **Rusttijd van / tot** (22:00 / 06:00): zie [hoofdstuk 5](#5-zo-leert-de-app).
- **Lang "uit" is vakantie voor alle gebeurtenissen** (bij Aankomst aan) en **Vakantie na** (36 h): zie [hoofdstuk 9](#9-vakantie-vrije-dagen-en-uitzonderingen).

[↑ Naar inhoud](#inhoud)

## 7. Flowkaarten

Bij alle kaarten met "…" kies je de gebeurtenis uit de lijst.

### Als …

- **…: … minuten voor / na de verwachte tijd, alleen als nog niet gebeurd / altijd:**
  - Gaat één keer per gebeurtenis af op deze afstand van de verwachte tijd, 0 tot 1440 minuten, ook over middernacht en 4:00 heen.
  - **voor + alleen als nog niet gebeurd:** de aanlooptijd, bijv. voorverwarmen. Bij gebeurtenissen met toestand alleen zolang de toestand "uit" is. Was je op dat moment nog thuis en ga je later weg, dan gaat de kaart af bij het weggaan.
  - **na + alleen als nog niet gebeurd:** "is tot dan niet gebeurd", bijv. het voorverwarmen stoppen als je 45 minuten na de gebruikelijke tijd nog niet thuis bent.
  - **na + altijd:** X minuten na de verwachte tijd, of de gebeurtenis nu heeft plaatsgevonden of niet.
  - Onder de minimale zekerheid van de gebeurtenis, bij pauze, vakantie, "vandaag overslaan" of op een uitzonderingsdag zonder triggers gaat de kaart niet af.
  - Gemiste momenten (bijv. na een herstart) haalt de kaart in: "voor" tot het einde van de marge, "na" hoogstens 60 minuten te laat.
  - Tags: verwachte tijd, zekerheid, typische afwijking, al gebeurd (ja/nee).
- **… herkend:** De app heeft de gebeurtenis geteld. Tags: tijd, afwijking van de voorspelling in minuten.
- **Toestand van … gemeld:** gaat af bij elke melding "aan" of "uit", meteen en ook als de toestand niet is veranderd. Anders dan "… herkend" dus ook bij het weggaan. Tags: toestand (aan/uit), "Toestand is aan" (ja/nee), tijd. Alleen voor gebeurtenissen met toestand.
- **Nieuwe voorspelling voor …:** als de voorspelling voor de volgende keer verandert: om 4:00 uur, bij nieuwe gegevens en direct nadat de gebeurtenis vandaag klaar of uitgebleven is (dan voor morgen).
- **Vakantie automatisch herkend** (vanaf versie 2.1.0): als een aankomst langer "uit" is dan ingesteld onder "Vakantie na" en daarom alle voorspellingen rusten. Gaat niet af bij een pauze via flow of schakelaar. Tag: "Sinds", het begin van de afwezigheid.
- **Vakantie beëindigd** (vanaf versie 2.1.0): als de herkende vakantie na de bevestigde aankomst voorbij is. Tag: "Sinds".

### En …

- **… wordt (niet) binnen … minuten verwacht:** waar zolang de volgende keer nog niet heeft plaatsgevonden en hoogstens zoveel minuten weg is, ook over 4:00 heen.
- **… is vandaag al / nog niet gebeurd**
- **Zekerheid voor … is minstens / lager dan … %:** zekerheid van de volgende keer, dezelfde waarde als in de tag "Zekerheid".
- **Voorspellingen zijn (niet) gepauzeerd:** gepauzeerd via een flow of door vakantie.
- **Vandaag is (geen) uitzonderingsdag**
- **Dagen worden (niet) behandeld als …** (vanaf versie 2.1.0): waar zolang "Dagen vanaf vandaag behandelen als …" met deze weekdag loopt. "Vandaag behandelen als …" voor één dag telt niet mee.

### Dan …

- **… melden** (voor momenten)
- **Toestand van … melden: aan / uit** (voor toestanden)
- **Voorspelling voor … vandaag overslaan:** geen triggers voor de volgende keer, de dag wordt niet geleerd. Is de gebeurtenis vandaag al geweest, dan geldt het voor morgen.
- **Vandaag behandelen als …:** voor feestdagen, geldt voor alle gebeurtenissen. Tussen 0:00 en 4:00 uur geldt het voor de nieuwe kalenderdag. Met de echte weekdag maak je het weer ongedaan.
- **Vandaag markeren als …:** uitzonderingsdag waarbij de triggers doorgaan, uitzonderingsdag zonder verdere triggers of normale dag ([hoofdstuk 9](#9-vakantie-vrije-dagen-en-uitzonderingen)). Tussen 0:00 en 4:00 uur geldt het voor de nieuwe kalenderdag.
- **Alle voorspellingen … dagen pauzeren:** vanaf vandaag, bijv. voor een vakantie. Na meer dan 90 dagen pauze begint het leren opnieuw, omdat de app meldingen maar 90 dagen bewaart.
- **Alle voorspellingen pauzeren tot hervatting** (vanaf versie 2.1.0): vanaf vandaag, zonder einddatum, tot "Pauze beëindigen".
- **Dagen vanaf vandaag behandelen als …** (vanaf versie 2.1.0): Elke dag geldt voor alle gebeurtenissen als de gekozen weekdag, bijv. voor vrije dagen thuis ([hoofdstuk 9](#9-vakantie-vrije-dagen-en-uitzonderingen)).
- **Normale weekdagen herstellen** (vanaf versie 2.1.0): beëindigt "Dagen vanaf vandaag behandelen als …" en heft ook "Vandaag behandelen als …" op.
- **Pauze beëindigen:** beëindigt de pauze en heft "vandaag overslaan" voor alle gebeurtenissen op.

### Tags voor elke flow

Voor elke gebeurtenis zijn er drie globale tags: "Aankomst: verwachte tijd", "Aankomst: zekerheid" en "Aankomst: volgende dag" (weekdag), telkens met de naam van de gebeurtenis. Ze gelden voor de **volgende** keer, na het opstaan dus al voor morgen. Je kunt ze in elke flow gebruiken, bijv. in een melding.

[↑ Naar inhoud](#inhoud)

## 8. Voorbeelden

### Voorverwarmen vóór je aankomst

Maak een Logica-variabele **Voorverwarmen** (ja/nee) en deze flows:

| Als … | Dan … |
|---|---|
| Aankomst: **120** minuten **voor** de verwachte tijd, alleen als nog niet gebeurd | Voorverwarmen = ja |
| Aankomst: **45** minuten **na** de verwachte tijd, alleen als nog niet gebeurd | Voorverwarmen = nee |
| Voordeur is van het slot gedaan | Voorverwarmen = nee |

In je verwarmingsflows behandel je "Voorverwarmen = ja" als "er is iemand thuis". Kom je thuis, dan neemt de normale aanwezigheid het over.

### Meer ideeën

- *Opstaan: 120 minuten voor de verwachte tijd* → vloerverwarming in de badkamer aan (bij opstaan om 5:00 dus om 3:00).
- *Opstaan: 60 minuten na de verwachte tijd, altijd* → badkamerverwarming weer lager.
- *Naar bed: 15 minuten voor de verwachte tijd* → licht in de woonkamer dimmen.
- *Aankomst: 30 minuten na de verwachte tijd, alleen als nog niet gebeurd* → melding "Vandaag later?".

> 💡 Kijk de eerste paar weken alleen mee. Op de instellingenpagina zie je hoe goed de voorspelling bij je gewoonten past.

[↑ Naar inhoud](#inhoud)

## 9. Vakantie, vrije dagen en uitzonderingen

**Wat past bij jouw situatie?**

| Situatie | Wat je gebruikt |
|---|---|
| Je bent op reis | niets, met een gebeurtenis "Aankomst" herkent de app het zelf, of de schakelaar **Vakantie** |
| Je bent vrij en thuis | de schakelaar **Vrij thuis** |
| Vandaag is een feestdag | **Vandaag behandelen als zondag** |
| Eén gebeurtenis past vandaag niet, bijv. thuiswerken | **Voorspelling voor … vandaag overslaan** |
| De hele dag is anders, bijv. omdat iemand ziek is | **Uitzonderingsdag** |
| Een gebeurtenis is er alleen op bepaalde weekdagen | **Voorspelling op deze dagen** |

### Vakantie

**Automatisch:** Bij gebeurtenissen met "Lang "uit" is vakantie voor alle gebeurtenissen" (sjabloon Aankomst) herkent de app vakantie zelf, zodra de toestand langer dan 36 uur "uit" is. Dan rusten alle voorspellingen en worden deze dagen bij geen enkele gebeurtenis geleerd. Met de volgende aankomst is de vakantie voorbij.

**Zelf pauzeren:** Wil je al vanaf je vertrek rust, dan zijn er drie manieren. Op gepauzeerde dagen gaat er niets af en ze worden normaal gesproken niet geleerd.

- Schakelaar **Vakantie** aanzetten (vanaf versie 2.1.0, zie hieronder)
- Kaart **Alle voorspellingen pauzeren tot hervatting** (vanaf versie 2.1.0), beëindigd met **Pauze beëindigen**
- Kaart **Alle voorspellingen … dagen pauzeren**, eindigt vanzelf

### Vrije dagen thuis

Vanaf versie 2.1.0 maakt **Dagen vanaf vandaag behandelen als zaterdag** van elke dag een zaterdag, zonder dagelijkse flow. Dat geldt voor alle gebeurtenissen, en de triggers lopen met de zaterdagtijden door. **Normale weekdagen herstellen** beëindigt het. Nog eenvoudiger gaat het met de schakelaar **Vrij thuis**.

Heb je bij een gebeurtenis de zaterdag onder "Voorspelling op deze dagen" uitgezet, dan gaat er in deze periode niets af.

### Twee schakelaars: "Vakantie" en "Vrij thuis" (vanaf versie 2.1.0)

<img src="bilder/device-vacation.png" alt="Apparaat Vakantie: schakelaar met koffer" width="110"> <img src="bilder/device-home.png" alt="Apparaat Vrij thuis: schakelaar met huis en kopje" width="110">

De app heeft twee apparaten die je net als elke schakelaar aantikt, op het dashboard zet of in flows schakelt. Zo voeg je ze toe: **Apparaten → + → Dagritme**, dan **Schakelaar Vakantie** of **Schakelaar Vrij thuis**.

- **Vakantie:** aan = pauze zonder einddatum, uit = pauze beëindigen.
- **Vrij thuis:** aan = elke dag als zaterdag, uit = normale weekdagen. Een andere weekdag kies je in de instellingen van het apparaat onder **Dagen behandelen als**.

De schakelaars tonen altijd de werkelijke stand, ook als een flow die heeft gewijzigd. Automatisch herkende vakantie toont de schakelaar "Vakantie" niet, want dat is geen pauze.

### Modus: wat geldt er nu? (vanaf versie 2.1.0)

<img src="bilder/nl/mode.png" alt="Onderdeel Modus: elke dag als zaterdag, met de twee schakelaars voor het leren" width="320">

Het onderdeel **Modus** in de app-instellingen en de widget "Routines vandaag" tonen wat er nu geldt en sinds wanneer, bijv. "Elke dag als zaterdag sinds 12-10".

<img src="bilder/nl/widget-mode.png" alt="Widget Routines vandaag met de regel Elke dag als zaterdag sinds 12-10" width="320">

Daar bepaal je ook of de app in deze periode blijft leren. Beide staan eerst uit:

- **Dagen "behandelen als …" leren:** Aan betekent dat de vrije dagen meetellen voor de gekozen weekdag.
- **Gepauzeerde dagen leren:** Aan betekent dat er niets afgaat, maar de meldingen wel blijven tellen. Laat het uit als je tijdens de pauze op reis bent.

> ⚠️ **Meer dan 90 dagen:** De app bewaart meldingen 90 dagen. Duurt een pauze langer, dan begint het leren daarna opnieuw. Hetzelfde geldt voor "Dagen vanaf vandaag behandelen als …" zonder leren. Vanaf dag 30 noemt het onderdeel "Modus" de datum.

### Feestdagen

Start op een feestdag **Vandaag behandelen als zondag**, bijv. met een agenda-app. Dat geldt voor alle gebeurtenissen en alleen voor vandaag.

### Eén gebeurtenis past niet

- **Alleen vandaag:** **Voorspelling voor … vandaag overslaan**, bijv. de aankomst bij thuiswerken. De dag vertekent dan de statistiek van deze gebeurtenis niet.
- **Vaste vrije dagen:** Heb je de aankomst bijv. alleen doordeweeks nodig, kies dan bij de gebeurtenis onder **Voorspelling op deze dagen** alleen ma t/m vr. In het weekend gaat er dan niets af, en op vrijdagavond is de volgende keer maandag. Een feestdag met "Vandaag behandelen als zondag" geldt dan ook als vrije dag.

### Uitzonderingsdagen

<img src="bilder/nl/exceptions.png" alt="Onderdeel Uitzonderingsdagen met één voorgestelde dag" width="320">

- **Uitzonderingsdag:** Is de hele dag anders, bijv. omdat iemand ziek is, markeer hem dan als uitzonderingsdag. Hij wordt dan voor **geen enkele** gebeurtenis geleerd. Dat kan in de app-instellingen, in de widget "Uitzonderingsdag" of via een flow. Je kiest of de triggers vandaag doorgaan of niet.
- **Opvallende dagen:** Wijken op een dag minstens twee gebeurtenissen af, dan stelt de app die dag voor. **Niet meetellen** maakt er achteraf een uitzonderingsdag van, **Klopt zo** verbergt het voorstel. Zonder jou gebeurt er niets.
- **Achteraf voor één gebeurtenis:** Onder "Verloop van de laatste 8 weken" haal je elke dag er met **niet meetellen** uit en zet je hem met **weer meetellen** terug ([hoofdstuk 10](#10-instellingenpagina-van-de-app)).

[↑ Naar inhoud](#inhoud)

## 10. Instellingenpagina van de app

Je opent hem via **Meer → Apps → Dagritme → Instellingen**. Hij heeft drie niveaus: overzicht, gebeurtenis en subpagina’s. De afbeeldingen tonen voorbeeldgegevens.

### Overzicht

<img src="bilder/nl/settings-overview.png" alt="Overzicht met gebeurtenissen, modus, uitzonderingsdagen en logboek" width="320">

- **Gebeurtenissen:** per gebeurtenis een kaart met verwachte tijd, aftelling en zekerheid, "klaar" of de leervoortgang. Tik erop om de pagina van de gebeurtenis te openen.
- **Modus** en **Uitzonderingsdagen:** zie [hoofdstuk 9](#9-vakantie-vrije-dagen-en-uitzonderingen).
- **Logboek:** schrijft details naar het app-logboek, alleen voor foutopsporing. Standaard uit.
- **"?"** rechtsboven opent de **Help** met elf uitklapbare hoofdstukken.

### Pagina van een gebeurtenis

<img src="bilder/nl/settings-event.png" alt="Pagina van de gebeurtenis Aankomst met volgende gebeurtenis, week en verloop voor maandag" width="320">

- **Volgende gebeurtenis:** tijd, vandaag of morgen, aftelling, zekerheid en status
- **Voorspelling per weekdag:** één balk per dag. De hoogte toont de zekerheid, erboven staat de verwachte tijd. Grijze stompjes betekenen: geen voorspelling ("···" leert nog, "–" geen patroon, "vrij" op uitgezette dagen).
- **Verloop voor [weekdag]:** de laatste gelijke weekdagen als punten. De streep is de verwachte tijd, het vlak de marge, een ring een uitschieter.
- **Instellingen:** zie [hoofdstuk 6](#6-instellingen-van-een-gebeurtenis)
- **Geleerde gegevens wissen:** wist meldingen en het geleerde, de gebeurtenis blijft.
- **Gebeurtenis verwijderen:** verwijdert de gebeurtenis met alle gegevens. Flows met deze gebeurtenis melden daarna "Gebeurtenis niet gevonden".

### Subpagina’s

<img src="bilder/nl/settings-history.png" alt="Verloop van de laatste 8 weken in donkere modus, per dag met beoordeling" width="320">

- **Voorspelling per weekdag:** tijd, zekerheid, treffers en opmerking per weekdag
- **Verloop van de laatste 8 weken:** één regel per dag met de werkelijke tijd, de voorspelling van toen, de afwijking en de beoordeling
- **Laatste meldingen:** de laatste 30 meldingen met tijd

Licht en donker volgen je telefoon. Op de iPhone blijft in de donkere modus onderaan een witte strook. Die hoort bij de Homey-app.

### Beoordeling in het verloop

Voor elke dag staat er welke rol hij speelt in de huidige voorspelling voor zijn weekdag:

| Beoordeling | Betekenis |
|---|---|
| ✓ meegeteld | telt mee en ligt binnen de marge rond de voorspelling |
| ⚠ uitschieter (geel) | telt mee, maar ligt verder weg. Verschuift de mediaan nauwelijks, maar verlaagt de zekerheid. |
| ✗ geen gebeurtenis | telt mee, de gebeurtenis vond die dag niet plaats. Verlaagt de zekerheid. |
| · te oud | hoort niet meer bij de laatste gelijke weekdagen |
| ⊘ niet meegeteld (grijs) | overgeslagen, gepauzeerd, vakantie, uitzonderingsdag, "als andere weekdag" of door jou eruit gehaald |
| · vandaag | de dag loopt nog |

Op de subpagina "Verloop van de laatste 8 weken" staat bij elke dag **niet meetellen**. Daarmee haal je hem helemaal uit de statistiek, bijv. een dag met een doktersafspraak. In plaats daarvan komt de eerstvolgende oudere gelijke weekdag. Met **weer meetellen** haal je hem terug; dat kan ook voor dagen waarop je "vandaag overslaan" hebt gebruikt. Pauze en vakantie kun je alleen via de pauze of de aankomst beëindigen, een uitzonderingsdag hef je in het overzicht op met **weer meetellen**.

### Status van een gebeurtenis

- *Wacht op de eerste melding*
- *Leert nog (2 van 3)*
- *Voorlopig: werkdagen samen* of *weekend samen*
- *Voorspelling actief*
- *Te onzeker voor triggers*
- *Geen vast patroon*
- *Vandaag geen voorspelling (vrije dag)*
- *Vandaag overgeslagen*, *Gepauzeerd t/m …*, *Gepauzeerd tot hervatting*, *Vakantie herkend*, *Uitzonderingsdag, vandaag geen triggers*, *Vandaag uitgebleven*

Geldt vandaag een andere weekdag, dan staat er bijv. "· als zondag" achter.

[↑ Naar inhoud](#inhoud)

## 11. Widgets voor het dashboard

Er zijn vier widgets. Drie daarvan tonen alleen iets, de widget "Uitzonderingsdag" heeft knoppen.

1. Voeg in het dashboard van de Homey-app een widget toe en kies bij de apps **Dagritme**.
2. Kies een van de widgets. Kies bij "Gebeurtenis" en "Gebeurtenistegel" de gebeurtenis in de widget-instellingen. Zonder keuze tonen ze de eerste gebeurtenis uit de app-instellingen.

De afbeeldingen tonen voorbeeldgegevens.

### Routines vandaag

Alle gebeurtenissen met verwachte tijd, aftelling en zekerheid. De volgorde stel je in: op verwachte tijd of zoals in de app-instellingen.

<img src="bilder/nl/widget-overview.png" alt="Widget Routines vandaag met vier gebeurtenissen" width="320">

### Gebeurtenis

Eén gebeurtenis groot, met zekerheid in % en de voorspelling voor elke weekdag. In de leerfase toont hij de voortgang.

<img src="bilder/nl/widget-event.png" alt="Widget Gebeurtenis: Aankomst om 17:20 met voorspelling voor de week" width="320">

<img src="bilder/nl/widget-event-learning.png" alt="Widget Gebeurtenis in de leerfase: 0 van 3 dagen" width="320">

### Gebeurtenistegel

Eén gebeurtenis klein.

<img src="bilder/nl/widget-tile.png" alt="Twee gebeurtenistegels: Aankomst en Opstaan" width="320">

### Uitzonderingsdag

Toont of het vandaag een normale dag of een uitzonderingsdag is, plus voorgestelde opvallende dagen. Met de knoppen markeer je een dag en maak je dat weer ongedaan. In de widget-instellingen kies je of de triggers op een uitzonderingsdag doorgaan of voor de rest van de dag stoppen.

<img src="bilder/nl/widget-exception.png" alt="Widget Uitzonderingsdag met één voorgestelde dag" width="320">

### Wat de weergaven betekenen

| Weergave | Betekenis |
|---|---|
| **17:20**, "over 2 u 42 min" | verwachte tijd vandaag en de tijd tot dan. Is het zover, dan staat er "nu verwacht". |
| Balk | Zekerheid. Geel betekent: onder de minimale zekerheid, de triggers gaan dan niet af. |
| groen vinkje met tijd | vandaag al gebeurd, daaronder de verwachte tijd en "morgen …" |
| doorgestreepte tijd | vandaag uitgebleven |
| ● **leert**, "maandag: 1 van 3 dagen" | leerfase: zoveel van de benodigde treffers heeft de weekdag van vandaag al |
| "Eerste voorspelling op z’n vroegst do 1-10" | de vroegste dag met een voorspelling als de gebeurtenis vanaf vandaag elke dag plaatsvindt |
| grijs, "rust vandaag" | pauze of vakantie, de reden staat bovenaan in de widget. Bij "vandaag overgeslagen" staat het direct bij de gebeurtenis. |
| "Elke dag als zaterdag sinds 12-10" of "Pauze sinds …" | de lopende modus, bovenaan in "Routines vandaag" (vanaf versie 2.1.0, [hoofdstuk 9](#9-vakantie-vrije-dagen-en-uitzonderingen)) |
| "voorlopig" | de voorspelling komt van de werkdagen of het weekend samen |
| grijs, "Vandaag geen voorspelling (vrije dag) · ma 17:00" | de dag is bij de gebeurtenis uitgezet, daarachter de volgende keer. In de week staat "vrij". |
| "Wacht op de eerste melding" | voor de gebeurtenis kwam nog geen melding binnen |

**Symbolen:** deur voor aankomst, zon voor opstaan, maan voor naar bed, klok voor eigen gebeurtenissen. Het symbool hangt af van het sjabloon waarmee de gebeurtenis is gemaakt.

De widgets worden bij elke melding en elke minuut bijgewerkt. Licht en donker volgen het dashboard.

[↑ Naar inhoud](#inhoud)

## 12. Verhuizen van de oude app

Sinds versie 2.0 is Dagritme een nieuwe app in de App Store. De oude app heet nu **"Dagritme Legacy"** en heeft een grijs symbool. Hij blijft werken tot je bent overgestapt, maar wordt niet verder ontwikkeld. Oud en nieuw mogen tegelijk draaien.

**Dit neemt de nieuwe app vanzelf over:** gebeurtenissen met alle instellingen, alles wat is geleerd, uitzonderingsdagen, feestdagen en pauzes.

**Dit gaat niet automatisch:** Flows en widgets zet je met de hand om, want Homey laat apps die niet wijzigen.

### Zo verhuis je

1. **Oude app bijwerken.** Die heeft minstens versie 1.2.2 nodig, anders kan hij zijn gegevens niet doorgeven.
2. **Nieuwe app installeren** en de instellingen openen. Heeft hij nog geen eigen gebeurtenissen, dan haalt hij bij de eerste start alles uit de oude app. Bovenaan verschijnt het onderdeel **"Verhuizing van de oude app"** met de datum van de overname.
3. **Flows omzetten:** Vervang in elke flow de kaarten van de oude app door de kaarten met dezelfde naam van de nieuwe app, ook de tags. Voor de oude kaarten "… verwacht over … minuten" en "… is uitgebleven" gebruik je de kaart "… minuten voor / na de verwachte tijd, alleen als nog niet gebeurd".
4. **Widgets vervangen:** Voeg op het dashboard de widgets van de nieuwe app toe en verwijder de oude.
5. **Laatste stand ophalen:** Zolang je flows nog aan de oude app melden, leert alleen die verder. Tik na het omzetten één keer op **Opnieuw overnemen**. Dat vervangt alle gebeurtenissen van de nieuwe app door die van de oude. Een lopende modus "Dagen vanaf vandaag behandelen als …", een pauze zonder einde en je keuze voor het leren houdt de nieuwe app (vanaf versie 2.1.0).
6. **Oude app verwijderen.**

<img src="bilder/nl/move.png" alt="Onderdeel Verhuizing van de oude app in de app-instellingen" width="320">

> ⚠️ Heb je in de nieuwe app al eigen gebeurtenissen gemaakt, dan neemt hij niets vanzelf over. Tik dan op **Gegevens overnemen**. Je nieuwe gebeurtenissen worden daarbij vervangen.

### Als je bij de oude app blijft

De oude app (versie 1.2.3) leert en rekent hetzelfde, het grootste deel van deze handleiding geldt dus ook daarvoor. Dit is er alleen in de nieuwe app:

- alles met de toevoeging "vanaf versie 2.1.0": de schakelaars "Vakantie" en "Vrij thuis", pauze zonder einde, "Dagen vanaf vandaag behandelen als …" en de triggers voor vakantie
- **Oplossingen uit 2.0.3:** In de oude app kan "Voorspelling voor … vandaag overslaan" in de leerfase of bij een tweede keer ook de volgende dag treffen. Na een late aankomst blijft daar ook "Vandaag uitgebleven" staan.

[↑ Naar inhoud](#inhoud)

## 13. Veelgestelde vragen

Tik op een vraag om het antwoord te zien.

<details>
<summary><b>Na een paar dagen is er nog geen voorspelling</b></summary>

Voor de werkdagen samen heeft de app 3 treffers nodig, voor elke afzonderlijke weekdag ongeveer 3 weken. Controleer onder "Laatste meldingen" of de meldingen binnenkomen.

</details>

<details>
<summary><b>Op de kaart staat "Nog geen gebeurtenis"</b></summary>

Voeg eerst een gebeurtenis toe in de instellingen van de app.

</details>

<details>
<summary><b>Bij "Toestand melden" ontbreekt mijn gebeurtenis</b></summary>

Die is als moment gemaakt. Gebruik "… melden" of voeg een gebeurtenis met toestand aan/uit toe.

</details>

<details>
<summary><b>’s Ochtends wordt een aankomst herkend, terwijl ik alleen de deur van het slot deed</b></summary>

De deur gaat ’s nachts op slot. Zet bij de gebeurtenis de rusttijd aan ([hoofdstuk 5](#5-zo-leert-de-app)).

</details>

<details>
<summary><b>Na het opstaan toont de tag "verwachte tijd" al de tijd voor morgen</b></summary>

Dat is de bedoeling: de tags gelden voor de volgende keer. Of het vandaag al is gebeurd, controleer je met "… is vandaag al gebeurd".

</details>

<details>
<summary><b>"… voor de verwachte tijd" gaat niet af</b></summary>

- De gebeurtenis is vandaag al geweest, of de toestand was op dat moment "aan". Dan gaat de kaart af zodra die naar "uit" gaat.
- De zekerheid ligt onder de minimale zekerheid (status "Te onzeker voor triggers").
- Er is een pauze, vakantie of een uitzonderingsdag zonder triggers, de gebeurtenis is vandaag overgeslagen, of de dag is uitgezet onder "Voorspelling op deze dagen". Wat er nu geldt, toont het onderdeel "Modus" (vanaf versie 2.1.0).

</details>

<details>
<summary><b>De schakelaar "Vakantie" is uit, terwijl de app vakantie heeft herkend</b></summary>

Dat is de bedoeling. De schakelaar toont alleen een pauze die je zelf hebt gestart. De herkende vakantie zie je in de widget en in de app-instellingen, en met "Vakantie automatisch herkend" kun je een flow starten (vanaf versie 2.1.0).

</details>

<details>
<summary><b>De widget "Gebeurtenis" toont een andere gebeurtenis dan ik wil</b></summary>

Kies de gebeurtenis in de widget-instellingen. Zonder keuze toont hij de eerste gebeurtenis uit de app-instellingen.

</details>

<details>
<summary><b>In de widget staat "Gebeurtenis niet gevonden"</b></summary>

De gebeurtenis is verwijderd. Kies een andere in de widget-instellingen.

</details>

<details>
<summary><b>De eerste voorspelling komt later dan de widget aangeeft</b></summary>

De widget noemt de vroegste dag als de gebeurtenis vanaf vandaag elke dag plaatsvindt. Dagen zonder melding, pauzes of vakantie schuiven die naar achteren.

</details>

<details>
<summary><b>Ik heb een gebeurtenis hernoemd, de kaart toont nog de oude naam</b></summary>

De kaart blijft werken. Kies de gebeurtenis opnieuw om de nieuwe naam te zien.

</details>

<details>
<summary><b>Eén dag past helemaal niet (uitschieter)</b></summary>

In het verloop is hij geel gemarkeerd. Hij verschuift de mediaan nauwelijks, maar verlaagt de zekerheid. Was de dag een uitzondering, haal hem er dan uit met "niet meetellen".

</details>

<details>
<summary><b>Ik wil ook bij het weggaan een flow starten</b></summary>

Gebruik de trigger "Toestand van … gemeld" en controleer in de flow de tag "Toestand is aan". "… herkend" gaat alleen af bij de aankomst.

</details>

<details>
<summary><b>"Werk eerst de oude app bij naar versie 1.2.2 of nieuwer."</b></summary>

De oude app is te oud voor de verhuizing. Werk hem bij in de Homey-app en open de instellingen van de nieuwe app nog een keer.

</details>

<details>
<summary><b>"De oude app reageert niet. Draait hij?"</b></summary>

De oude app is geïnstalleerd, maar gestopt of net aan het starten. Start hem en tik op "Gegevens overnemen".

</details>

<details>
<summary><b>"De oude app heeft geen gebeurtenissen, er valt niets over te nemen."</b></summary>

In de oude app is geen gebeurtenis gemaakt. Voeg je gebeurtenissen direct toe in de nieuwe app ([hoofdstuk 3](#3-gebeurtenis-toevoegen)).

</details>

<details>
<summary><b>Wat gebeurt er bij de overgang naar zomer- of wintertijd?</b></summary>

Niets bijzonders. De app rekent in lokale tijd, 17:00 blijft 17:00.

</details>

<details>
<summary><b>Welke gegevens slaat de app op?</b></summary>

De tijden van je meldingen van de laatste 90 dagen en je uitzonderingen, lokaal op Homey. De app stuurt niets naar een cloud.

</details>

### Hulp krijgen

Vraag het op het Homey-forum: [Duits](https://community.homey.app/t/161783) of [Engels](https://community.homey.app/t/161782).

Bij een fout helpt een diagnoserapport:

1. Zet helemaal onderaan in de app-instellingen **Logboek inschakelen** aan en wacht tot de fout opnieuw optreedt.
2. Open in de Homey-app **Meer → Apps → Dagritme** en stuur een **diagnoserapport**.
3. Zet het getoonde logboek-ID op het forum.

[↑ Naar inhoud](#inhoud)

## 14. Nieuw in de laatste versies

- **2.1.0** (testversie): Vakantie en vrije dagen zonder dagelijkse flow, met pauze zonder einde, "Dagen vanaf vandaag behandelen als …" en de schakelaars "Vakantie" en "Vrij thuis". Nieuwe triggers "Vakantie automatisch herkend" en "Vakantie beëindigd". Instellingen en widget tonen de modus en sinds wanneer die geldt ([hoofdstuk 9](#9-vakantie-vrije-dagen-en-uitzonderingen)).
- **2.0.3:** "Voorspelling voor … vandaag overslaan" treft altijd de juiste dag. "Gegevens overnemen" wist je gebeurtenissen niet meer als de oude app er geen heeft. Na een late aankomst klopt de status weer.
- **2.0.1:** "Alle voorspellingen … dagen pauzeren" accepteert meer dan 60 dagen.
- **2.0.0:** Nieuwe app in de App Store met verhuizing van de oude ([hoofdstuk 12](#12-verhuizen-van-de-oude-app)).

[↑ Naar inhoud](#inhoud)

[‹ Alle handleidingen](../README.nl.md)
