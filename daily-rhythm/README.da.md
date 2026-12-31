<!-- Diese Seite wird automatisch übernommen, bitte nicht hier ändern. -->

[‹ Alle vejledninger](../README.da.md)

# Døgnrytme til Homey – Vejledning

🌐 [Deutsch](README.md) · [English](README.en.md) · [Nederlands](README.nl.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Svenska](README.sv.md) · [Norsk](README.no.md) · **Dansk**

<img src="bilder/icon-app.png" alt="Appikonet for Døgnrytme: søjler og ur på orange" width="96">

**Version 2.1.0** · December 2026 · [Appen i Homey App Store](https://homey.app/a/com.andresensoft.dailyrhythm/) · [Spørgsmål i forummet](https://community.homey.app/t/161782)

**Døgnrytme** lærer, hvornår noget sker hjemme hos dig hver dag, for eksempel hvornår du kommer hjem eller står op, og starter dine Flows i god tid før.

> ℹ️ I App Store ligger version 2.0.3. Alt med tilføjelsen **»fra version 2.1.0«** er allerede i [testversionen](https://homey.app/a/com.andresensoft.dailyrhythm/test/) og kommer senere i butikken.

> 🔁 **Bruger du stadig den gamle app »Døgnrytme Legacy«** (gråt ikon)? Den nye henter dine hændelser og alt, hvad der er lært. Hvordan du gør, står i [kapitel 12](#12-flytning-fra-den-gamle-app).

## Indhold

1. [Hvad appen er til](#1-hvad-appen-er-til)
2. [Installation](#2-installation)
3. [Tilføje en hændelse](#3-tilføje-en-hændelse)
4. [Melde hændelser](#4-melde-hændelser)
5. [Sådan lærer appen](#5-sådan-lærer-appen)
6. [Indstillinger for en hændelse](#6-indstillinger-for-en-hændelse)
7. [Flow-kort](#7-flow-kort)
8. [Eksempler](#8-eksempler)
9. [Ferie, fridage og undtagelser](#9-ferie-fridage-og-undtagelser)
10. [Appens indstillingsside](#10-appens-indstillingsside)
11. [Widgets til dashboardet](#11-widgets-til-dashboardet)
12. [Flytning fra den gamle app](#12-flytning-fra-den-gamle-app)
13. [Ofte stillede spørgsmål](#13-ofte-stillede-spørgsmål)
14. [Nyt i de seneste versioner](#14-nyt-i-de-seneste-versioner)

**Hurtig hjælp:** [Tilføje en hændelse](#3-tilføje-en-hændelse) · [Forvarme](#8-eksempler) · [Ferie og fridage](#9-ferie-fridage-og-undtagelser) · [Flytte fra den gamle app](#12-flytning-fra-den-gamle-app) · [Ofte stillede spørgsmål](#13-ofte-stillede-spørgsmål)

Tryk på billederne for at se dem større.

## 1. Hvad appen er til

Meget sker hver dag på omtrent samme tid: Du kommer hjem, står op, går i seng. Døgnrytme lærer, hvornår sådanne hændelser normalt sker på hver ugedag, og starter dine Flows i god tid før. Udebliver en hændelse, kan appen også starte et Flow for det.

Eksempler:

- **Ankomst:** Gulvvarmen begynder at forvarme to timer før.
- **Stå op:** Det varme vand eller håndklædetørreren er klar til tiden.
- **Sengetid:** Lyset dæmpes, soveværelset luftes ud.

Appen styrer ikke selv nogen enheder. Den giver kun prognosen. Hvad der skal ske, bestemmer du i dine Flows. På dashboardet viser widgets, hvad der venter i dag ([kapitel 11](#11-widgets-til-dashboardet)). Alle data bliver på din Homey.

[↑ Til indholdet](#indhold)

## 2. Installation

Du skal bruge en **Homey Pro** med Homey 12.4.5 eller nyere.

1. Åbn siden i Homey App Store: https://homey.app/a/com.andresensoft.dailyrhythm/
2. Tryk på **Installer**, og vælg din Homey.

Ved installationen viser Homey en tilladelse til den gamle app Døgnrytme. Med den henter den nye app dine data ved flytningen. Mere må den ikke.

Du behøver ingen enhed. Fra version 2.1.0 kan du tilføje to kontakter til ferie og fridage, hvis du vil ([kapitel 9](#9-ferie-fridage-og-undtagelser)).

Appen findes på tysk, engelsk, hollandsk, fransk, italiensk, spansk, svensk, norsk og dansk. Den bruger sproget på din Homey og engelsk ved andre sprog.

[↑ Til indholdet](#indhold)

## 3. Tilføje en hændelse

1. Åbn **Mere → Apps → Døgnrytme → Indstillinger** i Homey-appen, og tryk på **Tilføj hændelse**.
2. Vælg en **skabelon** (se nedenfor).
3. Skriv et **navn**, f.eks. »Ankomst« eller »Ankomst Alex«, og tryk på **Opret**.

Du kan tilføje så mange hændelser, du vil, f.eks. én pr. person.

| Skabelon | Forudindstilling |
|---|---|
| **Ankomst** | Tilstand: til = hjemme, fra = væk. Langt »fra« gælder som ferie. |
| **Stå op** | Tidspunkt: første melding mellem 04:00 og 12:00 |
| **Sengetid** | Tidspunkt: sidste melding mellem 19:00 og 04:00 |
| **Egen hændelse som tidspunkt** | første melding den dag |
| **Egen hændelse med tilstand til/fra** | som Ankomst, men uden ferie |

Forskellen på tilstand og tidspunkt står i [kapitel 4](#4-melde-hændelser).

[↑ Til indholdet](#indhold)

## 4. Melde hændelser

Appen ved kun det, du melder til den. Der er en Flow-handling til hver slags hændelse:

### Tilstand til/fra

Handlingen hedder **Meld tilstand for …: til / fra**. Eksempel Ankomst:

| Når … | Så … |
|---|---|
| Hoveddøren er låst op | Meld tilstand for Ankomst: **til** |
| Hoveddøren er låst | Meld tilstand for Ankomst: **fra** |

Hændelsen sker, når tilstanden efter en mindste fra-tid (standard 2 timer »fra«) skifter til »til« og forbliver sådan mindst i bekræftelsestiden (standard 5 minutter). At låse op et øjeblik, når du går, og korte ærinder tæller altså ikke.

### Tidspunkt

Handlingen hedder **Meld …**. Eksempel Stå op:

| Når … | Så … |
|---|---|
| Soveværelseslampen er tændt | Meld Stå op |

Hver dag tæller den **første** eller den **sidste** melding i tidsvinduet. Meldinger med mindre end 10 minutters mellemrum tæller som én. En bevægelsessensor, der melder hele tiden, er altså ikke noget problem.

> 💡 Jo mere pålidelig meldingen er, desto bedre bliver prognosen. Dørlås, lyskontakt eller bevægelsessensor egner sig godt.

[↑ Til indholdet](#indhold)

## 5. Sådan lærer appen

- **Prognose:** Appen tager de 4 seneste ens ugedage, f.eks. de 4 seneste mandage, og beregner medianen. En enkelt afviger flytter den næsten ikke.
- **Lignende ugedage:** Ligger den sædvanlige tid for andre ugedage inden for samme tolerance, tæller de dage halvt med, f.eks. tir–fre for mandag. En enkelt usædvanlig dag vejer så mindre. I ugetabellen står der så f.eks. »med tir, ons«. Ugedage med egen tid, som weekenden, holdes adskilt. Du kan slå det fra under »Avanceret« ([kapitel 6](#6-indstillinger-for-en-hændelse)).
- **Sikkerhed:** andelen af disse dage, hvor hændelsen skete inden for ±30 minutter fra den forventede tid. Dage uden hændelsen (f.eks. hjemmearbejde ved »Ankomst«) tæller imod.
- **Læringsfase:** En ugedag skal have 3 træffere for at få sin egen prognose. Indtil da bruger appen alle hverdage (man–fre) eller weekenden samlet og viser »Foreløbig«, med halv sikkerhed. Efter cirka 3 uger har hver ugedag sin egen prognose.
- **Intet fast mønster:** Sker en hændelse aldrig eller sjældent på en ugedag, giver appen ingen prognose for den dag.
- **Døgnskifte:** I statistikken begynder en dag klokken 04:00. 00:30 hører altså stadig til aftenen før.
- **Næste forekomst:** Udløserne ser altid på den næste forventede forekomst. Er hændelsen færdig eller udeblevet i dag, gælder prognosen for i morgen med det samme. Derfor virker en forudgående tid også hen over midnat og 04:00.

### Hviletid (kun ved tilstand)

Låser du også døren indefra om natten, slår du **»Fra« i hviletiden er ingen afbrydelse** til for hændelsen »Ankomst« og indstiller hviletiden (standard 22:00–06:00).

- At låse i hviletiden gælder så som nattero. At låse op om morgenen er ingen ankomst.
- Kommer du hjem i hviletiden og låser indefra med det samme, tæller det som ankomst.
- Går du tidligt hjemmefra, f.eks. 05:30, viser appen først »nattero«. Varer »fra« indtil 3 timer efter hviletidens slutning, tæller det bagefter som, at du gik.

[↑ Til indholdet](#indhold)

## 6. Indstillinger for en hændelse

Tryk på en hændelse på appens indstillingsside, gå ned til **Indstillinger**, ret værdierne, og tryk på **Gem**. Ændringer virker også bagud i tiden: Appen vurderer alle gemte meldinger på ny.

**For alle hændelser**

- **Prognose på disse dage** (standard: alle dage): knapperne man til søn. Fravalgte dage har hverken prognose eller udløsere, men appen lærer videre. Mindst én dag skal være valgt.
- **Mindste sikkerhed for udløsere** (50 %): Under den starter udløseren »før / efter forventet tid« ikke.

**Kun ved tilstand til/fra**

- **Bekræftelsestid** (5 min): så længe skal »til« vare.
- **Mindste fra-tid** (2 h): så længe skal det have været »fra« inden.

**Kun ved tidspunkt**

- **Tidsvindue fra / til** (afhænger af skabelonen): Kun meldinger inden for det tæller. 04:00 til 04:00 er hele dagen.
- **Hvilken melding tæller** (første eller sidste): den første f.eks. til at stå op, den sidste til sengetid.

### Avanceret

Felter, du sjældnere skal bruge, er foldet sammen. Ved siden af »Avanceret« ser du »standard« eller »ændret (n)«, og med en knap sætter du dem tilbage til skabelonens værdier.

- **Brugte ens ugedage** (4): 3 til 8, se [kapitel 5](#5-sådan-lærer-appen).
- **Mindste antal træffere** (3): fra hvornår en ugedag får sin egen prognose.
- **Tolerance** (30 min): ± omkring den forventede tid. Så længe gælder en »før«-udløser stadig som rettidig.
- **Medtag lignende ugedage** (til): se [kapitel 5](#5-sådan-lærer-appen).

Kun ved tilstand:

- **»Fra« i hviletiden er ingen afbrydelse** (fra) og **Hviletid fra / til** (22:00 / 06:00): se [kapitel 5](#5-sådan-lærer-appen).
- **Langt »fra« er ferie for alle hændelser** (til for Ankomst) og **Ferie efter** (36 h): se [kapitel 9](#9-ferie-fridage-og-undtagelser).

[↑ Til indholdet](#indhold)

## 7. Flow-kort

På alle kort med »…« vælger du hændelsen på listen.

### Når …

- **…: … minutter før / efter forventet tid, kun hvis det ikke er sket endnu / altid:**
  - Starter én gang pr. forekomst med denne afstand til den forventede tid, 0 til 1440 minutter, også hen over midnat og 04:00.
  - **før + kun hvis det ikke er sket endnu:** den forudgående tid, f.eks. til at forvarme. Ved hændelser med tilstand kun, så længe tilstanden er »fra«. Var du stadig hjemme på det tidspunkt og går senere, starter kortet, når du går.
  - **efter + kun hvis det ikke er sket endnu:** »er ikke sket indtil da«, f.eks. for at stoppe forvarmningen, hvis du ikke er hjemme 45 minutter efter den sædvanlige tid.
  - **efter + altid:** X minutter efter den forventede tid, uanset om hændelsen er sket eller ej.
  - Kortet starter ikke under hændelsens mindste sikkerhed, ved pause, ferie, »sæt ud i dag« eller på en undtagelsesdag uden udløsere.
  - Tidspunkter, der blev overset (f.eks. efter en genstart), indhenter kortet: »før« indtil tolerancens slutning, »efter« højst 60 minutter for sent.
  - Tags: forventet tid, sikkerhed, typisk afvigelse, allerede sket (ja/nej).
- **… registreret:** Appen har talt hændelsen. Tags: tid, afvigelse fra prognosen i minutter.
- **Tilstand for … meldt:** starter ved hver melding »til« eller »fra«, med det samme og også når tilstanden ikke har ændret sig. I modsætning til »… registreret« altså også, når du går. Tags: tilstand (til/fra), »Tilstanden er til« (ja/nej), tid. Kun til hændelser med tilstand.
- **Ny prognose for …:** når prognosen for næste forekomst ændrer sig: klokken 04:00, ved nye data og lige efter at hændelsen i dag er færdig eller udeblevet (så for i morgen).
- **Ferie registreret automatisk** (fra version 2.1.0): når en ankomst har været »fra« længere end indstillet under »Ferie efter«, og alle prognoser derfor hviler. Starter ikke ved en pause via Flow eller kontakt. Tag: »Siden«, begyndelsen på fraværet.
- **Ferie afsluttet** (fra version 2.1.0): når den registrerede ferie er slut efter den bekræftede ankomst. Tag: »Siden«.

### Og …

- **… er (ikke) forventet inden for … minutter:** sandt, så længe næste forekomst ikke er sket endnu og er højst så mange minutter væk, også hen over 04:00.
- **… er / er ikke sket i dag**
- **Sikkerheden for … er mindst / er under … %:** sikkerheden for næste forekomst, samme værdi som i tagget »Sikkerhed«.
- **Prognoser er (ikke) sat på pause:** sat på pause af et Flow eller på grund af ferie.
- **I dag er (ikke) en undtagelsesdag**
- **Dage behandles (ikke) som …** (fra version 2.1.0): sandt, så længe »Behandl dage fra i dag som …« gælder med denne ugedag. »Behandl i dag som …« for en enkelt dag tæller ikke.

### Så …

- **Meld …** (til tidspunkter)
- **Meld tilstand for …: til / fra** (til tilstande)
- **Sæt prognosen for … ud i dag:** ingen udløsere for næste forekomst, dagen læres ikke. Er hændelsen allerede sket i dag, gælder det i morgen.
- **Behandl i dag som …:** til helligdage, gælder alle hændelser. Mellem 00:00 og 04:00 gælder det den nye kalenderdag. Med den rigtige ugedag ophæver du det igen.
- **Markér i dag som …:** undtagelsesdag, hvor udløserne fortsætter, undtagelsesdag uden flere udløsere eller normal dag ([kapitel 9](#9-ferie-fridage-og-undtagelser)). Mellem 00:00 og 04:00 gælder det den nye kalenderdag.
- **Sæt alle prognoser på pause i … dage:** fra i dag, f.eks. før en ferie. Efter mere end 90 dages pause begynder indlæringen forfra, fordi appen kun gemmer meldinger i 90 dage.
- **Sæt alle prognoser på pause indtil videre** (fra version 2.1.0): fra i dag, uden slutdato, indtil »Afslut pause«.
- **Behandl dage fra i dag som …** (fra version 2.1.0): Hver dag gælder for alle hændelser som den valgte ugedag, f.eks. til fridage derhjemme ([kapitel 9](#9-ferie-fridage-og-undtagelser)).
- **Gendan normale ugedage** (fra version 2.1.0): afslutter »Behandl dage fra i dag som …« og ophæver også »Behandl i dag som …«.
- **Afslut pause:** afslutter pausen og ophæver »sæt ud i dag« for alle hændelser.

### Tags til alle Flows

Til hver hændelse er der tre globale tags: »Ankomst: forventet tid«, »Ankomst: sikkerhed« og »Ankomst: næste dag« (ugedag), altid med hændelsens navn. De gælder **næste** forekomst, altså allerede i morgen, når du er stået op. Du kan bruge dem i alle Flows, f.eks. i en notifikation.

[↑ Til indholdet](#indhold)

## 8. Eksempler

### Forvarme før din ankomst

Opret en logikvariabel **Forvarme** (ja/nej) og disse Flows:

| Når … | Så … |
|---|---|
| Ankomst: **120** minutter **før** forventet tid, kun hvis det ikke er sket endnu | Forvarme = ja |
| Ankomst: **45** minutter **efter** forventet tid, kun hvis det ikke er sket endnu | Forvarme = nej |
| Hoveddøren er låst op | Forvarme = nej |

I dine varme-Flows behandler du »Forvarme = ja« som »der er nogen hjemme«. Når du kommer hjem, tager den normale tilstedeværelse over.

### Flere idéer

- *Stå op: 120 minutter før forventet tid* → gulvvarmen på badeværelset til (når du står op 05:00, altså 03:00).
- *Stå op: 60 minutter efter forventet tid, altid* → sænk varmen på badeværelset igen.
- *Sengetid: 15 minutter før forventet tid* → dæmp lyset i stuen.
- *Ankomst: 30 minutter efter forventet tid, kun hvis det ikke er sket endnu* → notifikation »Senere i dag?«.

> 💡 De første uger er det nok at kigge med. På indstillingssiden ser du, hvor godt prognosen passer til dine vaner.

[↑ Til indholdet](#indhold)

## 9. Ferie, fridage og undtagelser

**Hvad passer til din situation?**

| Situation | Hvad du bruger |
|---|---|
| Du er på rejse | ingenting, med en hændelse »Ankomst« registrerer appen det selv, eller kontakten **Ferie** |
| Du har fri og er hjemme | kontakten **Fri derhjemme** |
| I dag er en helligdag | **Behandl i dag som søndag** |
| En enkelt hændelse passer ikke i dag, f.eks. hjemmearbejde | **Sæt prognosen for … ud i dag** |
| Hele dagen er anderledes, f.eks. fordi nogen er syg | **Undtagelsesdag** |
| En hændelse findes kun på bestemte ugedage | **Prognose på disse dage** |

### Ferie

**Automatisk:** Ved hændelser med »Langt »fra« er ferie for alle hændelser« (skabelonen Ankomst) registrerer appen selv ferie, så snart tilstanden har været »fra« i mere end 36 timer. Så hviler alle prognoser, og disse dage læres ikke for nogen hændelse. Med næste ankomst er ferien slut.

**Sæt selv på pause:** Vil du have ro allerede fra afrejsen, er der tre måder. Dage på pause udløser ingenting og læres normalt ikke.

- Slå kontakten **Ferie** til (fra version 2.1.0, se nedenfor)
- Kortet **Sæt alle prognoser på pause indtil videre** (fra version 2.1.0), afsluttes med **Afslut pause**
- Kortet **Sæt alle prognoser på pause i … dage**, slutter af sig selv

### Fridage derhjemme

Fra version 2.1.0 gør **Behandl dage fra i dag som lørdag** hver dag til en lørdag, uden et dagligt Flow. Det gælder alle hændelser, og udløserne fortsætter med lørdagens tider. **Gendan normale ugedage** afslutter det. Endnu nemmere er kontakten **Fri derhjemme**.

Har du fravalgt lørdag for en hændelse under »Prognose på disse dage«, udløser den ingenting i denne periode.

### To kontakter: »Ferie« og »Fri derhjemme« (fra version 2.1.0)

<img src="bilder/device-vacation.png" alt="Enheden Ferie: kontakt med kuffert" width="110"> <img src="bilder/device-home.png" alt="Enheden Fri derhjemme: kontakt med hus og kop" width="110">

Appen har to enheder, som du trykker på som enhver anden kontakt, lægger på dashboardet eller styrer i Flows. Sådan tilføjer du dem: **Enheder → + → Døgnrytme**, derefter **Kontakt Ferie** eller **Kontakt Fri derhjemme**.

- **Ferie:** til = pause uden slutdato, fra = afslut pausen.
- **Fri derhjemme:** til = hver dag som lørdag, fra = normale ugedage. En anden ugedag vælger du i enhedens indstillinger under **Behandl dage som**.

Kontakterne viser altid den virkelige stilling, også når et Flow har ændret den. Automatisk registreret ferie vises ikke på kontakten »Ferie«, for det er ingen pause.

### Modus: Hvad gælder lige nu? (fra version 2.1.0)

<img src="bilder/da/mode.png" alt="Afsnittet Modus: hver dag som lørdag, med de to valg for indlæring" width="320">

Afsnittet **Modus** i appens indstillinger og widgetten »Rutiner i dag« viser, hvad der gælder lige nu, og siden hvornår, f.eks. »Hver dag som lørdag siden 12.10.«.

<img src="bilder/da/widget-mode.png" alt="Widgetten Rutiner i dag med linjen Hver dag som lørdag siden 12.10." width="320">

Der bestemmer du også, om appen skal lære videre i den tid. Begge er slået fra i starten:

- **Lær dage »behandles som …«:** Til betyder, at fridagene tæller for den valgte ugedag.
- **Lær dage på pause:** Til betyder, at intet udløses, men meldingerne tæller stadig. Lad det være slået fra, hvis du er på rejse i pausen.

> ⚠️ **Mere end 90 dage:** Appen gemmer meldinger i 90 dage. Varer en pause længere, begynder indlæringen forfra bagefter. Det samme gælder »Behandl dage fra i dag som …« uden indlæring. Fra dag 30 viser afsnittet »Modus« datoen.

### Helligdage

På en helligdag starter du **Behandl i dag som søndag**, f.eks. med en kalenderapp. Det gælder alle hændelser og kun i dag.

### En enkelt hændelse passer ikke

- **Kun i dag:** **Sæt prognosen for … ud i dag**, f.eks. ankomsten ved hjemmearbejde. Dagen forstyrrer så ikke hændelsens statistik.
- **Faste fridage:** Har du f.eks. kun brug for ankomsten på hverdage, vælger du kun man til fre for hændelsen under **Prognose på disse dage**. Så udløses intet i weekenden, og fredag aften er næste forekomst mandag. En helligdag med »Behandl i dag som søndag« gælder så også som fridag.

### Undtagelsesdage

<img src="bilder/da/exceptions.png" alt="Afsnittet Undtagelsesdage med én foreslået dag" width="320">

- **Undtagelsesdag:** Er hele dagen anderledes, f.eks. fordi nogen er syg, markerer du den som undtagelsesdag. Den læres så ikke for **nogen** hændelse. Det gør du i appens indstillinger, i widgetten »Undtagelsesdag« eller med et Flow. Du vælger, om udløserne skal fortsætte i dag eller ej.
- **Usædvanlige dage:** Afviger mindst to hændelser på en dag, foreslår appen den. **Tæl ikke** gør den til en undtagelsesdag bagefter, **Det passer** skjuler forslaget. Uden dig sker der ingenting.
- **Bagefter for en enkelt hændelse:** Under »Historik for de seneste 8 uger« tager du en dag ud med **tæl ikke** og henter den tilbage med **tæl igen** ([kapitel 10](#10-appens-indstillingsside)).

[↑ Til indholdet](#indhold)

## 10. Appens indstillingsside

Du åbner den via **Mere → Apps → Døgnrytme → Indstillinger**. Den har tre niveauer: oversigt, hændelse og undersider. Billederne viser eksempeldata.

### Oversigt

<img src="bilder/da/settings-overview.png" alt="Oversigt med hændelser, modus, undtagelsesdage og log" width="320">

- **Hændelser:** ét kort pr. hændelse med forventet tid, nedtælling og sikkerhed, »færdig« eller hvor langt indlæringen er nået. Tryk på det for at åbne hændelsens side.
- **Modus** og **Undtagelsesdage:** se [kapitel 9](#9-ferie-fridage-og-undtagelser).
- **Log:** skriver detaljer til appens log, kun til fejlsøgning. Slået fra som standard.
- **»?«** øverst til højre åbner **Hjælp** med elleve kapitler, du kan folde ud.

### Siden for en hændelse

<img src="bilder/da/settings-event.png" alt="Siden for hændelsen Ankomst med næste forekomst, ugen og historik for mandag" width="320">

- **Næste forekomst:** tid, i dag eller i morgen, nedtælling, sikkerhed og status
- **Prognose pr. ugedag:** én søjle pr. dag. Højden viser sikkerheden, over den står den forventede tid. Grå stumper betyder: ingen prognose (»···« lærer stadig, »–« intet mønster, »fri« på fravalgte dage).
- **Historik for [ugedag]:** de seneste ens ugedage som punkter. Stregen er den forventede tid, båndet tolerancen, en ring en afviger.
- **Indstillinger:** se [kapitel 6](#6-indstillinger-for-en-hændelse)
- **Slet lærte data:** sletter meldinger og det lærte, hændelsen bliver.
- **Slet hændelse:** fjerner hændelsen med alle data. Flows med denne hændelse viser derefter »Hændelsen blev ikke fundet«.

### Undersider

<img src="bilder/da/settings-history.png" alt="Historik for de seneste 8 uger i mørk tilstand, med vurdering pr. dag" width="320">

- **Prognose pr. ugedag:** tid, sikkerhed, træffere og bemærkning pr. ugedag
- **Historik for de seneste 8 uger:** én linje pr. dag med den virkelige tid, den daværende prognose, afvigelsen og vurderingen
- **Seneste meldinger:** de 30 seneste meldinger med tid

Lyst og mørkt følger din telefon. På iPhone bliver der i mørk tilstand en hvid stribe nederst. Den hører til Homey-appen.

### Vurdering i historikken

For hver dag ser du, hvilken rolle den har i den aktuelle prognose for sin ugedag:

| Vurdering | Betydning |
|---|---|
| ✓ talt | tæller med og ligger inden for tolerancen omkring prognosen |
| ⚠ afviger (gul) | tæller med, men ligger længere væk. Flytter næsten ikke medianen, men sænker sikkerheden. |
| ✗ ingen forekomst | tæller med, hændelsen skete ikke den dag. Sænker sikkerheden. |
| · for gammel | hører ikke længere til de seneste ens ugedage |
| ⊘ ikke talt (grå) | sat ud, på pause, ferie, undtagelsesdag, »som en anden ugedag« eller taget ud af dig |
| · i dag | dagen er ikke slut endnu |

På undersiden »Historik for de seneste 8 uger« har hver dag **tæl ikke**. Så tager du den helt ud af statistikken, f.eks. en dag med lægebesøg. I stedet kommer den nærmeste ældre ens ugedag med. Med **tæl igen** henter du den tilbage; det virker også for dage, hvor du har brugt »sæt ud i dag«. Pause og ferie ophæves kun via pausen eller ankomsten, en undtagelsesdag ophæver du i oversigten med **tæl igen**.

### Status for en hændelse

- *Venter på første melding*
- *Lærer (2 af 3)*
- *Foreløbig: hverdage samlet* eller *weekend samlet*
- *Prognose aktiv*
- *For usikker til udløsere*
- *Intet fast mønster*
- *Ingen prognose i dag (fridag)*
- *Sat ud i dag*, *Sat på pause til og med …*, *Sat på pause indtil videre*, *Ferie registreret*, *Undtagelsesdag, ingen udløsere i dag*, *Skete ikke i dag*

Gælder en anden ugedag i dag, står der f.eks. »· som søndag« bagefter.

[↑ Til indholdet](#indhold)

## 11. Widgets til dashboardet

Der er fire widgets. Tre af dem viser kun, widgetten »Undtagelsesdag« har knapper.

1. Tilføj en widget på dashboardet i Homey-appen, og vælg **Døgnrytme** blandt appsene.
2. Vælg en af widgetterne. Ved »Hændelse« og »Hændelsesfelt« vælger du hændelsen i widgettens indstillinger. Uden valg viser de den første hændelse i appens indstillinger.

Billederne viser eksempeldata.

### Rutiner i dag

Alle hændelser med forventet tid, nedtælling og sikkerhed. Du indstiller rækkefølgen: efter forventet tid eller som i appens indstillinger.

<img src="bilder/da/widget-overview.png" alt="Widgetten Rutiner i dag med fire hændelser" width="320">

### Hændelse

Én hændelse i stort, med sikkerhed i % og prognosen for hver ugedag. I læringsfasen viser den, hvor langt den er nået.

<img src="bilder/da/widget-event.png" alt="Widgetten Hændelse: Ankomst 17:20 med prognose for ugen" width="320">

<img src="bilder/da/widget-event-learning.png" alt="Widgetten Hændelse i læringsfasen: 0 af 3 dage" width="320">

### Hændelsesfelt

Én hændelse i lille format.

<img src="bilder/da/widget-tile.png" alt="To hændelsesfelter: Ankomst og Stå op" width="320">

### Undtagelsesdag

Viser, om i dag er en normal dag eller en undtagelsesdag, og foreslåede usædvanlige dage. Med knapperne markerer du en dag og ophæver det igen. I widgettens indstillinger vælger du, om udløserne skal fortsætte på en undtagelsesdag eller stoppe resten af dagen.

<img src="bilder/da/widget-exception.png" alt="Widgetten Undtagelsesdag med én foreslået dag" width="320">

### Hvad visningerne betyder

| Visning | Betydning |
|---|---|
| **17:20**, »om 2 t 42 min« | forventet tid i dag og tiden indtil da. Når tiden er inde, står der »forventet nu«. |
| Søjle | Sikkerhed. Gult betyder: under den mindste sikkerhed, så starter udløserne ikke. |
| grønt flueben med tid | allerede sket i dag, under det den forventede tid og »i morgen …« |
| overstreget tid | skete ikke i dag |
| ● **lærer**, »mandag: 1 af 3 dage« | læringsfase: så mange af de nødvendige træffere har dagens ugedag allerede |
| »Første prognose tidligst tor 1.10.« | den tidligste dag med en prognose, hvis hændelsen sker hver dag fra i dag |
| gråt, »hviler i dag« | pause eller ferie, årsagen står øverst i widgetten. Ved »sat ud i dag« står det direkte ved hændelsen. |
| »Hver dag som lørdag siden 12.10.« eller »Pause siden …« | den gældende modus, øverst i »Rutiner i dag« (fra version 2.1.0, [kapitel 9](#9-ferie-fridage-og-undtagelser)) |
| »foreløbig« | prognosen kommer fra hverdagene eller weekenden samlet |
| gråt, »Ingen prognose i dag (fridag) · man 17:00« | dagen er fravalgt for hændelsen, bagefter står næste forekomst. I ugen står der »fri«. |
| »Venter på første melding« | der er endnu ikke kommet nogen melding for hændelsen |

**Symboler:** dør til ankomst, sol til at stå op, måne til sengetid, ur til egne hændelser. Symbolet afhænger af den skabelon, hændelsen blev oprettet med.

Widgetterne opdateres ved hver melding og hvert minut. Lyst og mørkt følger dashboardet.

[↑ Til indholdet](#indhold)

## 12. Flytning fra den gamle app

Siden version 2.0 er Døgnrytme en ny app i App Store. Den gamle app hedder nu **»Døgnrytme Legacy«** og har et gråt ikon. Den virker, indtil du er skiftet, men udvikles ikke længere. Den gamle og den nye må gerne køre samtidig.

**Det henter den nye app selv:** hændelser med alle indstillinger, alt det lærte, undtagelsesdage, helligdage og pauser.

**Det sker ikke automatisk:** Flows og widgets skifter du i hånden, for Homey lader ikke apps ændre dem.

### Sådan flytter du

1. **Opdater den gamle app.** Den skal mindst have version 1.2.2, ellers kan den ikke aflevere sine data.
2. **Installer den nye app**, og åbn dens indstillinger. Har den endnu ingen egne hændelser, henter den alt fra den gamle app ved første start. Øverst vises afsnittet **»Flytning fra den gamle app«** med datoen for, hvornår dataene blev hentet.
3. **Skift dine Flows:** Erstat i hvert Flow den gamle apps kort med kortene med samme navn fra den nye app, også tags. Til de gamle kort »… forventet om … minutter« og »… skete ikke« bruger du kortet »… minutter før / efter forventet tid, kun hvis det ikke er sket endnu«.
4. **Skift widgets:** Tilføj den nye apps widgets på dashboardet, og fjern de gamle.
5. **Hent det seneste:** Så længe dine Flows stadig melder til den gamle app, er det kun den, der lærer videre. Tryk én gang på **Hent igen**, når du er skiftet. Det erstatter alle hændelser i den nye app med dem fra den gamle. Den nye app beholder en igangværende »Behandl dage fra i dag som …«, en pause uden slutning og dine valg for indlæring (fra version 2.1.0).
6. **Fjern den gamle app.**

<img src="bilder/da/move.png" alt="Afsnittet Flytning fra den gamle app i appens indstillinger" width="320">

> ⚠️ Har du allerede oprettet egne hændelser i den nye app, henter den ikke noget selv. Tryk så på **Hent data**. Dine nye hændelser bliver så erstattet.

### Hvis du bliver ved den gamle app

Den gamle app (version 1.2.3) lærer og regner på samme måde, så det meste i denne vejledning gælder også den. Dette findes kun i den nye app:

- alt med tilføjelsen »fra version 2.1.0«: kontakterne »Ferie« og »Fri derhjemme«, pause uden slutning, »Behandl dage fra i dag som …« og udløserne for ferie
- **Rettelser fra 2.0.3:** I den gamle app kan »Sæt prognosen for … ud i dag« også ramme næste dag i læringsfasen, eller når du bruger det en gang til. Efter en sen ankomst bliver »Skete ikke i dag« også stående der.

[↑ Til indholdet](#indhold)

## 13. Ofte stillede spørgsmål

Tryk på et spørgsmål for at se svaret.

<details>
<summary><b>Efter nogle dage er der stadig ingen prognose</b></summary>

Til hverdagene samlet skal appen bruge 3 træffere, til hver enkelt ugedag cirka 3 uger. Se under »Seneste meldinger«, om meldingerne kommer frem.

</details>

<details>
<summary><b>På kortet står der »Ingen hændelser endnu«</b></summary>

Tilføj først en hændelse i appens indstillinger.

</details>

<details>
<summary><b>Min hændelse mangler under »Meld tilstand«</b></summary>

Den er oprettet som tidspunkt. Brug »Meld …«, eller tilføj en hændelse med tilstand til/fra.

</details>

<details>
<summary><b>Om morgenen registreres en ankomst, selvom jeg kun låste døren op</b></summary>

Døren låses om natten. Slå hviletiden til for hændelsen ([kapitel 5](#5-sådan-lærer-appen)).

</details>

<details>
<summary><b>Når jeg er stået op, viser tagget »forventet tid« allerede tiden for i morgen</b></summary>

Det er meningen: Tags gælder næste forekomst. Om det allerede er sket i dag, tjekker du med »… er sket i dag«.

</details>

<details>
<summary><b>»… før forventet tid« starter ikke</b></summary>

- Hændelsen er allerede sket i dag, eller tilstanden var »til« på det tidspunkt. Så starter kortet, så snart den skifter til »fra«.
- Sikkerheden ligger under den mindste sikkerhed (status »For usikker til udløsere«).
- Der er pause, ferie eller en undtagelsesdag uden udløsere, hændelsen er sat ud i dag, eller dagen er fravalgt under »Prognose på disse dage«. Hvad der gælder lige nu, viser afsnittet »Modus« (fra version 2.1.0).

</details>

<details>
<summary><b>Kontakten »Ferie« er slået fra, selvom appen har registreret ferie</b></summary>

Det er meningen. Kontakten viser kun en pause, du selv har startet. Den registrerede ferie ser du i widgetten og i appens indstillinger, og med »Ferie registreret automatisk« kan du starte et Flow (fra version 2.1.0).

</details>

<details>
<summary><b>Widgetten »Hændelse« viser en anden hændelse, end jeg vil have</b></summary>

Vælg hændelsen i widgettens indstillinger. Uden valg viser den den første hændelse i appens indstillinger.

</details>

<details>
<summary><b>I widgetten står der »Hændelsen blev ikke fundet«</b></summary>

Hændelsen er slettet. Vælg en anden i widgettens indstillinger.

</details>

<details>
<summary><b>Den første prognose kommer senere, end der står i widgetten</b></summary>

Widgetten viser den tidligste dag, hvis hændelsen sker hver dag fra i dag. Dage uden melding, pauser eller ferie skubber den.

</details>

<details>
<summary><b>Jeg har omdøbt en hændelse, kortet viser stadig det gamle navn</b></summary>

Kortet virker stadig. Vælg hændelsen igen for at se det nye navn.

</details>

<details>
<summary><b>En enkelt dag passer slet ikke (afviger)</b></summary>

I historikken er den markeret med gult. Den flytter næsten ikke medianen, men sænker sikkerheden. Var dagen en undtagelse, tager du den ud med »tæl ikke«.

</details>

<details>
<summary><b>Jeg vil også starte et Flow, når jeg går</b></summary>

Brug udløseren »Tilstand for … meldt«, og tjek tagget »Tilstanden er til« i dit Flow. »… registreret« starter kun ved ankomsten.

</details>

<details>
<summary><b>»Opdater først den gamle app til version 1.2.2 eller nyere.«</b></summary>

Den gamle app er for gammel til flytningen. Opdater den i Homey-appen, og åbn den nye apps indstillinger igen.

</details>

<details>
<summary><b>»Den gamle app svarer ikke. Kører den?«</b></summary>

Den gamle app er installeret, men stoppet eller ved at starte. Start den, og tryk på »Hent data«.

</details>

<details>
<summary><b>»Den gamle app har ingen hændelser, der er intet at hente.«</b></summary>

Der er ikke oprettet nogen hændelse i den gamle app. Tilføj dine hændelser direkte i den nye app ([kapitel 3](#3-tilføje-en-hændelse)).

</details>

<details>
<summary><b>Hvad sker der, når uret stilles til sommertid eller vintertid?</b></summary>

Ikke noget særligt. Appen regner i lokal tid, 17:00 forbliver 17:00.

</details>

<details>
<summary><b>Hvilke data gemmer appen?</b></summary>

Tiderne for dine meldinger fra de seneste 90 dage og dine undtagelser, lokalt på Homey. Appen sender ikke noget til skyen.

</details>

### Få hjælp

Spørg i Homey-forummet: [tysk](https://community.homey.app/t/161783) eller [engelsk](https://community.homey.app/t/161782).

Ved en fejl hjælper en diagnoserapport:

1. Sæt kontakten **Slå log til** helt nederst i appens indstillinger til, og vent, til fejlen opstår igen.
2. Åbn **Mere → Apps → Døgnrytme** i Homey-appen, og send en **diagnoserapport**.
3. Skriv det viste log-ID i forummet.

[↑ Til indholdet](#indhold)

## 14. Nyt i de seneste versioner

- **2.1.0** (testversion): Ferie og fridage uden et dagligt Flow, med pause uden slutning, »Behandl dage fra i dag som …« og kontakterne »Ferie« og »Fri derhjemme«. Nye udløsere »Ferie registreret automatisk« og »Ferie afsluttet«. Indstillinger og widget viser modus, og siden hvornår den gælder ([kapitel 9](#9-ferie-fridage-og-undtagelser)).
- **2.0.3:** »Sæt prognosen for … ud i dag« rammer altid den rigtige dag. »Hent data« sletter ikke længere dine hændelser, hvis den gamle app ingen har. Efter en sen ankomst passer statussen igen.
- **2.0.1:** »Sæt alle prognoser på pause i … dage« accepterer mere end 60 dage.
- **2.0.0:** Ny app i App Store med flytning fra den gamle ([kapitel 12](#12-flytning-fra-den-gamle-app)).

[↑ Til indholdet](#indhold)

[‹ Alle vejledninger](../README.da.md)
