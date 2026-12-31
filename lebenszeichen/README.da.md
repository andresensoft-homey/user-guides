<!-- Diese Seite wird automatisch übernommen, bitte nicht hier ändern. -->

[‹ Alle vejledninger](../README.da.md)

# Livstegn til Homey – Brugervejledning

🌐 [Deutsch](README.md) · [English](README.en.md) · [Nederlands](README.nl.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Svenska](README.sv.md) · [Norsk](README.no.md) · **Dansk**


<img src="bilder/large.png" alt="Hænder skifter batteri i en vindueskontakt" width="500">

**Version 0.6.2** · December 2026 · [Appen i Homey App Store](https://homey.app/a/com.andresensoft.signoflife/) · [Spørgsmål i forummet](https://community.homey.app/t/164267)

**Livstegn** giver besked, når en enhed bliver stille, ikke længere kan nås eller er ved at løbe tør for batteri. En vindueskontakt med tomt batteri siger ikke farvel, den tier bare. Appen lærer for hver enhed, hvor længe den normalt er stille, og melder sig først, når det varer usædvanligt længe.

Appen læser kun. Den styrer intet, ændrer ingen indstillinger på dine enheder og tilføjer ikke selv enheder. Alle data bliver på din Homey.

> ℹ️ I App Store ligger version 0.5.1. Ferietilstanden og alt andet, der står fra 0.5.2 i [kapitel 14](#14-nyt-i-de-seneste-versioner), er allerede med i [testversionen](https://homey.app/a/com.andresensoft.signoflife/test/) og kommer senere i butikken.

## Indhold

1. [Forudsætninger](#1-forudsætninger)
2. [Installation](#2-installation)
3. [Kom godt i gang](#3-kom-godt-i-gang)
4. [Hvad der meldes](#4-hvad-der-meldes)
5. [Beskeder](#5-beskeder)
6. [Oversigt og enheder](#6-oversigt-og-enheder)
7. [Batterier](#7-batterier)
8. [Ferietilstand](#8-ferietilstand)
9. [Log](#9-log)
10. [Flow-kort](#10-flow-kort)
11. [Widgets til dashboardet](#11-widgets-til-dashboardet)
12. [Alle indstillinger](#12-alle-indstillinger)
13. [Ofte stillede spørgsmål og fejl](#13-ofte-stillede-spørgsmål-og-fejl)
14. [Nyt i de seneste versioner](#14-nyt-i-de-seneste-versioner)

**Hurtig hjælp:** [Der kommer ingen push](#push-til-telefonen) · [Falsk alarm for en enhed](#13-ofte-stillede-spørgsmål-og-fejl) · [Hvad gør jeg før ferien?](#8-ferietilstand) · [Angiv batteritype](#7-batterier)

Tryk på billederne for at se dem større.

## 1. Forudsætninger

- **Homey Pro** med Homey-version 12.4.5 eller nyere.
- Internet kun til forslagene til batterityper ([kapitel 7](#7-batterier)).

[↑ Til indholdet](#indhold)

## 2. Installation

1. Åbn siden i Homey App Store: https://homey.app/a/com.andresensoft.signoflife/
2. Tryk på **Installer**, og vælg din Homey.

Du kender appen på dette symbol:

<img src="bilder/icon-app.png" alt="Appsymbolet for Livstegn: et hus med en pulslinje" width="72">

Homey beder om tilladelse til at få adgang til alle enheder. Uden den kan appen ikke se, hvornår en enhed sidst har meldt sig.

Appen findes på tysk, engelsk, hollandsk, fransk, italiensk, spansk, svensk, norsk og dansk. Den bruger sproget på din Homey.

[↑ Til indholdet](#indhold)

## 3. Kom godt i gang

Du indstiller alt på indstillingssiden: **Mere → Apps → Livstegn → Indstillinger**.

1. **Vælg enheder:** Tryk på **Vælg enheder** i oversigten, og sæt flueben ved enhederne. Med **Alle** tager du et helt rum. Alt gemmes med det samme.
2. **Send testbesked:** I oversigten står spørgsmålet »Når beskederne frem til din telefon?«. Tryk på **Send testbesked**, og svar derefter med **En af dem**, **Begge** eller **Ingen** ([kapitel 5](#5-beskeder)).
3. **Vent to uger:** I indlæringsfasen kan »melder sig ikke« være en falsk alarm. Appen gør opmærksom på det med en gul boks.

<img src="bilder/da/auswaehlen.png" alt="Vælg enheder: liste efter rum med flueben" width="320">

> 💡 **Velegnede** er enheder med batteri og enheder, der af og til bliver stille. Enheder, du senere føjer til Homey, tages automatisk med, hvis de har et batteri. Det ændrer du under **Indstillinger → Valg af enheder**.

[↑ Til indholdet](#indhold)

## 4. Hvad der meldes

| Tilfælde | Betydning |
|---|---|
| **Melder sig ikke** | Enheden har ikke sendt noget i længere tid end normalt. |
| **Ikke tilgængelig** | Homey eller enhedens app melder den som ikke tilgængelig, og det i mere end 30 minutter. |
| **Lavt batteri** | Niveauet er under 20 %. Beskeden slutter først 10 point over tærsklen. |
| **Batteriet sandsynligvis tomt** | Enheden melder sig ikke længere eller er ikke tilgængelig, og batteriet var allerede svagt (30 % eller mindre). Skift altså batteriet først. |
| **Problemet løst** | Enheden virker igen. |
| **Batteri skiftet** | Niveauet er steget med mindst 30 point og er blevet der i 3 timer, eller du har registreret skiftet (tæller med det samme). Begge dele sammen giver kun én besked. |

### Sådan lærer appen

- Grænsen er den **længste pause de seneste 30 dage gange 2**. Eksempel: Var en sensor højst stille i 5 timer, melder appen den efter 10 timer.
- **En enkelt usædvanligt lang pause** tæller højst dobbelt så meget som den næstlængste. Den tæller først fuldt, når den sker igen.
- **Sensorer, der melder sig jævnligt,** lærer i 7 dage. Indtil da melder appen dem efter 24 timers stilhed. Den lærte grænse ligger mellem 1 time og 7 dage.
- **Enheder, der kun melder sig ved brug** (lamper, stikkontakter, knapper, rullegardiner, kameraer, vindues- og dørkontakter, rene bevægelsessensorer), lærer i 14 dage. Indtil da melder appen dem tidligst efter 7 dage, regnet fra overvågningens start. Den lærte grænse ligger mellem 2 og 30 dage. Hvis en sådan enhed påviseligt melder sig regelmæssigt, f.eks. en stikkontakt med en måleværdi pr. minut, er en grænse fra 12 timer nok.
- **Røg-, vand- og gasalarmer** og andre detektorer uden måleværdier lærer i 7 dage. Indtil da gælder også for dem 7 dage fra overvågningens start. Den lærte grænse er højst 30 dage.
- **Udfald lærer appen ikke som en normal pause:** et tomt batteri, en enhed, der er utilgængelig eller på pause, og tid, hvor Homey eller appen var slukket. Var Homey slukket i længere tid, melder appen derfor ikke straks alle enheder som stille. Omvendt tæller et kort udfald efter en genstart ikke som livstegn.
- Er der allerede værdier for mindst 7 dage i Homeys historik (Insights), bruger appen dem som pejlemærke, indtil indlæringsfasen er slut, for en sikkerheds skyld gange 3.
- **Ens enheder:** Har du allerede ens enheder, der er lært, overtager en ny sin første grænse fra dem.
- **Genkend ferie:** Er ingen hjemme i mere end 24 timer, tælles denne tid ikke med for enheder, der kun melder sig ved brug. Beskeder om dem venter, til du er tilbage. Det kræver, at personernes tilstedeværelse er sat op i Homey. Uden tilstedeværelse bruger du **ferietilstanden** ([kapitel 8](#8-ferietilstand)).
- **Zigbee:** Her tæller »senest set« i Zigbee-netværket også som livstegn.
- Nogle enheder sender aldrig værdier til Homey, f.eks. nogle røgalarmer via en sky. Ved dem står »ingen værdier«, og appen tjekker kun, om de er tilgængelige.

### Fælles udfald

Hvis en sikring, en router eller en producents sky svigter, bliver flere enheder stille på én gang. Appen genkender det selv, der er intet at indstille.

- **Meldes tidligere:** Hvis mindst tre enheder, der normalt melder sig regelmæssigt, bliver stille samtidig og hører til samme app eller samme rum, kommer beskeden efter cirka 2 timer og ikke først ved hver enheds grænse.
- **Én besked i stedet for mange,** med alle navne og den sandsynlige årsag.
- **Læres ikke:** Tiden for udfaldet tæller ikke som en normal pause.
- **Samles også ellers:** samme tilfælde på flere enheder på omtrent samme tid, påmindelser, beskederne efter stilletiden og »Problemet løst«. Ved »Problemet løst« venter appen op til 10 minutter på de andre enheder.

**Sådan ser en fælles besked ud:**

> 🔕 4 enheder melder sig ikke  
> Stikkontakt arbejdsbord, Stikkontakt oplader, Stikkontakt lys, Stikkontakt pumpe  
> Sandsynligvis en fælles årsag: Garage · Shelly. Stille i 2 t.

[↑ Til indholdet](#indhold)

## 5. Beskeder

Under fanen **Beskeder** sætter du for hvert tilfælde flueben ved de veje, der skal bruges.

<img src="bilder/da/meldungen.png" alt="Fanen Beskeder: tabel med flueben for hvert tilfælde og hver vej" width="320">

- **Tidslinje**: post i Homeys tidslinje, med push hvis du vil. *Fra start: til, undtagen ved »Problemet løst«.*
- **Flow**: starter dine Flows med appens kort. *Fra start: til.*
- **Opsummering**: tilfældet tælles med i opsummeringen. *Fra start: flueben sat, selve opsummeringen er slået fra.*
- **Påmindelse**: tilfældet meldes gentagne gange. *Fra start: flueben sat, selve påmindelsen er slået fra.*

### Push til telefonen

Homey lader ikke apps sende pushbeskeder selv. Der er to veje.

> ⚠️ **Vigtigt:** Brug kun **én** vej pr. tilfælde, ellers kommer beskeden to gange.

**Vej A: tidslinjen med push (uden Flow)**

1. Sæt i tabellen flueben i kolonnen **»Tidsl.«** for de ønskede tilfælde.
2. Slå i Homey-appen **Mere → Indstillinger → Tidslinje → Livstegn → Pushnotifikation** til. Hver bruger bestemmer selv.

**Vej B: Flow (modtagere efter eget valg)**

1. Sæt i tabellen flueben i kolonnen **»Flow«** for de ønskede tilfælde.
2. Opret et Flow: **Når** Livstegn *En pushbesked er klar*, **Så** Homey *Send en pushnotifikation*.
3. Vælg modtagere, og indsæt kun tagget **Tekst** som tekst. Det nævner allerede enhed, type og rum.

Ét Flow er nok til alle tilfælde. Tryk derefter på **Send testbesked**. Appen sender én besked via tidslinjen og én via Flow og spørger, hvad der nåede frem:

<p>
<img src="bilder/da/test-1.png" alt="Meddelelse med knappen Send testbesked" width="320">
<img src="bilder/da/test-2.png" alt="Spørgsmål efter testen: En af dem, Begge eller Ingen" width="320">
</p>

### Opsummering, påmindelse og stilletid

Alle tre er slået fra fra start. Tryk på linjen for at indstille dem.

- **Opsummering:** hver dag eller hver uge én besked med alle åbne problemer og en **indkøbsliste til batterier**. Den kommer kun, hvis der er noget at gøre. **Opret nu** sender den med det samme.
- **Påmindelse:** gentager en besked, så længe problemet består, f.eks. hver 3. dag og højst 5 gange. Kvitterede problemer og enheder på pause gentages ikke.
- **Stilletid:** Push og tidslinje venter til slutningen, f.eks. fra 22:00 til 7:00. Derefter kommer én besked pr. tilfælde med alle enheder. Er et problem væk inden da, kommer der ingenting. Beskeder som »Problemet løst« bortfalder i denne tid. Dine øvrige Flows starter stadig med det samme.

Er ferietilstanden slået til, står det også i opsummeringen, med de enheder, der ikke tjekkes for stilhed.

[↑ Til indholdet](#indhold)

## 6. Oversigt og enheder

<p>
<img src="bilder/da/uebersicht.png" alt="Fanen Oversigt: åbne problemer, statistik og batterier" width="320">
<img src="bilder/da/geraete.png" alt="Fanen Enheder: overvågede enheder efter rum" width="320">
</p>

**Oversigten** viser øverst, hvad der kræver opmærksomhed. Nedenunder står statistik og batterier: problemer, gennemsnitlig tid til løsning, »Ballademagere« og batteribehovet de næste 30 dage. **Tjek nu** starter et tjek med det samme.

Under fanen **Enheder** søger, filtrerer, sorterer og grupperer du de overvågede enheder, f.eks. efter rum eller batteriniveau. Angivelserne til højre betyder: **Stille** (melder sig ikke), **Offline** (ikke tilgængelig), **Tomt?** (batteriet sandsynligvis tomt), et procenttal (batteriniveau).

### En enheds side

<img src="bilder/da/geraet.png" alt="En enheds side med livstegn, batteri og betjening" width="320">

- **Livstegn:** hvornår enheden sidst har meldt sig, hvor meget af den tilladte tid der er brugt, hvornår den senest skal melde sig, og hvorfor.
- **Batteri:** niveau, historik, type og en prognose for, hvor længe det holder.
- **Betjening:**
    - **Kvittér:** Du ved besked. Du får ikke flere påmindelser om problemet, og det mangler i opsummeringen. I appen er det synligt, indtil det er løst.
    - **Pause:** i 1 dag, 1 uge, 1 måned eller 3 måneder, f.eks. hvis enheden er slukket med vilje.
    - **Batteri skiftet:** hvis appen ikke selv har bemærket skiftet.
    - **Overvåg:** slår overvågningen til eller fra.
- **Egne værdier for denne enhed:** egen grænse for »melder sig ikke«, egen batteritærskel, opførsel i ferien og mere. Et tomt felt bruger den generelle værdi.

[↑ Til indholdet](#indhold)

## 7. Batterier

- **Niveau:** kommer fra enheden. Nogle enheder sender ingen procentværdi, men kun en alarm. Så tæller alarmen.
- **Prognose:** Når overvågningen starter, læser appen batterihistorikken fra Homey Insights (op til 6 måneder). Mangler den, har appen brug for cirka to uger.
- **Skift:** Springer niveauet op, venter appen 3 timer. Først når det bliver oppe, regnes batteriet for skiftet. Et kort fald, f.eks. på grund af kulde, er altså ikke et skift.
- **Type:** Næsten ingen enheder oplyser selv deres batteritype. Appen bruger i denne rækkefølge: din værdi på enheden, din værdi for modellen, et match i fællesskabslisten **Battery Notes** (hentes hver uge) og oplysningen fra enhedens app.
- **Angiv type:** **Indstillinger → Batterityper**. En angivelse gælder for alle ens enheder. Typen står derefter i beskederne og på indkøbslisten.
- **Apps, der samler mange forskellige enheder** (f.eks. Zigbee2MQTT): Appen skelner dem efter model. Oplyser enhedens app ingen model, gælder en angivelse for alle enheder af samme slags, f.eks. for alle dens vindueskontakter. På en enheds side er **For alle ens enheder** så slået fra til at begynde med.
- **Hjemmebatterier, biler, robotstøvsugere og lignende enheder** oplades hele tiden. For dem melder appen hverken »Lavt batteri« eller »Batteri skiftet«. Vil du alligevel advares, så angiv en værdi ved »Lavt batteri under« under **Egne værdier** på enhedens side.

[↑ Til indholdet](#indhold)

## 8. Ferietilstand

I ferien er knapper, vindues- og dørkontakter eller bevægelsessensorer ofte stille i ugevis, fordi ingen bruger dem. Ferietilstanden forhindrer falske beskeder om dem. Den findes fra version 0.6.0.

<img src="bilder/da/urlaub.png" alt="Ferietilstand i indstillingerne med kontakt og styrende enhed" width="360">

- **Enheder, der kun melder sig ved brug** (f.eks. knapper, vindues- og dørkontakter, rene bevægelsessensorer, lamper): »Melder sig ikke« hviler.
- **Enheder, der melder sig regelmæssigt** (f.eks. termostater, temperatursensorer) samt røg-, vand- og gasalarmer: overvåges fuldt ud.
- **»Lavt batteri« og »Ikke tilgængelig«**: fortsætter for alle enheder.
- **»Batteriet sandsynligvis tomt«**: kommer for undtagne enheder kun, hvis de ikke er tilgængelige.

### Slå til og fra

Der er tre veje. Det, der sidst er slået til eller fra, gælder.

- **Manuelt:** **Indstillinger → Ferietilstand**.
- **Med et Flow:** Så-kort *Ferietilstand: til* eller *fra*.
- **Med en enhed, uden Flow:** Vælg for eksempel din virtuelle feriekontakt under **Enhed, der styrer ferietilstand**. Slår du den til, starter ferietilstanden, slår du den fra, slutter den. Appen læser kun kontakten og ændrer den aldrig.

Når den slås til eller fra, skriver appen en post i tidslinjen, også i stilletiden. Oversigten, opsummeringen og widgetten **Livstegn-status** viser, hvor længe tilstanden har været slået til, og hvilke enheder der er undtaget.

### Efter ferien

- For de undtagne enheder begynder tiden forfra. De regnes altså ikke straks for stille.
- Appen lærer intet om dem i ferien. Det, den har lært før, bliver.
- Var en enhed allerede meldt som stille før ferien, består problemet, indtil den melder sig igen.

### Angiv pr. enhed

På en enheds side under **Egne værdier** står **Fortsæt overvågningen i ferien**: *automatisk*, *ja* eller *nej*. I parentes ser du, hvad automatikken giver for denne enhed. Vælg for eksempel *ja* for en bevægelsessensor, som nogen går forbi også i ferien. Valget gælder også for »Genkend ferie«.

> ℹ️ **Forskel på »Genkend ferie«:** Det kører af sig selv via tilstedeværelsen i Homey og virker først efter 24 timer. Ferietilstanden slår du selv til, og den gælder med det samme. Begge dele virker sammen.

[↑ Til indholdet](#indhold)

## 9. Log

<img src="bilder/da/verlauf.png" alt="Fanen Log: beskedliste med tid og bogstaver" width="320">

**Loggen** er en beskedliste som i et industrianlæg. Hver post har et bogstav:

| Tegn | Betydning |
|---|---|
| **K** | kommer: Et problem blev fundet. »aktiv« betyder, at det stadig består. |
| **G** | går: Problemet er væk, med varighed. |
| **B** | kvitteret |
| **M** | besked sendt, holdt tilbage (stilletid) eller mislykket |
| **H** | handling: sat på pause, genoptaget, »Batteri skiftet« eller ferietilstand til og fra |
| **I** | info: kort udfald eller langt fravær, ikke meldt. Udfald af mange enheder, f.eks. efter en genstart, står i én post. |

Posterne gemmes i 30 dage, højst 500.

[↑ Til indholdet](#indhold)

## 10. Flow-kort

**Når …**

- Problem fundet: [Årsag] for [Enhed]
- Problem løst: [Årsag] for [Enhed]
- Batteri skiftet for [Enhed]
- Batteriet i [Enhed] er tomt om [Antal] dage eller mindre
- Opsummeringen er klar
- En pushbesked er klar

**Og …**

- [Enhed] har et problem: [Årsag]
- Mindst [Antal] enheder har et problem: [Årsag]
- Overvågningen af [Enhed] er på pause
- Ferietilstand er slået til

**Så …**

- Kvittér for problemet med [Enhed]
- Registrér batteriskift for [Enhed]
- Opret opsummeringen nu
- Sæt [Enhed] på pause i [Antal] dage
- Genoptag overvågningen af [Enhed]
- Tjek enhederne nu
- Ferietilstand: [til/fra]

Som enhed kan du i Når-kortene også vælge **Enhver overvåget enhed**. Kortene giver tags som enhed, rum, problem, batteriniveau og batteritype.

»Batteriet i [Enhed] er tomt om [Antal] dage eller mindre« starter kun én gang pr. batteri, også når prognosen svinger.

Falder flere enheder ud sammen, starter »Problem fundet« og »Problem løst« for hver enhed. »En pushbesked er klar« starter én gang pr. besked. »Batteri skiftet« starter, så snart skiftet er sikkert, altså efter 3 timer eller lige efter, at du har registreret det.

> ⚠️ **Vigtigt:** »Problem fundet«, »Problem løst«, »Batteri skiftet« og »En pushbesked er klar« starter kun for tilfælde, der har flueben ved **Flow** under **Beskeder**. »Opsummeringen er klar« kræver kontakten **Udløs Flow** i opsummeringen.

**Eksempel »Vandlækagesensor«:** Når *Problem fundet: ethvert problem for Vandsensor kælder* → Så højttaler: *»Vandsensoren i kælderen har brug for hjælp«*.

**Eksempel »Indkøb«:** Når *Opsummeringen er klar* → Så note eller e-mail med tagget *Indkøbsliste*.

**Eksempel »Renovering«:** Når en kontakt er tændt → Så *Sæt Bevægelsessensor entré på pause i 14 dage*.

**Eksempel »Giv naboerne besked i ferien«:** Når *Problem fundet: ethvert problem for Vandsensor kælder*, Og *Ferietilstand er slået til* → Så e-mail til naboerne.

[↑ Til indholdet](#indhold)

## 11. Widgets til dashboardet

Der er fem widgets. Der er intet at indstille. Billederne viser eksempeldata.

**Enheder med problemer**: alle åbne problemer med årsag og rum.

<img src="bilder/da/widget-problems.png" alt="Widgetten Enheder med problemer" width="320">

**Livstegn-status**: antal problemer, i orden, på pause, kvitteret, samt ferietilstanden, så længe den er slået til.

<img src="bilder/da/widget-status.png" alt="Widgetten Livstegn-status" width="320">

**Batterier snart tomme**: enheder efter prognose, de mest presserende først.

<img src="bilder/da/widget-forecast.png" alt="Widgetten Batterier snart tomme" width="320">

**Senest hørt**: hvor længe enheder har været stille, og hvor meget af grænsen der er brugt.

<img src="bilder/da/widget-silence.png" alt="Widgetten Senest hørt" width="320">

**Rum**: for hvert rum, om alt er i orden.

<img src="bilder/da/widget-rooms.png" alt="Widgetten Rum" width="320">

[↑ Til indholdet](#indhold)

## 12. Alle indstillinger

Efter kolonet står værdien fra start.

### Nye enheder

- **Overvåg nye enheder automatisk:** til. Enheder, du senere føjer til Homey.
- **Kun enheder med batteri:** til. Gælder for enheder, der tages med automatisk.
- **Overvåg nye enheder i valgte rum automatisk:** fra. Kun rum, du har slået til som helhed.

### Registrering

- **Standard: stille efter:** 24 timer. Gælder for sensorer med måleværdier, indtil de er lært.
- **Lær det normale interval:** til. Egen grænse for hver enhed.
- **Lavt batteri under:** 20 %. Tærskel for advarslen.
- **Ikke tilgængelig tæller efter:** 30 minutter. Undgår beskeder ved korte udfald.

### Ferie

- **Genkend ferie:** til. Se [kapitel 4](#4-hvad-der-meldes).
- **Ferietilstand:** fra. Se [kapitel 8](#8-ferietilstand).
- **Enhed, der styrer ferietilstand:** ingen. En enhed med tænd/sluk, f.eks. en virtuel kontakt.

### Avanceret

- **Faktor for den lærte grænse:** 2. Større = senere, men færre falske alarmer.
- **Lært grænse mindst / højst:** 1 time / 7 dage. For sensorer. Den højeste værdi gælder også for lamper, knapper og lignende, indtil de er lært.
- **Indlæringsfase for sensorer:** 7 dage. Enheder, der kun melder sig ved brug, lærer altid i 14 dage.
- **Stille og batteri under:** 30 %. Herfra hedder det »Batteriet sandsynligvis tomt«.
- **Fravær regnes som langt fra:** 24 timer. Til »Genkend ferie«.
- **Ventetid efter start:** 5 minutter. Ingen beskeder, mens Homey starter.
- **Skriv log:** fra. Kun til fejlsøgning.

<details>
<summary>Vis billede af indstillingssiden</summary>

<img src="bilder/da/einstellungen.png" alt="Fanen Indstillinger med valg af enheder, registrering og ferietilstand" width="320">

</details>

Den runde knap **»?«** øverst til højre åbner **Hjælp** med alle forklaringer, der kan foldes ud.

[↑ Til indholdet](#indhold)

## 13. Ofte stillede spørgsmål og fejl

Tryk på et spørgsmål for at se svaret.

<details>
<summary><b>Der kommer ingen push</b></summary>

Sæt en af de to veje op under **Beskeder → Push til telefonen**, og send en testbesked ([kapitel 5](#5-beskeder)).

</details>

<details>
<summary><b>Beskeder kommer to gange</b></summary>

For dette tilfælde er der flueben ved både tidslinjen med push og Flow. Fjern et af de to flueben.

</details>

<details>
<summary><b>»Livstegn« mangler i Homeys indstillinger for tidslinjen</b></summary>

Det vises først efter den første besked. Tryk én gang på **Send testbesked**.

</details>

<details>
<summary><b>En enhed står som »melder sig ikke«, men virker</b></summary>

Den ændrer sig sjældent. Angiv en længere tid under **Egne værdier** på enhedens side, eller sæt den på pause.

</details>

<details>
<summary><b>I ferien står knapper eller vindueskontakter som stille</b></summary>

Slå **ferietilstanden** til ([kapitel 8](#8-ferietilstand)).

</details>

<details>
<summary><b>En enhed meldes som stille trods ferietilstanden</b></summary>

Den melder sig ellers regelmæssigt, derfor overvåges den stadig. Vælg *nej* ved **Fortsæt overvågningen i ferien** under **Egne værdier** på enhedens side.

</details>

<details>
<summary><b>Besked med »Lærer stadig denne enhed indtil …, falsk alarm mulig«</b></summary>

Enheden er ny. Grænsen bliver mere præcis i de kommende dage.

</details>

<details>
<summary><b>En enhed viser ingen procentværdi</b></summary>

Den sender kun en batterialarm. Så tæller kun den.

</details>

<details>
<summary><b>Et hjemmebatteri eller en robotstøvsuger med tomt batteri meldes ikke</b></summary>

Det er med vilje, fordi disse enheder oplades hele tiden. Med en egen værdi på enheden melder appen dem alligevel ([kapitel 7](#7-batterier)).

</details>

<details>
<summary><b>»Batteri skiftet« kommer ikke med det samme</b></summary>

Appen venter 3 timer for at se, om det nye niveau holder. På enhedens side kan du også registrere skiftet med det samme.

</details>

<details>
<summary><b>Ingen prognose</b></summary>

Der er endnu for lidt historik, eller enheden angiver kun niveauet i grove trin.

</details>

<details>
<summary><b>På indkøbslisten står »ukendt type«</b></summary>

Angiv typen for modellen under **Indstillinger → Batterityper**.

</details>

<details>
<summary><b>Lige efter en genstart kommer der ingenting</b></summary>

I de første 5 minutter melder appen ingen nye problemer.

</details>

<details>
<summary><b>Et Flow med »Problem fundet« starter ikke</b></summary>

Sæt flueben ved **Flow** for dette tilfælde under **Beskeder**, og tjek, at enheden overvåges.

</details>

<details>
<summary><b><i>Livstegn starter stadig …</i></b></summary>

Vent et par minutter, og prøv igen.

</details>

**Ved problemer:** slå loggen til under **Indstillinger → Avanceret** (den indeholder enhedsnavne), genskab problemet, og send en **diagnoserapport** fra appens side. Spørgsmål og tilbagemeldinger er velkomne i Homey-forummet: https://community.homey.app/t/164267

[↑ Til indholdet](#indhold)

## 14. Nyt i de seneste versioner

- **0.6.2:** Et nedbrud i 0.6.1 cirka ti minutter efter start er rettet.
- **0.6.1:** Appen bruger mindre hukommelse. Betjening og beskeder er uændrede.
- **0.6.0:** [Ferietilstanden](#8-ferietilstand) er ny. Enheder fra apps som Zigbee2MQTT skelnes efter model.
- **0.5.3:** Falder flere enheder ud sammen, kommer der én besked i stedet for mange. En genstart af Homey tæller ikke længere som livstegn.
- **0.5.2:** Udfald læres ikke længere som en normal pause.

[↑ Til indholdet](#indhold)

[‹ Alle vejledninger](../README.da.md)
