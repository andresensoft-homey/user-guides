<!-- Diese Seite wird automatisch übernommen, bitte nicht hier ändern. -->

[‹ Alle veiledninger](../README.no.md)

# Døgnrytme for Homey – Veiledning

🌐 [Deutsch](README.md) · [English](README.en.md) · [Nederlands](README.nl.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Svenska](README.sv.md) · **Norsk** · [Dansk](README.da.md)

<img src="bilder/icon-app.png" alt="Appikonet til Døgnrytme: stolper og klokke på oransje" width="96">

**Versjon 2.1.0** · Desember 2026 · [Appen i Homey App Store](https://homey.app/a/com.andresensoft.dailyrhythm/) · [Spørsmål i forumet](https://community.homey.app/t/161782)

**Døgnrytme** lærer når noe skjer hjemme hos deg hver dag, for eksempel når du kommer hjem eller står opp, og starter Flows i god tid før.

> ℹ️ I App Store ligger versjon 2.0.3. Alt med tillegget **«fra versjon 2.1.0»** finnes allerede i [testversjonen](https://homey.app/a/com.andresensoft.dailyrhythm/test/) og kommer senere i butikken.

> 🔁 **Bruker du fortsatt den gamle appen «Døgnrytme Legacy»** (grått ikon)? Den nye henter hendelsene dine og alt som er lært. Hvordan du gjør det, står i [kapittel 12](#12-flytting-fra-den-gamle-appen).

## Innhold

1. [Hva appen er til for](#1-hva-appen-er-til-for)
2. [Installasjon](#2-installasjon)
3. [Legge til en hendelse](#3-legge-til-en-hendelse)
4. [Melde hendelser](#4-melde-hendelser)
5. [Slik lærer appen](#5-slik-lærer-appen)
6. [Innstillinger for en hendelse](#6-innstillinger-for-en-hendelse)
7. [Flow-kort](#7-flow-kort)
8. [Eksempler](#8-eksempler)
9. [Ferie, fridager og unntak](#9-ferie-fridager-og-unntak)
10. [Innstillingssiden til appen](#10-innstillingssiden-til-appen)
11. [Widgeter for dashbordet](#11-widgeter-for-dashbordet)
12. [Flytting fra den gamle appen](#12-flytting-fra-den-gamle-appen)
13. [Vanlige spørsmål](#13-vanlige-spørsmål)
14. [Nytt i de siste versjonene](#14-nytt-i-de-siste-versjonene)

**Rask hjelp:** [Legge til en hendelse](#3-legge-til-en-hendelse) · [Forvarme](#8-eksempler) · [Ferie og fridager](#9-ferie-fridager-og-unntak) · [Flytte fra den gamle appen](#12-flytting-fra-den-gamle-appen) · [Vanlige spørsmål](#13-vanlige-spørsmål)

Trykk på bildene for å se dem større.

## 1. Hva appen er til for

Mye skjer hver dag på omtrent samme tid: Du kommer hjem, står opp, legger deg. Døgnrytme lærer når slike hendelser vanligvis skjer hver ukedag, og starter Flows i god tid før. Uteblir en hendelse, kan appen starte en Flow for det også.

Eksempler:

- **Ankomst:** Gulvvarmen begynner å forvarme to timer før.
- **Stå opp:** Varmtvannet eller håndkletørkeren er klar i tide.
- **Leggetid:** Lyset dempes, soverommet luftes.

Appen styrer ingen enheter selv. Den gir bare prognosen. Hva som skal skje, bestemmer du i dine Flows. På dashbordet viser widgeter hva som venter i dag ([kapittel 11](#11-widgeter-for-dashbordet)). Alle data blir på din Homey.

[↑ Til innholdet](#innhold)

## 2. Installasjon

Du trenger en **Homey Pro** med Homey 12.4.5 eller nyere.

1. Åpne siden i Homey App Store: https://homey.app/a/com.andresensoft.dailyrhythm/
2. Trykk på **Installer** og velg din Homey.

Ved installasjonen viser Homey en tillatelse for den gamle appen Døgnrytme. Med den henter den nye appen dataene dine ved flyttingen. Mer får den ikke lov til.

Du trenger ingen enhet. Fra versjon 2.1.0 kan du legge til to brytere for ferie og fridager hvis du vil ([kapittel 9](#9-ferie-fridager-og-unntak)).

Appen finnes på tysk, engelsk, nederlandsk, fransk, italiensk, spansk, svensk, norsk og dansk. Den bruker språket på din Homey, og engelsk for andre språk.

[↑ Til innholdet](#innhold)

## 3. Legge til en hendelse

1. Åpne **Mer → Apper → Døgnrytme → Innstillinger** i Homey-appen og trykk på **Legg til hendelse**.
2. Velg en **mal** (se nedenfor).
3. Skriv inn et **navn**, f.eks. «Ankomst» eller «Ankomst Alex», og trykk på **Opprett**.

Du kan legge til så mange hendelser du vil, f.eks. én per person.

| Mal | Forhåndsinnstilling |
|---|---|
| **Ankomst** | Tilstand: på = hjemme, av = borte. Langt «av» teller som ferie. |
| **Stå opp** | Tidspunkt: første melding mellom 04:00 og 12:00 |
| **Leggetid** | Tidspunkt: siste melding mellom 19:00 og 04:00 |
| **Egen hendelse som tidspunkt** | første melding den dagen |
| **Egen hendelse med tilstand på/av** | som Ankomst, men uten ferie |

Forskjellen mellom tilstand og tidspunkt står i [kapittel 4](#4-melde-hendelser).

[↑ Til innholdet](#innhold)

## 4. Melde hendelser

Appen vet bare det du melder til den. Det finnes en Flow-handling for hver type hendelse:

### Tilstand på/av

Handlingen heter **Meld tilstand for …: på / av**. Eksempel Ankomst:

| Når … | Så … |
|---|---|
| Ytterdøren er låst opp | Meld tilstand for Ankomst: **på** |
| Ytterdøren er låst | Meld tilstand for Ankomst: **av** |

Hendelsen skjer når tilstanden etter en minste av-tid (standard 2 timer «av») skifter til «på» og blir slik minst i bekreftelsestiden (standard 5 minutter). Å låse opp et øyeblikk når du går, og korte ærend teller altså ikke.

### Tidspunkt

Handlingen heter **Meld …**. Eksempel Stå opp:

| Når … | Så … |
|---|---|
| Soveromslampen er slått på | Meld Stå opp |

Hver dag teller den **første** eller den **siste** meldingen i tidsvinduet. Meldinger med mindre enn 10 minutters mellomrom teller som én. En bevegelsessensor som melder hele tiden, er altså ikke noe problem.

> 💡 Jo mer pålitelig meldingen er, desto bedre blir prognosen. Dørlås, lysbryter eller bevegelsessensor egner seg godt.

[↑ Til innholdet](#innhold)

## 5. Slik lærer appen

- **Prognose:** Appen tar de 4 siste like ukedagene, f.eks. de 4 siste mandagene, og regner ut medianen. En enkelt avviker flytter den knapt.
- **Lignende ukedager:** Ligger den vanlige tiden for andre ukedager innenfor samme toleranse, teller disse dagene halvt med, f.eks. tir–fre for mandag. En enkelt uvanlig dag veier da mindre. I uketabellen står det da f.eks. «med tir, ons». Ukedager med egen tid, som helgen, holdes atskilt. Du kan slå det av under «Avansert» ([kapittel 6](#6-innstillinger-for-en-hendelse)).
- **Sikkerhet:** andelen av disse dagene der hendelsen skjedde innenfor ±30 minutter fra forventet tid. Dager uten hendelsen (f.eks. hjemmekontor for «Ankomst») teller imot.
- **Læringsfase:** En ukedag trenger 3 treff for en egen prognose. Fram til da bruker appen alle hverdager (man–fre) eller helgen samlet og viser «Foreløpig», med halv sikkerhet. Etter omtrent 3 uker har hver ukedag en egen prognose.
- **Ikke noe fast mønster:** Skjer en hendelse aldri eller sjelden på en ukedag, gir appen ingen prognose for den dagen.
- **Døgnskille:** I statistikken begynner en dag klokken 04:00. 00:30 hører altså fortsatt til kvelden før.
- **Neste forekomst:** Utløserne ser alltid på neste forventede forekomst. Er hendelsen ferdig eller uteblitt i dag, gjelder prognosen for i morgen med en gang. Derfor virker en forhåndstid også over midnatt og over 04:00.

### Hviletid (bare for tilstand)

Låser du døren innenfra om natten også, slår du på **«Av» i hviletiden er ikke et avbrudd** for hendelsen «Ankomst» og stiller inn hviletiden (standard 22:00–06:00).

- Å låse i hviletiden teller da som nattero. Å låse opp om morgenen er ingen ankomst.
- Kommer du hjem i hviletiden og låser innenfra med en gang, teller det som ankomst.
- Går du tidlig hjemmefra, f.eks. 05:30, viser appen først «nattero». Varer «av» til 3 timer etter slutten av hviletiden, teller det i ettertid som at du gikk.

[↑ Til innholdet](#innhold)

## 6. Innstillinger for en hendelse

Trykk på en hendelse på innstillingssiden til appen, gå ned til **Innstillinger**, endre verdiene og trykk på **Lagre**. Endringer virker også bakover i tid: Appen vurderer alle lagrede meldinger på nytt.

**For alle hendelser**

- **Prognose disse dagene** (standard: alle dager): knappene man til søn. Bortvalgte dager har verken prognose eller utløsere, men appen fortsetter å lære. Minst én dag må være valgt.
- **Minste sikkerhet for utløsere** (50 %): Under dette starter ikke utløseren «før / etter forventet tid».

**Bare for tilstand på/av**

- **Bekreftelsestid** (5 min): så lenge må «på» vare.
- **Minste av-tid** (2 h): så lenge må det ha vært «av» før.

**Bare for tidspunkt**

- **Tidsvindu fra / til** (avhenger av malen): Bare meldinger innenfor teller. 04:00 til 04:00 er hele dagen.
- **Hvilken melding teller** (første eller siste): den første f.eks. for å stå opp, den siste for leggetid.

### Avansert

Felt du sjeldnere trenger, er skjult. Ved siden av «Avansert» ser du «standard» eller «endret (n)», og med en knapp setter du dem tilbake til verdiene fra malen.

- **Like ukedager som brukes** (4): 3 til 8, se [kapittel 5](#5-slik-lærer-appen).
- **Minste antall treff** (3): fra når en ukedag får en egen prognose.
- **Toleranse** (30 min): ± rundt forventet tid. Så lenge regnes en «før»-utløser fortsatt som i tide.
- **Ta med lignende ukedager** (på): se [kapittel 5](#5-slik-lærer-appen).

Bare for tilstand:

- **«Av» i hviletiden er ikke et avbrudd** (av) og **Hviletid fra / til** (22:00 / 06:00): se [kapittel 5](#5-slik-lærer-appen).
- **Langt «av» er ferie for alle hendelser** (på for Ankomst) og **Ferie etter** (36 h): se [kapittel 9](#9-ferie-fridager-og-unntak).

[↑ Til innholdet](#innhold)

## 7. Flow-kort

På alle kort med «…» velger du hendelsen fra listen.

### Når …

- **…: … minutter før / etter forventet tid, bare hvis det ikke har skjedd ennå / alltid:**
  - Starter én gang per forekomst med denne avstanden til forventet tid, 0 til 1440 minutter, også over midnatt og over 04:00.
  - **før + bare hvis det ikke har skjedd ennå:** forhåndstiden, f.eks. for å forvarme. For hendelser med tilstand bare så lenge tilstanden er «av». Var du fortsatt hjemme på det tidspunktet og går senere, starter kortet når du går.
  - **etter + bare hvis det ikke har skjedd ennå:** «har ikke skjedd innen da», f.eks. for å stoppe forvarmingen hvis du ikke er hjemme 45 minutter etter den vanlige tiden.
  - **etter + alltid:** X minutter etter forventet tid, enten hendelsen har skjedd eller ikke.
  - Kortet starter ikke under minste sikkerhet for hendelsen, ved pause, ferie, «sett ut i dag» eller på en unntaksdag uten utløsere.
  - Tidspunkter som ble gått glipp av (f.eks. etter en omstart), tar kortet igjen: «før» til slutten av toleransen, «etter» høyst 60 minutter for sent.
  - Tagger: forventet tid, sikkerhet, typisk avvik, har allerede skjedd (ja/nei).
- **… oppdaget:** Appen har telt hendelsen. Tagger: tid, avvik fra prognosen i minutter.
- **Tilstand for … meldt:** starter ved hver melding «på» eller «av», med en gang og også når tilstanden ikke har endret seg. I motsetning til «… oppdaget» altså også når du går. Tagger: tilstand (på/av), «Tilstanden er på» (ja/nei), tid. Bare for hendelser med tilstand.
- **Ny prognose for …:** når prognosen for neste forekomst endrer seg: klokken 04:00, ved nye data og rett etter at hendelsen i dag er ferdig eller uteblitt (da for i morgen).
- **Ferie oppdaget automatisk** (fra versjon 2.1.0): når en ankomst har vært «av» lenger enn innstilt under «Ferie etter» og alle prognoser derfor hviler. Starter ikke ved en pause via Flow eller bryter. Tagg: «Siden», begynnelsen på fraværet.
- **Ferie avsluttet** (fra versjon 2.1.0): når den oppdagede ferien er over etter den bekreftede ankomsten. Tagg: «Siden».

### Og …

- **… er (ikke) forventet innen … minutter:** sant så lenge neste forekomst ikke har skjedd ennå og er høyst så mange minutter unna, også over 04:00.
- **… har / har ikke skjedd i dag**
- **Sikkerheten for … er minst / er under … %:** sikkerheten for neste forekomst, samme verdi som i taggen «Sikkerhet».
- **Prognoser er (ikke) satt på pause:** satt på pause av en Flow eller på grunn av ferie.
- **I dag er (ikke) en unntaksdag**
- **Dager behandles (ikke) som …** (fra versjon 2.1.0): sant så lenge «Behandle dager fra i dag som …» gjelder med denne ukedagen. «Behandle i dag som …» for en enkelt dag teller ikke.

### Så …

- **Meld …** (for tidspunkter)
- **Meld tilstand for …: på / av** (for tilstander)
- **Sett ut prognosen for … i dag:** ingen utløsere for neste forekomst, dagen læres ikke. Har hendelsen allerede skjedd i dag, gjelder det i morgen.
- **Behandle i dag som …:** for helligdager, gjelder alle hendelser. Mellom 00:00 og 04:00 gjelder det den nye kalenderdagen. Med den virkelige ukedagen opphever du det igjen.
- **Merk i dag som …:** unntaksdag der utløserne fortsetter, unntaksdag uten flere utløsere eller vanlig dag ([kapittel 9](#9-ferie-fridager-og-unntak)). Mellom 00:00 og 04:00 gjelder det den nye kalenderdagen.
- **Sett alle prognoser på pause i … dager:** fra i dag, f.eks. før en ferie. Etter mer enn 90 dagers pause begynner læringen på nytt, fordi appen bare lagrer meldinger i 90 dager.
- **Sett alle prognoser på pause inntil videre** (fra versjon 2.1.0): fra i dag, uten sluttdato, til «Avslutt pause».
- **Behandle dager fra i dag som …** (fra versjon 2.1.0): Hver dag gjelder for alle hendelser som den valgte ukedagen, f.eks. for fridager hjemme ([kapittel 9](#9-ferie-fridager-og-unntak)).
- **Gjenopprett vanlige ukedager** (fra versjon 2.1.0): avslutter «Behandle dager fra i dag som …» og opphever også «Behandle i dag som …».
- **Avslutt pause:** avslutter pausen og opphever «sett ut i dag» for alle hendelser.

### Tagger for alle Flows

For hver hendelse finnes det tre globale tagger: «Ankomst: forventet tid», «Ankomst: sikkerhet» og «Ankomst: neste dag» (ukedag), alltid med navnet på hendelsen. De gjelder **neste** forekomst, altså allerede i morgen når du har stått opp. Du kan bruke dem i alle Flows, f.eks. i et varsel.

[↑ Til innholdet](#innhold)

## 8. Eksempler

### Forvarme før ankomsten din

Opprett en logikkvariabel **Forvarme** (ja/nei) og disse Flows:

| Når … | Så … |
|---|---|
| Ankomst: **120** minutter **før** forventet tid, bare hvis det ikke har skjedd ennå | Forvarme = ja |
| Ankomst: **45** minutter **etter** forventet tid, bare hvis det ikke har skjedd ennå | Forvarme = nei |
| Ytterdøren er låst opp | Forvarme = nei |

I varme-Flows behandler du «Forvarme = ja» som «noen er hjemme». Når du kommer hjem, tar den vanlige tilstedeværelsen over.

### Flere ideer

- *Stå opp: 120 minutter før forventet tid* → gulvvarmen på badet på (når du står opp 05:00, altså 03:00).
- *Stå opp: 60 minutter etter forventet tid, alltid* → senk varmen på badet igjen.
- *Leggetid: 15 minutter før forventet tid* → demp lyset i stuen.
- *Ankomst: 30 minutter etter forventet tid, bare hvis det ikke har skjedd ennå* → varsel «Senere i dag?».

> 💡 De første ukene holder det å se på. På innstillingssiden ser du hvor godt prognosen passer til vanene dine.

[↑ Til innholdet](#innhold)

## 9. Ferie, fridager og unntak

**Hva passer til din situasjon?**

| Situasjon | Hva du bruker |
|---|---|
| Du er på reise | ingenting, med en hendelse «Ankomst» oppdager appen det selv, eller bryteren **Ferie** |
| Du har fri og er hjemme | bryteren **Fri hjemme** |
| I dag er en helligdag | **Behandle i dag som søndag** |
| En enkelt hendelse passer ikke i dag, f.eks. hjemmekontor | **Sett ut prognosen for … i dag** |
| Hele dagen er annerledes, f.eks. fordi noen er syk | **Unntaksdag** |
| En hendelse finnes bare på visse ukedager | **Prognose disse dagene** |

### Ferie

**Automatisk:** For hendelser med «Langt «av» er ferie for alle hendelser» (malen Ankomst) oppdager appen ferie selv så snart tilstanden har vært «av» i mer enn 36 timer. Da hviler alle prognoser, og disse dagene læres ikke for noen hendelse. Med neste ankomst er ferien over.

**Sette på pause selv:** Vil du ha ro allerede fra avreisen, finnes det tre måter. Dager på pause utløser ingenting og læres normalt ikke.

- Slå på bryteren **Ferie** (fra versjon 2.1.0, se nedenfor)
- Kortet **Sett alle prognoser på pause inntil videre** (fra versjon 2.1.0), avsluttes med **Avslutt pause**
- Kortet **Sett alle prognoser på pause i … dager**, slutter av seg selv

### Fridager hjemme

Fra versjon 2.1.0 gjør **Behandle dager fra i dag som lørdag** hver dag til en lørdag, uten en daglig Flow. Det gjelder alle hendelser, og utløserne fortsetter med lørdagstidene. **Gjenopprett vanlige ukedager** avslutter det. Enda enklere er bryteren **Fri hjemme**.

Har du valgt bort lørdag for en hendelse under «Prognose disse dagene», utløser den ingenting i denne perioden.

### To brytere: «Ferie» og «Fri hjemme» (fra versjon 2.1.0)

<img src="bilder/device-vacation.png" alt="Enheten Ferie: bryter med koffert" width="110"> <img src="bilder/device-home.png" alt="Enheten Fri hjemme: bryter med hus og kopp" width="110">

Appen har to enheter som du trykker på som en hvilken som helst bryter, legger på dashbordet eller styrer i Flows. Slik legger du dem til: **Enheter → + → Døgnrytme**, deretter **Bryter Ferie** eller **Bryter Fri hjemme**.

- **Ferie:** på = pause uten sluttdato, av = avslutt pausen.
- **Fri hjemme:** på = hver dag som lørdag, av = vanlige ukedager. En annen ukedag velger du i enhetens innstillinger under **Behandle dager som**.

Bryterne viser alltid den virkelige stillingen, også når en Flow har endret den. Automatisk oppdaget ferie vises ikke på bryteren «Ferie», for det er ingen pause.

### Modus: Hva gjelder nå? (fra versjon 2.1.0)

<img src="bilder/no/mode.png" alt="Delen Modus: hver dag som lørdag, med de to valgene for læring" width="320">

Delen **Modus** i appinnstillingene og widgeten «Rutiner i dag» viser hva som gjelder nå og siden når, f.eks. «Hver dag som lørdag siden 12.10.».

<img src="bilder/no/widget-mode.png" alt="Widgeten Rutiner i dag med linjen Hver dag som lørdag siden 12.10." width="320">

Der bestemmer du også om appen skal fortsette å lære i denne tiden. Begge er av fra starten:

- **Lær dager «behandles som …»:** På betyr at fridagene teller for den valgte ukedagen.
- **Lær dager på pause:** På betyr at ingenting utløses, men meldingene fortsetter å telle. La det være av hvis du er på reise i pausen.

> ⚠️ **Mer enn 90 dager:** Appen lagrer meldinger i 90 dager. Varer en pause lenger, begynner læringen på nytt etterpå. Det samme gjelder «Behandle dager fra i dag som …» uten læring. Fra dag 30 viser delen «Modus» datoen.

### Helligdager

På en helligdag starter du **Behandle i dag som søndag**, f.eks. med en kalenderapp. Det gjelder alle hendelser og bare i dag.

### En enkelt hendelse passer ikke

- **Bare i dag:** **Sett ut prognosen for … i dag**, f.eks. ankomsten ved hjemmekontor. Dagen forstyrrer da ikke statistikken for denne hendelsen.
- **Faste fridager:** Trenger du f.eks. ankomsten bare på hverdager, velger du bare man til fre for hendelsen under **Prognose disse dagene**. Da utløses ingenting i helgen, og fredag kveld er neste forekomst mandag. En helligdag med «Behandle i dag som søndag» teller da også som fridag.

### Unntaksdager

<img src="bilder/no/exceptions.png" alt="Delen Unntaksdager med én foreslått dag" width="320">

- **Unntaksdag:** Er hele dagen annerledes, f.eks. fordi noen er syk, merker du den som unntaksdag. Den læres da ikke for **noen** hendelse. Det gjør du i appinnstillingene, i widgeten «Unntaksdag» eller med en Flow. Du velger om utløserne skal fortsette i dag eller ikke.
- **Uvanlige dager:** Avviker minst to hendelser på en dag, foreslår appen den. **Ikke tell** gjør den til en unntaksdag i ettertid, **Det stemmer** skjuler forslaget. Uten deg skjer det ingenting.
- **I ettertid for en enkelt hendelse:** Under «Historikk for de siste 8 ukene» tar du ut en dag med **ikke tell** og henter den tilbake med **tell igjen** ([kapittel 10](#10-innstillingssiden-til-appen)).

[↑ Til innholdet](#innhold)

## 10. Innstillingssiden til appen

Du åpner den via **Mer → Apper → Døgnrytme → Innstillinger**. Den har tre nivåer: oversikt, hendelse og undersider. Bildene viser eksempeldata.

### Oversikt

<img src="bilder/no/settings-overview.png" alt="Oversikt med hendelser, modus, unntaksdager og logg" width="320">

- **Hendelser:** ett kort per hendelse med forventet tid, nedtelling og sikkerhet, «ferdig» eller hvor langt læringen er kommet. Trykk på det for å åpne siden til hendelsen.
- **Modus** og **Unntaksdager:** se [kapittel 9](#9-ferie-fridager-og-unntak).
- **Logg:** skriver detaljer til appens logg, bare for feilsøking. Av som standard.
- **«?»** øverst til høyre åpner **Hjelp** med elleve kapitler du kan åpne.

### Siden for en hendelse

<img src="bilder/no/settings-event.png" alt="Siden for hendelsen Ankomst med neste forekomst, uken og historikk for mandag" width="320">

- **Neste forekomst:** tid, i dag eller i morgen, nedtelling, sikkerhet og status
- **Prognose per ukedag:** én stolpe per dag. Høyden viser sikkerheten, over står forventet tid. Grå stubber betyr: ingen prognose («···» lærer fortsatt, «–» ikke noe mønster, «fri» på bortvalgte dager).
- **Historikk for [ukedag]:** de siste like ukedagene som punkter. Streken er forventet tid, båndet toleransen, en ring en avviker.
- **Innstillinger:** se [kapittel 6](#6-innstillinger-for-en-hendelse)
- **Slett lærte data:** sletter meldinger og det som er lært, hendelsen blir værende.
- **Slett hendelse:** fjerner hendelsen med alle data. Flows med denne hendelsen viser deretter «Fant ikke hendelsen».

### Undersider

<img src="bilder/no/settings-history.png" alt="Historikk for de siste 8 ukene i mørk modus, med vurdering per dag" width="320">

- **Prognose per ukedag:** tid, sikkerhet, treff og merknad per ukedag
- **Historikk for de siste 8 ukene:** én linje per dag med den virkelige tiden, prognosen den gang, avviket og vurderingen
- **Siste meldinger:** de 30 siste meldingene med tid

Lyst og mørkt følger telefonen din. På iPhone blir det igjen en hvit stripe nederst i mørk modus. Den hører til Homey-appen.

### Vurdering i historikken

For hver dag ser du hvilken rolle den har i den gjeldende prognosen for sin ukedag:

| Vurdering | Betydning |
|---|---|
| ✓ telt | teller med og ligger innenfor toleransen rundt prognosen |
| ⚠ avviker (gul) | teller med, men ligger lenger unna. Flytter knapt medianen, men senker sikkerheten. |
| ✗ ingen forekomst | teller med, hendelsen skjedde ikke den dagen. Senker sikkerheten. |
| · for gammel | hører ikke lenger til de siste like ukedagene |
| ⊘ ikke telt (grå) | satt ut, på pause, ferie, unntaksdag, «som en annen ukedag» eller tatt ut av deg |
| · i dag | dagen er ikke over ennå |

På undersiden «Historikk for de siste 8 ukene» har hver dag **ikke tell**. Da tar du den helt ut av statistikken, f.eks. en dag med legetime. I stedet kommer den nærmeste eldre like ukedagen med. Med **tell igjen** henter du den tilbake; det virker også for dager der du har brukt «sett ut i dag». Pause og ferie oppheves bare via pausen eller ankomsten, en unntaksdag opphever du i oversikten med **tell igjen**.

### Status for en hendelse

- *Venter på første melding*
- *Lærer (2 av 3)*
- *Foreløpig: hverdager samlet* eller *helg samlet*
- *Prognose aktiv*
- *For usikker for utløsere*
- *Ikke noe fast mønster*
- *Ingen prognose i dag (fridag)*
- *Satt ut i dag*, *Satt på pause til og med …*, *Satt på pause inntil videre*, *Ferie oppdaget*, *Unntaksdag, ingen utløsere i dag*, *Skjedde ikke i dag*

Gjelder en annen ukedag i dag, står det f.eks. «· som søndag» bak.

[↑ Til innholdet](#innhold)

## 11. Widgeter for dashbordet

Det finnes fire widgeter. Tre av dem viser bare, widgeten «Unntaksdag» har knapper.

1. Legg til en widget på dashbordet i Homey-appen og velg **Døgnrytme** blant appene.
2. Velg en av widgetene. For «Hendelse» og «Hendelsesflis» velger du hendelsen i widgetinnstillingene. Uten valg viser de den første hendelsen i appinnstillingene.

Bildene viser eksempeldata.

### Rutiner i dag

Alle hendelser med forventet tid, nedtelling og sikkerhet. Du stiller inn rekkefølgen: etter forventet tid eller som i appinnstillingene.

<img src="bilder/no/widget-overview.png" alt="Widgeten Rutiner i dag med fire hendelser" width="320">

### Hendelse

Én hendelse i stort, med sikkerhet i % og prognosen for hver ukedag. I læringsfasen viser den hvor langt den er kommet.

<img src="bilder/no/widget-event.png" alt="Widgeten Hendelse: Ankomst 17:20 med prognose for uken" width="320">

<img src="bilder/no/widget-event-learning.png" alt="Widgeten Hendelse i læringsfasen: 0 av 3 dager" width="320">

### Hendelsesflis

Én hendelse i lite format.

<img src="bilder/no/widget-tile.png" alt="To hendelsesfliser: Ankomst og Stå opp" width="320">

### Unntaksdag

Viser om i dag er en vanlig dag eller en unntaksdag, og foreslåtte uvanlige dager. Med knappene merker du en dag og opphever det igjen. I widgetinnstillingene velger du om utløserne skal fortsette på en unntaksdag eller stoppe resten av dagen.

<img src="bilder/no/widget-exception.png" alt="Widgeten Unntaksdag med én foreslått dag" width="320">

### Hva visningene betyr

| Visning | Betydning |
|---|---|
| **17:20**, «om 2 t 42 min» | forventet tid i dag og tiden til da. Når det er så langt, står det «forventet nå». |
| Stolpe | Sikkerhet. Gult betyr: under minste sikkerhet, da starter ikke utløserne. |
| grønn hake med tid | har allerede skjedd i dag, under det forventet tid og «i morgen …» |
| overstreket tid | skjedde ikke i dag |
| ● **lærer**, «mandag: 1 av 3 dager» | læringsfase: så mange av de nødvendige treffene har dagens ukedag allerede |
| «Første prognose tidligst tor 1.10.» | den tidligste dagen med en prognose hvis hendelsen skjer hver dag fra i dag |
| grått, «hviler i dag» | pause eller ferie, årsaken står øverst i widgeten. Ved «satt ut i dag» står det rett ved hendelsen. |
| «Hver dag som lørdag siden 12.10.» eller «Pause siden …» | modusen som gjelder, øverst i «Rutiner i dag» (fra versjon 2.1.0, [kapittel 9](#9-ferie-fridager-og-unntak)) |
| «foreløpig» | prognosen kommer fra hverdagene eller helgen samlet |
| grått, «Ingen prognose i dag (fridag) · man 17:00» | dagen er valgt bort for hendelsen, bak står neste forekomst. I uken står det «fri». |
| «Venter på første melding» | det har ikke kommet noen melding for hendelsen ennå |

**Symboler:** dør for ankomst, sol for å stå opp, måne for leggetid, klokke for egne hendelser. Symbolet avhenger av malen hendelsen ble opprettet med.

Widgetene oppdateres ved hver melding og hvert minutt. Lyst og mørkt følger dashbordet.

[↑ Til innholdet](#innhold)

## 12. Flytting fra den gamle appen

Siden versjon 2.0 er Døgnrytme en ny app i App Store. Den gamle appen heter nå **«Døgnrytme Legacy»** og har et grått ikon. Den virker til du har byttet, men videreutvikles ikke. Den gamle og den nye kan kjøre samtidig.

**Dette henter den nye appen selv:** hendelser med alle innstillinger, alt som er lært, unntaksdager, helligdager og pauser.

**Dette skjer ikke automatisk:** Flows og widgeter bytter du for hånd, for Homey lar ikke apper endre dem.

### Slik flytter du

1. **Oppdater den gamle appen.** Den trenger minst versjon 1.2.2, ellers kan den ikke gi fra seg dataene.
2. **Installer den nye appen** og åpne innstillingene. Har den ingen egne hendelser ennå, henter den alt fra den gamle appen ved første start. Øverst vises delen **«Flytting fra den gamle appen»** med datoen dataene ble hentet.
3. **Bytt i Flows:** Erstatt i hver Flow kortene fra den gamle appen med kortene med samme navn fra den nye, også taggene. For de gamle kortene «… forventet om … minutter» og «… skjedde ikke» bruker du kortet «… minutter før / etter forventet tid, bare hvis det ikke har skjedd ennå».
4. **Bytt widgeter:** Legg til widgetene fra den nye appen på dashbordet og fjern de gamle.
5. **Hent siste stand:** Så lenge dine Flows fortsatt melder til den gamle appen, er det bare den som lærer videre. Trykk én gang på **Hent på nytt** når du har byttet. Det erstatter alle hendelser i den nye appen med dem fra den gamle. Den nye appen beholder en pågående «Behandle dager fra i dag som …», en pause uten slutt og valgene dine for læring (fra versjon 2.1.0).
6. **Fjern den gamle appen.**

<img src="bilder/no/move.png" alt="Delen Flytting fra den gamle appen i appinnstillingene" width="320">

> ⚠️ Har du allerede opprettet egne hendelser i den nye appen, henter den ingenting selv. Trykk da på **Hent data**. De nye hendelsene dine blir da erstattet.

### Hvis du blir værende på den gamle appen

Den gamle appen (versjon 1.2.3) lærer og regner på samme måte, så det meste i denne veiledningen gjelder også den. Dette finnes bare i den nye appen:

- alt med tillegget «fra versjon 2.1.0»: bryterne «Ferie» og «Fri hjemme», pause uten slutt, «Behandle dager fra i dag som …» og utløserne for ferie
- **Rettelser fra 2.0.3:** I den gamle appen kan «Sett ut prognosen for … i dag» også treffe neste dag i læringsfasen eller når du bruker det en gang til. Etter en sen ankomst blir også «Skjedde ikke i dag» stående der.

[↑ Til innholdet](#innhold)

## 13. Vanlige spørsmål

Trykk på et spørsmål for å se svaret.

<details>
<summary><b>Etter noen dager er det fortsatt ingen prognose</b></summary>

For hverdagene samlet trenger appen 3 treff, for hver enkelt ukedag omtrent 3 uker. Se under «Siste meldinger» om meldingene kommer fram.

</details>

<details>
<summary><b>På kortet står det «Ingen hendelser ennå»</b></summary>

Legg først til en hendelse i appinnstillingene.

</details>

<details>
<summary><b>Hendelsen min mangler under «Meld tilstand»</b></summary>

Den er opprettet som tidspunkt. Bruk «Meld …» eller legg til en hendelse med tilstand på/av.

</details>

<details>
<summary><b>Om morgenen oppdages en ankomst, selv om jeg bare låste opp døren</b></summary>

Døren låses om natten. Slå på hviletiden for hendelsen ([kapittel 5](#5-slik-lærer-appen)).

</details>

<details>
<summary><b>Etter at jeg har stått opp, viser taggen «forventet tid» allerede tiden for i morgen</b></summary>

Det er meningen: Taggene gjelder neste forekomst. Om det allerede har skjedd i dag, sjekker du med «… har skjedd i dag».

</details>

<details>
<summary><b>«… før forventet tid» starter ikke</b></summary>

- Hendelsen har allerede skjedd i dag, eller tilstanden var «på» på det tidspunktet. Da starter kortet så snart den skifter til «av».
- Sikkerheten ligger under minste sikkerhet (status «For usikker for utløsere»).
- Det er pause, ferie eller en unntaksdag uten utløsere, hendelsen er satt ut i dag, eller dagen er valgt bort under «Prognose disse dagene». Hva som gjelder nå, viser delen «Modus» (fra versjon 2.1.0).

</details>

<details>
<summary><b>Bryteren «Ferie» er av, selv om appen har oppdaget ferie</b></summary>

Det er meningen. Bryteren viser bare en pause du har startet selv. Den oppdagede ferien ser du i widgeten og i appinnstillingene, og med «Ferie oppdaget automatisk» kan du starte en Flow (fra versjon 2.1.0).

</details>

<details>
<summary><b>Widgeten «Hendelse» viser en annen hendelse enn jeg vil</b></summary>

Velg hendelsen i widgetinnstillingene. Uten valg viser den den første hendelsen i appinnstillingene.

</details>

<details>
<summary><b>I widgeten står det «Fant ikke hendelsen»</b></summary>

Hendelsen er slettet. Velg en annen i widgetinnstillingene.

</details>

<details>
<summary><b>Den første prognosen kommer senere enn det som står i widgeten</b></summary>

Widgeten viser den tidligste dagen hvis hendelsen skjer hver dag fra i dag. Dager uten melding, pauser eller ferie skyver den bakover.

</details>

<details>
<summary><b>Jeg har gitt en hendelse nytt navn, kortet viser fortsatt det gamle</b></summary>

Kortet virker fortsatt. Velg hendelsen på nytt for å se det nye navnet.

</details>

<details>
<summary><b>En enkelt dag passer ikke i det hele tatt (avviker)</b></summary>

I historikken er den merket med gult. Den flytter knapt medianen, men senker sikkerheten. Var dagen et unntak, tar du den ut med «ikke tell».

</details>

<details>
<summary><b>Jeg vil starte en Flow også når jeg går</b></summary>

Bruk utløseren «Tilstand for … meldt» og sjekk taggen «Tilstanden er på» i Flow. «… oppdaget» starter bare ved ankomsten.

</details>

<details>
<summary><b>«Oppdater først den gamle appen til versjon 1.2.2 eller nyere.»</b></summary>

Den gamle appen er for gammel for flyttingen. Oppdater den i Homey-appen og åpne innstillingene til den nye appen igjen.

</details>

<details>
<summary><b>«Den gamle appen svarer ikke. Kjører den?»</b></summary>

Den gamle appen er installert, men stoppet eller i ferd med å starte. Start den og trykk på «Hent data».

</details>

<details>
<summary><b>«Den gamle appen har ingen hendelser, det er ingenting å hente.»</b></summary>

Det er ikke opprettet noen hendelse i den gamle appen. Legg til hendelsene dine direkte i den nye appen ([kapittel 3](#3-legge-til-en-hendelse)).

</details>

<details>
<summary><b>Hva skjer når klokken stilles til sommertid eller vintertid?</b></summary>

Ingenting spesielt. Appen regner i lokal tid, 17:00 forblir 17:00.

</details>

<details>
<summary><b>Hvilke data lagrer appen?</b></summary>

Tidene for meldingene dine fra de siste 90 dagene og unntakene dine, lokalt på Homey. Appen sender ingenting til skyen.

</details>

### Få hjelp

Spør i Homey-forumet: [tysk](https://community.homey.app/t/161783) eller [engelsk](https://community.homey.app/t/161782).

Ved en feil hjelper en diagnoserapport:

1. Slå på bryteren **Slå på logg** helt nederst i appinnstillingene og vent til feilen oppstår igjen.
2. Åpne **Mer → Apper → Døgnrytme** i Homey-appen og send en **diagnoserapport**.
3. Skriv logg-ID-en som vises, i forumet.

[↑ Til innholdet](#innhold)

## 14. Nytt i de siste versjonene

- **2.1.0** (testversjon): Ferie og fridager uten en daglig Flow, med pause uten slutt, «Behandle dager fra i dag som …» og bryterne «Ferie» og «Fri hjemme». Nye utløsere «Ferie oppdaget automatisk» og «Ferie avsluttet». Innstillinger og widget viser modusen og siden når den gjelder ([kapittel 9](#9-ferie-fridager-og-unntak)).
- **2.0.3:** «Sett ut prognosen for … i dag» treffer alltid riktig dag. «Hent data» sletter ikke lenger hendelsene dine hvis den gamle appen ikke har noen. Etter en sen ankomst stemmer statusen igjen.
- **2.0.1:** «Sett alle prognoser på pause i … dager» godtar mer enn 60 dager.
- **2.0.0:** Ny app i App Store med flytting fra den gamle ([kapittel 12](#12-flytting-fra-den-gamle-appen)).

[↑ Til innholdet](#innhold)

[‹ Alle veiledninger](../README.no.md)
