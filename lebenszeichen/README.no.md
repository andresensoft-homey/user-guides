<!-- Diese Seite wird automatisch übernommen, bitte nicht hier ändern. -->

[‹ Alle veiledninger](../README.no.md)

# Livstegn for Homey – Brukerveiledning

🌐 [Deutsch](README.md) · [English](README.en.md) · [Nederlands](README.nl.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Svenska](README.sv.md) · **Norsk** · [Dansk](README.da.md)


<img src="bilder/large.png" alt="Hender bytter batteri i en vinduskontakt" width="500">

**Versjon 0.6.2** · Desember 2026 · [Appen i Homey App Store](https://homey.app/a/com.andresensoft.signoflife/) · [Spørsmål i forumet](https://community.homey.app/t/164267)

**Livstegn** sier fra når en enhet blir stille, ikke lenger kan nås eller begynner å gå tom for batteri. En vinduskontakt med tomt batteri sier ikke ha det, den bare tier. Appen lærer for hver enhet hvor lenge den vanligvis er stille, og sier bare fra når det varer uvanlig lenge.

Appen bare leser. Den styrer ingenting, endrer ingen innstillinger på enhetene dine og legger ikke til egne enheter. Alle data blir på din Homey.

> ℹ️ I App Store ligger versjon 0.5.1. Feriemodus og alt annet som står fra 0.5.2 i [kapittel 14](#14-nytt-i-de-siste-versjonene), er allerede med i [testversjonen](https://homey.app/a/com.andresensoft.signoflife/test/) og kommer senere i butikken.

## Innhold

1. [Forutsetninger](#1-forutsetninger)
2. [Installasjon](#2-installasjon)
3. [Kom i gang](#3-kom-i-gang)
4. [Hva som meldes](#4-hva-som-meldes)
5. [Meldinger](#5-meldinger)
6. [Oversikt og enheter](#6-oversikt-og-enheter)
7. [Batterier](#7-batterier)
8. [Feriemodus](#8-feriemodus)
9. [Logg](#9-logg)
10. [Flow-kort](#10-flow-kort)
11. [Widgeter til dashbordet](#11-widgeter-til-dashbordet)
12. [Alle innstillinger](#12-alle-innstillinger)
13. [Vanlige spørsmål og feil](#13-vanlige-spørsmål-og-feil)
14. [Nytt i de siste versjonene](#14-nytt-i-de-siste-versjonene)

**Rask hjelp:** [Det kommer ingen push](#push-til-telefonen) · [Falsk alarm for en enhet](#13-vanlige-spørsmål-og-feil) · [Hva gjør jeg før ferien?](#8-feriemodus) · [Angi batteritype](#7-batterier)

Trykk på bildene for å se dem større.

## 1. Forutsetninger

- **Homey Pro** med Homey-versjon 12.4.5 eller nyere.
- Internett bare for forslagene til batterityper ([kapittel 7](#7-batterier)).

[↑ Til innholdet](#innhold)

## 2. Installasjon

1. Åpne siden i Homey App Store: https://homey.app/a/com.andresensoft.signoflife/
2. Trykk på **Installer** og velg din Homey.

Du kjenner igjen appen på dette symbolet:

<img src="bilder/icon-app.png" alt="Appsymbolet for Livstegn: et hus med en pulslinje" width="72">

Homey ber om tillatelse til å få tilgang til alle enheter. Uten den kan ikke appen se når en enhet sist ga lyd fra seg.

Appen finnes på tysk, engelsk, nederlandsk, fransk, italiensk, spansk, svensk, norsk og dansk. Den bruker språket på din Homey.

[↑ Til innholdet](#innhold)

## 3. Kom i gang

Alt stiller du inn på innstillingssiden: **Mer → Apper → Livstegn → Innstillinger**.

1. **Velg enheter:** Trykk på **Velg enheter** i oversikten og kryss av enhetene. Med **Alle** tar du et helt rom. Alt lagres med en gang.
2. **Send testmelding:** I oversikten står spørsmålet «Kommer meldingene frem til telefonen din?». Trykk på **Send testmelding** og svar deretter med **En av dem**, **Begge** eller **Ingen** ([kapittel 5](#5-meldinger)).
3. **Vent i to uker:** I læringsfasen kan «gir ikke lyd fra seg» være en falsk alarm. Appen minner om det med en gul boks.

<img src="bilder/no/auswaehlen.png" alt="Velge enheter: liste etter rom med avkryssingsbokser" width="320">

> 💡 **Godt egnet** er enheter med batteri og enheter som av og til blir stille. Enheter du legger til i Homey senere, tas med automatisk hvis de har et batteri. Det endrer du under **Innstillinger → Valg av enheter**.

[↑ Til innholdet](#innhold)

## 4. Hva som meldes

| Tilfelle | Betydning |
|---|---|
| **Gir ikke lyd fra seg** | Enheten har ikke sendt noe på lengre tid enn vanlig. |
| **Ikke tilgjengelig** | Homey eller enhetens app melder den som ikke tilgjengelig, og det i mer enn 30 minutter. |
| **Lavt batteri** | Nivået ligger under 20 %. Meldingen avsluttes først 10 poeng over terskelen. |
| **Batteriet trolig tomt** | Enheten gir ikke lenger lyd fra seg eller er ikke tilgjengelig, og batteriet var allerede svakt (30 % eller mindre). Bytt altså batteriet først. |
| **Problemet løst** | Enheten fungerer igjen. |
| **Batteri byttet** | Nivået har steget med minst 30 poeng og holdt seg der i 3 timer, eller du har registrert byttet (teller med en gang). Begge deler sammen gir bare én melding. |

### Slik lærer appen

- Grensen er den **lengste pausen de siste 30 dagene ganget med 2**. Eksempel: Var en sensor stille i høyst 5 timer, melder appen den etter 10 timer.
- **En enkelt uvanlig lang pause** teller høyst dobbelt så mye som den nest lengste. Den teller fullt først når den skjer igjen.
- **Sensorer som gir lyd fra seg jevnlig,** lærer i 7 dager. Frem til da melder appen dem etter 24 timer med stillhet. Den lærte grensen ligger mellom 1 time og 7 dager.
- **Enheter som bare gir lyd fra seg ved bruk** (lamper, stikkontakter, knapper, rullegardiner, kameraer, vindus- og dørkontakter, rene bevegelsessensorer), lærer i 14 dager. Frem til da melder appen dem tidligst etter 7 dager, regnet fra overvåkingen startet. Den lærte grensen ligger mellom 2 og 30 dager. Hvis en slik enhet beviselig gir lyd fra seg jevnlig, f.eks. en stikkontakt med en måleverdi per minutt, holder en grense fra 12 timer.
- **Røyk-, vann- og gassvarslere** og andre detektorer uten måleverdier lærer i 7 dager. Frem til da gjelder også for dem 7 dager fra overvåkingen startet. Den lærte grensen er høyst 30 dager.
- **Avbrudd lærer ikke appen som en normal pause:** et tomt batteri, en enhet som er utilgjengelig eller satt på pause, og tid der Homey eller appen var av. Var Homey av lenge, melder appen derfor ikke straks alle enheter som stille. Omvendt teller ikke et kort bortfall etter en omstart som livstegn.
- Finnes det allerede verdier for minst 7 dager i Homeys historikk (Insights), bruker appen dem som rettesnor til læringsfasen er over, for sikkerhets skyld ganget med 3.
- **Like enheter:** Har du allerede like enheter som er lært, tar en ny sin første grense fra dem.
- **Gjenkjenn ferie:** Er ingen hjemme på mer enn 24 timer, telles ikke denne tiden for enheter som bare gir lyd fra seg ved bruk. Meldinger om dem venter til du er tilbake. Da må tilstedeværelsen til personene være satt opp i Homey. Uten tilstedeværelse bruker du **feriemodus** ([kapittel 8](#8-feriemodus)).
- **Zigbee:** Her teller også «sist sett» i Zigbee-nettverket som livstegn.
- Noen enheter sender aldri verdier til Homey, f.eks. noen røykvarslere via en sky. Hos dem står det «ingen verdier», og appen sjekker bare om de er tilgjengelige.

### Felles avbrudd

Hvis en sikring, en ruter eller en produsents sky svikter, blir flere enheter stille på en gang. Appen kjenner det igjen selv, det er ingenting å stille inn.

- **Meldes tidligere:** Hvis minst tre enheter som vanligvis gir lyd fra seg jevnlig, blir stille samtidig og hører til samme app eller samme rom, kommer meldingen etter cirka 2 timer og ikke først ved grensen for hver enhet.
- **Én melding i stedet for mange,** med alle navnene og den sannsynlige årsaken.
- **Læres ikke:** Tiden avbruddet varer, teller ikke som en normal pause.
- **Samles også ellers:** samme tilfelle på flere enheter omtrent samtidig, påminnelser, meldingene etter stilletiden og «Problemet løst». Ved «Problemet løst» venter appen inntil 10 minutter på de andre enhetene.

**Slik ser en felles melding ut:**

> 🔕 4 enheter gir ikke lyd fra seg  
> Stikkontakt arbeidsbenk, Stikkontakt lader, Stikkontakt lys, Stikkontakt pumpe  
> Trolig en felles årsak: Garasje · Shelly. Stille i 2 t.

[↑ Til innholdet](#innhold)

## 5. Meldinger

I fanen **Meldinger** krysser du for hvert tilfelle av hvilke veier som skal brukes.

<img src="bilder/no/meldungen.png" alt="Fanen Meldinger: tabell med kryss per tilfelle og vei" width="320">

- **Tidslinje**: oppføring i Homeys tidslinje, med push hvis du vil. *Fra start: på, unntatt ved «Problemet løst».*
- **Flow**: starter dine Flows med kortene fra appen. *Fra start: på.*
- **Sammendrag**: tilfellet telles med i sammendraget. *Fra start: krysset av, selve sammendraget er av.*
- **Påminnelse**: tilfellet meldes flere ganger. *Fra start: krysset av, selve påminnelsen er av.*

### Push til telefonen

Homey lar ikke apper sende pushvarsler selv. Det finnes to veier.

> ⚠️ **Viktig:** Bruk bare **én** vei per tilfelle, ellers kommer meldingen to ganger.

**Vei A: tidslinjen med push (uten Flow)**

1. Kryss av i kolonnen **«Tidsl.»** i tabellen for tilfellene du ønsker.
2. Slå på **Mer → Innstillinger → Tidslinje → Livstegn → Pushvarsel** i Homey-appen. Hver bruker bestemmer selv.

**Vei B: Flow (mottakere du velger)**

1. Kryss av i kolonnen **«Flow»** i tabellen for tilfellene du ønsker.
2. Lag en Flow: **Når** Livstegn *En pushmelding er klar*, **Så** Homey *Send et pushvarsel*.
3. Velg mottakere og sett bare inn taggen **Tekst** som tekst. Den oppgir allerede enhet, type og rom.

Én Flow er nok for alle tilfeller. Trykk deretter på **Send testmelding**. Appen sender én melding via tidslinjen og én via Flow og spør hva som kom frem:

<p>
<img src="bilder/no/test-1.png" alt="Varsel med knappen Send testmelding" width="320">
<img src="bilder/no/test-2.png" alt="Spørsmål etter testen: En av dem, Begge eller Ingen" width="320">
</p>

### Sammendrag, påminnelse og stilletid

Alle tre er av fra start. Trykk på linjen for å stille dem inn.

- **Sammendrag:** hver dag eller hver uke én melding med alle åpne problemer og en **handleliste for batterier**. Det kommer bare hvis det er noe å gjøre. **Lag nå** sender det med en gang.
- **Påminnelse:** gjentar en melding så lenge problemet finnes, f.eks. hver 3. dag og høyst 5 ganger. Kvitterte problemer og enheter på pause gjentas ikke.
- **Stilletid:** Push og tidslinje venter til slutten, f.eks. fra 22:00 til 7:00. Deretter kommer én melding per tilfelle med alle enhetene. Er et problem borte innen da, kommer det ingenting. Meldinger som «Problemet løst» faller bort i denne tiden. De andre Flowene dine starter fortsatt med en gang.

Er feriemodus på, står også det i sammendraget, med enhetene som ikke sjekkes for stillhet.

[↑ Til innholdet](#innhold)

## 6. Oversikt og enheter

<p>
<img src="bilder/no/uebersicht.png" alt="Fanen Oversikt: åpne problemer, statistikk og batterier" width="320">
<img src="bilder/no/geraete.png" alt="Fanen Enheter: overvåkede enheter etter rom" width="320">
</p>

**Oversikten** viser øverst det som trenger oppmerksomhet. Under den finner du statistikk og batterier: problemer, gjennomsnittlig tid til løsning, «Bråkmakere» og batteribehovet de neste 30 dagene. **Sjekk nå** starter en sjekk med en gang.

I fanen **Enheter** søker, filtrerer, sorterer og grupperer du de overvåkede enhetene, f.eks. etter rom eller batterinivå. Merkene til høyre betyr: **Stille** (gir ikke lyd fra seg), **Frakoblet** (ikke tilgjengelig), **Tomt?** (batteriet trolig tomt), et prosenttall (batterinivå).

### Siden til en enhet

<img src="bilder/no/geraet.png" alt="Siden til en enhet med livstegn, batteri og betjening" width="320">

- **Livstegn:** når enheten sist ga lyd fra seg, hvor mye av den tillatte tiden som er brukt, når den senest må gi lyd fra seg, og hvorfor.
- **Batteri:** nivå, historikk, type og en prognose for hvor lenge det holder.
- **Betjening:**
    - **Kvitter:** Du vet om det. Du får ikke flere påminnelser om problemet, og det mangler i sammendraget. I appen er det synlig til det er løst.
    - **Pause:** i 1 dag, 1 uke, 1 måned eller 3 måneder, f.eks. hvis enheten er av med vilje.
    - **Batteri byttet:** i tilfelle appen ikke har merket byttet selv.
    - **Overvåk:** slår overvåkingen på eller av.
- **Egne verdier for denne enheten:** egen grense for «gir ikke lyd fra seg», egen batteriterskel, oppførsel i ferien og mer. Et tomt felt bruker den generelle verdien.

[↑ Til innholdet](#innhold)

## 7. Batterier

- **Nivå:** kommer fra enheten. Noen enheter sender ingen prosentverdi, bare en alarm. Da teller alarmen.
- **Prognose:** Når overvåkingen starter, leser appen batterihistorikken fra Homey Insights (inntil 6 måneder). Mangler den, trenger appen omtrent to uker.
- **Bytte:** Hopper nivået opp, venter appen i 3 timer. Først når det holder seg oppe, regnes batteriet som byttet. Et kort fall, f.eks. på grunn av kulde, er altså ikke et bytte.
- **Type:** Nesten ingen enheter oppgir batteritypen selv. Appen bruker i denne rekkefølgen: din verdi på enheten, din verdi for modellen, et treff i fellesskapslisten **Battery Notes** (lastes hver uke) og opplysningen fra enhetens app.
- **Angi type:** **Innstillinger → Batterityper**. En oppføring gjelder for alle like enheter. Typen står deretter i meldingene og på handlelisten.
- **Apper som samler mange ulike enheter** (f.eks. Zigbee2MQTT): Appen skiller dem etter modell. Oppgir ikke enhetens app noen modell, gjelder en oppføring for alle enheter av samme slag, f.eks. for alle vinduskontaktene. På siden til en enhet er **For alle like enheter** da av til å begynne med.
- **Hjemmebatterier, biler, robotstøvsugere og lignende enheter** lades hele tiden. For dem melder appen verken «Lavt batteri» eller «Batteri byttet». Vil du likevel bli varslet, skriver du inn en verdi for «Lavt batteri under» under **Egne verdier** på siden til enheten.

[↑ Til innholdet](#innhold)

## 8. Feriemodus

I ferien er knapper, vindus- og dørkontakter eller bevegelsessensorer ofte stille i ukevis fordi ingen bruker dem. Feriemodus hindrer falske meldinger om dem. Den finnes fra versjon 0.6.0.

<img src="bilder/no/urlaub.png" alt="Feriemodus i innstillingene med bryter og styrende enhet" width="360">

- **Enheter som bare gir lyd fra seg ved bruk** (f.eks. knapper, vindus- og dørkontakter, rene bevegelsessensorer, lamper): «Gir ikke lyd fra seg» hviler.
- **Enheter som gir lyd fra seg jevnlig** (f.eks. termostater, temperatursensorer) samt røyk-, vann- og gassvarslere: overvåkes fullt ut.
- **«Lavt batteri» og «Ikke tilgjengelig»**: fortsetter for alle enheter.
- **«Batteriet trolig tomt»**: kommer for unntatte enheter bare hvis de ikke er tilgjengelige.

### Slå på og av

Det finnes tre veier. Det som ble slått på eller av sist, gjelder.

- **For hånd:** **Innstillinger → Feriemodus**.
- **Med en Flow:** Så-kort *Feriemodus: på* eller *av*.
- **Med en enhet, uten Flow:** Velg for eksempel den virtuelle feriebryteren din under **Enhet som styrer feriemodus**. Slår du den på, starter feriemodus, slår du den av, slutter den. Appen leser bare bryteren og endrer den aldri.

Når den slås på eller av, skriver appen en oppføring i tidslinjen, også i stilletiden. Oversikten, sammendraget og widgeten **Livstegn-status** viser hvor lenge modusen har vært på, og hvilke enheter som er unntatt.

### Etter ferien

- For de unntatte enhetene begynner tiden på nytt. De regnes altså ikke som stille med en gang.
- Appen lærer ingenting om dem i ferien. Det den har lært før, beholdes.
- Var en enhet allerede meldt som stille før ferien, består problemet til den gir lyd fra seg igjen.

### Angi per enhet

På siden til en enhet under **Egne verdier** står **Fortsett overvåkingen i ferien**: *automatisk*, *ja* eller *nei*. I parentes ser du hva automatikken gir for denne enheten. Velg for eksempel *ja* for en bevegelsessensor der noen går forbi også i ferien. Valget gjelder også for «Gjenkjenn ferie».

> ℹ️ **Forskjell fra «Gjenkjenn ferie»:** Det går av seg selv via tilstedeværelsen i Homey og virker først etter 24 timer. Feriemodus slår du på selv, og den gjelder med en gang. Begge fungerer sammen.

[↑ Til innholdet](#innhold)

## 9. Logg

<img src="bilder/no/verlauf.png" alt="Fanen Logg: meldingsliste med tid og bokstaver" width="320">

**Loggen** er en meldingsliste som i et industrianlegg. Hver oppføring har en bokstav:

| Tegn | Betydning |
|---|---|
| **K** | kommer: Et problem ble oppdaget. «aktiv» betyr at det fortsatt finnes. |
| **G** | går: Problemet er borte, med varighet. |
| **B** | kvittert |
| **M** | melding sendt, holdt tilbake (stilletid) eller mislykket |
| **H** | handling: satt på pause, gjenopptatt, «Batteri byttet» eller feriemodus på og av |
| **I** | info: kort bortfall eller langt fravær, ikke meldt. Bortfall av mange enheter, f.eks. etter en omstart, står i én oppføring. |

Oppføringene beholdes i 30 dager, høyst 500.

[↑ Til innholdet](#innhold)

## 10. Flow-kort

**Når …**

- Problem oppdaget: [Årsak] for [Enhet]
- Problem løst: [Årsak] for [Enhet]
- Batteri byttet for [Enhet]
- Batteriet i [Enhet] er tomt om [Antall] dager eller mindre
- Sammendraget er klart
- En pushmelding er klar

**Og …**

- [Enhet] har et problem: [Årsak]
- Minst [Antall] enheter har et problem: [Årsak]
- Overvåkingen av [Enhet] er på pause
- Feriemodus er på

**Så …**

- Kvitter problemet for [Enhet]
- Registrer batteribytte for [Enhet]
- Lag sammendraget nå
- Sett [Enhet] på pause i [Antall] dager
- Gjenoppta overvåkingen av [Enhet]
- Sjekk enhetene nå
- Feriemodus: [på/av]

Som enhet kan du i Når-kortene også velge **Hvilken som helst overvåket enhet**. Kortene gir tagger som enhet, rom, problem, batterinivå og batteritype.

«Batteriet i [Enhet] er tomt om [Antall] dager eller mindre» starter bare én gang per batteri, også når prognosen varierer.

Faller flere enheter ut sammen, starter «Problem oppdaget» og «Problem løst» for hver enhet. «En pushmelding er klar» starter én gang per melding. «Batteri byttet» starter så snart byttet er sikkert, altså etter 3 timer eller rett etter at du har registrert det.

> ⚠️ **Viktig:** «Problem oppdaget», «Problem løst», «Batteri byttet» og «En pushmelding er klar» starter bare for tilfeller som er krysset av for **Flow** under **Meldinger**. «Sammendraget er klart» trenger bryteren **Utløs Flow** i sammendraget.

**Eksempel «Vannlekkasjesensor»:** Når *Problem oppdaget: hvilket som helst problem for Vannsensor kjeller* → Så høyttaler: *«Vannsensoren i kjelleren trenger hjelp»*.

**Eksempel «Handling»:** Når *Sammendraget er klart* → Så notat eller e-post med taggen *Handleliste*.

**Eksempel «Oppussing»:** Når en bryter er på → Så *Sett Bevegelsessensor gang på pause i 14 dager*.

**Eksempel «Gi naboene beskjed i ferien»:** Når *Problem oppdaget: hvilket som helst problem for Vannsensor kjeller*, Og *Feriemodus er på* → Så e-post til naboene.

[↑ Til innholdet](#innhold)

## 11. Widgeter til dashbordet

Det finnes fem widgeter. Det er ingenting å stille inn. Bildene viser eksempeldata.

**Enheter med problemer**: alle åpne problemer med årsak og rom.

<img src="bilder/no/widget-problems.png" alt="Widgeten Enheter med problemer" width="320">

**Livstegn-status**: antall problemer, i orden, på pause, kvittert, og feriemodus så lenge den er på.

<img src="bilder/no/widget-status.png" alt="Widgeten Livstegn-status" width="320">

**Batterier snart tomme**: enheter etter prognose, de som haster mest, først.

<img src="bilder/no/widget-forecast.png" alt="Widgeten Batterier snart tomme" width="320">

**Sist hørt**: hvor lenge enheter har vært stille, og hvor mye av grensen som er brukt.

<img src="bilder/no/widget-silence.png" alt="Widgeten Sist hørt" width="320">

**Rom**: for hvert rom om alt er i orden.

<img src="bilder/no/widget-rooms.png" alt="Widgeten Rom" width="320">

[↑ Til innholdet](#innhold)

## 12. Alle innstillinger

Etter kolonet står verdien fra start.

### Nye enheter

- **Overvåk nye enheter automatisk:** på. Enheter du legger til i Homey senere.
- **Bare enheter med batteri:** på. Gjelder enheter som tas med automatisk.
- **Overvåk nye enheter i valgte rom automatisk:** av. Bare rom du har slått på i sin helhet.

### Gjenkjenning

- **Standard: stille etter:** 24 timer. Gjelder sensorer med måleverdier til de er lært.
- **Lær det vanlige intervallet:** på. Egen grense for hver enhet.
- **Lavt batteri under:** 20 %. Terskel for varselet.
- **Ikke tilgjengelig teller etter:** 30 minutter. Unngår meldinger ved korte bortfall.

### Ferie

- **Gjenkjenn ferie:** på. Se [kapittel 4](#4-hva-som-meldes).
- **Feriemodus:** av. Se [kapittel 8](#8-feriemodus).
- **Enhet som styrer feriemodus:** ingen. En enhet med av/på, f.eks. en virtuell bryter.

### Avansert

- **Faktor for den lærte grensen:** 2. Større = senere, men færre falske alarmer.
- **Lært grense minst / høyst:** 1 time / 7 dager. For sensorer. Høyeste verdi gjelder også for lamper, knapper og lignende til de er lært.
- **Læringsfase for sensorer:** 7 dager. Enheter som bare gir lyd fra seg ved bruk, lærer alltid i 14 dager.
- **Stille og batteri under:** 30 %. Herfra heter det «Batteriet trolig tomt».
- **Fravær regnes som langt fra:** 24 timer. For «Gjenkjenn ferie».
- **Ventetid etter start:** 5 minutter. Ingen meldinger mens Homey starter.
- **Skriv logg:** av. Bare for feilsøking.

<details>
<summary>Vis bilde av innstillingssiden</summary>

<img src="bilder/no/einstellungen.png" alt="Fanen Innstillinger med valg av enheter, gjenkjenning og feriemodus" width="320">

</details>

Den runde knappen **«?»** øverst til høyre åpner **Hjelp** med alle forklaringene, som kan foldes ut.

[↑ Til innholdet](#innhold)

## 13. Vanlige spørsmål og feil

Trykk på et spørsmål for å se svaret.

<details>
<summary><b>Det kommer ingen push</b></summary>

Sett opp en av de to veiene under **Meldinger → Push til telefonen** og send en testmelding ([kapittel 5](#5-meldinger)).

</details>

<details>
<summary><b>Meldinger kommer to ganger</b></summary>

For dette tilfellet er både tidslinjen med push og Flow krysset av. Fjern ett av de to kryssene.

</details>

<details>
<summary><b>«Livstegn» mangler i Homeys innstillinger for tidslinjen</b></summary>

Det vises først etter den første meldingen. Trykk én gang på **Send testmelding**.

</details>

<details>
<summary><b>En enhet står som «gir ikke lyd fra seg», men fungerer</b></summary>

Den endrer seg sjelden. Skriv inn en lengre tid under **Egne verdier** på siden til enheten, eller sett den på pause.

</details>

<details>
<summary><b>I ferien står knapper eller vinduskontakter som stille</b></summary>

Slå på **feriemodus** ([kapittel 8](#8-feriemodus)).

</details>

<details>
<summary><b>En enhet meldes som stille til tross for feriemodus</b></summary>

Den gir ellers lyd fra seg jevnlig, derfor overvåkes den fortsatt. Velg *nei* for **Fortsett overvåkingen i ferien** under **Egne verdier** på siden til enheten.

</details>

<details>
<summary><b>Melding med «Lærer fortsatt denne enheten til …, falsk alarm mulig»</b></summary>

Enheten er ny. Grensen blir mer nøyaktig de neste dagene.

</details>

<details>
<summary><b>En enhet viser ingen prosentverdi</b></summary>

Den sender bare en batterialarm. Da teller bare den.

</details>

<details>
<summary><b>Et hjemmebatteri eller en robotstøvsuger med tomt batteri meldes ikke</b></summary>

Det er meningen, fordi disse enhetene lades hele tiden. Med en egen verdi på enheten melder appen dem likevel ([kapittel 7](#7-batterier)).

</details>

<details>
<summary><b>«Batteri byttet» kommer ikke med en gang</b></summary>

Appen venter i 3 timer for å se om det nye nivået holder seg. På siden til enheten kan du også registrere byttet med en gang.

</details>

<details>
<summary><b>Ingen prognose</b></summary>

Det finnes for lite historikk ennå, eller enheten oppgir bare nivået i grove trinn.

</details>

<details>
<summary><b>På handlelisten står det «ukjent type»</b></summary>

Angi typen for modellen under **Innstillinger → Batterityper**.

</details>

<details>
<summary><b>Rett etter en omstart kommer det ingenting</b></summary>

De første 5 minuttene melder appen ingen nye problemer.

</details>

<details>
<summary><b>En Flow med «Problem oppdaget» starter ikke</b></summary>

Kryss av for **Flow** for dette tilfellet under **Meldinger**, og sjekk at enheten overvåkes.

</details>

<details>
<summary><b><i>Livstegn starter fortsatt …</i></b></summary>

Vent noen minutter og prøv igjen.

</details>

**Ved problemer:** slå på loggen under **Innstillinger → Avansert** (den inneholder enhetsnavn), gjenskap problemet og send en **diagnoserapport** fra appens side. Spørsmål og tilbakemeldinger er velkomne i Homey-forumet: https://community.homey.app/t/164267

[↑ Til innholdet](#innhold)

## 14. Nytt i de siste versjonene

- **0.6.2:** Et krasj i 0.6.1 omtrent ti minutter etter start er rettet.
- **0.6.1:** Appen trenger mindre minne. Betjening og meldinger er uendret.
- **0.6.0:** [Feriemodus](#8-feriemodus) er ny. Enheter fra apper som Zigbee2MQTT skilles etter modell.
- **0.5.3:** Faller flere enheter ut sammen, kommer det én melding i stedet for mange. En omstart av Homey teller ikke lenger som livstegn.
- **0.5.2:** Avbrudd læres ikke lenger som en normal pause.

[↑ Til innholdet](#innhold)

[‹ Alle veiledninger](../README.no.md)
