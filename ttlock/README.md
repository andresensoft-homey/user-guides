<!-- Diese Seite wird automatisch übernommen, bitte nicht hier ändern. -->

[‹ Alle Anleitungen](../README.md)

# TTLock für Homey – Anleitung

🌐 **Deutsch** · [English](README.en.md)

<img src="bilder/large.png" alt="Türschloss mit Tastenfeld und Fingerabdruckleser an einer Tür, in Grau, darunter ein gelber Balken mit „Pausiert · Paused“" width="500">

**Version 0.1.2** (Testversion) · Stand Januar 2027 · [Testversion installieren](https://homey.app/a/com.andresensoft.ttlock/test/) · [Fragen im Forum](https://community.homey.app/t/164354)

Mit **TTLock** schließt du Türschlösser mit TTLock-Technik über Homey auf und zu. Du siehst, ob abgeschlossen ist und wie voll die Batterien sind. Und du startest Flows, wenn jemand aufschließt, mit Namen und ob es Fingerabdruck, Code oder Karte war. Viele Marken nutzen diese Technik. Steuerst du dein Schloss mit der App „TTLock“, passt es.

> ⚠️ **Entwicklung pausiert (1. Januar 2027):** Für TTLock gibt es schon die App [TTLock Guard](https://homey.app/de-de/app/com.gpm.ttlock/test/), auch eine Testversion, die laut Beschreibung mehr kann. Neue Funktionen und Korrekturen sind hier vorerst nicht geplant. Mehr dazu [im Forum](https://community.homey.app/t/164354).

> ⚠️ **Erste Testversion:** Bisher ist die App nur mit einem nachgebauten Schloss getestet, noch nicht mit einem echten. Teste in Ruhe, solange du einen Schlüssel in der Hand hast.

> ℹ️ **Hinweis:** Die App ist inoffiziell und stammt nicht von TTLock.

## Inhalt

1. [Voraussetzungen](#1-voraussetzungen)
2. [Installation](#2-installation)
3. [Ohne Schloss ausprobieren](#3-ohne-schloss-ausprobieren)
4. [API-Zugang beantragen](#4-api-zugang-beantragen)
5. [Anmelden](#5-anmelden)
6. [Schlösser hinzufügen](#6-schlösser-hinzufügen)
7. [Bedienen](#7-bedienen)
8. [Flows](#8-flows)
9. [Wie oft die App liest](#9-wie-oft-die-app-liest)
10. [Datenschutz und Sicherheit](#10-datenschutz-und-sicherheit)
11. [Häufige Fragen und Fehler](#11-häufige-fragen-und-fehler)
12. [Protokoll und Hilfe](#12-protokoll-und-hilfe)
13. [Neu in den letzten Versionen](#13-neu-in-den-letzten-versionen)

**Schnelle Hilfe:** [API-Zugang beantragen](#4-api-zugang-beantragen) · [Anmelden](#5-anmelden) · [Flows](#8-flows) · [Fehler](#11-häufige-fragen-und-fehler) · [Hilfe](#12-protokoll-und-hilfe)

Bilder kannst du antippen, um sie größer zu sehen.

## 1. Voraussetzungen

- **Homey Pro** mit Homey 12.4.5 oder neuer
- Ein **Schloss, das in der App „TTLock“ eingerichtet ist**. Du brauchst das Konto, mit dem es hinzugefügt wurde.
- Ein **TTLock-Gateway** in der Nähe des Schlosses oder ein Schloss mit eigenem WLAN. Über Bluetooth allein kommt Homey nicht an das Schloss.
- Ein eigener, kostenloser **API-Zugang von TTLock**. Wie du ihn bekommst, steht in [Kapitel 4](#4-api-zugang-beantragen). Die Freigabe dauert meist ein paar Tage.
- In der TTLock-App muss in den Einstellungen des Schlosses **Remote unlock** eingeschaltet sein, wenn du über Homey aufschließen willst.

> 💡 Probiere zuerst in der TTLock-App, ob du das Schloss aus der Ferne öffnen kannst, zum Beispiel mit ausgeschaltetem Bluetooth. Klappt es dort nicht, klappt es auch mit Homey nicht.

[↑ Zum Inhalt](#inhalt)

## 2. Installation

Die App ist noch eine Testversion und nicht im App Store zu finden.

1. Diesen Link öffnen: https://homey.app/a/com.andresensoft.ttlock/test/
2. **Installieren** tippen und deinen Homey auswählen.

Die App erkennst du an diesem Symbol:

<img src="bilder/icon-app.png" alt="App-Symbol von TTLock: weißes Vorhängeschloss mit Pausenzeichen auf Grau, darunter „PAUSED“" width="72">

Die App gibt es auf Deutsch und Englisch.

[↑ Zum Inhalt](#inhalt)

## 3. Ohne Schloss ausprobieren

Solange du auf deinen API-Zugang wartest, kannst du die App mit zwei erfundenen Schlössern testen. An TTLock wird dabei nichts gesendet.

1. In der Homey-App **Mehr → Apps → TTLock → Einstellungen** öffnen.
2. **Ohne Schloss ausprobieren** tippen.
3. Die Demo-Schlösser hinzufügen, siehe [Kapitel 6](#6-schlösser-hinzufügen).

<img src="bilder/settings-demo.png" alt="Knopf Ohne Schloss ausprobieren in den Einstellungen" width="320">

- **Haustür (Demo)** schließt nach 30 Sekunden von selbst wieder ab. Zu jeder vollen Stunde schließt dort „Anna“ mit dem Fingerabdruck auf, damit du Flows testen kannst.
- **Nebeneingang (Demo)** bleibt so, wie du ihn stellst.

Meldest du dich später mit deinem echten Konto an, sind die Demo-Schlösser nicht mehr verfügbar. Lösche sie dann in Homey.

[↑ Zum Inhalt](#inhalt)

## 4. API-Zugang beantragen

TTLock lässt Apps nur mit einem Zugang für Entwickler an die Schlösser. Jeder Nutzer beantragt seinen eigenen, du musst dafür nichts programmieren. Die Seite von TTLock ist auf Englisch.

1. https://euopen.ttlock.com/register öffnen und ein Entwicklerkonto anlegen. Die E-Mail-Adresse bestätigst du mit einem Code.
2. Anmelden und oben **Management** öffnen.
3. **Create application** wählen und ausfüllen:
   - **Application name:** zum Beispiel „Homey“
   - **Description:** kurz und ehrlich, zum Beispiel „Private use: control my own TTLock door lock with my Homey smart home hub“
   - **Logo:** ein beliebiges eigenes Bild
   - **Type:** **Web**
4. Absenden und auf die Freigabe warten.
5. Nach der Freigabe die Anwendung öffnen und **Client ID** und **Client Secret** kopieren.

> ℹ️ Das Entwicklerkonto ist ein anderes Konto als das in deiner TTLock-App. Du brauchst beide.

> ⚠️ Behandle das Client Secret wie ein Passwort und poste es nie im Forum.

Die kostenlose Version erlaubt 30.000 Abfragen im Monat. Das reicht, siehe [Kapitel 9](#9-wie-oft-die-app-liest).

[↑ Zum Inhalt](#inhalt)

## 5. Anmelden

1. In der Homey-App **Mehr → Apps → TTLock → Einstellungen** öffnen.
2. Unter **Dein API-Zugang** alle vier Felder ausfüllen.
3. **Anmelden** tippen. Oben steht dann **Angemeldet**.

<img src="bilder/settings-access.png" alt="Dein API-Zugang: Client ID, Client Secret, TTLock-Benutzername und TTLock-Passwort" width="320">

- **Client ID** und **Client Secret:** von der Entwicklerseite, siehe [Kapitel 4](#4-api-zugang-beantragen).
- **TTLock-Benutzername:** die E-Mail-Adresse oder Telefonnummer, mit der du dich in der TTLock-App anmeldest. Eine Telefonnummer mit Ländervorwahl eintragen.
- **TTLock-Passwort:** das Passwort aus der TTLock-App. Die App speichert es nicht.

Die Anmeldung verlängert sich von selbst. Kommt doch einmal die Mitteilung, dass du nicht angemeldet bist, melde dich hier neu an.

[↑ Zum Inhalt](#inhalt)

## 6. Schlösser hinzufügen

1. In der Homey-App auf **Geräte → + → TTLock** tippen.
2. Die gewünschten Schlösser auswählen und hinzufügen.

| Symbol | Gerät |
|---|---|
| <img src="bilder/device-lock.png" alt="Symbol TTLock-Schloss: Türgriff mit Tastenfeld" width="48"> | **TTLock-Schloss** |

Es erscheinen nur Schlösser, die mit deinem Konto eingerichtet wurden. Schlösser, für die dir jemand nur einen eKey geschickt hat, kann die App noch nicht.

[↑ Zum Inhalt](#inhalt)

## 7. Bedienen

Tippe auf das Gerät, um auf- oder zuzuschließen. Der Befehl geht über die TTLock-Cloud und das Gateway zum Schloss, das kann ein paar Sekunden dauern.

| Wert | Bedeutung |
|---|---|
| **Verriegelt** | Zustand des Schlosses. Nach dem Aufschließen über Homey schaut die App noch einmal nach, sobald es sich selbst wieder abgeschlossen haben sollte. |
| **Batterie** | Ladung in Prozent, einmal am Tag aktualisiert |

- **Klappt ein Befehl nicht,** zeigt Homey den Grund an. Die App wiederholt ihn nicht von selbst, damit sich die Tür nicht unerwartet öffnet.
- **Ist das Schloss gerade nicht erreichbar,** zeigt das Gerät eine Warnung und den letzten bekannten Zustand. Nach drei erfolglosen Versuchen steht es auf „nicht verfügbar“.

[↑ Zum Inhalt](#inhalt)

## 8. Flows

Eigene Karten der App unter **Wenn**:

| Karte | Platzhalter |
|---|---|
| **Jemand hat aufgeschlossen** | **Name** (z. B. Anna) und **Womit** (z. B. Fingerabdruck) |
| **Das Schloss meldet eine Warnung** | **Warnung**, z. B. Manipulationsalarm |

- **Womit** kann sein: TTLock-App, Code, Karte, Fingerabdruck, Armband, Schlüssel, Fernzugriff, Von innen, QR-Code, Gesicht, Handfläche, Durchgangsmodus oder Hitzeschutz.
- **Warnungen** sind: Erschütterung am Schloss, Manipulationsalarm, Gesperrt nach zu vielen falschen Versuchen, Wegen Hitze geöffnet, Tür steht offen, Aufschließen fehlgeschlagen und Abschließen fehlgeschlagen. Welche davon vorkommen, hängt vom Schloss ab.
- **Verriegeln** und **Entriegeln** unter **Dann** und die Bedingung, ob das Schloss verriegelt ist, bringt Homey für jedes Schloss selbst mit.

**Beispiel:** Wenn „Jemand hat aufgeschlossen“, dann eine Nachricht aufs Handy mit „**Name** ist da (**Womit**)“.

> ℹ️ Die Karten starten nicht sofort, sondern wenn die App das nächste Mal liest, bei einem Schloss also bis zu 5 Minuten später. Für Licht, das beim Heimkommen angehen soll, ist das zu langsam.

> ⚠️ Überlege dir gut, ob ein Flow eine Tür von selbst aufschließen soll. Zuschließen ist unbedenklicher.

[↑ Zum Inhalt](#inhalt)

## 9. Wie oft die App liest

Unter **Status** siehst du, wann die App zuletzt gelesen hat und wie viele Abfragen du diesen Monat verbraucht hast.

<img src="bilder/settings-status.png" alt="Status: Konto, zuletzt gelesen, Abfragen diesen Monat und Abstand" width="320">

- **Schlösser lesen alle:** 5, 10, 15, 30 oder 60 Minuten. Voreingestellt sind 5.
- **Mehrere Schlösser:** Damit die 30.000 kostenlosen Abfragen sicher reichen, liest die App dann seltener, bei zwei Schlössern alle 7 und bei drei alle 10 Minuten. Das steht unter der Auswahl.
- **Jetzt lesen** fragt alle Schlösser sofort ab.

Nutzt du denselben API-Zugang noch woanders, etwa in Home Assistant, zählen auch diese Abfragen mit. Homey sieht sie nicht. Lege dafür besser eine zweite Anwendung an.

[↑ Zum Inhalt](#inhalt)

## 10. Datenschutz und Sicherheit

- **Auf deinem Homey** speichert die App Client ID, Client Secret, deinen TTLock-Benutzernamen und die Anmeldung bei TTLock. Das Passwort speichert sie nicht.
- **Kontakt** hat sie nur mit der europäischen Cloud von TTLock.
- **Codes und Kartennummern** schickt TTLock mit. Die App verwirft sie sofort, sie erscheinen weder in Flows noch im Protokoll.
- **Namen** aus dem Protokoll des Schlosses gehen nur in deine Flows.
- **Abmelden** löscht den Zugang von deinem Homey. Die Schlösser sind dann nicht mehr verfügbar.

> ⚠️ Wer deinen Homey bedienen darf, kann auch die Tür öffnen. Prüfe, wen du in deinen Homey eingeladen hast.

[↑ Zum Inhalt](#inhalt)

## 11. Häufige Fragen und Fehler

Tippe auf eine Frage, um die Antwort zu sehen.

<details>
<summary><b>„TTLock kennt diesen API-Zugang nicht“</b></summary>

Kopiere Client ID und Client Secret noch einmal ohne Leerzeichen von der Entwicklerseite. Steht die Anwendung dort noch auf Prüfung, warte auf die Freigabe.

</details>

<details>
<summary><b>„Benutzername oder Passwort stimmt nicht“</b></summary>

Gemeint ist das Konto aus der TTLock-App, nicht das Entwicklerkonto. Melde dich zur Probe in der TTLock-App ab und wieder an. Bei einer Telefonnummer gehört die Ländervorwahl davor, zum Beispiel +49 statt der ersten 0.

</details>

<details>
<summary><b>„Das Schloss erlaubt das Öffnen aus der Ferne nicht“</b></summary>

Öffne in der TTLock-App das Schloss, dann seine Einstellungen, und schalte **Remote unlock** ein. Dafür musst du meist direkt am Schloss stehen.

</details>

<details>
<summary><b>„Das Schloss ist mit keinem TTLock-Gateway verbunden“</b></summary>

Füge in der TTLock-App ein Gateway hinzu und stelle es in die Nähe des Schlosses. Homey merkt das spätestens nach einem Tag. Schneller geht es, wenn du die App TTLock in Homey neu startest.

</details>

<details>
<summary><b>„Das TTLock-Gateway ist offline“ oder „beschäftigt“</b></summary>

Offline: Prüfe Strom und WLAN am Gateway. Beschäftigt: Warte ein paar Sekunden und versuch es noch einmal.

</details>

<details>
<summary><b>„Das Schloss schläft, um Batterie zu sparen“</b></summary>

Das betrifft Schlösser mit eigenem WLAN. Berühre das Tastenfeld und versuch es noch einmal. Mit einem Gateway gibt es das Problem nicht.

</details>

<details>
<summary><b>„Die kostenlosen Abfragen … sind für diesen Monat aufgebraucht“</b></summary>

Am Monatsanfang geht es von selbst weiter. Stell einen größeren Abstand ein und prüfe, ob du denselben API-Zugang noch woanders nutzt.

</details>

<details>
<summary><b>Mein Schloss fehlt beim Hinzufügen</b></summary>

Melde dich mit dem Konto an, mit dem das Schloss in der TTLock-App eingerichtet wurde. Ein geteilter eKey reicht nicht.

</details>

<details>
<summary><b>Mein Schloss wird mit „TTHotel“ verwaltet</b></summary>

TTHotel hat eine eigene Datenbank. Damit ist die App nicht getestet.

</details>

<details>
<summary><b>Ich habe das Gateway G6 mit Matter</b></summary>

Dann kannst du das Schloss auch ohne diese App über Matter in Homey einbinden. Auf- und zuschließen geht damit, wer womit aufgeschlossen hat, zeigt nur diese App. Erfahrungen stehen [im Forum](https://community.homey.app/t/149656).

</details>

Nichts Passendes dabei? So bekommst du Hilfe: [Kapitel 12](#12-protokoll-und-hilfe).

[↑ Zum Inhalt](#inhalt)

## 12. Protokoll und Hilfe

Frag im [Homey-Forum](https://community.homey.app/t/164354), gern auch auf Deutsch. Hilfreich ist das Protokoll der App:

1. In den App-Einstellungen **Jetzt lesen** tippen oder den Befehl wiederholen, der nicht klappt.
2. Ganz unten **Protokoll anzeigen** tippen.
3. Den Text kopieren und im Forum einfügen. Schreib dazu, was passiert ist und welches Schloss und Gateway du hast.

<img src="bilder/settings-log.png" alt="Protokoll: Uhrzeit, Art der Abfrage und Ergebnis" width="320">

Im Protokoll stehen nur Uhrzeit, Art der Abfrage und Ergebnis. Namen und Zugangsdaten enthält es nicht.

[↑ Zum Inhalt](#inhalt)

## 13. Neu in den letzten Versionen

- **0.1.2:** Bild und Symbol der App sind grau und zeigen die Pause.
- **0.1.1:** Hinweis auf die pausierte Entwicklung im Bild und in den Einstellungen der App, dort auch ein Knopf für diese Anleitung.
- **0.1.0:** Erste Testversion.

[↑ Zum Inhalt](#inhalt)

[‹ Alle Anleitungen](../README.md)
