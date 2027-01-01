<!-- Diese Seite wird automatisch übernommen, bitte nicht hier ändern. -->

[‹ Alle Anleitungen](../README.md)

# Wecker für Homey – Anleitung

🌐 **Deutsch** · [English](README.en.md)

<img src="bilder/large.png" alt="Blauer Wecker mit zwei Glocken auf einem Nachttisch, dahinter ein Bett in der Morgensonne" width="500">

**Version 0.1.2** (Testversion) · Stand Januar 2027 · [Testversion installieren](https://homey.app/a/com.andresensoft.alarmclock/test/)

Mit **Wecker** änderst du Homeys eigene Wecker direkt im Dashboard: ein- und ausschalten, Uhrzeit und Wochentage ändern oder einen Wecker nur einmal auslassen. In Flows stellst du Wecker auf eine Uhrzeit, startest etwas kurz vor dem Klingeln und nutzt die Weckzeit als Tag.

Es klingelt weiterhin Homey selbst. Was du hier änderst, gilt sofort auch in der Homey-App.

> ⚠️ **Erste Testversion:** Verlass dich beim Aufstehen noch nicht allein darauf. Stell dir für wichtige Termine zusätzlich einen anderen Wecker.

## Inhalt

1. [Voraussetzungen](#1-voraussetzungen)
2. [Installation](#2-installation)
3. [Widget ins Dashboard legen](#3-widget-ins-dashboard-legen)
4. [Wecker stellen](#4-wecker-stellen)
5. [Einmal auslassen](#5-einmal-auslassen)
6. [Flows](#6-flows)
7. [Einstellungen der App](#7-einstellungen-der-app)
8. [Datenschutz](#8-datenschutz)
9. [Häufige Fragen und Fehler](#9-häufige-fragen-und-fehler)
10. [Neu in den letzten Versionen](#10-neu-in-den-letzten-versionen)

**Schnelle Hilfe:** [Widget](#3-widget-ins-dashboard-legen) · [Auslassen](#5-einmal-auslassen) · [Flows](#6-flows) · [Fehler](#9-häufige-fragen-und-fehler)

Bilder kannst du antippen, um sie größer zu sehen.

## 1. Voraussetzungen

- **Homey Pro** mit Homey 12.4.5 oder neuer
- Mindestens ein **Wecker in der Homey-App**. Neue Wecker legst du immer dort an, diese App kann sie nur ändern.

[↑ Zum Inhalt](#inhalt)

## 2. Installation

Die App ist noch eine Testversion und nicht im App Store zu finden.

1. Diesen Link öffnen: https://homey.app/a/com.andresensoft.alarmclock/test/
2. **Installieren** tippen und deinen Homey auswählen.

Die App erkennst du an diesem Symbol:

<img src="bilder/icon-app.png" alt="App-Symbol von Wecker: weißer Wecker auf Blau" width="72">

Die App gibt es auf Deutsch und Englisch.

[↑ Zum Inhalt](#inhalt)

## 3. Widget ins Dashboard legen

1. In der Homey-App dein **Dashboard** öffnen und ein Widget hinzufügen.
2. Die App **Wecker** und das Widget **Wecker** wählen.

<img src="bilder/widget.png" alt="Widget mit dem nächsten Wecker und drei Weckern mit Schaltern" width="320">

Oben steht, welcher Wecker als Nächstes klingelt. Darunter kommen alle Wecker, sortiert nach Uhrzeit.

In den Einstellungen des Widgets gibt es zwei Möglichkeiten:

- **Wecker:** Das Widget zeigt nur diesen einen Wecker. Leer zeigt es alle.
- **Ausgeschaltete Wecker ausblenden:** Es bleiben nur die Wecker, die auch klingeln.

[↑ Zum Inhalt](#inhalt)

## 4. Wecker stellen

- **Ein oder aus:** Tippe auf den Schalter.
- **Uhrzeit oder Tage ändern:** Tippe auf den Wecker, ändere ihn und tippe auf **Speichern**.

<img src="bilder/widget-bearbeiten.png" alt="Wecker im Widget bearbeiten: Uhrzeit, Wochentage, Speichern und Einmal auslassen" width="320">

Mit **−5** und **+5** verschiebst du die Uhrzeit um fünf Minuten.

> ℹ️ Ohne Wochentag klingelt der Wecker einmal und schaltet sich dann aus. Er steht dann als **Einmalig** in der Liste.

[↑ Zum Inhalt](#inhalt)

## 5. Einmal auslassen

Morgen frei? Tippe auf den Wecker und dann auf **Einmal auslassen**. Im Widget steht danach **Fällt aus** mit dem Termin.

<img src="bilder/widget-auslassen.png" alt="Widget mit einem Wecker, der morgen ausfällt" width="320">

- Der Wecker klingelt beim nächsten Mal nicht und danach wieder wie gewohnt.
- Mit **Doch klingeln** nimmst du es zurück.
- Änderst du inzwischen die Uhrzeit, fällt das nächste Klingeln mit der neuen Uhrzeit aus.

**So funktioniert es:** Die App schaltet den Wecker aus und etwa zwei Minuten nach dem ausgelassenen Klingeln wieder ein. In der Homey-App steht er so lange auf Aus. Schaltest du ihn dort selbst wieder ein, klingelt er ganz normal. Ist Homey zu dieser Zeit aus, holt die App das Einschalten beim nächsten Start nach.

> ⚠️ Lösche die App nicht, solange ein Wecker ausgelassen wird. Er bliebe sonst ausgeschaltet.

[↑ Zum Inhalt](#inhalt)

## 6. Flows

### Wenn

- **Ein Wecker klingelt in … Minuten:** startet den Flow vor dem Klingeln, mit 0 Minuten genau zur Weckzeit. Ausgelassene und ausgeschaltete Wecker zählen nicht.
- **Der nächste Wecker hat sich geändert:** startet, wenn ein anderer Wecker oder eine andere Zeit als Nächstes dran ist.

### Und

- **Ein Wecker klingelt in den nächsten … Stunden**
- **Ein Wecker wird beim nächsten Mal ausgelassen**

### Dann

- **Stelle einen Wecker auf eine Uhrzeit:** Du kannst eine Uhrzeit wie 06:30 eintippen oder einen Tag einsetzen.
- **Schalte einen Wecker ein oder aus**
- **Lasse einen Wecker einmal aus:** Mit **Nächster Wecker** trifft es immer den, der zuerst klingelt.
- **Lasse einen Wecker doch nicht aus**

### Tags

In allen Flows findest du Uhrzeit, Name und Wochentag des nächsten Weckers und die Uhrzeit jedes einzelnen Weckers.

### Beispiele

- **Kaffee zum Aufstehen:** Wenn „Arbeit klingelt in 15 Minuten“, dann Kaffeemaschine einschalten. Verstellst du den Wecker, passt sich der Flow von selbst an.
- **Urlaub:** Wenn du abends den Urlaubsschalter einschaltest, dann „Lasse Nächster Wecker einmal aus“.
- **Erinnerung am Abend:** Wenn es 22 Uhr ist und kein Wecker in den nächsten 12 Stunden klingelt, dann eine Nachricht an dich.

[↑ Zum Inhalt](#inhalt)

## 7. Einstellungen der App

In der Homey-App unter **Mehr → Apps → Wecker → Einstellungen** kannst du dasselbe wie im Widget.

<img src="bilder/einstellungen.png" alt="Einstellungsseite mit dem nächsten Wecker, allen Weckern und dem Verlauf" width="320">

Der **Verlauf** zeigt die letzten 30 Änderungen durch diese App und ob sie aus einem Flow, dem Widget oder den Einstellungen kamen. Das **Fragezeichen** oben rechts öffnet diese Anleitung.

[↑ Zum Inhalt](#inhalt)

## 8. Datenschutz

Die App arbeitet nur auf deinem Homey und sendet nichts ins Internet. Sie darf Homeys Wecker sehen und ändern. Auf Geräte und Flows greift sie nicht zu.

> ℹ️ Auf einem Homey vor Version 13.7.1 kennt Homey diese Einschränkung noch nicht. Dort hätte die App technisch mehr Rechte, sie nutzt aber nur die Wecker.

[↑ Zum Inhalt](#inhalt)

## 9. Häufige Fragen und Fehler

<details>
<summary><b>Mein Wecker erscheint nicht im Widget</b></summary>

Neue Wecker erscheinen spätestens nach einer Minute. Sieh auch in den Einstellungen des Widgets nach, ob dort ein einzelner Wecker gewählt ist oder ausgeschaltete ausgeblendet sind.

</details>

<details>
<summary><b>„Homeys Wecker lassen sich gerade nicht lesen“</b></summary>

Meist startet Homey gerade neu. Die App versucht es jede Minute erneut. Bleibt es dabei, starte die App unter **Mehr → Apps → Wecker** neu.

</details>

<details>
<summary><b>„Homey hat die Änderung nicht übernommen“</b></summary>

Die App prüft nach jeder Änderung, ob sie wirklich in Homey angekommen ist. Steht diese Meldung da, gilt noch die alte Einstellung. Versuche es gleich noch einmal.

</details>

<details>
<summary><b>„… ist keine gültige Uhrzeit“ in einem Flow</b></summary>

Die Karte versteht zum Beispiel 06:30, 6.30, 0630, 6 Uhr und 6:30 PM. Ein Wert wie 6.5 ist nicht eindeutig und wird abgelehnt.

</details>

<details>
<summary><b>Kann die App neue Wecker anlegen oder löschen?</b></summary>

Nein, das geht nur in der Homey-App.

</details>

[↑ Zum Inhalt](#inhalt)

## 10. Neu in den letzten Versionen

- **0.1.2:** Die Seite im App Store führt zur Anleitung und zum [Forum-Thema](https://community.homey.app/t/164366).
- **0.1.1:** Neues App-Bild. Das Fragezeichen in den Einstellungen öffnet diese Anleitung.
- **0.1.0:** Erste Testversion.

[↑ Zum Inhalt](#inhalt)

[‹ Alle Anleitungen](../README.md)
