<!-- Diese Seite wird automatisch übernommen, bitte nicht hier ändern. -->

[‹ Alla bruksanvisningar](../README.sv.md)

# Livstecken för Homey – Bruksanvisning

🌐 [Deutsch](README.md) · [English](README.en.md) · [Nederlands](README.nl.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · **Svenska** · [Norsk](README.no.md) · [Dansk](README.da.md)


<img src="bilder/large.png" alt="Händer byter batteri i en fönsterkontakt" width="500">

**Version 0.6.2** · December 2026 · [Appen i Homey App Store](https://homey.app/a/com.andresensoft.signoflife/) · [Frågor i forumet](https://community.homey.app/t/164267)

**Livstecken** säger till när en enhet tystnar, inte längre går att nå eller håller på att få slut på batteri. En fönsterkontakt med tomt batteri säger inte hej då, den bara tystnar. Appen lär sig för varje enhet hur länge den brukar vara tyst och hör bara av sig när det dröjer ovanligt länge.

Appen läser bara. Den styr ingenting, ändrar inga inställningar på dina enheter och lägger inte till några egna enheter. Alla data stannar på din Homey.

> ℹ️ I App Store finns version 0.5.1. Semesterläget och allt annat som står från 0.5.2 i [kapitel 14](#14-nytt-i-de-senaste-versionerna) finns redan i [testversionen](https://homey.app/a/com.andresensoft.signoflife/test/) och kommer senare till butiken.

## Innehåll

1. [Förutsättningar](#1-förutsättningar)
2. [Installation](#2-installation)
3. [Kom igång](#3-kom-igång)
4. [Vad som rapporteras](#4-vad-som-rapporteras)
5. [Meddelanden](#5-meddelanden)
6. [Översikt och enheter](#6-översikt-och-enheter)
7. [Batterier](#7-batterier)
8. [Semesterläge](#8-semesterläge)
9. [Logg](#9-logg)
10. [Flow-kort](#10-flow-kort)
11. [Widgetar för dashboarden](#11-widgetar-för-dashboarden)
12. [Alla inställningar](#12-alla-inställningar)
13. [Vanliga frågor och fel](#13-vanliga-frågor-och-fel)
14. [Nytt i de senaste versionerna](#14-nytt-i-de-senaste-versionerna)

**Snabb hjälp:** [Det kommer ingen push](#push-till-telefonen) · [Falsklarm för en enhet](#13-vanliga-frågor-och-fel) · [Vad göra före semestern?](#8-semesterläge) · [Ange batterityp](#7-batterier)

Tryck på bilderna för att se dem större.

## 1. Förutsättningar

- **Homey Pro** med Homey-version 12.4.5 eller nyare.
- Internet bara för förslagen på batterityper ([kapitel 7](#7-batterier)).

[↑ Till innehållet](#innehåll)

## 2. Installation

1. Öppna sidan i Homey App Store: https://homey.app/a/com.andresensoft.signoflife/
2. Tryck på **Installera** och välj din Homey.

Du känner igen appen på den här symbolen:

<img src="bilder/icon-app.png" alt="Appsymbolen för Livstecken: ett hus med en pulslinje" width="72">

Homey frågar om behörighet att komma åt alla enheter. Utan den kan appen inte se när en enhet senast hörde av sig.

Appen finns på tyska, engelska, nederländska, franska, italienska, spanska, svenska, norska och danska. Den använder språket i din Homey.

[↑ Till innehållet](#innehåll)

## 3. Kom igång

Allt ställer du in på inställningssidan: **Mer → Appar → Livstecken → Inställningar**.

1. **Välj enheter:** Tryck på **Välj enheter** i översikten och kryssa i enheterna. Med **Alla** tar du ett helt rum. Allt sparas direkt.
2. **Skicka testmeddelande:** I översikten står frågan ”Når meddelandena din telefon?”. Tryck på **Skicka testmeddelande** och svara sedan med **Ett av dem**, **Båda** eller **Inget** ([kapitel 5](#5-meddelanden)).
3. **Vänta två veckor:** Under inlärningsfasen kan ”hör inte av sig” vara ett falsklarm. Appen påminner om det med en gul ruta.

<img src="bilder/sv/auswaehlen.png" alt="Välja enheter: lista per rum med kryssrutor" width="320">

> 💡 **Passar bra** gör enheter med batteri och enheter som ibland tystnar. Enheter som du lägger till i Homey senare tas med automatiskt om de har ett batteri. Det ändrar du under **Inställningar → Val av enheter**.

[↑ Till innehållet](#innehåll)

## 4. Vad som rapporteras

| Fall | Betydelse |
|---|---|
| **Hör inte av sig** | Enheten har inte skickat något på längre tid än vanligt. |
| **Inte nåbar** | Homey eller enhetens app anger att den inte går att nå, och det i mer än 30 minuter. |
| **Lågt batteri** | Nivån ligger under 20 %. Meddelandet upphör först 10 punkter över gränsen. |
| **Batteriet troligen slut** | Enheten hör inte längre av sig eller går inte att nå, och batteriet var redan svagt (30 % eller mindre). Byt alltså batteriet först. |
| **Problemet löst** | Enheten fungerar igen. |
| **Batteri bytt** | Nivån har stigit med minst 30 punkter och legat kvar i 3 timmar, eller så har du registrerat bytet (räknas direkt). Båda tillsammans ger bara ett meddelande. |

### Så lär sig appen

- Gränsen är den **längsta pausen de senaste 30 dagarna gånger 2**. Exempel: Om en sensor som mest var tyst i 5 timmar rapporterar appen den efter 10 timmar.
- **En enstaka ovanligt lång paus** räknas högst dubbelt så mycket som den näst längsta. Den räknas fullt ut först om den händer igen.
- **Sensorer som hör av sig regelbundet** lär sig i 7 dagar. Fram till dess rapporterar appen dem efter 24 timmars tystnad. Den inlärda gränsen ligger mellan 1 timme och 7 dagar.
- **Enheter som bara hör av sig vid användning** (lampor, uttag, knappar, rullgardiner, kameror, fönster- och dörrkontakter, rena rörelsesensorer) lär sig i 14 dagar. Fram till dess rapporterar appen dem tidigast efter 7 dagar, räknat från övervakningens början. Den inlärda gränsen ligger mellan 2 och 30 dagar. Om en sådan enhet bevisligen hör av sig regelbundet, t.ex. ett uttag med ett mätvärde per minut, räcker en gräns från 12 timmar.
- **Rök-, vatten- och gaslarm** och andra detektorer utan mätvärden lär sig i 7 dagar. Fram till dess gäller även för dem 7 dagar från övervakningens början. Den inlärda gränsen är högst 30 dagar.
- **Avbrott lär sig appen inte som en normal paus:** ett tomt batteri, en enhet som är onåbar eller pausad och tid då Homey eller appen var avstängd. Om Homey har varit avstängd längre rapporterar appen därför inte genast alla enheter som tysta. Omvänt räknas ett kort bortfall efter en omstart inte som livstecken.
- Finns det redan värden för minst 7 dagar i Homeys historik (Insights) använder appen dem som riktvärde till slutet av inlärningsfasen, för säkerhets skull gånger 3.
- **Likadana enheter:** Om du redan har likadana enheter som är inlärda tar en ny sin första gräns från dem.
- **Känn igen semester:** Om ingen är hemma på mer än 24 timmar räknas den tiden inte för enheter som bara hör av sig vid användning. Meddelanden om dem väntar tills du är tillbaka. För det måste personernas närvaro vara inställd i Homey. Utan närvaro använder du **semesterläget** ([kapitel 8](#8-semesterläge)).
- **Zigbee:** Här räknas även ”senast sedd” i Zigbee-nätverket som livstecken.
- Vissa enheter skickar aldrig värden till Homey, t.ex. vissa brandvarnare via ett moln. Hos dem står ”inga värden”, och appen kontrollerar bara om de går att nå.

### Gemensamma avbrott

Om en säkring, en router eller en tillverkares moln slutar fungera blir flera enheter tysta på en gång. Appen känner igen det själv, det finns inget att ställa in.

- **Rapporteras tidigare:** Om minst tre enheter som normalt hör av sig regelbundet tystnar samtidigt och hör till samma app eller samma rum kommer meddelandet efter cirka 2 timmar och inte först vid varje enhets gräns.
- **Ett meddelande i stället för många,** med alla namn och den troliga orsaken.
- **Lärs inte in:** Tiden för avbrottet räknas inte som en normal paus.
- **Samlas även i andra fall:** samma fall på flera enheter vid ungefär samma tid, påminnelser, meddelandena efter den tysta tiden och ”Problemet löst”. Vid ”Problemet löst” väntar appen upp till 10 minuter på de andra enheterna.

**Så ser ett gemensamt meddelande ut:**

> 🔕 4 enheter hör inte av sig  
> Uttag arbetsbänk, Uttag laddare, Uttag lampa, Uttag pump  
> Troligen en gemensam orsak: Garage · Shelly. Tysta i 2 tim.

[↑ Till innehållet](#innehåll)

## 5. Meddelanden

På fliken **Meddelanden** kryssar du för varje fall i vilka vägar som ska användas.

<img src="bilder/sv/meldungen.png" alt="Fliken Meddelanden: tabell med kryss per fall och väg" width="320">

- **Tidslinje**: post i Homeys tidslinje, med push om du vill. *Från början: på, utom för ”Problemet löst”.*
- **Flow**: startar dina Flows med appens kort. *Från början: på.*
- **Sammanfattning**: fallet räknas med i sammanfattningen. *Från början: ikryssat, själva sammanfattningen är av.*
- **Påminnelse**: fallet meddelas upprepade gånger. *Från början: ikryssat, själva påminnelsen är av.*

### Push till telefonen

Homey låter inte appar skicka pushnotiser själva. Det finns två vägar.

> ⚠️ **Viktigt:** Använd bara **en** väg per fall, annars kommer meddelandet två gånger.

**Väg A: tidslinjen med push (utan Flow)**

1. Kryssa i kolumnen **”Tidsl.”** i tabellen för de fall du vill ha.
2. Slå på **Mer → Inställningar → Tidslinje → Livstecken → Pushnotis** i Homey-appen. Varje användare bestämmer själv.

**Väg B: Flow (valfria mottagare)**

1. Kryssa i kolumnen **”Flow”** i tabellen för de fall du vill ha.
2. Skapa ett Flow: **När** Livstecken *Ett pushmeddelande är klart*, **Då** Homey *Skicka en pushnotis*.
3. Välj mottagare och infoga bara taggen **Text** som text. Den anger redan enhet, typ och rum.

Ett Flow räcker för alla fall. Tryck sedan på **Skicka testmeddelande**. Appen skickar ett meddelande via tidslinjen och ett via Flow och frågar vad som kom fram:

<p>
<img src="bilder/sv/test-1.png" alt="Notis med knappen Skicka testmeddelande" width="320">
<img src="bilder/sv/test-2.png" alt="Fråga efter testet: Ett av dem, Båda eller Inget" width="320">
</p>

### Sammanfattning, påminnelse och tyst tid

Alla tre är av från början. Tryck på raden för att ställa in dem.

- **Sammanfattning:** varje dag eller varje vecka ett meddelande med alla öppna problem och en **inköpslista för batterier**. Den kommer bara om det finns något att göra. **Skapa nu** skickar den direkt.
- **Påminnelse:** upprepar ett meddelande så länge problemet finns kvar, t.ex. var 3:e dag och högst 5 gånger. Kvitterade problem och pausade enheter upprepas inte.
- **Tyst tid:** Push och tidslinje väntar till slutet, t.ex. från 22:00 till 7:00. Därefter kommer ett meddelande per fall med alla enheter. Har ett problem redan försvunnit kommer inget. Meddelanden som ”Problemet löst” utgår under den här tiden. Dina andra Flows startar fortfarande direkt.

Om semesterläget är på står även det i sammanfattningen, med de enheter vars tystnad inte kontrolleras.

[↑ Till innehållet](#innehåll)

## 6. Översikt och enheter

<p>
<img src="bilder/sv/uebersicht.png" alt="Fliken Översikt: öppna problem, statistik och batterier" width="320">
<img src="bilder/sv/geraete.png" alt="Fliken Enheter: övervakade enheter per rum" width="320">
</p>

**Översikten** visar överst vad som behöver uppmärksamhet. Under den finns statistik och batterier: problem, genomsnittlig tid till lösning, ”Bråkstakar” och batteribehovet de närmaste 30 dagarna. **Kontrollera nu** startar en kontroll direkt.

På fliken **Enheter** söker, filtrerar, sorterar och grupperar du de övervakade enheterna, t.ex. efter rum eller batterinivå. Uppgifterna till höger betyder: **Tyst** (hör inte av sig), **Offline** (inte nåbar), **Slut?** (batteriet troligen slut), ett procenttal (batterinivå).

### En enhets sida

<img src="bilder/sv/geraet.png" alt="En enhets sida med livstecken, batteri och styrning" width="320">

- **Livstecken:** när enheten senast hörde av sig, hur mycket av den tillåtna tiden som har gått, när den senast måste höra av sig och varför.
- **Batteri:** nivå, historik, typ och en prognos för hur länge det räcker.
- **Styrning:**
    - **Kvittera:** Du känner till det. Du får inga fler påminnelser om problemet och det saknas i sammanfattningen. I appen syns det tills det är löst.
    - **Pausa:** i 1 dag, 1 vecka, 1 månad eller 3 månader, t.ex. om enheten är avstängd med flit.
    - **Batteri bytt:** om appen inte själv har märkt bytet.
    - **Övervaka:** slår på eller av övervakningen.
- **Egna värden för den här enheten:** egen gräns för ”hör inte av sig”, egen batterigräns, beteende under semestern och mer. Ett tomt fält använder det allmänna värdet.

[↑ Till innehållet](#innehåll)

## 7. Batterier

- **Nivå:** kommer från enheten. Vissa enheter skickar inget procentvärde utan bara ett larm. Då räknas larmet.
- **Prognos:** När övervakningen börjar läser appen batterihistoriken från Homey Insights (upp till 6 månader). Saknas den behöver appen ungefär två veckor.
- **Byte:** Om nivån hoppar upp väntar appen 3 timmar. Först om den ligger kvar räknas batteriet som bytt. En kort nedgång, t.ex. på grund av kyla, är alltså inget byte.
- **Typ:** Nästan ingen enhet anger själv sin batterityp. Appen använder i den här ordningen: ditt värde på enheten, ditt värde för modellen, en träff i gemenskapslistan **Battery Notes** (hämtas varje vecka) och uppgiften från enhetens app.
- **Ange typ:** **Inställningar → Batterityper**. En uppgift gäller för alla likadana enheter. Typen står sedan i meddelandena och på inköpslistan.
- **Appar som samlar många olika enheter** (t.ex. Zigbee2MQTT): Appen skiljer dem åt efter modell. Om enhetens app inte anger någon modell gäller en uppgift för alla enheter av samma slag, t.ex. för alla dess fönsterkontakter. På en enhets sida är **För alla likadana enheter** då av till att börja med.
- **Hembatterier, bilar, robotdammsugare och liknande enheter** laddas hela tiden. För dem rapporterar appen varken ”Lågt batteri” eller ”Batteri bytt”. Vill du ändå bli varnad anger du ett värde för ”Lågt batteri under” under **Egna värden** på enhetens sida.

[↑ Till innehållet](#innehåll)

## 8. Semesterläge

Under semestern är knappar, fönster- och dörrkontakter eller rörelsesensorer ofta tysta i veckor eftersom ingen använder dem. Semesterläget förhindrar falska meddelanden om dem. Det finns från version 0.6.0.

<img src="bilder/sv/urlaub.png" alt="Semesterläget i inställningarna med omkopplare och styrande enhet" width="360">

- **Enheter som bara hör av sig vid användning** (t.ex. knappar, fönster- och dörrkontakter, rena rörelsesensorer, lampor): ”Hör inte av sig” vilar.
- **Enheter som hör av sig regelbundet** (t.ex. termostater, temperatursensorer) samt rök-, vatten- och gaslarm: övervakas fullt ut.
- **”Lågt batteri” och ”Inte nåbar”**: fortsätter för alla enheter.
- **”Batteriet troligen slut”**: kommer för undantagna enheter bara om de inte går att nå.

### Slå på och av

Det finns tre vägar. Det som ändrades senast gäller.

- **För hand:** **Inställningar → Semesterläge**.
- **Med ett Flow:** Då-kort *Semesterläge: på* eller *av*.
- **Med en enhet, utan Flow:** Välj till exempel din virtuella semesterknapp under **Enhet som styr semesterläget**. När du slår på den startar semesterläget, när du slår av den slutar det. Appen läser bara omkopplaren och ändrar den aldrig.

När läget slås på eller av skriver appen en post i tidslinjen, även under den tysta tiden. Sedan när läget är på och vilka enheter som är undantagna visas i översikten, sammanfattningen och widgeten **Livstecken-status**.

### Efter semestern

- För de undantagna enheterna börjar tiden om. De räknas alltså inte genast som tysta.
- Appen lär sig ingenting om dem under semestern. Det den lärt sig tidigare finns kvar.
- Om en enhet redan före semestern var rapporterad som tyst finns problemet kvar tills den hör av sig igen.

### Ange per enhet

På en enhets sida under **Egna värden** finns **Fortsätt övervaka under semestern**: *automatiskt*, *ja* eller *nej*. Inom parentes ser du vad automatiken ger för den här enheten. Välj till exempel *ja* för en rörelsesensor där någon går förbi även under semestern. Valet gäller även för ”Känn igen semester”.

> ℹ️ **Skillnad mot ”Känn igen semester”:** Det sköter sig självt via närvaron i Homey och börjar gälla först efter 24 timmar. Semesterläget slår du på själv och det gäller direkt. Båda fungerar tillsammans.

[↑ Till innehållet](#innehåll)

## 9. Logg

<img src="bilder/sv/verlauf.png" alt="Fliken Logg: meddelandelista med tid och bokstäver" width="320">

**Loggen** är en meddelandelista som i en industrianläggning. Varje post har en bokstav:

| Tecken | Betydelse |
|---|---|
| **K** | kommer: Ett problem har upptäckts. ”aktiv” betyder att det finns kvar. |
| **G** | går: Problemet är borta, med varaktighet. |
| **B** | kvitterat |
| **M** | meddelande skickat, hålls kvar (tyst tid) eller misslyckat |
| **H** | hantering: pausad, återupptagen, ”Batteri bytt” eller semesterläge på och av |
| **I** | info: kort bortfall eller lång frånvaro, inte rapporterat. Bortfall för många enheter, t.ex. efter en omstart, står i en enda post. |

Posterna sparas i 30 dagar, högst 500.

[↑ Till innehållet](#innehåll)

## 10. Flow-kort

**När …**

- Problem upptäckt: [Orsak] för [Enhet]
- Problem löst: [Orsak] för [Enhet]
- Batteri bytt för [Enhet]
- Batteriet i [Enhet] är slut om [Antal] dagar eller mindre
- Sammanfattningen är klar
- Ett pushmeddelande är klart

**Och …**

- [Enhet] har ett problem: [Orsak]
- Minst [Antal] enheter har ett problem: [Orsak]
- Övervakningen av [Enhet] är pausad
- Semesterläget är på

**Då …**

- Kvittera problemet för [Enhet]
- Registrera batteribyte för [Enhet]
- Skapa sammanfattningen nu
- Pausa [Enhet] i [Antal] dagar
- Återuppta övervakningen av [Enhet]
- Kontrollera enheterna nu
- Semesterläge: [på/av]

Som enhet kan du i När-korten även välja **Valfri övervakad enhet**. Korten ger taggar som enhet, rum, problem, batterinivå och batterityp.

”Batteriet i [Enhet] är slut om [Antal] dagar eller mindre” startar bara en gång per batteri, även om prognosen varierar.

Om flera enheter faller bort tillsammans startar ”Problem upptäckt” och ”Problem löst” för varje enhet. ”Ett pushmeddelande är klart” startar en gång per meddelande. ”Batteri bytt” startar så snart bytet är säkert, alltså efter 3 timmar eller direkt efter att du registrerat det.

> ⚠️ **Viktigt:** ”Problem upptäckt”, ”Problem löst”, ”Batteri bytt” och ”Ett pushmeddelande är klart” startar bara för fall där **Flow** är ikryssat under **Meddelanden**. ”Sammanfattningen är klar” kräver omkopplaren **Utlös Flow** i sammanfattningen.

**Exempel ”Vattenläckagesensor”:** När *Problem upptäckt: vilket problem som helst för Vattensensor källare* → Då högtalare: *”Vattensensorn i källaren behöver hjälp”*.

**Exempel ”Inköp”:** När *Sammanfattningen är klar* → Då anteckning eller e-post med taggen *Inköpslista*.

**Exempel ”Renovering”:** När en strömbrytare är på → Då *Pausa Rörelsesensor hall i 14 dagar*.

**Exempel ”Meddela grannarna under semestern”:** När *Problem upptäckt: vilket problem som helst för Vattensensor källare*, Och *Semesterläget är på* → Då e-post till grannarna.

[↑ Till innehållet](#innehåll)

## 11. Widgetar för dashboarden

Det finns fem widgetar. Det finns inget att ställa in. Bilderna visar exempeldata.

**Enheter med problem**: alla öppna problem med orsak och rum.

<img src="bilder/sv/widget-problems.png" alt="Widgeten Enheter med problem" width="320">

**Livstecken-status**: antal problem, i ordning, pausade, kvitterade, samt semesterläget så länge det är på.

<img src="bilder/sv/widget-status.png" alt="Widgeten Livstecken-status" width="320">

**Batterier snart slut**: enheter efter prognos, de mest brådskande först.

<img src="bilder/sv/widget-forecast.png" alt="Widgeten Batterier snart slut" width="320">

**Senast hörd**: hur länge enheter har varit tysta och hur mycket av gränsen som har gått.

<img src="bilder/sv/widget-silence.png" alt="Widgeten Senast hörd" width="320">

**Rum**: för varje rum om allt är i ordning.

<img src="bilder/sv/widget-rooms.png" alt="Widgeten Rum" width="320">

[↑ Till innehållet](#innehåll)

## 12. Alla inställningar

Efter kolonet står värdet från början.

### Nya enheter

- **Övervaka nya enheter automatiskt:** på. Enheter som du lägger till i Homey senare.
- **Bara enheter med batteri:** på. Gäller enheter som tas med automatiskt.
- **Övervaka nya enheter i valda rum automatiskt:** av. Bara rum som du har slagit på i sin helhet.

### Identifiering

- **Standard: tyst efter:** 24 timmar. Gäller sensorer med mätvärden tills de är inlärda.
- **Lär in det vanliga intervallet:** på. Egen gräns för varje enhet.
- **Lågt batteri under:** 20 %. Gräns för varningen.
- **Inte nåbar räknas efter:** 30 minuter. Undviker meddelanden vid korta bortfall.

### Semester

- **Känn igen semester:** på. Se [kapitel 4](#4-vad-som-rapporteras).
- **Semesterläge:** av. Se [kapitel 8](#8-semesterläge).
- **Enhet som styr semesterläget:** ingen. En enhet med av/på, t.ex. en virtuell strömbrytare.

### Avancerat

- **Faktor för den inlärda gränsen:** 2. Större = senare, men färre falsklarm.
- **Inlärd gräns minst / högst:** 1 timme / 7 dagar. För sensorer. Det högsta värdet gäller även för lampor, knappar och liknande tills de är inlärda.
- **Inlärningsfas för sensorer:** 7 dagar. Enheter som bara hör av sig vid användning lär sig alltid i 14 dagar.
- **Tyst och batteri under:** 30 %. Härifrån heter det ”Batteriet troligen slut”.
- **Frånvaro räknas som lång från:** 24 timmar. För ”Känn igen semester”.
- **Väntetid efter start:** 5 minuter. Inga meddelanden medan Homey startar.
- **Skriv logg:** av. Bara för felsökning.

<details>
<summary>Visa bild av inställningssidan</summary>

<img src="bilder/sv/einstellungen.png" alt="Fliken Inställningar med val av enheter, identifiering och semesterläge" width="320">

</details>

Den runda knappen **”?”** uppe till höger öppnar **Hjälp** med alla förklaringar att fälla ut.

[↑ Till innehållet](#innehåll)

## 13. Vanliga frågor och fel

Tryck på en fråga för att se svaret.

<details>
<summary><b>Det kommer ingen push</b></summary>

Ställ in en av de två vägarna under **Meddelanden → Push till telefonen** och skicka ett testmeddelande ([kapitel 5](#5-meddelanden)).

</details>

<details>
<summary><b>Meddelanden kommer två gånger</b></summary>

För det här fallet är både tidslinjen med push och Flow ikryssade. Ta bort ett av de två kryssen.

</details>

<details>
<summary><b>”Livstecken” saknas i Homeys inställningar för tidslinjen</b></summary>

Det visas först efter det första meddelandet. Tryck en gång på **Skicka testmeddelande**.

</details>

<details>
<summary><b>En enhet anges som ”hör inte av sig” men fungerar</b></summary>

Den ändras sällan. Ange en längre tid under **Egna värden** på enhetens sida eller pausa den.

</details>

<details>
<summary><b>Under semestern anges knappar eller fönsterkontakter som tysta</b></summary>

Slå på **semesterläget** ([kapitel 8](#8-semesterläge)).

</details>

<details>
<summary><b>En enhet rapporteras som tyst trots semesterläget</b></summary>

Den hör annars av sig regelbundet och övervakas därför fortfarande. Välj *nej* för **Fortsätt övervaka under semestern** under **Egna värden** på enhetens sida.

</details>

<details>
<summary><b>Meddelande med ”Lär sig fortfarande den här enheten till …, falsklarm möjligt”</b></summary>

Enheten är ny. Gränsen blir noggrannare under de närmaste dagarna.

</details>

<details>
<summary><b>En enhet visar inget procentvärde</b></summary>

Den skickar bara ett batterilarm. Då räknas bara det.

</details>

<details>
<summary><b>Ett hembatteri eller en robotdammsugare med tomt batteri rapporteras inte</b></summary>

Det är avsiktligt, eftersom de här enheterna laddas hela tiden. Med ett eget värde på enheten rapporterar appen dem ändå ([kapitel 7](#7-batterier)).

</details>

<details>
<summary><b>”Batteri bytt” kommer inte direkt</b></summary>

Appen väntar 3 timmar för att se om den nya nivån ligger kvar. På enhetens sida kan du också registrera bytet direkt.

</details>

<details>
<summary><b>Ingen prognos</b></summary>

Det finns ännu för lite historik, eller så anger enheten nivån bara i grova steg.

</details>

<details>
<summary><b>På inköpslistan står ”okänd typ”</b></summary>

Ange typen för modellen under **Inställningar → Batterityper**.

</details>

<details>
<summary><b>Direkt efter en omstart kommer inget</b></summary>

Under de första 5 minuterna rapporterar appen inga nya problem.

</details>

<details>
<summary><b>Ett Flow med ”Problem upptäckt” startar inte</b></summary>

Kryssa i **Flow** för det här fallet under **Meddelanden** och kontrollera att enheten övervakas.

</details>

<details>
<summary><b><i>Livstecken startar fortfarande …</i></b></summary>

Vänta några minuter och försök igen.

</details>

**Vid problem:** slå på loggen under **Inställningar → Avancerat** (den innehåller enhetsnamn), återskapa problemet och skicka en **diagnosrapport** från appens sida. Frågor och synpunkter är välkomna i Homey-forumet: https://community.homey.app/t/164267

[↑ Till innehållet](#innehåll)

## 14. Nytt i de senaste versionerna

- **0.6.2:** En krasch i 0.6.1 ungefär tio minuter efter start är åtgärdad.
- **0.6.1:** Appen behöver mindre minne. Hantering och meddelanden är oförändrade.
- **0.6.0:** [Semesterläget](#8-semesterläge) är nytt. Enheter från appar som Zigbee2MQTT skiljs åt efter modell.
- **0.5.3:** Om flera enheter faller bort tillsammans kommer ett meddelande i stället för många. En omstart av Homey räknas inte längre som livstecken.
- **0.5.2:** Avbrott lärs inte längre in som en normal paus.

[↑ Till innehållet](#innehåll)

[‹ Alla bruksanvisningar](../README.sv.md)
