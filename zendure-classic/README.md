<!-- Diese Seite wird automatisch übernommen, bitte nicht hier ändern. -->

[‹ Alle Anleitungen](../README.md)

# Zendure Classic für Homey – Anleitung

🌐 **Deutsch** · [English](README.en.md) · [Nederlands](README.nl.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md)

<img src="bilder/icon-app.png" alt="App-Symbol von Zendure Classic: weißer Hub auf Grün" width="96">

**Version 2.0.4** · Stand Dezember 2026 · [App im Homey App Store](https://homey.app/a/com.andresensoft.zendureclassic/) · [Fragen im Forum](https://community.homey.app/t/160740)

Mit der App **Zendure Classic** bindest du ältere Zendure-Geräte in Homey Pro ein: vor allem den **SolarFlow Hub 1200** und **Hub 2000**, außerdem **AIO 2400** und **Ace 1500**. Du siehst Solarleistung, Akku und Einspeisung, kannst Flows bauen und auf Wunsch einige Einstellungen des Hubs aus Homey ändern.

> 🔁 **Du nutzt noch die alte App „Zendure Classic Legacy“** (graues Symbol)? Sie läuft weiter, ein Umzug ist empfohlen, aber nicht nötig. Wie er geht und worin sich die Apps unterscheiden, steht in [Kapitel 11](#11-umzug-von-der-alten-app).

> ℹ️ **Hinweis:** Die App ist inoffiziell und stammt nicht von Zendure. Getestet ist sie mit dem SolarFlow Hub 2000 und dem Akku AB2000. Hub 1200, AIO 2400 und Ace 1500 werden unterstützt, sind aber nicht getestet. Für neuere Geräte (Hyper 2000, SolarFlow 800 bis 4000) gibt es die offizielle App **„Zendure“** im Homey App Store.

## Inhalt

1. [Voraussetzungen](#1-voraussetzungen)
2. [Installation](#2-installation)
3. [Cloud Key eintragen](#3-cloud-key-eintragen)
4. [Geräte hinzufügen](#4-geräte-hinzufügen)
5. [Was die Geräte anzeigen](#5-was-die-geräte-anzeigen)
6. [„Nur Anzeige“ und Steuerung](#6-nur-anzeige-und-steuerung)
7. [Flow-Karten](#7-flow-karten)
8. [Widgets fürs Dashboard](#8-widgets-fürs-dashboard)
9. [Homey Energy](#9-homey-energy)
10. [App-Einstellungen und Diagnose](#10-app-einstellungen-und-diagnose)
11. [Umzug von der alten App](#11-umzug-von-der-alten-app)
12. [Häufige Fragen und Fehler](#12-häufige-fragen-und-fehler)
13. [Neu in den letzten Versionen](#13-neu-in-den-letzten-versionen)

**Schnelle Hilfe:** [Cloud Key finden](#3-cloud-key-eintragen) · [Umzug von der alten App](#11-umzug-von-der-alten-app) · [Steuerung einschalten](#6-nur-anzeige-und-steuerung) · [Fehlermeldung nachschlagen](#12-häufige-fragen-und-fehler)

Bilder kannst du antippen, um sie größer zu sehen.

## 1. Voraussetzungen

- **Homey Pro** mit Homey-Version 12.3.0 oder neuer.
- Dein Zendure-Gerät ist in der **Zendure-App** eingerichtet und online.
- Den **Authorization Cloud Key** aus der Zendure-App ([Kapitel 3](#3-cloud-key-eintragen)).
- Die App verbindet sich über die **Zendure-Cloud**. Homey braucht also Internet, nicht dasselbe Netz wie der Hub.

> ⚠️ **Wichtig:** Zendure erlaubt pro Konto nur **eine** solche Cloud-Verbindung gleichzeitig. Nutzt du den Cloud Key schon in Home Assistant, ioBroker oder einer anderen Homey-App, trennen sich die Verbindungen gegenseitig. Verwende den Key nur an einer Stelle.

[↑ Zum Inhalt](#inhalt)

## 2. Installation

1. Seite im Homey App Store öffnen: https://homey.app/a/com.andresensoft.zendureclassic/
2. **Installieren** tippen und deinen Homey auswählen.

> 🔁 **Du nutzt noch die alte App „Zendure Classic Legacy“?** Dann lies vor dem Hinzufügen der Geräte [Kapitel 11](#11-umzug-von-der-alten-app). Den Cloud Key musst du in dem Fall nicht neu eintragen.

Die App erkennst du am grünen Symbol ganz oben auf dieser Seite. Das graue gehört zur alten App.

Die App gibt es auf Deutsch, Englisch, Niederländisch, Französisch, Italienisch und Spanisch. Sie nimmt die Sprache deines Homeys.

[↑ Zum Inhalt](#inhalt)

## 3. Cloud Key eintragen

1. Öffne die **Zendure-App** auf dem Handy und melde dich mit dem Konto an, in dem deine Geräte eingerichtet sind.
2. Wechsle in den Bereich **Profil** und tippe auf **Authorization Cloud Key**.
3. Kopiere den angezeigten Key **vollständig**.
4. In der Homey-App: **Apps → Zendure Classic → Einstellungen**. Solange noch kein Key gespeichert ist, stehen dort die Anleitung und das Feld **„Authorization Cloud Key“**.
5. Den Key in das Feld einfügen und auf **Speichern** tippen.

Nach etwa 15 Sekunden steht in der Karte **„Zendure Cloud“** oben **„Verbunden über Zendure Cloud“** mit grünem Haken. Darunter siehst du unter **„Geräte im Zendure-Konto“** die gefundenen Geräte. Den Key änderst du später über die Zeile **„Zendure Cloud Key“**.

<img src="bilder/settings.png" alt="Einstellungsseite: Verbindung zur Zendure-Cloud und Geräte im Konto" width="320">

> ⚠️ Behandle den Cloud Key wie ein Passwort. Mit ihm lassen sich die Daten deiner Geräte abrufen. Die App schickt ihn nur verschlüsselt und nur an Server von Zendure.

Die App zeigt nur Geräte, die sie unterstützt. Zähler, Steckdosen und neuere SolarFlow-Geräte im selben Konto blendet sie aus.

[↑ Zum Inhalt](#inhalt)

## 4. Geräte hinzufügen

1. In der Homey-App auf **Geräte → +** tippen und **Zendure Classic** auswählen.
2. Den Gerätetyp wählen und das Gerät hinzufügen:
    - **Zendure Solar** für die Solarwerte
    - **Zendure Akku** für den Akku
3. Füge für jedes Zendure-Gerät **beide** hinzu. Die Reihenfolge ist egal.

Hast du mehrere Zendure-Geräte oder hat dein Gerät in der Zendure-App einen eigenen Namen, tragen die Homey-Geräte diesen Namen, z. B. „Balkon Solar“ und „Balkon Akku“. Der Namensvorschlag kommt in der Sprache, die in Homey eingestellt ist.

| Symbol | Gerät |
|---|---|
| <img src="bilder/icon-solar.png" alt="Symbol des Geräts Zendure Solar" width="48"> | **Zendure Solar** |
| <img src="bilder/icon-battery.png" alt="Symbol des Geräts Zendure Akku" width="48"> | **Zendure Akku** |

[↑ Zum Inhalt](#inhalt)

## 5. Was die Geräte anzeigen

**Zendure Solar:**

- **Solarleistung** gesamt
- **Solar Eingang 1 und 2.** Meldet dein Gerät weitere Eingänge, erscheinen sie automatisch.
- **Solarertrag heute** (beginnt um Mitternacht bei 0) und **Solarertrag gesamt**
- **Einspeisung Haus:** was der Hub gerade an den Wechselrichter bzw. ins Haus abgibt

**Zendure Akku:**

- **Ladestand** in Prozent
- **Akkuleistung:** positiv beim Laden, negativ beim Entladen
- **Akkustatus:** Laden, Entladen oder Standby
- **Akkutemperatur** (wärmste Zelle)
- **Zellspannung max. und min.** und **Zellspannungsdifferenz.** Eine kleine Differenz heißt: Die Zellen sind gut ausgeglichen.
- **Akkugesundheit** (wenn das Gerät sie meldet). Bei mehreren Akkus zählt der schwächste.
- **Bei Entladegrenze:** was der Hub bei leerem Akku tut (Standby oder Ausschalten)
- **Geladen gesamt** und **Entladen gesamt**
- **Energieplan:** der in der Zendure-App eingestellte Plan, z. B. Smart-CT, Abgleich oder Zeitplan
- **Ladegrenze, Entladegrenze, Bypass, Bypass zurücksetzen, Signalton:** die aktuellen Einstellungen des Hubs. Sie erscheinen, sobald der Hub sie meldet.
- **Laden aus dem Netz** und **Notstrom-Steckdose,** falls dein Gerät das hat

**Beide Geräte:**

- **Verbindungsalarm** (ab Version 2.0.3): geht an, wenn 15 Minuten lang keine Daten kamen, und mit der nächsten Nachricht wieder aus. Schaltet sich der Hub nachts bei leerem Akku ab, kommt der Alarm ebenfalls.

Die Werte kommen von der Zendure-Cloud. Der Hub meldet Änderungen meist innerhalb weniger Sekunden. Zusätzlich fragt die App jede Minute alle Werte ab.

### Symbole im Gerät

Neben Homeys eigenen Symbolen für Leistung, Energie, Ladestand, Temperatur und Spannung nutzt die App diese Symbole:

| Symbol | Wert |
|---|---|
| <img src="bilder/symbol-state.png" alt="Symbol Status" width="32"> | Akkustatus, Bei Entladegrenze |
| <img src="bilder/symbol-cells.png" alt="Symbol Zellen" width="32"> | Zellspannungsdifferenz, Akkugesundheit |
| <img src="bilder/symbol-limit.png" alt="Symbol Grenze" width="32"> | Ladegrenze, Entladegrenze |
| <img src="bilder/symbol-bypass.png" alt="Symbol Bypass" width="32"> | Bypass, Bypass zurücksetzen |
| <img src="bilder/symbol-bell.png" alt="Symbol Glocke" width="32"> | Signalton |
| <img src="bilder/symbol-mode.png" alt="Symbol Energieplan" width="32"> | Energieplan |

[↑ Zum Inhalt](#inhalt)

## 6. „Nur Anzeige“ und Steuerung

Steuern lassen sich vorerst nur der **SolarFlow Hub 1200** und der **Hub 2000**. Bei AIO 2400 und Ace 1500 zeigt die App nur Werte an.

Jedes Akku-Gerät startet im Modus **„Nur Anzeige“**. Homey zeigt dann nur Werte an, ändert aber nichts. So kann nichts versehentlich verstellt werden.

**Steuerung einschalten:**

1. Das Gerät **Zendure Akku** öffnen, dann **Zahnrad (Einstellungen)**.
2. Unter **„Steuerung“** die Option **„Nur Anzeige“** ausschalten.
3. Bei Bedarf einzelne Einstellungen sperren: Häkchen bei z. B. **„Bypass steuern“** entfernen.

Danach erscheinen im Gerät Regler, Auswahl und Schalter für die freigegebenen Einstellungen. Die Flow-Aktionen funktionieren dann ebenfalls.

- **Ladegrenze** (70–100 %): Bis zu diesem Ladestand lädt der Hub den Akku.
- **Entladegrenze** (0–50 %): Bis zu diesem Ladestand entlädt der Hub den Akku.
- **Bypass** (automatisch / immer aus / immer an): Bypass leitet den Solarstrom am Akku vorbei direkt zum Wechselrichter.
- **Bypass zurücksetzen** (an / aus): Stellt den Bypass am nächsten Tag wieder auf automatisch, nachdem du ihn von Hand geschaltet hast.
- **Signalton** (an / aus): Piepton des Hubs

**Gut zu wissen:**

- Der Hub speichert diese Einstellungen **dauerhaft**. Ändere sie deshalb nur gelegentlich, nicht im Minutentakt. Die App erlaubt je Einstellung höchstens eine Änderung pro Minute.
- Nach jeder Änderung wartet die App, bis der Hub sie bestätigt (bis zu 20 Sekunden). Erst dann zeigt Homey den neuen Wert.
- Steht ein Gerät auf „Nur Anzeige“ oder ist eine Einstellung gesperrt, lehnt die App jeden Befehl ab, egal ob aus dem Gerät oder einem Flow.

> ℹ️ **Feste Ausgangsleistung und Energieplan** lassen sich aus Homey bewusst **nicht** setzen. Bei Smart-CT schickt die Zendure-Cloud dem Hub alle paar Sekunden selbst eine neue Leistung und würde jeden Wert aus Homey sofort überschreiben. Den Energieplan stellst du in der Zendure-App ein. Homey zeigt ihn an und kann in Flows darauf reagieren.

[↑ Zum Inhalt](#inhalt)

## 7. Flow-Karten

Alle Karten der App gehören zum Gerät **Zendure Akku**. Für Messwerte wie Leistung oder Temperatur und für den Verbindungsalarm gibt es Homeys **Standardkarten**, z. B. „Leistung hat sich geändert“. Sie gelten für beide Geräte.

**Wenn …**

- Akkustatus hat sich geändert (mit Status)
- Energieplan hat sich geändert (mit Energieplan)

**Und …**

- Akku ist / ist nicht im Zustand Laden, Entladen oder Standby
- Energieplan ist / ist nicht Smart-CT, Abgleich, Zeitplan, Akku-Priorität, Strompreis oder Kein Plan

**Dann …**

- Ladegrenze auf X % setzen
- Entladegrenze auf X % setzen
- Bypass auf automatisch / immer aus / immer an setzen
- Bypass automatisch zurücksetzen an/aus
- Signalton an-/ausschalten

Die Dann-Karten funktionieren nur, wenn „Nur Anzeige“ aus und die jeweilige Einstellung freigegeben ist ([Kapitel 6](#6-nur-anzeige-und-steuerung)).

**Beispiel „Reserve bei Unwetter“:** Wenn eine Unwetterwarnung kommt (z. B. aus einer Wetter-App) → Dann *Entladegrenze auf 40 % setzen*. Später mit einem zweiten Flow wieder auf deinen normalen Wert.

**Beispiel „Info bei Planwechsel“:** Wenn *Energieplan hat sich geändert* → Dann *Benachrichtigung senden* mit dem Tag *Energieplan*.

**Beispiel „Keine Daten mehr“:** Wenn der *Verbindungsalarm* von Zendure Akku angeht (Homeys Standardkarte) → Dann *Benachrichtigung senden*.

[↑ Zum Inhalt](#inhalt)

## 8. Widgets fürs Dashboard

Bei jedem Widget wählst du in den Einstellungen das **Gerät**. Leer bzw. **„Alle Geräte (Summe)“** rechnet alle Zendure-Geräte zusammen. Die Abbildungen zeigen Beispieldaten.

**Zendure Energiefluss**: Solar, Akku und Haus mit Flussrichtung. Mit der Option „Solar-Eingänge und Akkudetails anzeigen“ zusätzlich die Eingänge, Temperatur und Akkugesundheit.

<img src="bilder/widget-energieflow.png" alt="Widget Energiefluss" width="320">

**Zendure Akku**: Ladestand als Ring, Laden oder Entladen mit Leistung, Akkugesundheit und Temperatur.

<img src="bilder/widget-akku.png" alt="Widget Akku" width="320">

**Zendure Tagesverlauf**: Solar, Haus und Akku über den Tag in 5-Minuten-Schritten, darunter der Ladestand. Antippen bzw. Darüberfahren zeigt die Werte zu einer Uhrzeit.

<img src="bilder/widget-verlauf.png" alt="Widget Tagesverlauf" width="320">

**Zendure Tagesbilanz**: Energie heute in kWh: Solar, ins Haus, Akku geladen und entladen, dazu der Akku-Anteil am Hausstrom.

<img src="bilder/widget-bilanz.png" alt="Widget Tagesbilanz" width="320">

**Zendure Solareingänge**: Leistung je Eingang mit Tagesertrag und Anteil, bei mehreren Geräten je Gerät.

<img src="bilder/widget-solar.png" alt="Widget Solareingänge" width="320">

Die Tageswerte beginnen um Mitternacht (Zeitzone des Homey) neu. Die App zählt sie selbst aus der Leistung. Sie können deshalb etwas von den Werten in der Zendure-App abweichen. Während Homey neu startet oder keine Daten ankommen, zählt die App nicht mit.

[↑ Zum Inhalt](#inhalt)

## 9. Homey Energy

- **Zendure Solar** erscheint in Homey Energy als **Solaranlage** mit Leistung und Ertrag.
- **Zendure Akku** erscheint als **Hausbatterie** mit Ladestand, Lade- und Entladeleistung sowie geladener und entladener Energie.

[↑ Zum Inhalt](#inhalt)

## 10. App-Einstellungen und Diagnose

Unter **Apps → Zendure Classic → Einstellungen** findest du eine Übersicht:

- **Zendure Cloud:** Verbindung zur Zendure-Cloud, letzte Nachricht und Anzahl der Nachrichten. Ein grüner Haken heißt verbunden, ein rotes Ausrufezeichen zeigt einen Fehler mit Grund.
- **Geräte im Zendure-Konto:** je Gerät eine Karte mit Name, Modell und rechts der Uhrzeit der letzten Nachricht. „Daten veraltet“ heißt: Seit über einer Stunde kam nichts. Antippen öffnet die Seite des Geräts mit Seriennummer, Anzahl der Nachrichten und vollständigen Berichten, dazu die Steuerbefehle und die letzte Nachricht nur dieses Geräts.
- **Zendure Cloud Key:** Anleitung und Feld für den Key
- **Steuerbefehle:** Einstellungen, die Homey an deine Geräte geschickt hat, und Änderungen aus der Zendure-App, jeweils mit Uhrzeit und Quelle
- **Letzte Nachricht:** die zuletzt vom Hub empfangenen Werte
- **Umzug von Zendure Classic Legacy:** erscheint ganz oben, solange die alte App noch installiert ist ([Kapitel 11](#11-umzug-von-der-alten-app))

Mit dem Knopf oben links oder der Zurück-Geste kommst du eine Ebene zurück. Die Seite folgt dem Hell- oder Dunkelmodus deines Handys.

**Bei Problemen:**

1. Das Problem nachstellen.
2. Auf der App-Seite einen **Diagnosebericht** senden und kurz beschreiben, was passiert ist.
3. Fragen und Rückmeldungen gerne auch im **Homey-Forum**: deutsch https://community.homey.app/t/160740, englisch https://community.homey.app/t/160523

[↑ Zum Inhalt](#inhalt)

## 11. Umzug von der alten App

Seit Version 2.0 ist Zendure Classic eine neue App im App Store. Die alte App heißt **„Zendure Classic Legacy“** und hat ein graues Symbol. Sie läuft weiter, solange sie genutzt wird, bekommt aber keine neuen Funktionen mehr. Ein Umzug ist deshalb **empfohlen, aber nicht nötig**.

**Das übernimmt die neue App:** Cloud Key, Namen der Geräte, „Nur Anzeige“ und die Freigaben, Zählerstände und Tageswerte.

**Das geht nicht automatisch:** Flows und Dashboard-Widgets stellst du von Hand um, denn Homey lässt Apps beides nicht ändern. Der Verlauf (Insights) und die Werte in Homey Energy beginnen beim neuen Gerät neu.

### So ziehst du um

1. **Alte App aktualisieren.** Sie braucht mindestens Version 1.1.9, sonst kann sie ihre Verbindung nicht übergeben.
2. **Neue App installieren.** Sie wartet, solange die alte App noch mit der Zendure-Cloud verbunden ist.
3. **Alte Geräte umbenennen** (Tipp), z. B. in „Zendure Akku alt“. Dann kannst du alt und neu in Flows leicht unterscheiden.
4. **Geräte neu hinzufügen:** **Geräte → + → Zendure Classic**, dann Zendure Akku bzw. Zendure Solar. Die Geräte der alten App stehen oben in der Liste. Mit dem ersten Gerät übernimmt die neue App die Verbindung. Die alte App zeigt ab dann keine Werte mehr.
5. **Flows umstellen:** Jeden Flow mit einem alten Zendure-Gerät öffnen und die Karte vom neuen Gerät wählen. Tags wie die Leistung ebenfalls neu einsetzen.
6. **Dashboards umstellen:** Das Widget neu hinzufügen, das Gerät wählen und das alte Widget löschen.
7. **Alte App entfernen,** wenn alles läuft. Flows, die noch alte Geräte nutzen, zeigt Homey danach als defekt an.

Den Stand siehst du in den App-Einstellungen unter **„Umzug von Zendure Classic Legacy“**, z. B. „Übernommen: 3 von 4 Geräten“.

<img src="bilder/move.png" alt="Umzugsseite in den App-Einstellungen mit den drei Schritten" width="320">

> ⚠️ Flows mit den alten Geräten laufen ab Schritt 4 nicht mehr. Plane für das Umstellen etwas Zeit ein und mach die Schritte 4 bis 6 am besten direkt nacheinander.

### Wenn du bei der alten App bleibst

Die alte App (Version 1.1.9) hat dieselben Geräte, Flow-Karten und Widgets, diese Anleitung gilt also auch für sie. In den App-Einstellungen heißt sie „Zendure Classic Legacy“ und ist grau. Diese Verbesserungen gibt es nur in der neuen App:

- Verbindungsalarm nach 15 Minuten ohne Daten
- Zähler und Tageswerte bleiben stehen, wenn keine Daten ankommen
- zuverlässigeres Neuverbinden, vor allem mit mehreren Hubs
- strengere Prüfung des Cloud Keys

Neue Nutzer finden die alte App nicht mehr im App Store.

[↑ Zum Inhalt](#inhalt)

## 12. Häufige Fragen und Fehler

Tippe auf eine Frage oder Meldung, um die Antwort zu sehen.

<details>
<summary><b><i>Cloud Key fehlt …</i></b></summary>

Den Key aus der Zendure-App eintragen ([Kapitel 3](#3-cloud-key-eintragen)).

</details>

<details>
<summary><b><i>Cloud Key ungültig …</i></b></summary>

Den Key noch einmal **vollständig** kopieren und einfügen.

</details>

<details>
<summary><b><i>Der Cloud Key führt zu einem unbekannten Server … und wurde nicht gesendet.</i></b></summary>

Den Key noch einmal **vollständig** aus der Zendure-App kopieren. Bleibt die Meldung, nenne bitte den angezeigten Servernamen im [Forum](https://community.homey.app/t/160740), aber nie den Key selbst.

</details>

<details>
<summary><b><i>Zu diesem Cloud Key wurde kein passendes Gerät gefunden …</i></b></summary>

Den Key aus dem Konto nehmen, in dem das Gerät eingerichtet ist. Neuere Zendure-Geräte unterstützt die offizielle Zendure-App.

</details>

<details>
<summary><b><i>Zugang abgelehnt (Not authorized) · neuer Versuch um …</i></b></summary>

Meist nutzt ein anderes System denselben Key, z. B. Home Assistant, ioBroker oder eine zweite Homey-App. Dort die Verbindung beenden. Die App versucht es nach 10 Minuten erneut. Speicherst du den Key in den App-Einstellungen noch einmal, versucht sie es sofort.

</details>

<details>
<summary><b><i>Wartet auf den Umzug: Zendure Classic Legacy ist noch verbunden.</i></b></summary>

Die alte App hält noch die Verbindung. Füge deine Geräte in der neuen App hinzu, dann übernimmt sie ([Kapitel 11](#11-umzug-von-der-alten-app)).

</details>

<details>
<summary><b><i>Die alte App Zendure Classic … kann die Verbindung aber nicht übergeben</i></b></summary>

Die alte App auf Version 1.1.9 oder neuer aktualisieren oder entfernen.

</details>

<details>
<summary><b><i>Die alte App hat die Verbindung nicht abgegeben. Neuer Versuch in einer Minute.</i></b></summary>

Kurz warten, die App versucht es jede Minute erneut. Sonst in den App-Einstellungen unter „Umzug von Zendure Classic Legacy“ auf **„Verbindung jetzt übernehmen“** tippen.

</details>

<details>
<summary><b>Die alten Geräte zeigen keine Werte mehr</b></summary>

Die neue App hat die Verbindung übernommen. Das ist richtig so. Hast du die neue App wieder entfernt, kannst du in der alten App auf **„Verbindung zurückholen“** tippen.

</details>

<details>
<summary><b><i>Zendure-Server nicht erreichbar …</i></b></summary>

Internetverbindung von Homey prüfen. Die App versucht es automatisch erneut.

</details>

<details>
<summary><b><i>Keine Zendure-Geräte gefunden …</i> beim Hinzufügen</b></summary>

Zuerst den Cloud Key eintragen und warten, bis „Verbunden“ erscheint.

</details>

<details>
<summary><b>Gerät „nicht verfügbar“: <i>Warte auf Daten vom Zendure-Gerät …</i></b></summary>

Ist der Hub in der Zendure-App online? Nach dem Verbinden kann es bis zu einer Minute dauern.

</details>

<details>
<summary><b>Warnung <i>Keine Verbindung zur Zendure-Cloud …</i></b></summary>

Die angezeigten Werte sind evtl. veraltet. Den Fehler in den App-Einstellungen ansehen.

</details>

<details>
<summary><b>Warnung <i>Seit über einer Stunde keine Nachricht von diesem Gerät.</i></b></summary>

Der Hub ist offline, z. B. ohne WLAN. In der Zendure-App prüfen.

</details>

<details>
<summary><b><i>Steuerung gesperrt: In den Geräteeinstellungen „Nur Anzeige“ ausschalten.</i></b></summary>

Siehe [Kapitel 6](#6-nur-anzeige-und-steuerung).

</details>

<details>
<summary><b><i>„…“ ist in den Geräteeinstellungen gesperrt.</i></b></summary>

In den Geräteeinstellungen das Häkchen bei dieser Einstellung setzen.

</details>

<details>
<summary><b><i>Steuerung gibt es vorerst nur für SolarFlow Hub 1200/2000 …</i></b></summary>

AIO 2400 und Ace 1500 lassen sich nur anzeigen.

</details>

<details>
<summary><b><i>Zu schnell hintereinander – bitte in … s erneut versuchen.</i></b></summary>

Je Einstellung ist eine Änderung pro Minute möglich.

</details>

<details>
<summary><b><i>Der Hub hat die Änderung nicht bestätigt.</i></b></summary>

In der Zendure-App nachsehen, ob die Änderung angekommen ist. Ist der Hub online?

</details>

<details>
<summary><b>Ich möchte eine feste Leistung bzw. Nulleinspeisung</b></summary>

Das regelt der Hub selbst: In der Zendure-App den Energieplan Smart-CT mit einem Zähler einrichten, z. B. einem Shelly. Aus Homey lässt sich das nicht vorgeben ([Kapitel 6](#6-nur-anzeige-und-steuerung)).

</details>

<details>
<summary><b>Der Verbindungsalarm geht nachts an</b></summary>

Der Hub schaltet sich bei leerem Akku ab und sendet dann nichts mehr. Ob dein Hub bei leerem Akku abschaltet oder auf Standby geht, steht im Gerät unter „Bei Entladegrenze“.

</details>

<details>
<summary><b>Tageswerte weichen von der Zendure-App ab</b></summary>

Die App berechnet sie selbst aus der Leistung. Kleine Abweichungen sind normal. Fehlt eine Zeitspanne, war Homey in dieser Zeit nicht verbunden.

</details>

<details>
<summary><b>Zwei gleiche Geräte im Zendure-Konto</b></summary>

In den App-Einstellungen unter „Geräte im Zendure-Konto“ siehst du Namen und Modell. Beim Hinzufügen das richtige Gerät wählen.

</details>

Nichts Passendes dabei? So sendest du einen Diagnosebericht: [Kapitel 10](#10-app-einstellungen-und-diagnose).

[↑ Zum Inhalt](#inhalt)

## 13. Neu in den letzten Versionen

- **2.0.4:** Der Cloud Key wird immer verschlüsselt und nur an Server von Zendure gesendet. Führt ein Key zu einem unbekannten Server, sagt die App es dir.
- **2.0.3:** Verbindungsalarm nach 15 Minuten ohne Daten. Zähler und Tageswerte laufen ohne Daten nicht mehr weiter. Zuverlässigeres Neuverbinden, und bei mehreren Hubs zeigt ein Gerät nicht mehr die Werte eines anderen.
- **2.0.2:** Neue Geräte bekommen einen Namen in der Sprache deines Homeys.
- **2.0.0:** Neue App im App Store mit Umzug von der alten ([Kapitel 11](#11-umzug-von-der-alten-app)).

[↑ Zum Inhalt](#inhalt)

[‹ Alle Anleitungen](../README.md)
