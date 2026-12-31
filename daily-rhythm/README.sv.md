<!-- Diese Seite wird automatisch übernommen, bitte nicht hier ändern. -->

[‹ Alla bruksanvisningar](../README.sv.md)

# Dygnsrytm för Homey – Guide

🌐 [Deutsch](README.md) · [English](README.en.md) · [Nederlands](README.nl.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · **Svenska** · [Norsk](README.no.md) · [Dansk](README.da.md)

<img src="bilder/icon-app.png" alt="Appikon för Dygnsrytm: staplar och klocka på orange" width="96">

**Version 2.1.0** · December 2026 · [Appen i Homey App Store](https://homey.app/a/com.andresensoft.dailyrhythm/) · [Frågor i forumet](https://community.homey.app/t/161782)

**Dygnsrytm** lär sig när något händer hemma hos dig varje dag, till exempel när du kommer hem eller stiger upp, och startar dina Flows i god tid innan.

> ℹ️ I App Store finns version 2.0.3. Allt med tillägget **”från version 2.1.0”** finns redan i [testversionen](https://homey.app/a/com.andresensoft.dailyrhythm/test/) och kommer senare till butiken.

> 🔁 **Använder du fortfarande den gamla appen ”Dygnsrytm Legacy”** (grå ikon)? Den nya hämtar dina händelser och allt som har lärts in. Hur det går till står i [kapitel 12](#12-flytt-från-den-gamla-appen).

## Innehåll

1. [Vad appen är till för](#1-vad-appen-är-till-för)
2. [Installation](#2-installation)
3. [Lägga till en händelse](#3-lägga-till-en-händelse)
4. [Rapportera händelser](#4-rapportera-händelser)
5. [Så lär sig appen](#5-så-lär-sig-appen)
6. [Inställningar för en händelse](#6-inställningar-för-en-händelse)
7. [Flow-kort](#7-flow-kort)
8. [Exempel](#8-exempel)
9. [Semester, lediga dagar och undantag](#9-semester-lediga-dagar-och-undantag)
10. [Appens inställningssida](#10-appens-inställningssida)
11. [Widgetar för instrumentpanelen](#11-widgetar-för-instrumentpanelen)
12. [Flytt från den gamla appen](#12-flytt-från-den-gamla-appen)
13. [Vanliga frågor](#13-vanliga-frågor)
14. [Nytt i de senaste versionerna](#14-nytt-i-de-senaste-versionerna)

**Snabb hjälp:** [Lägga till en händelse](#3-lägga-till-en-händelse) · [Förvärma](#8-exempel) · [Semester och lediga dagar](#9-semester-lediga-dagar-och-undantag) · [Flytta från den gamla appen](#12-flytt-från-den-gamla-appen) · [Vanliga frågor](#13-vanliga-frågor)

Tryck på bilderna för att se dem större.

## 1. Vad appen är till för

Mycket händer varje dag vid ungefär samma tid: du kommer hem, stiger upp, går och lägger dig. Dygnsrytm lär sig när sådana händelser brukar inträffa varje veckodag och startar dina Flows i god tid innan. Om en händelse uteblir kan appen starta ett Flow även för det.

Exempel:

- **Ankomst:** Golvvärmen börjar förvärma två timmar tidigare.
- **Uppstigning:** Varmvattnet eller handdukstorken är klar i tid.
- **Läggdags:** Ljuset dämpas, sovrummet vädras.

Appen styr inga enheter själv. Den ger bara prognosen. Vad som ska hända bestämmer du i dina Flows. På instrumentpanelen visar widgetar vad som väntar i dag ([kapitel 11](#11-widgetar-för-instrumentpanelen)). Alla data stannar på din Homey.

[↑ Till innehållet](#innehåll)

## 2. Installation

Du behöver en **Homey Pro** med Homey 12.4.5 eller senare.

1. Öppna sidan i Homey App Store: https://homey.app/a/com.andresensoft.dailyrhythm/
2. Tryck på **Installera** och välj din Homey.

Vid installationen visar Homey en behörighet för den gamla appen Dygnsrytm. Med den hämtar den nya appen dina data vid flytten. Mer än så får den inte göra.

Du behöver ingen enhet. Från version 2.1.0 kan du om du vill lägga till två brytare för semester och lediga dagar ([kapitel 9](#9-semester-lediga-dagar-och-undantag)).

Appen finns på tyska, engelska, nederländska, franska, italienska, spanska, svenska, norska och danska. Den använder språket i din Homey, och engelska för andra språk.

[↑ Till innehållet](#innehåll)

## 3. Lägga till en händelse

1. Öppna **Mer → Appar → Dygnsrytm → Inställningar** i Homey-appen och tryck på **Lägg till händelse**.
2. Välj en **mall** (se nedan).
3. Ange ett **namn**, t.ex. ”Ankomst” eller ”Ankomst Alex”, och tryck på **Skapa**.

Du kan lägga till så många händelser du vill, t.ex. en per person.

| Mall | Förinställning |
|---|---|
| **Ankomst** | Läge: på = hemma, av = borta. Långt ”av” räknas som semester. |
| **Uppstigning** | Tidpunkt: första rapporten mellan 04:00 och 12:00 |
| **Läggdags** | Tidpunkt: sista rapporten mellan 19:00 och 04:00 |
| **Egen händelse som tidpunkt** | första rapporten på dagen |
| **Egen händelse med läge på/av** | som Ankomst, men utan semester |

Skillnaden mellan läge och tidpunkt står i [kapitel 4](#4-rapportera-händelser).

[↑ Till innehållet](#innehåll)

## 4. Rapportera händelser

Appen vet bara det du rapporterar till den. Det finns en Flow-åtgärd för varje sorts händelse:

### Läge på/av

Åtgärden heter **Rapportera läge för …: på / av**. Exempel Ankomst:

| När … | Då … |
|---|---|
| Ytterdörren har låsts upp | Rapportera läge för Ankomst: **på** |
| Ytterdörren har låsts | Rapportera läge för Ankomst: **av** |

Händelsen inträffar när läget efter en minsta av-tid (standard 2 timmar ”av”) byter till ”på” och förblir så minst under bekräftelsetiden (standard 5 minuter). Att låsa upp en kort stund när du går och korta ärenden räknas alltså inte.

### Tidpunkt

Åtgärden heter **Rapportera …**. Exempel Uppstigning:

| När … | Då … |
|---|---|
| Sovrumslampan har tänts | Rapportera Uppstigning |

Varje dag räknas den **första** eller den **sista** rapporten i tidsfönstret. Rapporter med mindre än 10 minuters mellanrum räknas som en. En rörelsesensor som rapporterar hela tiden är alltså inget problem.

> 💡 Ju pålitligare rapporten är, desto bättre blir prognosen. Dörrlås, strömbrytare eller rörelsesensor passar bra.

[↑ Till innehållet](#innehåll)

## 5. Så lär sig appen

- **Prognos:** Appen tar de 4 senaste likadana veckodagarna, t.ex. de 4 senaste måndagarna, och räknar ut medianen. En enstaka avvikare flyttar den knappt.
- **Liknande veckodagar:** Ligger den vanliga tiden för andra veckodagar inom samma tolerans räknas de dagarna till hälften, t.ex. tis–fre för måndag. En enstaka ovanlig dag väger då mindre. I veckotabellen står det då t.ex. ”med tis, ons”. Veckodagar med egen tid, som helgen, hålls isär. Du kan stänga av det under ”Avancerat” ([kapitel 6](#6-inställningar-för-en-händelse)).
- **Säkerhet:** andelen av dessa dagar då händelsen inträffade inom ±30 minuter från den förväntade tiden. Dagar utan händelsen (t.ex. hemarbete vid ”Ankomst”) räknas emot.
- **Inlärningsfas:** En veckodag behöver 3 träffar för en egen prognos. Tills dess använder appen alla vardagar (mån–fre) eller helgen tillsammans och visar ”Preliminär”, med halv säkerhet. Efter ungefär 3 veckor har varje veckodag en egen prognos.
- **Inget regelbundet mönster:** Om en händelse aldrig eller sällan inträffar på en veckodag gör appen ingen prognos för den dagen.
- **Dygnsgräns:** I statistiken börjar en dag klockan 04:00. 00:30 hör alltså fortfarande till kvällen innan.
- **Nästa tillfälle:** Utlösarna ser alltid till nästa förväntade tillfälle. Om händelsen är klar eller har uteblivit i dag gäller genast prognosen för i morgon. Därför fungerar en framförhållning även över midnatt och över 04:00.

### Vilotid (bara för läge)

Låser du dörren även inifrån på natten slår du för händelsen ”Ankomst” på **”Av” under vilotiden är inget avbrott** och ställer in vilotiden (standard 22:00–06:00).

- Att låsa under vilotiden räknas då som nattvila. Att låsa upp på morgonen är ingen ankomst.
- Kommer du hem under vilotiden och låser inifrån direkt räknas det som ankomst.
- Går du hemifrån tidigt, t.ex. 05:30, visar appen först ”nattvila”. Varar ”av” till 3 timmar efter att vilotiden är slut räknas det i efterhand som att du gick.

[↑ Till innehållet](#innehåll)

## 6. Inställningar för en händelse

Tryck på en händelse på appens inställningssida, gå ner till **Inställningar**, ändra värdena och tryck på **Spara**. Ändringar gäller även bakåt i tiden: appen bedömer alla sparade rapporter på nytt.

**För alla händelser**

- **Prognos dessa dagar** (standard: alla dagar): knapparna mån till sön. Bortvalda dagar har varken prognos eller utlösare, men appen fortsätter att lära sig. Minst en dag måste vara vald.
- **Minsta säkerhet för utlösare** (50 %): Under det värdet körs inte utlösaren ”före / efter förväntad tid”.

**Bara för läge på/av**

- **Bekräftelsetid** (5 min): så länge måste ”på” vara.
- **Minsta av-tid** (2 h): så länge måste det ha varit ”av” innan.

**Bara för tidpunkt**

- **Tidsfönster från / till** (beror på mallen): Bara rapporter inom det räknas. 04:00 till 04:00 är hela dagen.
- **Vilken rapport räknas** (första eller sista): den första t.ex. för uppstigning, den sista för läggdags.

### Avancerat

Fält som behövs mer sällan är hopfällda. Bredvid ”Avancerat” ser du ”standard” eller ”ändrat (n)”, och med en knapp återställer du dem till mallens värden.

- **Använda samma veckodagar** (4): 3 till 8, se [kapitel 5](#5-så-lär-sig-appen).
- **Minsta antal träffar** (3): från när en veckodag får en egen prognos.
- **Tolerans** (30 min): ± kring den förväntade tiden. Så länge räknas en ”före”-utlösare fortfarande som i tid.
- **Ta med liknande veckodagar** (på): se [kapitel 5](#5-så-lär-sig-appen).

Bara för läge:

- **”Av” under vilotiden är inget avbrott** (av) och **Vilotid från / till** (22:00 / 06:00): se [kapitel 5](#5-så-lär-sig-appen).
- **Långt ”av” är semester för alla händelser** (på för Ankomst) och **Semester efter** (36 h): se [kapitel 9](#9-semester-lediga-dagar-och-undantag).

[↑ Till innehållet](#innehåll)

## 7. Flow-kort

På alla kort med ”…” väljer du händelsen i listan.

### När …

- **…: … minuter före / efter förväntad tid, bara om det inte har inträffat än / alltid:**
  - Körs en gång per tillfälle på det här avståndet från den förväntade tiden, 0 till 1440 minuter, även över midnatt och över 04:00.
  - **före + bara om det inte har inträffat än:** framförhållningen, t.ex. för att förvärma. För händelser med läge bara så länge läget är ”av”. Var du fortfarande hemma vid den tiden och går senare körs kortet när du går.
  - **efter + bara om det inte har inträffat än:** ”har inte inträffat till dess”, t.ex. för att avbryta förvärmningen om du inte är hemma 45 minuter efter den vanliga tiden.
  - **efter + alltid:** X minuter efter den förväntade tiden, oavsett om händelsen har inträffat eller inte.
  - Kortet körs inte under händelsens minsta säkerhet, vid paus, semester, ”stäng av i dag” eller på en undantagsdag utan utlösare.
  - Missade tidpunkter (t.ex. efter en omstart) tar kortet igen: ”före” fram till slutet av toleransen, ”efter” högst 60 minuter för sent.
  - Taggar: förväntad tid, säkerhet, typisk avvikelse, redan inträffat (ja/nej).
- **… upptäckt:** Appen har räknat händelsen. Taggar: tid, avvikelse från prognosen i minuter.
- **Läge för … rapporterat:** körs vid varje rapport ”på” eller ”av”, direkt och även om läget inte har ändrats. Till skillnad från ”… upptäckt” alltså även när du går. Taggar: läge (på/av), ”Läget är på” (ja/nej), tid. Bara för händelser med läge.
- **Ny prognos för …:** när prognosen för nästa tillfälle ändras: klockan 04:00, vid nya data och direkt efter att dagens händelse är klar eller har uteblivit (då för i morgon).
- **Semester upptäckt automatiskt** (från version 2.1.0): när en ankomst har varit ”av” längre än inställt under ”Semester efter” och alla prognoser därför vilar. Körs inte vid en paus via Flow eller brytare. Tagg: ”Sedan”, början av frånvaron.
- **Semester avslutad** (från version 2.1.0): när den upptäckta semestern är slut efter den bekräftade ankomsten. Tagg: ”Sedan”.

### Och …

- **… förväntas (inte) inom … minuter:** sant så länge nästa tillfälle inte har inträffat och är högst så många minuter bort, även över 04:00.
- **… har / har inte inträffat i dag**
- **Säkerheten för … är minst / är under … %:** säkerheten för nästa tillfälle, samma värde som i taggen ”Säkerhet”.
- **Prognoserna är (inte) pausade:** pausade via ett Flow eller på grund av semester.
- **I dag är (inte) en undantagsdag**
- **Dagar behandlas (inte) som …** (från version 2.1.0): sant så länge ”Behandla dagar från i dag som …” gäller med den här veckodagen. ”Behandla i dag som …” för en enda dag räknas inte.

### Då …

- **Rapportera …** (för tidpunkter)
- **Rapportera läge för …: på / av** (för lägen)
- **Stäng av prognosen för … i dag:** inga utlösare för nästa tillfälle, dagen lärs inte in. Har händelsen redan inträffat i dag gäller det i morgon.
- **Behandla i dag som …:** för helgdagar, gäller alla händelser. Mellan 00:00 och 04:00 gäller det den nya kalenderdagen. Med den riktiga veckodagen ångrar du det.
- **Markera i dag som …:** undantagsdag där utlösarna fortsätter, undantagsdag utan fler utlösare eller vanlig dag ([kapitel 9](#9-semester-lediga-dagar-och-undantag)). Mellan 00:00 och 04:00 gäller det den nya kalenderdagen.
- **Pausa alla prognoser i … dagar:** från i dag, t.ex. inför en semester. Efter mer än 90 dagars paus börjar inlärningen om från början, eftersom appen bara sparar rapporter i 90 dagar.
- **Pausa alla prognoser tills vidare** (från version 2.1.0): från i dag, utan slutdatum, till ”Avsluta paus”.
- **Behandla dagar från i dag som …** (från version 2.1.0): Varje dag gäller för alla händelser som den valda veckodagen, t.ex. för lediga dagar hemma ([kapitel 9](#9-semester-lediga-dagar-och-undantag)).
- **Återställ vanliga veckodagar** (från version 2.1.0): avslutar ”Behandla dagar från i dag som …” och tar även bort ”Behandla i dag som …”.
- **Avsluta paus:** avslutar pausen och tar bort ”stäng av i dag” för alla händelser.

### Taggar för alla Flows

För varje händelse finns tre globala taggar: ”Ankomst: förväntad tid”, ”Ankomst: säkerhet” och ”Ankomst: nästa dag” (veckodag), alltid med händelsens namn. De gäller **nästa** tillfälle, alltså redan i morgon när du har stigit upp. Du kan använda dem i alla Flows, t.ex. i en notis.

[↑ Till innehållet](#innehåll)

## 8. Exempel

### Förvärma före din ankomst

Skapa en logikvariabel **Förvärma** (ja/nej) och dessa Flows:

| När … | Då … |
|---|---|
| Ankomst: **120** minuter **före** förväntad tid, bara om det inte har inträffat än | Förvärma = ja |
| Ankomst: **45** minuter **efter** förväntad tid, bara om det inte har inträffat än | Förvärma = nej |
| Ytterdörren har låsts upp | Förvärma = nej |

I dina värme-Flows behandlar du ”Förvärma = ja” som ”någon är hemma”. När du kommer hem tar den vanliga närvaron över.

### Fler idéer

- *Uppstigning: 120 minuter före förväntad tid* → golvvärmen i badrummet på (vid uppstigning 05:00 alltså 03:00).
- *Uppstigning: 60 minuter efter förväntad tid, alltid* → sänk badrumsvärmen igen.
- *Läggdags: 15 minuter före förväntad tid* → dämpa ljuset i vardagsrummet.
- *Ankomst: 30 minuter efter förväntad tid, bara om det inte har inträffat än* → notis ”Senare i dag?”.

> 💡 De första veckorna räcker det att titta på. På inställningssidan ser du hur väl prognosen stämmer med dina vanor.

[↑ Till innehållet](#innehåll)

## 9. Semester, lediga dagar och undantag

**Vad passar din situation?**

| Situation | Vad du använder |
|---|---|
| Du är bortrest | ingenting, med en händelse ”Ankomst” upptäcker appen det själv, eller brytaren **Semester** |
| Du är ledig och hemma | brytaren **Ledig hemma** |
| I dag är en helgdag | **Behandla i dag som söndag** |
| En enstaka händelse passar inte i dag, t.ex. hemarbete | **Stäng av prognosen för … i dag** |
| Hela dagen är annorlunda, t.ex. för att någon är sjuk | **Undantagsdag** |
| En händelse finns bara vissa veckodagar | **Prognos dessa dagar** |

### Semester

**Automatiskt:** För händelser med ”Långt ”av” är semester för alla händelser” (mallen Ankomst) upptäcker appen semester själv så snart läget har varit ”av” i mer än 36 timmar. Då vilar alla prognoser och dessa dagar lärs inte in för någon händelse. Med nästa ankomst är semestern slut.

**Pausa själv:** Vill du ha lugnt redan från avresan finns det tre sätt. Pausade dagar utlöser ingenting och lärs normalt inte in.

- Slå på brytaren **Semester** (från version 2.1.0, se nedan)
- Kortet **Pausa alla prognoser tills vidare** (från version 2.1.0), avslutas med **Avsluta paus**
- Kortet **Pausa alla prognoser i … dagar**, slutar av sig självt

### Lediga dagar hemma

Från version 2.1.0 gör **Behandla dagar från i dag som lördag** varje dag till en lördag, utan ett dagligt Flow. Det gäller alla händelser, och utlösarna fortsätter med lördagens tider. **Återställ vanliga veckodagar** avslutar det. Ännu enklare är brytaren **Ledig hemma**.

Har du valt bort lördag för en händelse under ”Prognos dessa dagar” utlöser den ingenting under den här tiden.

### Två brytare: ”Semester” och ”Ledig hemma” (från version 2.1.0)

<img src="bilder/device-vacation.png" alt="Enheten Semester: brytare med en resväska" width="110"> <img src="bilder/device-home.png" alt="Enheten Ledig hemma: brytare med hus och kopp" width="110">

Appen har två enheter som du trycker på som vilken brytare som helst, lägger på instrumentpanelen eller styr i Flows. Så lägger du till dem: **Enheter → + → Dygnsrytm**, sedan **Brytare Semester** eller **Brytare Ledig hemma**.

- **Semester:** på = paus utan slutdatum, av = avsluta pausen.
- **Ledig hemma:** på = varje dag som lördag, av = vanliga veckodagar. En annan veckodag väljer du i enhetens inställningar under **Behandla dagar som**.

Brytarna visar alltid det verkliga läget, även om ett Flow har ändrat det. Automatiskt upptäckt semester visas inte på brytaren ”Semester”, eftersom det inte är en paus.

### Driftläge: vad gäller just nu? (från version 2.1.0)

<img src="bilder/sv/mode.png" alt="Avsnittet Driftläge: varje dag som lördag, med de två valen för inlärning" width="320">

Avsnittet **Driftläge** i appens inställningar och widgeten ”Rutiner i dag” visar vad som gäller just nu och sedan när, t.ex. ”Varje dag som lördag sedan 12/10”.

<img src="bilder/sv/widget-mode.png" alt="Widgeten Rutiner i dag med raden Varje dag som lördag sedan 12/10" width="320">

Där bestämmer du också om appen ska fortsätta lära sig under tiden. Båda är av från början:

- **Lär in dagar ”behandlas som …”:** På betyder att de lediga dagarna räknas för den valda veckodagen.
- **Lär in pausade dagar:** På betyder att ingenting utlöses, men rapporterna fortsätter att räknas. Låt det vara av om du är bortrest under pausen.

> ⚠️ **Mer än 90 dagar:** Appen sparar rapporter i 90 dagar. Varar en paus längre börjar inlärningen sedan om från början. Detsamma gäller ”Behandla dagar från i dag som …” utan inlärning. Från dag 30 visar avsnittet ”Driftläge” datumet.

### Helgdagar

På en helgdag startar du **Behandla i dag som söndag**, t.ex. med en kalenderapp. Det gäller alla händelser och bara i dag.

### En enstaka händelse passar inte

- **Bara i dag:** **Stäng av prognosen för … i dag**, t.ex. ankomsten vid hemarbete. Dagen förvränger då inte händelsens statistik.
- **Fasta lediga dagar:** Behöver du t.ex. ankomsten bara på vardagar väljer du för händelsen under **Prognos dessa dagar** bara mån till fre. Då utlöses ingenting på helgen, och på fredag kväll är nästa tillfälle måndag. En helgdag med ”Behandla i dag som söndag” räknas då också som ledig dag.

### Undantagsdagar

<img src="bilder/sv/exceptions.png" alt="Avsnittet Undantagsdagar med en föreslagen dag" width="320">

- **Undantagsdag:** Är hela dagen annorlunda, t.ex. för att någon är sjuk, markerar du den som undantagsdag. Den lärs då inte in för **någon** händelse. Det gör du i appens inställningar, i widgeten ”Undantagsdag” eller med ett Flow. Du väljer om utlösarna ska fortsätta i dag eller inte.
- **Avvikande dagar:** Avviker minst två händelser på en dag föreslår appen den. **Räkna inte** gör den i efterhand till en undantagsdag, **Det stämmer** döljer förslaget. Utan dig händer ingenting.
- **I efterhand för en enstaka händelse:** Under ”Historik för de senaste 8 veckorna” tar du bort en dag med **räkna inte** och tar tillbaka den med **räkna igen** ([kapitel 10](#10-appens-inställningssida)).

[↑ Till innehållet](#innehåll)

## 10. Appens inställningssida

Du öppnar den via **Mer → Appar → Dygnsrytm → Inställningar**. Den har tre nivåer: översikt, händelse och undersidor. Bilderna visar exempeldata.

### Översikt

<img src="bilder/sv/settings-overview.png" alt="Översikt med händelser, driftläge, undantagsdagar och logg" width="320">

- **Händelser:** ett kort per händelse med förväntad tid, nedräkning och säkerhet, ”klar” eller hur långt inlärningen har kommit. Tryck på det för att öppna händelsens sida.
- **Driftläge** och **Undantagsdagar:** se [kapitel 9](#9-semester-lediga-dagar-och-undantag).
- **Logg:** skriver detaljer till appens logg, bara för felsökning. Av som standard.
- **”?”** uppe till höger öppnar **Hjälp** med elva kapitel att fälla ut.

### Sidan för en händelse

<img src="bilder/sv/settings-event.png" alt="Sidan för händelsen Ankomst med nästa tillfälle, veckan och historik för måndag" width="320">

- **Nästa tillfälle:** tid, i dag eller i morgon, nedräkning, säkerhet och status
- **Prognos per veckodag:** en stapel per dag. Höjden visar säkerheten, ovanför står den förväntade tiden. Grå stumpar betyder: ingen prognos (”···” lär sig fortfarande, ”–” inget mönster, ”ledig” på bortvalda dagar).
- **Historik för [veckodag]:** de senaste likadana veckodagarna som punkter. Strecket är den förväntade tiden, bandet toleransen, en ring en avvikare.
- **Inställningar:** se [kapitel 6](#6-inställningar-för-en-händelse)
- **Radera inlärda data:** raderar rapporter och det inlärda, händelsen finns kvar.
- **Radera händelse:** tar bort händelsen med alla data. Flows med den här händelsen visar sedan ”Händelsen hittades inte”.

### Undersidor

<img src="bilder/sv/settings-history.png" alt="Historik för de senaste 8 veckorna i mörkt läge, med bedömning per dag" width="320">

- **Prognos per veckodag:** tid, säkerhet, träffar och anmärkning per veckodag
- **Historik för de senaste 8 veckorna:** en rad per dag med den verkliga tiden, den dåvarande prognosen, avvikelsen och bedömningen
- **Senaste rapporter:** de 30 senaste rapporterna med tid

Ljust och mörkt följer din telefon. På iPhone blir det i mörkt läge kvar en vit remsa längst ner. Den hör till Homey-appen.

### Bedömning i historiken

För varje dag ser du vilken roll den har i den aktuella prognosen för sin veckodag:

| Bedömning | Betydelse |
|---|---|
| ✓ räknad | räknas med och ligger inom toleransen kring prognosen |
| ⚠ avvikare (gul) | räknas med men ligger längre bort. Flyttar knappt medianen men sänker säkerheten. |
| ✗ inget tillfälle | räknas med, händelsen inträffade inte den dagen. Sänker säkerheten. |
| · för gammal | hör inte längre till de senaste likadana veckodagarna |
| ⊘ räknas inte (grå) | avstängd, pausad, semester, undantagsdag, ”som annan veckodag” eller borttagen av dig |
| · i dag | dagen pågår fortfarande |

På undersidan ”Historik för de senaste 8 veckorna” har varje dag **räkna inte**. Då tar du bort den helt ur statistiken, t.ex. en dag med ett läkarbesök. I stället kommer närmast äldre likadana veckodag med. Med **räkna igen** tar du tillbaka den; det fungerar även för dagar då du har använt ”stäng av i dag”. Paus och semester upphävs bara via pausen eller ankomsten, en undantagsdag upphäver du i översikten med **räkna igen**.

### Status för en händelse

- *Väntar på första rapporten*
- *Lär sig (2 av 3)*
- *Preliminärt: vardagar sammanslagna* eller *helg sammanslagen*
- *Prognos aktiv*
- *För osäker för utlösare*
- *Inget regelbundet mönster*
- *Ingen prognos i dag (ledig dag)*
- *Avstängd i dag*, *Pausad till och med …*, *Pausad tills vidare*, *Semester upptäckt*, *Undantagsdag, inga utlösare i dag*, *Inträffade inte i dag*

Gäller en annan veckodag i dag står det t.ex. ”· som söndag” efteråt.

[↑ Till innehållet](#innehåll)

## 11. Widgetar för instrumentpanelen

Det finns fyra widgetar. Tre av dem visar bara, widgeten ”Undantagsdag” har knappar.

1. Lägg till en widget på Homey-appens instrumentpanel och välj **Dygnsrytm** bland apparna.
2. Välj en av widgetarna. För ”Händelse” och ”Händelseruta” väljer du händelsen i widgetens inställningar. Utan val visar de den första händelsen i appens inställningar.

Bilderna visar exempeldata.

### Rutiner i dag

Alla händelser med förväntad tid, nedräkning och säkerhet. Du ställer in ordningen: efter förväntad tid eller som i appens inställningar.

<img src="bilder/sv/widget-overview.png" alt="Widgeten Rutiner i dag med fyra händelser" width="320">

### Händelse

En händelse i stort format, med säkerhet i % och prognosen för varje veckodag. Under inlärningsfasen visar den hur långt den har kommit.

<img src="bilder/sv/widget-event.png" alt="Widgeten Händelse: Ankomst 17:20 med prognos för veckan" width="320">

<img src="bilder/sv/widget-event-learning.png" alt="Widgeten Händelse under inlärningsfasen: 0 av 3 dagar" width="320">

### Händelseruta

En händelse i litet format.

<img src="bilder/sv/widget-tile.png" alt="Två händelserutor: Ankomst och Uppstigning" width="320">

### Undantagsdag

Visar om i dag är en vanlig dag eller en undantagsdag, och föreslagna avvikande dagar. Med knapparna markerar du en dag och ångrar det igen. I widgetens inställningar väljer du om utlösarna ska fortsätta på en undantagsdag eller stoppas resten av dagen.

<img src="bilder/sv/widget-exception.png" alt="Widgeten Undantagsdag med en föreslagen dag" width="320">

### Vad visningarna betyder

| Visning | Betydelse |
|---|---|
| **17:20**, ”om 2 h 42 min” | förväntad tid i dag och tiden dit. När det är dags står det ”förväntas nu”. |
| Stapel | Säkerhet. Gult betyder: under minsta säkerheten, då körs inte utlösarna. |
| grön bock med tid | redan inträffat i dag, under det den förväntade tiden och ”i morgon …” |
| överstruken tid | inträffade inte i dag |
| ● **lär sig**, ”måndag: 1 av 3 dagar” | inlärningsfas: så många av de träffar som behövs har dagens veckodag redan |
| ”Första prognos tidigast tor 1/10” | den tidigaste dagen med prognos om händelsen inträffar varje dag från i dag |
| grått, ”vilar i dag” | paus eller semester, orsaken står överst i widgeten. Vid ”avstängd i dag” står det direkt vid händelsen. |
| ”Varje dag som lördag sedan 12/10” eller ”Paus sedan …” | det driftläge som gäller, överst i ”Rutiner i dag” (från version 2.1.0, [kapitel 9](#9-semester-lediga-dagar-och-undantag)) |
| ”preliminär” | prognosen kommer från vardagarna eller helgen tillsammans |
| grått, ”Ingen prognos i dag (ledig dag) · mån 17:00” | dagen är bortvald för händelsen, efter det nästa tillfälle. I veckan står det ”ledig”. |
| ”Väntar på första rapporten” | det har inte kommit någon rapport för händelsen än |

**Symboler:** dörr för ankomst, sol för uppstigning, måne för läggdags, klocka för egna händelser. Symbolen beror på vilken mall händelsen skapades med.

Widgetarna uppdateras vid varje rapport och varje minut. Ljust och mörkt följer instrumentpanelen.

[↑ Till innehållet](#innehåll)

## 12. Flytt från den gamla appen

Sedan version 2.0 är Dygnsrytm en ny app i App Store. Den gamla appen heter nu **”Dygnsrytm Legacy”** och har en grå ikon. Den fungerar tills du har bytt men utvecklas inte längre. Den gamla och den nya får köras samtidigt.

**Det här hämtar den nya appen själv:** händelser med alla inställningar, allt som har lärts in, undantagsdagar, helgdagar och pauser.

**Det här sker inte automatiskt:** Flows och widgetar byter du för hand, eftersom Homey inte låter appar ändra dem.

### Så flyttar du

1. **Uppdatera den gamla appen.** Den behöver minst version 1.2.2, annars kan den inte lämna över sina data.
2. **Installera den nya appen** och öppna dess inställningar. Har den inga egna händelser än hämtar den allt från den gamla appen vid första starten. Överst visas avsnittet **”Flytt från den gamla appen”** med datumet då data hämtades.
3. **Byt i dina Flows:** Ersätt i varje Flow den gamla appens kort med korten med samma namn från den nya appen, även taggarna. I stället för de gamla korten ”… förväntas om … minuter” och ”… inträffade inte” använder du kortet ”… minuter före / efter förväntad tid, bara om det inte har inträffat än”.
4. **Byt widgetar:** Lägg till den nya appens widgetar på instrumentpanelen och ta bort de gamla.
5. **Hämta det senaste:** Så länge dina Flows fortfarande rapporterar till den gamla appen är det bara den som lär sig. Tryck en gång på **Hämta igen** när du har bytt. Det ersätter alla händelser i den nya appen med dem från den gamla. Den nya appen behåller ett pågående ”Behandla dagar från i dag som …”, en paus utan slut och dina val för inlärning (från version 2.1.0).
6. **Ta bort den gamla appen.**

<img src="bilder/sv/move.png" alt="Avsnittet Flytt från den gamla appen i appens inställningar" width="320">

> ⚠️ Har du redan skapat egna händelser i den nya appen hämtar den ingenting själv. Tryck då på **Hämta data**. Dina nya händelser ersätts.

### Om du stannar kvar på den gamla appen

Den gamla appen (version 1.2.3) lär sig och räknar på samma sätt, så det mesta i den här guiden gäller även den. Det här finns bara i den nya appen:

- allt med tillägget ”från version 2.1.0”: brytarna ”Semester” och ”Ledig hemma”, paus utan slut, ”Behandla dagar från i dag som …” och utlösarna för semester
- **Rättningar från 2.0.3:** I den gamla appen kan ”Stäng av prognosen för … i dag” även träffa nästa dag under inlärningsfasen eller när du kör det en andra gång. Efter en sen ankomst står där också ”Inträffade inte i dag” kvar.

[↑ Till innehållet](#innehåll)

## 13. Vanliga frågor

Tryck på en fråga för att se svaret.

<details>
<summary><b>Efter några dagar finns det fortfarande ingen prognos</b></summary>

För vardagarna tillsammans behöver appen 3 träffar, för varje enskild veckodag ungefär 3 veckor. Kontrollera under ”Senaste rapporter” om rapporterna kommer fram.

</details>

<details>
<summary><b>På kortet står det ”Inga händelser än”</b></summary>

Lägg först till en händelse i appens inställningar.

</details>

<details>
<summary><b>Min händelse saknas i ”Rapportera läge”</b></summary>

Den är skapad som tidpunkt. Använd ”Rapportera …” eller lägg till en händelse med läge på/av.

</details>

<details>
<summary><b>På morgonen upptäcks en ankomst, fast jag bara låste upp dörren</b></summary>

Dörren låses på natten. Slå på vilotiden för händelsen ([kapitel 5](#5-så-lär-sig-appen)).

</details>

<details>
<summary><b>Efter uppstigningen visar taggen ”förväntad tid” redan tiden för i morgon</b></summary>

Det är avsikten: taggarna gäller nästa tillfälle. Om det redan har inträffat i dag kontrollerar du med ”… har inträffat i dag”.

</details>

<details>
<summary><b>”… före förväntad tid” körs inte</b></summary>

- Händelsen har redan inträffat i dag, eller så var läget ”på” vid den tiden. Då körs kortet så snart det byter till ”av”.
- Säkerheten ligger under minsta säkerheten (status ”För osäker för utlösare”).
- Det är paus, semester eller en undantagsdag utan utlösare, händelsen är avstängd i dag eller dagen är bortvald under ”Prognos dessa dagar”. Vad som gäller just nu visar avsnittet ”Driftläge” (från version 2.1.0).

</details>

<details>
<summary><b>Brytaren ”Semester” är av, fast appen har upptäckt semester</b></summary>

Det är avsikten. Brytaren visar bara en paus som du själv har startat. Den upptäckta semestern ser du i widgeten och i appens inställningar, och med ”Semester upptäckt automatiskt” kan du starta ett Flow (från version 2.1.0).

</details>

<details>
<summary><b>Widgeten ”Händelse” visar en annan händelse än jag vill</b></summary>

Välj händelsen i widgetens inställningar. Utan val visar den den första händelsen i appens inställningar.

</details>

<details>
<summary><b>I widgeten står det ”Händelsen hittades inte”</b></summary>

Händelsen har tagits bort. Välj en annan i widgetens inställningar.

</details>

<details>
<summary><b>Den första prognosen kommer senare än vad som står i widgeten</b></summary>

Widgeten visar den tidigaste dagen om händelsen inträffar varje dag från i dag. Dagar utan rapport, pauser eller semester skjuter fram den.

</details>

<details>
<summary><b>Jag har bytt namn på en händelse, kortet visar fortfarande det gamla namnet</b></summary>

Kortet fortsätter att fungera. Välj händelsen igen för att se det nya namnet.

</details>

<details>
<summary><b>En enstaka dag stämmer inte alls (avvikare)</b></summary>

I historiken är den markerad med gult. Den flyttar knappt medianen men sänker säkerheten. Var dagen ett undantag tar du bort den med ”räkna inte”.

</details>

<details>
<summary><b>Jag vill starta ett Flow även när jag går</b></summary>

Använd utlösaren ”Läge för … rapporterat” och kontrollera taggen ”Läget är på” i ditt Flow. ”… upptäckt” körs bara vid ankomsten.

</details>

<details>
<summary><b>”Uppdatera först den gamla appen till version 1.2.2 eller senare.”</b></summary>

Den gamla appen är för gammal för flytten. Uppdatera den i Homey-appen och öppna den nya appens inställningar igen.

</details>

<details>
<summary><b>”Den gamla appen svarar inte. Körs den?”</b></summary>

Den gamla appen är installerad men stoppad eller håller på att starta. Starta den och tryck på ”Hämta data”.

</details>

<details>
<summary><b>”Den gamla appen har inga händelser, det finns inget att hämta.”</b></summary>

I den gamla appen har ingen händelse skapats. Lägg till dina händelser direkt i den nya appen ([kapitel 3](#3-lägga-till-en-händelse)).

</details>

<details>
<summary><b>Vad händer när klockan ställs om till sommartid eller vintertid?</b></summary>

Inget särskilt. Appen räknar i lokal tid, 17:00 förblir 17:00.

</details>

<details>
<summary><b>Vilka data sparar appen?</b></summary>

Tiderna för dina rapporter från de senaste 90 dagarna och dina undantag, lokalt på Homey. Appen skickar ingenting till molnet.

</details>

### Få hjälp

Fråga i Homey-forumet: [tyska](https://community.homey.app/t/161783) eller [engelska](https://community.homey.app/t/161782).

Vid ett fel hjälper en diagnosrapport:

1. Slå på **Aktivera logg** längst ner i appens inställningar och vänta tills felet uppstår igen.
2. Öppna **Mer → Appar → Dygnsrytm** i Homey-appen och skicka en **diagnosrapport**.
3. Skriv logg-ID:t som visas i forumet.

[↑ Till innehållet](#innehåll)

## 14. Nytt i de senaste versionerna

- **2.1.0** (testversion): Semester och lediga dagar utan ett dagligt Flow, med paus utan slut, ”Behandla dagar från i dag som …” och brytarna ”Semester” och ”Ledig hemma”. Nya utlösare ”Semester upptäckt automatiskt” och ”Semester avslutad”. Inställningar och widget visar driftläget och sedan när det gäller ([kapitel 9](#9-semester-lediga-dagar-och-undantag)).
- **2.0.3:** ”Stäng av prognosen för … i dag” träffar alltid rätt dag. ”Hämta data” raderar inte längre dina händelser om den gamla appen inte har några. Efter en sen ankomst stämmer statusen igen.
- **2.0.1:** ”Pausa alla prognoser i … dagar” tar emot mer än 60 dagar.
- **2.0.0:** Ny app i App Store med flytt från den gamla ([kapitel 12](#12-flytt-från-den-gamla-appen)).

[↑ Till innehållet](#innehåll)

[‹ Alla bruksanvisningar](../README.sv.md)
