<!-- Diese Seite wird automatisch übernommen, bitte nicht hier ändern. -->

[‹ Alle Anleitungen](../README.md)

# Lebenszeichen für Homey – Anleitung

🌐 **Deutsch** · [English](README.en.md) · [Nederlands](README.nl.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Svenska](README.sv.md) · [Norsk](README.no.md) · [Dansk](README.da.md)


<img src="bilder/large.png" alt="Hände wechseln die Batterie eines Fensterkontakts" width="500">

**Version 0.6.2** · Stand Dezember 2026 · [App im Homey App Store](https://homey.app/a/com.andresensoft.signoflife/) · [Fragen im Forum](https://community.homey.app/t/164269)

**Lebenszeichen** sagt dir Bescheid, wenn ein Gerät verstummt, nicht mehr erreichbar ist oder seine Batterie leer wird. Ein Fensterkontakt mit leerer Batterie meldet sich nämlich nicht ab, er schweigt einfach. Die App lernt für jedes Gerät, wie lange es im Alltag still ist, und meldet sich erst, wenn es ungewöhnlich lange dauert.

Die App liest nur. Sie schaltet nichts, ändert keine Einstellungen deiner Geräte und legt selbst keine Geräte an. Alle Daten bleiben auf deinem Homey.

> ℹ️ Im App Store ist Version 0.5.1. Der Urlaubsmodus und alles andere, was in [Kapitel 14](#14-neu-in-den-letzten-versionen) ab 0.5.2 steht, steckt schon in der [Testversion](https://homey.app/a/com.andresensoft.signoflife/test/) und kommt später in den Store.

## Inhalt

1. [Voraussetzungen](#1-voraussetzungen)
2. [Installation](#2-installation)
3. [Erste Schritte](#3-erste-schritte)
4. [Was gemeldet wird](#4-was-gemeldet-wird)
5. [Meldungen](#5-meldungen)
6. [Übersicht und Geräte](#6-übersicht-und-geräte)
7. [Batterien](#7-batterien)
8. [Urlaubsmodus](#8-urlaubsmodus)
9. [Verlauf](#9-verlauf)
10. [Flow-Karten](#10-flow-karten)
11. [Widgets fürs Dashboard](#11-widgets-fürs-dashboard)
12. [Alle Einstellungen](#12-alle-einstellungen)
13. [Häufige Fragen und Fehler](#13-häufige-fragen-und-fehler)
14. [Neu in den letzten Versionen](#14-neu-in-den-letzten-versionen)

**Schnelle Hilfe:** [Es kommt kein Push](#push-aufs-handy) · [Fehlalarm bei einem Gerät](#13-häufige-fragen-und-fehler) · [Was tun vor dem Urlaub?](#8-urlaubsmodus) · [Batterietyp eintragen](#7-batterien)

Bilder kannst du antippen, um sie größer zu sehen.

## 1. Voraussetzungen

- **Homey Pro** mit Homey-Version 12.4.5 oder neuer.
- Internet nur für die Vorschläge zu Batterietypen ([Kapitel 7](#7-batterien)).

[↑ Zum Inhalt](#inhalt)

## 2. Installation

1. Seite im Homey App Store öffnen: https://homey.app/a/com.andresensoft.signoflife/
2. **Installieren** tippen und deinen Homey auswählen.

Die App erkennst du an diesem Symbol:

<img src="bilder/icon-app.png" alt="App-Symbol von Lebenszeichen: ein Haus mit Pulslinie" width="72">

Homey fragt nach der Berechtigung, auf alle Geräte zuzugreifen. Ohne sie kann die App nicht sehen, wann sich ein Gerät zuletzt gemeldet hat.

Die App gibt es auf Deutsch, Englisch, Niederländisch, Französisch, Italienisch, Spanisch, Schwedisch, Norwegisch und Dänisch. Sie nimmt die Sprache deines Homeys.

[↑ Zum Inhalt](#inhalt)

## 3. Erste Schritte

Alles stellst du auf der Einstellungsseite ein: **Mehr → Apps → Lebenszeichen → Einstellungen**.

1. **Geräte wählen:** Auf der Übersicht **Geräte wählen** tippen und die Geräte anhaken. Mit **Alle** nimmst du einen ganzen Raum. Es wird sofort gespeichert.
2. **Testmeldung senden:** Auf der Übersicht steht die Frage „Kommen die Meldungen auf dein Handy?“. Tippe auf **Testmeldung senden** und beantworte sie danach mit **Eine davon**, **Beide** oder **Keine** ([Kapitel 5](#5-meldungen)).
3. **Zwei Wochen warten:** In der Lernphase kann „meldet sich nicht“ ein Fehlalarm sein. Die App weist dich mit einem gelben Kasten darauf hin.

<img src="bilder/auswaehlen.png" alt="Geräte auswählen: Liste nach Räumen mit Häkchen" width="320">

> 💡 **Gut geeignet** sind Geräte mit Batterie und Geräte, die manchmal verstummen. Geräte, die du später in Homey hinzufügst, nimmt die App von selbst auf, wenn sie eine Batterie haben. Das änderst du unter **Einstellungen → Geräteauswahl**.

[↑ Zum Inhalt](#inhalt)

## 4. Was gemeldet wird

| Fall | Bedeutung |
|---|---|
| **Meldet sich nicht** | Das Gerät hat länger als üblich nichts gesendet. |
| **Nicht erreichbar** | Homey oder die Geräte-App meldet es als nicht erreichbar, und zwar länger als 30 Minuten. |
| **Batterie niedrig** | Der Stand liegt unter 20 %. Die Meldung endet erst 10 Punkte über der Schwelle. |
| **Batterie vermutlich leer** | Das Gerät meldet sich nicht mehr oder ist nicht erreichbar, und die Batterie war schon schwach (30 % oder weniger). Also zuerst die Batterie wechseln. |
| **Problem behoben** | Das Gerät funktioniert wieder. |
| **Batterie gewechselt** | Der Stand ist um mindestens 30 Punkte gestiegen und 3 Stunden so geblieben, oder du hast den Wechsel eingetragen (zählt sofort). Beides zusammen gibt nur eine Meldung. |

### So lernt die App

- Die Grenze ist die **längste Pause der letzten 30 Tage mal 2**. Beispiel: War ein Sensor höchstens 5 Stunden still, meldet die App ihn nach 10 Stunden.
- **Eine einzelne ungewöhnlich lange Pause** zählt höchstens doppelt so viel wie die zweitlängste. Voll zählt sie erst, wenn sie noch einmal vorkommt.
- **Sensoren, die regelmäßig senden,** lernen 7 Tage. Bis dahin meldet die App sie nach 24 Stunden Stille. Die gelernte Grenze liegt zwischen 1 Stunde und 7 Tagen.
- **Geräte, die nur bei Nutzung senden** (Licht, Steckdosen, Taster, Rollläden, Kameras, Fenster- und Türkontakte, reine Bewegungsmelder), lernen 14 Tage. Bis dahin meldet die App sie frühestens nach 7 Tagen, gezählt ab Beginn der Überwachung. Die gelernte Grenze liegt zwischen 2 und 30 Tagen. Meldet sich so ein Gerät nachweislich regelmäßig, z. B. eine Steckdose mit einem Messwert je Minute, reicht eine Grenze ab 12 Stunden.
- **Rauch-, Wasser- und Gasmelder** und andere Melder ohne Messwerte lernen 7 Tage. Bis dahin gelten auch bei ihnen 7 Tage ab Beginn der Überwachung. Die gelernte Grenze liegt bei höchstens 30 Tagen.
- **Ausfälle lernt die App nicht als normale Pause:** eine leere Batterie, ein nicht erreichbares oder pausiertes Gerät und Zeit, in der Homey oder die App aus war. War Homey länger aus, meldet die App deshalb nicht gleich alle Geräte als stumm. Umgekehrt zählt ein kurzer Aussetzer nach einem Neustart nicht als Lebenszeichen.
- Gibt es im Homey-Verlauf (Insights) schon Werte von mindestens 7 Tagen, nutzt die App sie bis zum Ende der Lernzeit als Richtwert, vorsichtshalber mal 3.
- **Gleiche Geräte:** Hast du schon gleiche Geräte, die gelernt sind, übernimmt ein neues seine erste Grenze von ihnen.
- **Urlaub erkennen:** Ist länger als 24 Stunden niemand zu Hause, zählt diese Zeit bei Geräten, die nur bei Nutzung senden, nicht mit. Meldungen für sie warten bis zur Rückkehr. Dafür muss in Homey die Anwesenheit von Personen eingerichtet sein. Ohne Anwesenheit nimmst du den **Urlaubsmodus** ([Kapitel 8](#8-urlaubsmodus)).
- **Zigbee:** Hier zählt auch „zuletzt gesehen“ im Zigbee-Netz als Lebenszeichen.
- Manche Geräte senden Homey nie Werte, z. B. einige Rauchmelder über eine Cloud. Bei ihnen steht „ohne Werte“, und die App prüft nur, ob sie erreichbar sind.

### Gemeinsame Ausfälle

Fällt eine Sicherung, ein Router oder die Cloud eines Herstellers aus, sind mehrere Geräte auf einmal still. Das erkennt die App von selbst, einzustellen gibt es nichts.

- **Früher gemeldet:** Werden mindestens drei Geräte, die sonst regelmäßig melden, zur selben Zeit still und gehören sie zur selben App oder zum selben Raum, kommt die Meldung nach etwa 2 Stunden und nicht erst an der Grenze jedes Geräts.
- **Eine Meldung statt vieler,** mit allen Namen und der vermutlichen Ursache.
- **Nicht gelernt:** Die Zeit des Ausfalls zählt nicht als normale Pause.
- **Auch sonst gebündelt:** derselbe Fall bei mehreren Geräten zur etwa selben Zeit, Erinnerungen, die Meldungen nach der Ruhezeit und „Problem behoben“. Bei „Problem behoben“ wartet die App bis zu 10 Minuten auf die übrigen Geräte.

**So sieht eine gemeinsame Meldung aus:**

> 🔕 4 Geräte melden sich nicht  
> Steckdose Werkbank, Steckdose Lader, Steckdose Licht, Steckdose Pumpe  
> Vermutlich eine gemeinsame Ursache: Garage · Shelly. Still seit 2 Std.

[↑ Zum Inhalt](#inhalt)

## 5. Meldungen

Im Reiter **Meldungen** hakst du für jeden Fall an, welche Wege genutzt werden.

<img src="bilder/meldungen.png" alt="Reiter Meldungen: Tabelle mit Häkchen je Fall und Weg" width="320">

- **Zeitleiste**: Eintrag in Homeys Zeitleiste, auf Wunsch mit Push. *Ab Werk: an, außer bei „Problem behoben“.*
- **Flow**: startet deine Flows mit den Karten der App. *Ab Werk: an.*
- **Sammelmeldung**: der Fall zählt in der Sammelmeldung mit. *Ab Werk: Häkchen gesetzt, Sammelmeldung selbst aus.*
- **Erinnerung**: der Fall wird wiederholt gemeldet. *Ab Werk: Häkchen gesetzt, Erinnerung selbst aus.*

### Push aufs Handy

Homey lässt Apps nicht selbst Push-Nachrichten senden. Es gibt zwei Wege.

> ⚠️ **Wichtig:** Nutze je Fall nur **einen** Weg, sonst kommt die Meldung doppelt.

**Weg A: Zeitleiste mit Push (ohne Flow)**

1. In der Tabelle die Spalte **„Zeitl.“** für die gewünschten Fälle anhaken.
2. In der Homey-App: **Mehr → Einstellungen → Zeitleiste → Lebenszeichen → Push-Benachrichtigung** einschalten. Das stellt jeder Nutzer für sich ein.

**Weg B: Flow (Empfänger wählbar)**

1. In der Tabelle die Spalte **„Flow“** für die gewünschten Fälle anhaken.
2. Einen Flow anlegen: **Wenn** Lebenszeichen *Eine Push-Nachricht ist bereit*, **Dann** Homey *Eine Push-Benachrichtigung senden*.
3. Empfänger wählen und als Text nur das Tag **Text** einsetzen. Es nennt schon Gerät, Typ und Raum.

Ein Flow reicht für alle Fälle. Danach **Testmeldung senden** tippen. Die App schickt eine Meldung über die Zeitleiste und eine über den Flow und fragt, was angekommen ist:

<p>
<img src="bilder/test-1.png" alt="Hinweis mit dem Knopf Testmeldung senden" width="320">
<img src="bilder/test-2.png" alt="Frage nach dem Test: Eine davon, Beide oder Keine" width="320">
</p>

### Sammelmeldung, Erinnerung und Ruhezeit

Alle drei sind ab Werk aus. Tippe auf die Zeile, um sie einzustellen.

- **Sammelmeldung:** täglich oder wöchentlich eine Meldung mit allen offenen Problemen und einer **Einkaufsliste für Batterien**. Sie kommt nur, wenn etwas ansteht. **Jetzt erstellen** schickt sie sofort.
- **Erinnerung:** wiederholt eine Meldung, solange das Problem besteht, z. B. alle 3 Tage und höchstens 5-mal. Quittierte Probleme und pausierte Geräte werden nicht wiederholt.
- **Ruhezeit:** Push und Zeitleiste warten bis zum Ende, z. B. von 22:00 bis 7:00 Uhr. Danach kommt je Fall eine Meldung mit allen Geräten. Hat sich ein Problem bis dahin erledigt, kommt nichts. Meldungen wie „Problem behoben“ entfallen in dieser Zeit. Deine übrigen Flows starten weiter sofort.

Ist der Urlaubsmodus an, steht auch das in der Sammelmeldung, mit den Geräten, die nicht auf Stille geprüft werden.

[↑ Zum Inhalt](#inhalt)

## 6. Übersicht und Geräte

<p>
<img src="bilder/uebersicht.png" alt="Reiter Übersicht: offene Probleme, Statistik und Batterien" width="320">
<img src="bilder/geraete.png" alt="Reiter Geräte: überwachte Geräte nach Räumen" width="320">
</p>

Die **Übersicht** zeigt oben, was Aufmerksamkeit braucht. Darunter stehen Statistik und Batterien: Störungen, mittlere Dauer bis zur Lösung, „Unruhestifter“ und der Batteriebedarf der nächsten 30 Tage. **Jetzt prüfen** startet eine Prüfung sofort.

Im Reiter **Geräte** suchst, filterst, sortierst und gruppierst du die überwachten Geräte, z. B. nach Raum oder Batteriestand. Die Anzeigen rechts bedeuten: **Stumm** (meldet sich nicht), **Offline** (nicht erreichbar), **Leer?** (Batterie vermutlich leer), eine Prozentzahl (Batteriestand).

### Seite eines Geräts

<img src="bilder/geraet.png" alt="Seite eines Geräts mit Lebenszeichen, Batterie und Bedienung" width="320">

- **Lebenszeichen:** wann sich das Gerät zuletzt gemeldet hat, wie viel der erlaubten Zeit verbraucht ist, bis wann es sich melden muss und warum.
- **Batterie:** Stand, Verlauf, Typ und Prognose, wie lange sie noch hält.
- **Bedienen:**
    - **Quittieren:** Du weißt Bescheid. Das Problem wird nicht mehr erinnert und fehlt in der Sammelmeldung. In der App bleibt es sichtbar, bis es behoben ist.
    - **Pausieren:** für 1 Tag, 1 Woche, 1 Monat oder 3 Monate, z. B. wenn das Gerät absichtlich aus ist.
    - **Batterie gewechselt:** falls die App den Wechsel nicht selbst bemerkt hat.
    - **Überwachen:** schaltet die Überwachung ein oder aus.
- **Eigene Werte für dieses Gerät:** eigene Grenze für „meldet sich nicht“, eigene Batterieschwelle, Verhalten im Urlaub und mehr. Ein leeres Feld nimmt den allgemeinen Wert.

[↑ Zum Inhalt](#inhalt)

## 7. Batterien

- **Stand:** kommt vom Gerät. Manche Geräte senden keinen Prozentwert, sondern nur einen Alarm. Dann zählt der Alarm.
- **Prognose:** Die App liest beim ersten Überwachen den Batterieverlauf aus Homey-Insights (bis zu 6 Monate). Fehlt er, braucht sie etwa zwei Wochen.
- **Wechsel:** Springt der Stand nach oben, wartet die App 3 Stunden. Erst wenn er oben bleibt, gilt die Batterie als gewechselt. Ein kurzer Einbruch, z. B. durch Kälte, ist damit kein Wechsel.
- **Typ:** Den Batterietyp meldet fast kein Gerät selbst. Die App nimmt in dieser Reihenfolge: deinen Wert am Gerät, deinen Wert für das Modell, einen Treffer in der Gemeinschaftsliste **Battery Notes** (wird wöchentlich geladen) und die Angabe der Geräte-App.
- **Typ festlegen:** **Einstellungen → Batterietypen**. Ein Eintrag gilt für alle gleichen Geräte. Der Typ steht dann in den Meldungen und auf der Einkaufsliste.
- **Apps, die viele verschiedene Geräte zusammenfassen** (z. B. Zigbee2MQTT): Die App trennt sie nach Modell. Nennt die Geräte-App kein Modell, gilt ein Eintrag für alle Geräte derselben Art, z. B. für alle ihre Fensterkontakte. Auf der Seite eines Geräts ist **Für alle gleichen Geräte** dann erst einmal aus.
- **Heimspeicher, Autos, Saugroboter und ähnliche Geräte** werden ständig geladen. Bei ihnen meldet die App weder „Batterie niedrig“ noch „Batterie gewechselt“. Willst du doch gewarnt werden, trage auf der Seite des Geräts unter **Eigene Werte** bei „Batterie niedrig unter“ einen Wert ein.

[↑ Zum Inhalt](#inhalt)

## 8. Urlaubsmodus

Im Urlaub bleiben Taster, Fenster- und Türkontakte oder Bewegungsmelder oft wochenlang still, weil niemand sie benutzt. Der Urlaubsmodus verhindert dafür falsche Meldungen. Es gibt ihn ab Version 0.6.0.

<img src="bilder/urlaub.png" alt="Urlaubsmodus in den Einstellungen mit Schalter und Schaltgerät" width="360">

- **Geräte, die nur bei Nutzung senden** (z. B. Taster, Fenster- und Türkontakte, reine Bewegungsmelder, Licht): „Meldet sich nicht“ ruht.
- **Geräte mit regelmäßigen Meldungen** (z. B. Thermostate, Temperatursensoren) sowie Rauch-, Wasser- und Gasmelder: bleiben voll überwacht.
- **„Batterie niedrig“ und „Nicht erreichbar“**: laufen für alle Geräte weiter.
- **„Batterie vermutlich leer“**: kommt bei ausgenommenen Geräten nur, wenn sie nicht erreichbar sind.

### Ein- und ausschalten

Es gibt drei Wege. Es gilt, was zuletzt geschaltet wurde.

- **Von Hand:** **Einstellungen → Urlaubsmodus**.
- **Mit einem Flow:** Dann-Karte *Urlaubsmodus: ein* oder *aus*.
- **Mit einem Gerät, ohne Flow:** Wähle unter **Gerät, das den Urlaubsmodus schaltet** zum Beispiel deinen virtuellen Urlaubsschalter. Schaltest du ihn ein, startet der Urlaubsmodus, schaltest du ihn aus, endet er. Die App liest den Schalter nur und stellt ihn nie um.

Beim Ein- und Ausschalten schreibt die App einen Eintrag in die Zeitleiste, auch in der Ruhezeit. Seit wann der Modus läuft und welche Geräte ausgenommen sind, zeigen die Übersicht, die Sammelmeldung und das Widget **Lebenszeichen-Status**.

### Nach dem Urlaub

- Bei den ausgenommenen Geräten beginnt die Zeit neu. Sie gelten also nicht gleich als stumm.
- Aus der Urlaubszeit lernt die App bei ihnen nichts. Was sie vorher gelernt hat, bleibt.
- War ein Gerät schon vor dem Urlaub als stumm gemeldet, bleibt das Problem bestehen, bis es sich wieder meldet.

### Je Gerät festlegen

Auf der Seite eines Geräts unter **Eigene Werte** steht **Im Urlaub weiter überwachen**: *automatisch*, *ja* oder *nein*. In Klammern siehst du, was die Automatik für dieses Gerät ergibt. Wähle *ja* zum Beispiel für einen Bewegungsmelder, an dem auch im Urlaub jemand vorbeikommt. Die Wahl gilt auch für „Urlaub erkennen“.

> ℹ️ **Unterschied zu „Urlaub erkennen“:** Das läuft von selbst über die Anwesenheit in Homey und greift erst nach 24 Stunden. Den Urlaubsmodus schaltest du selbst, er gilt sofort. Beides geht zusammen.

[↑ Zum Inhalt](#inhalt)

## 9. Verlauf

<img src="bilder/verlauf.png" alt="Reiter Verlauf: Meldeliste mit Uhrzeit und Buchstaben" width="320">

Der **Verlauf** ist eine Meldeliste wie bei einer Industrieanlage. Jeder Eintrag hat einen Buchstaben:

| Zeichen | Bedeutung |
|---|---|
| **K** | kommt: Ein Problem wurde erkannt. „offen“ heißt, es besteht noch. |
| **G** | geht: Das Problem ist weg, mit Dauer. |
| **Q** | quittiert |
| **M** | Meldung gesendet, zurückgehalten (Ruhezeit) oder fehlgeschlagen |
| **B** | Bedienung: pausiert, fortgesetzt, „Batterie gewechselt“ oder Urlaubsmodus ein und aus |
| **I** | Info: kurzer Aussetzer oder lange Abwesenheit, nicht gemeldet. Aussetzer vieler Geräte, z. B. nach einem Neustart, stehen in einem Eintrag. |

Die Einträge bleiben 30 Tage erhalten, höchstens 500.

[↑ Zum Inhalt](#inhalt)

## 10. Flow-Karten

**Wenn …**

- Problem erkannt: [Ursache] bei [Gerät]
- Problem behoben: [Ursache] bei [Gerät]
- Batterie gewechselt bei [Gerät]
- Batterie von [Gerät] ist in höchstens [Zahl] Tagen leer
- Die Sammelmeldung ist fertig
- Eine Push-Nachricht ist bereit

**Und …**

- [Gerät] hat ein Problem: [Ursache]
- Mindestens [Zahl] Geräte haben ein Problem: [Ursache]
- Überwachung von [Gerät] ist pausiert
- Urlaubsmodus ist aktiv

**Dann …**

- Problem von [Gerät] quittieren
- Batteriewechsel für [Gerät] eintragen
- Sammelmeldung jetzt erstellen
- [Gerät] für [Zahl] Tage pausieren
- Überwachung von [Gerät] fortsetzen
- Geräte jetzt prüfen
- Urlaubsmodus: [ein/aus]

Als Gerät kannst du in den Wenn-Karten auch **Beliebiges überwachtes Gerät** wählen. Die Karten liefern Tags wie Gerät, Raum, Problem, Batteriestand und Batterietyp.

„Batterie von [Gerät] ist in höchstens [Zahl] Tagen leer“ startet je Batterie nur einmal, auch wenn die Prognose schwankt.

Fallen mehrere Geräte gemeinsam aus, starten „Problem erkannt“ und „Problem behoben“ für jedes Gerät. „Eine Push-Nachricht ist bereit“ startet einmal je Meldung. „Batterie gewechselt“ startet, sobald der Wechsel feststeht, also nach 3 Stunden oder sofort nach deinem Eintrag.

> ⚠️ **Wichtig:** „Problem erkannt“, „Problem behoben“, „Batterie gewechselt“ und „Eine Push-Nachricht ist bereit“ starten nur bei Fällen, die unter **Meldungen** ein Häkchen bei **Flow** haben. „Die Sammelmeldung ist fertig“ braucht den Schalter **Flow auslösen** in der Sammelmeldung.

**Beispiel „Wasserschaden-Sensor“:** Wenn *Problem erkannt: irgendein Problem bei Wassersensor Keller* → Dann Lautsprecher: *„Der Wassersensor im Keller braucht Hilfe“*.

**Beispiel „Einkaufen“:** Wenn *Die Sammelmeldung ist fertig* → Dann Notiz oder E-Mail mit dem Tag *Einkaufsliste*.

**Beispiel „Renovierung“:** Wenn ein Schalter an ist → Dann *Bewegungsmelder Flur für 14 Tage pausieren*.

**Beispiel „Im Urlaub Nachbarn informieren“:** Wenn *Problem erkannt: irgendein Problem bei Wassersensor Keller*, Und *Urlaubsmodus ist aktiv* → Dann E-Mail an die Nachbarn.

[↑ Zum Inhalt](#inhalt)

## 11. Widgets fürs Dashboard

Es gibt fünf Widgets. Einzustellen ist nichts. Die Abbildungen zeigen Beispieldaten.

**Geräte mit Problem**: alle offenen Probleme mit Ursache und Raum.

<img src="bilder/widget-problems.png" alt="Widget Geräte mit Problem" width="320">

**Lebenszeichen-Status**: Anzahl Probleme, in Ordnung, pausiert, quittiert, dazu den Urlaubsmodus, solange er an ist.

<img src="bilder/widget-status.png" alt="Widget Lebenszeichen-Status" width="320">

**Batterien bald leer**: Geräte nach Prognose, die knappsten zuerst.

<img src="bilder/widget-forecast.png" alt="Widget Batterien bald leer" width="320">

**Zuletzt gemeldet**: wie lange Geräte schon still sind und wie viel der Grenze verbraucht ist.

<img src="bilder/widget-silence.png" alt="Widget Zuletzt gemeldet" width="320">

**Räume**: je Raum, ob alles in Ordnung ist.

<img src="bilder/widget-rooms.png" alt="Widget Räume" width="320">

[↑ Zum Inhalt](#inhalt)

## 12. Alle Einstellungen

Nach dem Doppelpunkt steht der Wert ab Werk.

### Neue Geräte

- **Neue Geräte automatisch überwachen:** an. Geräte, die du später in Homey hinzufügst.
- **Nur Geräte mit Batterie:** an. Gilt für automatisch aufgenommene Geräte.
- **Neue Geräte in gewählten Räumen automatisch überwachen:** aus. Nur Räume, die du als Ganzes eingeschaltet hast.

### Erkennung

- **Standard: meldet sich nicht nach:** 24 Stunden. Gilt für Sensoren mit Messwerten, bis sie gelernt sind.
- **Üblichen Abstand lernen:** an. Eigene Grenze je Gerät.
- **Batterie niedrig unter:** 20 %. Schwelle für die Warnung.
- **Nicht erreichbar zählt nach:** 30 Minuten. Vermeidet Meldungen bei kurzen Aussetzern.

### Urlaub

- **Urlaub erkennen:** an. Siehe [Kapitel 4](#4-was-gemeldet-wird).
- **Urlaubsmodus:** aus. Siehe [Kapitel 8](#8-urlaubsmodus).
- **Gerät, das den Urlaubsmodus schaltet:** keins. Ein Gerät mit Ein/Aus, z. B. ein virtueller Schalter.

### Erweitert

- **Faktor für die gelernte Grenze:** 2. Größer = später, dafür weniger Fehlalarme.
- **Gelernte Grenze mindestens / höchstens:** 1 Stunde / 7 Tage. Für Sensoren. Der Höchstwert gilt auch für Licht, Taster und Ähnliches, bis sie gelernt sind.
- **Lernphase für Sensoren:** 7 Tage. Geräte, die nur bei Nutzung senden, lernen immer 14 Tage.
- **Meldet sich nicht und Batterie unter:** 30 %. Ab hier heißt es „Batterie vermutlich leer“.
- **Abwesenheit gilt als lang ab:** 24 Stunden. Für „Urlaub erkennen“.
- **Wartezeit nach dem Start:** 5 Minuten. Keine Meldungen, solange Homey startet.
- **Protokoll schreiben:** aus. Nur zur Fehlersuche.

<details>
<summary>Bild der Einstellungsseite zeigen</summary>

<img src="bilder/einstellungen.png" alt="Reiter Einstellungen mit Geräteauswahl, Erkennung und Urlaubsmodus" width="320">

</details>

Der runde Knopf **„?“** oben rechts öffnet die **Hilfe** mit allen Erklärungen zum Aufklappen.

[↑ Zum Inhalt](#inhalt)

## 13. Häufige Fragen und Fehler

Tippe auf eine Frage, um die Antwort zu sehen.

<details>
<summary><b>Es kommt kein Push</b></summary>

Unter **Meldungen → Push aufs Handy** einen der beiden Wege einrichten und eine Testmeldung senden ([Kapitel 5](#5-meldungen)).

</details>

<details>
<summary><b>Meldungen kommen doppelt</b></summary>

Bei diesem Fall sind Zeitleiste mit Push und Flow angehakt. Eines der beiden Häkchen entfernen.

</details>

<details>
<summary><b>„Lebenszeichen“ fehlt in Homeys Zeitleisten-Einstellungen</b></summary>

Es erscheint erst nach der ersten Meldung. Einmal **Testmeldung senden** tippen.

</details>

<details>
<summary><b>Ein Gerät gilt als „meldet sich nicht“, funktioniert aber</b></summary>

Es ändert sich selten. Auf der Seite des Geräts unter **Eigene Werte** eine längere Zeit eintragen oder es pausieren.

</details>

<details>
<summary><b>Im Urlaub gelten Taster oder Fensterkontakte als stumm</b></summary>

Den **Urlaubsmodus** einschalten ([Kapitel 8](#8-urlaubsmodus)).

</details>

<details>
<summary><b>Ein Gerät wird trotz Urlaubsmodus als stumm gemeldet</b></summary>

Es sendet sonst regelmäßig, deshalb bleibt es überwacht. Auf der Seite des Geräts unter **Eigene Werte** bei **Im Urlaub weiter überwachen** *nein* wählen.

</details>

<details>
<summary><b>Meldung mit „Lernt dieses Gerät noch …, Fehlalarm möglich“</b></summary>

Das Gerät ist neu. Die Grenze wird in den nächsten Tagen genauer.

</details>

<details>
<summary><b>Ein Gerät zeigt keinen Prozentwert</b></summary>

Es sendet nur einen Batteriealarm. Dann zählt nur dieser.

</details>

<details>
<summary><b>Heimspeicher oder Saugroboter mit leerem Akku wird nicht gemeldet</b></summary>

Das ist Absicht, weil diese Geräte ständig geladen werden. Mit einem eigenen Wert am Gerät meldet die App sie doch ([Kapitel 7](#7-batterien)).

</details>

<details>
<summary><b>„Batterie gewechselt“ kommt nicht sofort</b></summary>

Die App wartet 3 Stunden, ob der neue Stand bleibt. Auf der Seite des Geräts kannst du den Wechsel auch gleich eintragen.

</details>

<details>
<summary><b>Keine Prognose</b></summary>

Es gibt noch zu wenig Verlauf, oder das Gerät meldet den Stand nur in groben Stufen.

</details>

<details>
<summary><b>Auf der Einkaufsliste steht „Typ unbekannt“</b></summary>

Unter **Einstellungen → Batterietypen** den Typ für das Modell festlegen.

</details>

<details>
<summary><b>Direkt nach einem Neustart kommt nichts</b></summary>

In den ersten 5 Minuten meldet die App keine neuen Probleme.

</details>

<details>
<summary><b>Ein Flow mit „Problem erkannt“ startet nicht</b></summary>

Unter **Meldungen** das Häkchen bei **Flow** für diesen Fall setzen und prüfen, ob das Gerät überwacht wird.

</details>

<details>
<summary><b><i>Lebenszeichen startet noch …</i></b></summary>

Ein paar Minuten warten und erneut versuchen.

</details>

**Bei Problemen:** unter **Einstellungen → Erweitert** das Protokoll einschalten (enthält Gerätenamen), das Problem nachstellen und auf der App-Seite einen **Diagnosebericht** senden. Fragen und Rückmeldungen gern im Homey-Forum: https://community.homey.app/t/164269

[↑ Zum Inhalt](#inhalt)

## 14. Neu in den letzten Versionen

- **0.6.2:** Ein Absturz von 0.6.1 etwa zehn Minuten nach dem Start ist behoben.
- **0.6.1:** Die App braucht weniger Arbeitsspeicher. Bedienung und Meldungen sind gleich geblieben.
- **0.6.0:** Der [Urlaubsmodus](#8-urlaubsmodus) ist neu. Geräte aus Apps wie Zigbee2MQTT werden nach Modell unterschieden.
- **0.5.3:** Fallen mehrere Geräte gemeinsam aus, kommt eine Meldung statt vieler. Ein Neustart von Homey zählt nicht mehr als Lebenszeichen.
- **0.5.2:** Ausfälle werden nicht mehr als normale Pause gelernt.

[↑ Zum Inhalt](#inhalt)

[‹ Alle Anleitungen](../README.md)
