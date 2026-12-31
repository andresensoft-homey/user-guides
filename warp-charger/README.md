<!-- Diese Seite wird automatisch übernommen, bitte nicht hier ändern. -->

[‹ Alle Anleitungen](../README.md)

# WARP Charger für Homey – Anleitung

🌐 **Deutsch** · [English](README.en.md)

<img src="bilder/large.png" alt="E-Auto lädt an einer Wallbox vor einem Haus mit Solaranlage" width="500">

**Version 2.0.3** · Stand Dezember 2026 · [App im Homey App Store](https://homey.app/a/com.andresensoft.warp/) · [Fragen im Forum](https://community.homey.app/t/160739)

Mit der App **WARP Charger** bindest du WARP-Wallboxen und den WARP Energy Manager in Homey Pro ein. Die App verbindet sich direkt über dein Heimnetz mit den Geräten, ohne Cloud. Du siehst alle wichtigen Werte, kannst Flows bauen und auf Wunsch die Geräte aus Homey steuern.

> ℹ️ **Hinweis:** Die App ist inoffiziell und stammt nicht von Tinkerforge. Getestet ist sie mit der WARP3-Wallbox und dem WARP Energy Manager 2.0. Die anderen Generationen (WARP1, WARP2, WARP4, jeweils Smart und Pro, und der Energy Manager 1) werden unterstützt, sind aber nicht getestet. Die Steuerfunktionen sind noch **in Erprobung**.

## Inhalt

1. [Voraussetzungen](#1-voraussetzungen)
2. [Installation](#2-installation)
3. [Geräte hinzufügen](#3-geräte-hinzufügen)
4. [Wo stelle ich was ein?](#4-wo-stelle-ich-was-ein)
5. [Steuerung und Freigaben](#5-steuerung-und-freigaben)
6. [Alle Einstellungen im Überblick](#6-alle-einstellungen-im-überblick)
7. [Was die Geräte anzeigen](#7-was-die-geräte-anzeigen)
8. [Anzeige anpassen](#8-anzeige-anpassen)
9. [Wallbox und Energy Manager zusammen](#9-wallbox-und-energy-manager-zusammen)
10. [Flow-Karten](#10-flow-karten)
11. [Relais und SG-Ready (Energy Manager 2.0)](#11-relais-und-sg-ready-energy-manager-20)
12. [API-Zähler: Werte aus Homey an WARP senden](#12-api-zähler-werte-aus-homey-an-warp-senden)
13. [Widgets fürs Dashboard](#13-widgets-fürs-dashboard)
14. [Homey Energy](#14-homey-energy)
15. [Hilfe, Protokoll, Fehlerliste und Diagnosebericht](#15-hilfe-protokoll-fehlerliste-und-diagnosebericht)
16. [Häufige Fragen und Fehler](#16-häufige-fragen-und-fehler)
17. [Neu in den letzten Versionen](#17-neu-in-den-letzten-versionen)

**Schnelle Hilfe:** [Gerät wird nicht gefunden](#3-geräte-hinzufügen) · [Schalter und Knöpfe fehlen](#5-steuerung-und-freigaben) · [Laden bis zu einer Menge](#lademenge-limit) · [Fehlermeldung nachschlagen](#16-häufige-fragen-und-fehler)

Bilder kannst du antippen, um sie größer zu sehen.

## 1. Voraussetzungen

- **Homey Pro** mit Homey-Version 12.4.5 oder neuer.
- **WARP-Gerät mit Firmware 2.x** im selben Netzwerk wie Homey.
- Am besten eine **feste IP-Adresse** für jedes WARP-Gerät, im Router reserviert. Die App findet geänderte Adressen zwar meist selbst, eine feste Adresse ist aber zuverlässiger.
- Ist im WARP-Webinterface eine **Anmeldung** aktiv, brauchst du Benutzername und Passwort.

[↑ Zum Inhalt](#inhalt)

## 2. Installation

1. Seite im Homey App Store öffnen: https://homey.app/a/com.andresensoft.warp/
2. **Installieren** tippen und deinen Homey auswählen.

Oder in der Homey-App den **App Store** öffnen und nach **„WARP Charger“** suchen.

Die App erkennst du an diesem Symbol:

<img src="bilder/icon-app.png" alt="App-Symbol von WARP Charger: weißer Schriftzug WARP auf Blau" width="72">

[↑ Zum Inhalt](#inhalt)

## 3. Geräte hinzufügen

1. In der Homey-App auf **Geräte → +** tippen und **WARP Charger** auswählen.
2. Den Gerätetyp wählen:
    - **WARP Charger** für eine Wallbox
    - **WARP Energy Manager** für den Energy Manager
3. Die App sucht im Netzwerk und zeigt gefundene Geräte an. Gerät auswählen.
4. Wird dein Gerät nicht gefunden, wähle **„Adresse manuell eingeben …“** und gib die IP-Adresse oder den Hostnamen ein, z. B. `192.168.178.40`.
5. Ist im WARP-Webinterface eine Anmeldung aktiv, fragt die App nach **Benutzername und Passwort**.

Hast du Wallbox **und** Energy Manager, füge beide hinzu. Die Reihenfolge ist egal.

| Symbol | Gerät |
|---|---|
| <img src="bilder/icon-wallbox.png" alt="Symbol der Wallbox" width="56"> | **WARP Charger** (Wallbox) |
| <img src="bilder/icon-energy_manager.png" alt="Symbol des Energy Managers" width="56"> | **WARP Energy Manager** |

Neue Geräte zeigen zuerst nur die wichtigsten Werte. Details wie Phasenströme, Spannungen oder die Eingänge des Energy Managers schaltest du bei Bedarf ein ([Kapitel 8](#8-anzeige-anpassen)).

[↑ Zum Inhalt](#inhalt)

## 4. Wo stelle ich was ein?

Es gibt zwei Orte:

- **App-Einstellungen** (**Apps → WARP Charger → Einstellungen**): Steuerung, Freigaben, Schätzung, Relais und SG-Ready, welche Werte ein Gerät zeigt, Protokoll und Hilfe. Hier stellst du fast alles ein.
- **Geräteeinstellungen** (Gerät öffnen → **Zahnrad**): Adresse, Anmeldung und Aktualisierungsintervall. Ganz oben steht dort der Hinweis auf die App-Einstellungen.

In den App-Einstellungen zeigt die Übersicht je Gerät eine Karte mit dem aktuellen Stand, z. B. „Lädt · ≈ 6,9 kW · PV“, und ob die Steuerung an ist. Tippe auf eine Karte, um das Gerät einzustellen. Mit **„‹ Übersicht“** oder der Zurück-Geste kommst du zurück. Der runde Knopf **„?“** oben rechts öffnet die **Hilfe**.

<img src="bilder/settings-overview.png" alt="App-Einstellungen: Übersicht mit einer Karte je Gerät" width="320">

Auf der Seite eines Geräts stehen nur die Optionen, die zu diesem Gerät passen. **Änderungen wirken sofort**, einen Speichern-Knopf gibt es nicht. Das **ⓘ** neben einer Option klappt eine kurze Erklärung auf.

<img src="bilder/settings-device.png" alt="App-Einstellungen: Seite einer Wallbox mit Steuerung und Freigaben" width="320">

[↑ Zum Inhalt](#inhalt)

## 5. Steuerung und Freigaben

Neue Geräte zeigen nur Werte an: **„Steuerung aus Homey“** ist aus. So kann nichts versehentlich verstellt werden.

**Steuerung einschalten:**

1. **Apps → WARP Charger → Einstellungen** öffnen und das Gerät antippen.
2. **„Steuerung aus Homey“** einschalten.

Danach erscheinen im Gerät Schalter und Auswahllisten, zum Beispiel Laden an/aus, Ladestrom-Limit und Lademodus. Flow-Aktionen und Widget-Knöpfe funktionieren dann ebenfalls. Ist die Steuerung aus, werden alle Steuerbefehle abgelehnt, egal ob aus dem Gerät, einem Flow oder einem Widget. Homey zeigt dann: *„Die Steuerung aus Homey ist für dieses Gerät aus …“*.

**Einzelne Funktionen sperren:**

Ist die Steuerung an, erscheint darunter die Zeile **„Freigaben“**, z. B. „7 von 7 Funktionen frei“. Antippen klappt die Schalter auf. Alle sind standardmäßig an. Schaltest du einen aus, ist nur diese Funktion gesperrt.

- **Wallbox:** Laden starten und stoppen · Ladestrom-Limit setzen · Lademodus ändern · Boost-Modus · Ladelimits · Eco-Ladeplan · Phasen umschalten
- **Energy Manager:** Lademodus ändern · Verfügbaren Strom setzen · Eco-Ladeplan · Phasen umschalten

Es erscheinen nur Freigaben, die zum Gerät passen. „Phasen umschalten“ gibt es z. B. nur, wenn das Gerät externes Umschalten erlaubt. Eine gesperrte Funktion verschwindet aus dem Gerät, den Lademodus zeigt Homey dann nur noch an. Flow-Aktionen und Widget-Knöpfe dazu werden abgelehnt mit: *„‚Lademodus‘ ist in den App-Einstellungen gesperrt …“*. Im Widget steht dann „Gesperrt“.

**Unabhängig von der Steuerung:**

- **Relais und SG-Ready** (nur Energy Manager 2.0) haben einen eigenen Schalter, siehe [Kapitel 11](#11-relais-und-sg-ready-energy-manager-20).
- **API-Zähler:** Die Flow-Aktion „Wert an API-Zähler senden“ funktioniert immer, siehe [Kapitel 12](#12-api-zähler-werte-aus-homey-an-warp-senden).

### Ladestrom-Limit

Das **Ladestrom-Limit** ist eine Auswahlliste von „Limit 6 A“ bis zum Maximum deiner Wallbox. Das Maximum ergibt sich aus den DIP-Schaltern in der Wallbox und dem Ladekabel, bei 16 A also bis 16 A. Höhere Werte, etwa aus einem Flow, begrenzt die App automatisch. Hat das Gerät mehrere Auswahllisten, etwa auch den Lademodus, wählst du oben aus, welche du ändern möchtest.

### Lademenge-Limit

Mit dem Regler **„Lademenge-Limit“** (0 bis 100 kWh) begrenzt du, wie viel Energie der laufende oder nächste Ladevorgang lädt. **0 kWh heißt kein Limit:** Das Auto lädt, bis es von selbst aufhört. Beim Abstecken springt der Regler wieder auf 0. Ein vergessenes Limit wirkt also nie auf den nächsten Tag.

- **Pro-Wallboxen (mit Zähler):** Die Wallbox hält das Limit selbst ein.
- **Smart-Wallboxen (ohne Zähler):** Homey schätzt die geladene Menge aus der geschätzten Leistung (erlaubter Strom × Phasen × 230 V) und stoppt das Laden, wenn die Menge erreicht ist. Dafür muss in den App-Einstellungen **„Leistung und Lademenge schätzen“** an sein (Standard).

Gut zu wissen bei der Smart:

- Zieht das Auto weniger als erlaubt, etwa einphasig oder kurz vor voll, ist die Schätzung zu hoch. Homey stoppt dann eher zu früh als zu spät.
- Homey muss laufen. Fällt Homey aus, lädt die Wallbox weiter.
- Für den Stopp braucht es nur die Freigabe „Ladelimits“, nicht „Laden starten und stoppen“. Willst du nach dem Stopp aus Homey weiterladen, brauchst du „Laden starten und stoppen“. Sonst startest du im WARP-Webinterface.

[↑ Zum Inhalt](#inhalt)

## 6. Alle Einstellungen im Überblick

Nach dem Doppelpunkt steht der Wert ab Werk.

### App-Einstellungen je Gerät

- **Steuerung aus Homey:** aus. Einschalten, um das Gerät aus Homey zu steuern ([Kapitel 5](#5-steuerung-und-freigaben)).
- **Freigaben:** alle an. Einzelne Funktionen sperren. Nur sichtbar, wenn die Steuerung an ist.
- **Leistung und Lademenge schätzen** (Wallbox ohne Zähler): an. Leistung = erlaubter Strom × Phasen × 230 V, aufsummiert zur Energie des Ladevorgangs. Wird als geschätzt angezeigt. Ermöglicht das Lademenge-Limit bei der Smart.
- **Relais und SG-Ready per Flow schalten** (Energy Manager 2.0): aus. Erlaubt die Flow-Aktionen für Relais und SG-Ready ([Kapitel 11](#11-relais-und-sg-ready-energy-manager-20)).
- **Anzeige der Werte:** wichtigste Werte. Welche Werte das Gerät zeigt und in welcher Reihenfolge ([Kapitel 8](#8-anzeige-anpassen)).

Unter **„Information“** stehen Adresse, Modell, Firmware und bei der Wallbox, wer sie steuert, beim Energy Manager der Stand des Lademanagers.

### Geräteeinstellungen

- **IP-Adresse oder Hostname:** Adresse des WARP-Geräts in deinem Netz.
- **Benutzername und Passwort:** Nur nötig, wenn im WARP-Webinterface eine Anmeldung aktiv ist.
- **Aktualisierungsintervall:** 5 Sekunden. Wie oft die Werte gelesen werden.

Unter **„Information“** stehen Modell und Firmware zum Nachlesen.

[↑ Zum Inhalt](#inhalt)

## 7. Was die Geräte anzeigen

**Wallbox:**

- **Status:** z. B. Ladebereit oder Lädt. Wartet die Wallbox auf Freigabe, steht der Grund dabei, z. B. *„Wartet auf Freigabe: PV-Überschuss“*, *„Lademodus Aus“*, *„Manuelle Freigabe“* oder *„Lastmanagement“*.
- **Ladezustand und Leistung.** Bei Wallboxen ohne Zähler wird die Leistung geschätzt.
- **Ladedauer und Energie des Ladevorgangs.** Bei Wallboxen mit Zähler (Pro) gemessen, bei Smart-Modellen geschätzt („Energie Ladevorgang (geschätzt)“).
- **Zählerstand** (Pro), **letzter Benutzer** (bei NFC) und **Fahrzeug-Ladestand** (nur WARP4 Pro mit ISO 15118).
- Zum Einschalten ([Kapitel 8](#8-anzeige-anpassen)): **erlaubter Strom, aktive Phasen, Ströme und Spannungen je Phase** und **„Gesteuert von“** (eigener Lademanager oder der Energy Manager, der die Wallbox steuert).

**Energy Manager:**

- **Netzleistung** (Bezug positiv, Einspeisung negativ) sowie **Netzbezug und Einspeisung gesamt**.
- **PV-Überschuss, Strompreis und PV-Prognose für heute.** Dafür müssen im WARP-Gerät ein dynamischer Tarif bzw. die Prognose eingerichtet sein.
- **§14a-Drosselung, Relais und SG-Ready.**
- **Lademodus.** Er erscheint nur, wenn der Lademanager des Energy Managers mindestens eine Wallbox steuert.
- Zum Einschalten ([Kapitel 8](#8-anzeige-anpassen)): **Eingänge 1–4, PV-Prognose morgen, Ströme je Phase, aktive Phasen und Außentemperatur.**

**„Lädt“** bedeutet in Homey: Es fließt gerade wirklich Strom zum Auto.

### Symbole im Gerät

Neben Homeys eigenen Symbolen für Leistung, Energie, Strom, Spannung, Temperatur und Fehler nutzt die App diese Symbole:

| Symbol | Wert und Gerät |
|---|---|
| <img src="bilder/symbol-status.png" alt="Symbol Status" width="32"> | **Status (mit Sperrgrund)**<br>Wallbox |
| <img src="bilder/symbol-mode.png" alt="Symbol Lademodus" width="32"> | **Lademodus**<br>Wallbox und Energy Manager |
| <img src="bilder/symbol-current.png" alt="Symbol Strom" width="32"> | **Ladestrom-Limit, erlaubter Strom**<br>Wallbox |
| <img src="bilder/symbol-phases.png" alt="Symbol Phasen" width="32"> | **Phasen umschalten, aktive Phasen**<br>Wallbox und Energy Manager |
| <img src="bilder/symbol-clock.png" alt="Symbol Uhr" width="32"> | **Ladedauer**<br>Wallbox |
| <img src="bilder/symbol-energy.png" alt="Symbol Energie" width="32"> | **Energie des Ladevorgangs, Lademenge-Limit**<br>Wallbox |
| <img src="bilder/symbol-car.png" alt="Symbol Auto" width="32"> | **Fahrzeug-Ladestand**<br>Wallbox (WARP4 Pro) |
| <img src="bilder/symbol-user.png" alt="Symbol Benutzer" width="32"> | **Letzter Benutzer (NFC)**<br>Wallbox |
| <img src="bilder/symbol-grid.png" alt="Symbol Netz" width="32"> | **Gesteuert von** (Wallbox), **§14a-Drosselung** (Energy Manager) |
| <img src="bilder/symbol-sun.png" alt="Symbol Sonne" width="32"> | **PV-Überschuss**<br>Energy Manager |
| <img src="bilder/symbol-forecast.png" alt="Symbol Prognose" width="32"> | **PV-Prognose heute und morgen**<br>Energy Manager |
| <img src="bilder/symbol-price.png" alt="Symbol Preis" width="32"> | **Strompreis**<br>Energy Manager |
| <img src="bilder/symbol-input.png" alt="Symbol Eingang" width="32"> | **Eingang 1–4**<br>Energy Manager |
| <img src="bilder/symbol-relay.png" alt="Symbol Relais" width="32"> | **Relais 1–2**<br>Energy Manager 2.0 |
| <img src="bilder/symbol-heatpump.png" alt="Symbol Wärmepumpe" width="32"> | **SG-Ready Sperre / Anhebung**<br>Energy Manager 2.0 |

[↑ Zum Inhalt](#inhalt)

## 8. Anzeige anpassen

In den App-Einstellungen das Gerät antippen, dann **„Anzeige der Werte“**:

- Mit **▲ / ▼** die Reihenfolge ändern.
- Mit dem **Schiebeschalter** rechts ein- und ausblenden.
- Werte mit dem Vermerk **„für Homey Energy nötig“** lassen sich verschieben, aber nicht ausblenden.
- **„derzeit aus“** bedeutet: Das Bedienelement erscheint erst, wenn „Steuerung aus Homey“ an und die Funktion freigegeben ist.
- **Speichern** übernimmt die Änderungen. **„Standard wiederherstellen“** findest du unter **„Erweitert“**. Der Standard zeigt die wichtigsten Werte, Details sind aus.

> ⚠️ Beim Speichern legt die App die Werte in der neuen Reihenfolge neu an. Homey-eigene Flow-Karten zu verschobenen Werten können danach als defekt angezeigt werden. Dann die Flows kurz öffnen und neu speichern. Die WARP-Flow-Karten sind davon nicht betroffen.

[↑ Zum Inhalt](#inhalt)

## 9. Wallbox und Energy Manager zusammen

Hat der Energy Manager einen **Lademanager**, der die Wallbox steuert, entscheidet er über Ladestrom und Phasen und setzt den Lademodus für alle seine Wallboxen. In Homey steht dann bei der Wallbox unter „Gesteuert von“ der Name des Energy Managers.

**An der Wallbox kannst du dann weiterhin:**

- Laden starten und stoppen
- eine Obergrenze für den Ladestrom setzen
- den Lademodus nur für diese Wallbox setzen. Die nächste Modusänderung am Energy Manager gilt wieder für alle.
- Boost und Ladelimits nutzen

**Nur am Energy Manager** gehen in diesem Fall:

- Lademodus für alle Wallboxen
- verfügbarer Strom
- Eco-Ladeplan

Ist die Wallbox **ihr eigener Lademanager** („Gesteuert von: selbst“), stellst du den Lademodus an der Wallbox ein. Der Lademodus am Energy Manager wirkt nur auf Wallboxen, die sein Lademanager steuert.

[↑ Zum Inhalt](#inhalt)

## 10. Flow-Karten

### Homey-Standardkarten

Für die Wallbox nutzt die App Homeys **Standardkarten**: Laden gestartet/gestoppt, Lädt, Laden starten/stoppen sowie die Karten zum **Ladezustand** (z. B. Fahrzeug angesteckt), zur **Leistung** und zum **Fehler**.

> ⚠️ Ist die Steuerung aus oder „Laden starten und stoppen“ gesperrt, gibt es den Schalter „Laden an/aus“ nicht. Damit fehlen auch Homeys Karten dazu. Die Karten zum **Ladezustand** gibt es immer.

### Wallbox

**Wenn …**

- Der Status hat sich geändert
- Ein Fehler ist aufgetreten (mit Fehlertext)
- Der Lademodus wurde geändert
- Ein NFC-Tag wurde vorgehalten
- Ein Ladevorgang ist beendet (mit Dauer, Energie, Benutzer)
- Fahrzeug-Ladestand hat X % erreicht

**Und …**

- Fahrzeug ist angesteckt
- Lademodus ist …
- Lädt mit 1/3 Phasen

**Dann …**

- Ladestrom begrenzen
- Lademodus setzen
- Phasen umschalten
- Boost-Modus
- Ladezeit begrenzen
- Lademenge begrenzen
- Fahrzeug-Ladestand begrenzen (WARP4 Pro)
- Eco-Ladeplan setzen/ausschalten
- Wert an API-Zähler senden

### Energy Manager

**Wenn …**

- Netzbezug stieg über X W
- Einspeisung stieg über X W
- PV-Überschuss stieg über / fiel unter X W
- Strompreis fiel unter / stieg über X ct
- Der Lademodus wurde geändert
- Ein Eingang wurde geschaltet
- §14a-Drosselung hat begonnen/ist beendet

**Und …**

- Speist gerade ein
- Strompreis ist unter X ct
- Jetzt ist unter den X günstigsten Stunden des Tages
- Relais X ist an
- Lademodus ist …
- §14a-Drosselung ist aktiv

**Dann …**

- Lademodus für alle Wallboxen setzen
- Phasen umschalten
- Relais schalten
- SG-Ready-Ausgang schalten
- Gesamtstrom für Lademanager vorgeben
- Eco-Ladeplan setzen/ausschalten
- Wert an API-Zähler senden

### Tipps und Beispiele

Willst du auf die **Netzleistung** oder auf **angesteckt / abgesteckt** reagieren, nimm Homeys Standardkarten „Leistung hat sich geändert“ und „Ladezustand hat sich geändert“. Eigene WARP-Karten gibt es dafür nicht.

**Beispiel „Laden mit Sonnenstrom“:** Wenn *PV-Überschuss stieg über 1400 W* → Dann *Lademodus auf PV setzen*.

**Beispiel „Günstig laden“:** Wenn *Jetzt ist unter den 3 günstigsten Stunden* (z. B. stündlich geprüft) → Dann *Lademodus auf Schnell setzen*.

**Beispiel „Laden bis 80 %“** (Auto-App in Homey nötig): Wenn der Ladestand in der Auto-App ≥ 80 % ist → Dann *Laden stoppen* (Homey-Standardkarte).

[↑ Zum Inhalt](#inhalt)

## 11. Relais und SG-Ready (Energy Manager 2.0)

1. In den App-Einstellungen beim Energy Manager **„Relais und SG-Ready per Flow schalten“** einschalten. Das geht unabhängig von „Steuerung aus Homey“.
2. Geschaltet wird per Flow (*Relais schalten*, *SG-Ready-Ausgang schalten*). Im Gerät siehst du den Zustand der Ausgänge.

Nutzt die Heizungssteuerung des Energy Managers einen SG-Ready-Ausgang, kann Homey ihn nicht schalten. Die App zeigt dann einen Hinweis.

[↑ Zum Inhalt](#inhalt)

## 12. API-Zähler: Werte aus Homey an WARP senden

Kann WARP ein Gerät nicht selbst auslesen, zum Beispiel einen Hausspeicher, kann Homey dessen Werte in einen **API-Zähler** schreiben.

1. **Im WARP-Webinterface** unter *Stromzähler* einen freien Platz als Zähler vom Typ **„API“** anlegen und die gewünschten Werte wählen.
    - Für die Leistung eines Speichers nimm **„Leistung (Laden minus Entladen) (DC)“** oder **„Wirkleistung (Bezug minus Einspeisung)“**. Nur dann zeigt WARP sie im Feld „Leistung“ an.
2. **Flow** anlegen, z. B. *Wenn: alle 5 Sekunden* → *Dann: Wert an API-Zähler senden*:
    - **API-Zähler:** zeigt die API-Zähler deines WARP-Geräts
    - **Messwert:** zeigt genau die Werte, die beim Zähler angelegt sind (erst den Zähler wählen)
    - **Zahl:** der Wert bzw. Tag aus dem anderen Gerät
    - **Vorzeichen:** „normal“ oder „umgekehrt (× −1)“. WARP erwartet: Laden positiv, Entladen negativ. Liefert dein Speicher es andersherum, wähle „umgekehrt“.

Ein eigener Schalter ist dafür nicht nötig. Die Karte funktioniert auch, wenn die Steuerung aus ist.

**Tipps:**

- WARP braucht immer **alle Werte** eines Zählers. Lege deshalb für jeden Wert eine Karte in **denselben** Flow. Die App fasst gleichzeitig gesendete Werte zu einem Update zusammen.
- Fällt Homey aus, bekommt WARP keine neuen Werte mehr.

[↑ Zum Inhalt](#inhalt)

## 13. Widgets fürs Dashboard

Die Abbildungen zeigen Beispieldaten.

**Wallbox-Status**: Status, Leistung, Ladedauer, Knopf zum Starten/Stoppen.

<img src="bilder/widget-wallbox_status.png" alt="Widget Wallbox-Status" width="320">

**Lademodus**: Knöpfe zum Wechseln des Lademodus (Wallbox oder Energy Manager).

<img src="bilder/widget-charge_mode.png" alt="Widget Lademodus" width="320">

**Energiefluss**, Ansicht „Groß“: Netz, PV, Hausverbrauch, Wallbox und Speicher mit Flussrichtung.

<img src="bilder/widget-energy_flow.png" alt="Widget Energiefluss" width="320">

**Energiefluss**, Ansicht „Kompakt“: Netz, Haus und Wallbox in einer Zeile. Die Ansicht wählst du in den Einstellungen des Widgets.

<img src="bilder/widget-energy_flow_compact.png" alt="Widget Energiefluss kompakt" width="320">

**PV-Überschuss**: der aktuelle Überschuss als Anzeige.

<img src="bilder/widget-pv_surplus.png" alt="Widget PV-Überschuss" width="320">

**Phasenlast**: Ströme L1–L3 mit Grenze.

<img src="bilder/widget-phase_load.png" alt="Widget Phasenlast" width="320">

**Strompreis heute**: Preis je Stunde, günstigste Stunden markiert.

<img src="bilder/widget-price_today.png" alt="Widget Strompreis heute" width="320">

**Ladehistorie**: die letzten Ladevorgänge mit Dauer und Energie.

<img src="bilder/widget-charge_history.png" alt="Widget Ladehistorie" width="320">

**Lademanager**: Wallboxen des Lademanagers mit Zustand und Strom.

<img src="bilder/widget-charge_manager.png" alt="Widget Lademanager" width="320">

Widget-Knöpfe halten sich an „Steuerung aus Homey“ und an gesperrte Funktionen.

[↑ Zum Inhalt](#inhalt)

## 14. Homey Energy

- Die **Wallbox** erscheint in Homey Energy als **Ladestation** mit Leistung und, bei Pro-Modellen, Zählerstand.
- Der **Energy Manager** liefert **Netzbezug und Einspeisung** und kann als Hauptzähler dienen.

[↑ Zum Inhalt](#inhalt)

## 15. Hilfe, Protokoll, Fehlerliste und Diagnosebericht

Der Knopf **„?“** oben rechts in den App-Einstellungen öffnet die **Hilfe** mit zehn aufklappbaren Kapiteln, von „So funktioniert es“ bis „Häufige Fragen“.

Unter **Apps → WARP Charger → Einstellungen** → Zeile **„Protokoll · Fehlerliste“**:

- **„Protokollierung einschalten“** (Standard aus): schreibt Befehle, Flow-Aktionen und Fehler ins App-Protokoll. Passwörter werden nie protokolliert.
- **Fehlerliste:** Bei eingeschaltetem Protokoll stehen hier die letzten 100 Fehler mit Uhrzeit und Gerät. Gleiche Fehler werden gezählt. Mit **„Aktualisieren“** lädst du sie neu, mit **„Liste leeren“** setzt du sie zurück. Auf der Übersicht zeigt ein Chip, ob das Protokoll an oder aus ist.

**Bei Problemen:**

1. Protokoll einschalten.
2. Das Problem nachstellen.
3. Auf der App-Seite einen **Diagnosebericht** senden und dabei kurz beschreiben, was passiert ist.

Fragen und Rückmeldungen gerne auch im **Homey-Forum**: deutsch https://community.homey.app/t/160739, englisch https://community.homey.app/t/160717

[↑ Zum Inhalt](#inhalt)

## 16. Häufige Fragen und Fehler

Tippe auf eine Frage oder Meldung, um die Antwort zu sehen.

<details>
<summary><b><i>WARP-Gerät unter … nicht erreichbar</i></b></summary>

Ist das Gerät eingeschaltet und im selben Netz? Stimmt die IP-Adresse in den Geräteeinstellungen? Am besten eine feste IP vergeben.

</details>

<details>
<summary><b><i>Anmeldung fehlgeschlagen</i></b></summary>

Benutzername und Passwort in den Geräteeinstellungen prüfen. Sie müssen denen im WARP-Webinterface entsprechen.

</details>

<details>
<summary><b><i>Die Steuerung aus Homey ist für dieses Gerät aus</i></b></summary>

In den App-Einstellungen beim Gerät „Steuerung aus Homey“ einschalten ([Kapitel 5](#5-steuerung-und-freigaben)).

</details>

<details>
<summary><b><i>„…“ ist in den App-Einstellungen gesperrt</i></b></summary>

In den App-Einstellungen beim Gerät unter „Freigaben“ die Funktion einschalten ([Kapitel 5](#5-steuerung-und-freigaben)).

</details>

<details>
<summary><b>Schalter, Ladestrom- oder Lademodus-Auswahl fehlen</b></summary>

Die Steuerung ist aus oder die Funktion ist unter „Freigaben“ gesperrt ([Kapitel 5](#5-steuerung-und-freigaben)).

</details>

<details>
<summary><b>Ein Wert fehlt im Gerät</b></summary>

Bei neuen Geräten sind Details aus. In den App-Einstellungen unter „Anzeige der Werte“ einschalten ([Kapitel 8](#8-anzeige-anpassen)).

</details>

<details>
<summary><b>Lademodus fehlt im Gerät</b></summary>

Der Lademodus erscheint nur mit Lademanager. An der Wallbox fehlt er, wenn weder ein eigener Lademanager noch ein Energy Manager aktiv ist. Am Energy Manager fehlt er, wenn sein Lademanager keine Wallbox steuert.

</details>

<details>
<summary><b><i>Der Lademanager dieses Energy Managers steuert keine Wallbox</i></b></summary>

Den Lademodus an der Wallbox einstellen ([Kapitel 9](#9-wallbox-und-energy-manager-zusammen)).

</details>

<details>
<summary><b>Phasen lassen sich nicht umschalten</b></summary>

Die Freigabe „Phasen umschalten“ einschalten. Bei Wallboxen, die ein Lademanager verwaltet, entscheidet dieser über die Phasen, die Freigabe erscheint dann gar nicht.

</details>

<details>
<summary><b>Laden startet nicht</b></summary>

Im Status steht der Sperrgrund, z. B. „PV-Überschuss“ (zu wenig Sonne), „Lademodus Aus“ oder „Lastmanagement“. Manche Autos laden nach einem Stopp erst wieder, wenn sie aufwachen.

</details>

<details>
<summary><b><i>Diese Wallbox wird von „…“ gesteuert. Den Eco-Ladeplan bitte dort einstellen.</i></b></summary>

Den Eco-Ladeplan am Energy Manager setzen.

</details>

<details>
<summary><b><i>Das Schalten von Relais und SG-Ready ist aus</i></b></summary>

„Relais und SG-Ready per Flow schalten“ einschalten ([Kapitel 11](#11-relais-und-sg-ready-energy-manager-20)).

</details>

<details>
<summary><b>Relais lassen sich im Gerät nicht schalten</b></summary>

Relais und SG-Ready werden nur per Flow geschaltet. Das Gerät zeigt ihren Zustand ([Kapitel 11](#11-relais-und-sg-ready-energy-manager-20)).

</details>

<details>
<summary><b><i>Der Zähler „…“ hat keinen Wert „…“</i></b></summary>

Den Wert im WARP-Webinterface beim API-Zähler ergänzen und in der Flow-Karte neu wählen.

</details>

<details>
<summary><b>API-Zähler: Feld „Leistung“ bleibt leer</b></summary>

Als Leistungswert „Leistung (Laden minus Entladen) (DC)“ oder „Wirkleistung (Bezug minus Einspeisung)“ verwenden ([Kapitel 12](#12-api-zähler-werte-aus-homey-an-warp-senden)).

</details>

<details>
<summary><b>Gelegentliche Zeitüberschreitungen</b></summary>

WARP-Geräte haben nur wenige Verbindungsplätze. Das WARP-Webinterface nicht dauerhaft im Browser offen lassen. Bei Bedarf das Aktualisierungsintervall erhöhen.

</details>

<details>
<summary><b>Ladestrom ist eine Liste statt ein Regler</b></summary>

Das ist Absicht: Homey zeigt einen einzelnen Regler ohne Namen, in der Liste steht z. B. „Limit 16 A“.

</details>

<details>
<summary><b>Widget „Energiefluss“ ist zu groß</b></summary>

In den Einstellungen des Widgets die Ansicht „Kompakt“ wählen ([Kapitel 13](#13-widgets-fürs-dashboard)).

</details>

<details>
<summary><b>Ich finde keine Karte „Fahrzeug wurde angesteckt“</b></summary>

Homeys Karte „Ladezustand hat sich geändert“ nutzen ([Kapitel 10](#10-flow-karten)).

</details>

<details>
<summary><b>Regler „Lademenge-Limit“ fehlt (Smart)</b></summary>

„Leistung und Lademenge schätzen“ einschalten. Außerdem müssen „Steuerung aus Homey“ und die Freigabe „Ladelimits“ an sein ([Kapitel 5](#5-steuerung-und-freigaben)).

</details>

<details>
<summary><b>Laden stoppt vor der eingestellten Menge (Smart)</b></summary>

Die Menge ist geschätzt. Zieht das Auto weniger als erlaubt, stoppt Homey zu früh. Limit etwas höher setzen oder auf 0 (kein Limit).

</details>

<details>
<summary><b>Nach dem Stopp lädt das Auto nicht weiter</b></summary>

Homey hat beim Limit gestoppt. Mit „Laden starten“ in Homey oder im WARP-Webinterface weiterladen.

</details>

<details>
<summary><b>Homey-Karten zu verschobenen Werten defekt</b></summary>

Nach dem Ändern der Anzeige-Reihenfolge Flows kurz öffnen und neu speichern ([Kapitel 8](#8-anzeige-anpassen)).

</details>

Nichts Passendes dabei? So sendest du einen Diagnosebericht: [Kapitel 15](#15-hilfe-protokoll-fehlerliste-und-diagnosebericht).

[↑ Zum Inhalt](#inhalt)

## 17. Neu in den letzten Versionen

- **2.0.3:** Stabiler bei kurzen Verbindungsabbrüchen. Werte verschwinden nicht mehr aus dem Gerät, und Auslöser kommen nicht mehr doppelt. An der Bedienung ändert sich nichts.
- **2.0.2:** Drei Flow-Karten sind entfallen, die Homeys Standardkarten doppelten: „Netzleistung hat sich geändert“, „Ein Fahrzeug wurde angesteckt“ und „Das Fahrzeug wurde abgesteckt“. Nimm stattdessen Homeys Karten „Leistung hat sich geändert“ und „Ladezustand hat sich geändert“ ([Kapitel 10](#10-flow-karten)).
- **2.0.0:** Hilfe in den App-Einstellungen, einfachere Einstellungen und der aktuelle Stand jedes Geräts in der Übersicht.

[↑ Zum Inhalt](#inhalt)

[‹ Alle Anleitungen](../README.md)
