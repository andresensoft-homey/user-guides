<!-- Diese Seite wird automatisch übernommen, bitte nicht hier ändern. -->

[‹ Alle Anleitungen](../README.md)

# Tagesrhythmus für Homey – Anleitung

🌐 **Deutsch** · [English](README.en.md) · [Nederlands](README.nl.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Svenska](README.sv.md) · [Norsk](README.no.md) · [Dansk](README.da.md)

<img src="bilder/icon-app.png" alt="App-Symbol von Tagesrhythmus: Balken und Uhr auf Orange" width="96">

**Version 2.1.0** · Stand Dezember 2026 · [App im Homey App Store](https://homey.app/a/com.andresensoft.dailyrhythm/) · [Fragen im Forum](https://community.homey.app/t/161783)

**Tagesrhythmus** lernt, wann bei dir jeden Tag etwas passiert, zum Beispiel wann du heimkommst oder aufstehst, und startet deine Flows rechtzeitig vorher.

> ℹ️ Im App Store ist Version 2.0.3. Alles mit dem Zusatz **„ab Version 2.1.0“** steckt schon in der [Testversion](https://homey.app/a/com.andresensoft.dailyrhythm/test/) und kommt später in den Store.

> 🔁 **Du nutzt noch die alte App „Tagesrhythmus Legacy“** (graues Symbol)? Die neue übernimmt deine Ereignisse und alles Gelernte. Wie das geht, steht in [Kapitel 12](#12-umzug-von-der-alten-app).

## Inhalt

1. [Wozu die App da ist](#1-wozu-die-app-da-ist)
2. [Installation](#2-installation)
3. [Ereignis anlegen](#3-ereignis-anlegen)
4. [Ereignisse melden](#4-ereignisse-melden)
5. [So lernt die App](#5-so-lernt-die-app)
6. [Einstellungen je Ereignis](#6-einstellungen-je-ereignis)
7. [Flow-Karten](#7-flow-karten)
8. [Beispiele](#8-beispiele)
9. [Urlaub, freie Tage und Ausnahmen](#9-urlaub-freie-tage-und-ausnahmen)
10. [Einstellungsseite der App](#10-einstellungsseite-der-app)
11. [Widgets fürs Dashboard](#11-widgets-fürs-dashboard)
12. [Umzug von der alten App](#12-umzug-von-der-alten-app)
13. [Häufige Fragen](#13-häufige-fragen)
14. [Neu in den letzten Versionen](#14-neu-in-den-letzten-versionen)

**Schnelle Hilfe:** [Ereignis anlegen](#3-ereignis-anlegen) · [Vorheizen](#8-beispiele) · [Urlaub und freie Tage](#9-urlaub-freie-tage-und-ausnahmen) · [Umzug von der alten App](#12-umzug-von-der-alten-app) · [Häufige Fragen](#13-häufige-fragen)

Bilder kannst du antippen, um sie größer zu sehen.

## 1. Wozu die App da ist

Vieles passiert jeden Tag ungefähr zur selben Zeit: Du kommst heim, stehst auf, gehst ins Bett. Tagesrhythmus lernt, wann solche Ereignisse an jedem Wochentag üblicherweise passieren, und startet deine Flows rechtzeitig vorher. Bleibt ein Ereignis aus, startet sie auch dafür einen Flow.

Beispiele:

- **Ankunft:** Die Fußbodenheizung heizt zwei Stunden vorher vor.
- **Aufstehen:** Das Warmwasser oder der Handtuchheizkörper ist rechtzeitig bereit.
- **Schlafengehen:** Das Licht wird gedimmt, das Schlafzimmer gelüftet.

Die App steuert selbst keine Geräte. Sie liefert nur die Vorhersage. Was daraus folgt, legst du in deinen Flows fest. Auf dem Dashboard zeigen dir Widgets, was heute ansteht ([Kapitel 11](#11-widgets-fürs-dashboard)). Alle Daten bleiben auf deinem Homey.

[↑ Zum Inhalt](#inhalt)

## 2. Installation

Du brauchst einen **Homey Pro** mit Homey 12.4.5 oder neuer.

1. Seite im Homey App Store öffnen: https://homey.app/a/com.andresensoft.dailyrhythm/
2. **Installieren** tippen und deinen Homey auswählen.

Homey zeigt bei der Installation eine Berechtigung für die alte App Tagesrhythmus. Damit holt sich die neue App beim Umzug deine Daten. Mehr darf sie nicht.

Ein Gerät brauchst du nicht. Ab Version 2.1.0 kannst du auf Wunsch zwei Schalter für Urlaub und freie Tage hinzufügen ([Kapitel 9](#9-urlaub-freie-tage-und-ausnahmen)).

Die App gibt es auf Deutsch, Englisch, Niederländisch, Französisch, Italienisch, Spanisch, Schwedisch, Norwegisch und Dänisch. Sie nimmt die Sprache deines Homeys, bei anderen Sprachen Englisch.

[↑ Zum Inhalt](#inhalt)

## 3. Ereignis anlegen

1. In der Homey-App **Mehr → Apps → Tagesrhythmus → Einstellungen** öffnen und **Ereignis hinzufügen** tippen.
2. Eine **Vorlage** wählen (siehe unten).
3. Einen **Namen** vergeben, z. B. „Ankunft“ oder „Ankunft Alex“, und **Anlegen** tippen.

Du kannst beliebig viele Ereignisse anlegen, z. B. eins je Person.

| Vorlage | Voreinstellung |
|---|---|
| **Ankunft** | Zustand: an = da, aus = weg. Lange „aus“ gilt als Urlaub. |
| **Aufstehen** | Zeitpunkt: erste Meldung zwischen 4:00 und 12:00 |
| **Schlafengehen** | Zeitpunkt: letzte Meldung zwischen 19:00 und 4:00 |
| **Eigenes Ereignis als Zeitpunkt** | erste Meldung am Tag |
| **Eigenes Ereignis mit Zustand an/aus** | wie Ankunft, aber ohne Urlaub |

Den Unterschied zwischen Zustand und Zeitpunkt erklärt [Kapitel 4](#4-ereignisse-melden).

[↑ Zum Inhalt](#inhalt)

## 4. Ereignisse melden

Die App weiß nur, was du ihr meldest. Je nach Art des Ereignisses gibt es eine Flow-Aktion:

### Zustand an/aus

Die Aktion heißt **Zustand für … melden: an / aus**. Beispiel Ankunft:

| Wenn … | Dann … |
|---|---|
| Wohnungstür wurde aufgesperrt | Zustand für Ankunft melden: **an** |
| Wohnungstür wurde abgeschlossen | Zustand für Ankunft melden: **aus** |

Das Ereignis passiert, wenn der Zustand nach einer Mindestpause (Standard 2 Stunden „aus“) auf „an“ wechselt und mindestens die Bestätigungszeit (Standard 5 Minuten) so bleibt. Das kurze Aufsperren beim Weggehen und kurze Wege zählen deshalb nicht.

### Zeitpunkt

Die Aktion heißt **… melden**. Beispiel Aufstehen:

| Wenn … | Dann … |
|---|---|
| Schlafzimmerlicht wurde eingeschaltet | Aufstehen melden |

Je Tag zählt die **erste** oder die **letzte** Meldung im Zeitfenster. Meldungen, die weniger als 10 Minuten auseinanderliegen, zählen als eine. Ein Bewegungsmelder, der dauernd meldet, ist deshalb kein Problem.

> 💡 Je verlässlicher die Meldung, desto besser die Vorhersage. Gut geeignet sind Türschloss, Lichtschalter oder Bewegungsmelder.

[↑ Zum Inhalt](#inhalt)

## 5. So lernt die App

- **Vorhersage:** Die App nimmt die letzten 4 gleichen Wochentage, also z. B. die letzten 4 Montage, und bildet den Median. Ein einzelner Ausreißer verschiebt ihn kaum.
- **Ähnliche Wochentage:** Liegt die übliche Uhrzeit anderer Wochentage im selben Toleranzfenster, zählen deren Tage mit halbem Gewicht mit, z. B. Di bis Fr für den Montag. Ein einzelner untypischer Tag fällt dann weniger ins Gewicht. In der Wochentabelle steht dann z. B. „mit Di, Mi“. Wochentage mit eigener Zeit, etwa das Wochenende, bleiben getrennt. Abschalten lässt sich das unter „Erweitert“ ([Kapitel 6](#6-einstellungen-je-ereignis)).
- **Sicherheit:** Anteil dieser Tage, an denen das Ereignis innerhalb von ±30 Minuten um die erwartete Uhrzeit passiert ist. Tage ohne das Ereignis (z. B. Homeoffice bei „Ankunft“) zählen dagegen.
- **Lernphase:** Ein Wochentag braucht 3 Treffer für eine eigene Vorhersage. Bis dahin nutzt die App alle Werktage (Mo–Fr) bzw. das Wochenende gemeinsam und zeigt „Vorläufig“, mit halber Sicherheit. Nach etwa 3 Wochen hat jeder Wochentag seine eigene Vorhersage.
- **Kein regelmäßiges Muster:** Passiert ein Ereignis an einem Wochentag nie oder selten, sagt die App für ihn nichts voraus.
- **Tagesgrenze:** Für die Statistik beginnt ein Tag um 4:00 Uhr. 0:30 Uhr gehört also noch zum Vorabend.
- **Nächstes Vorkommen:** Die Auslöser schauen immer auf das nächste erwartete Vorkommen. Ist das Ereignis heute erledigt oder ausgeblieben, gilt sofort die Vorhersage für morgen. Ein Vorlauf klappt deshalb auch über Mitternacht und 4:00 hinweg.

### Ruhezeit (nur bei Zustand)

Schließt du die Tür nachts auch von innen ab, schalte beim Ereignis „Ankunft“ **„Aus“ in der Ruhezeit zählt nicht als Pause** ein und stelle die Ruhezeit ein (Standard 22:00–06:00).

- Abschließen in der Ruhezeit gilt dann als Nachtruhe. Das Aufsperren am Morgen ist keine Ankunft.
- Kommst du in der Ruhezeit heim und schließt gleich von innen ab, zählt das als Ankunft.
- Gehst du früh aus dem Haus, z. B. um 5:30, zeigt die App zunächst „Nachtruhe“. Hält „aus“ bis 3 Stunden nach Ende der Ruhezeit an, zählt es rückwirkend als Weggehen.

[↑ Zum Inhalt](#inhalt)

## 6. Einstellungen je Ereignis

Auf der Einstellungsseite der App ein Ereignis antippen, nach unten zu **Einstellungen** gehen, die Werte ändern und **Speichern**. Änderungen wirken auch rückwirkend: Die App bewertet alle gespeicherten Meldungen neu.

**Für alle Ereignisse**

- **Prognose an diesen Tagen** (Standard: alle Tage): Knöpfe Mo bis So. An abgewählten Tagen gibt es keine Vorhersage und keine Auslöser, gelernt wird trotzdem. Mindestens ein Tag muss gewählt sein.
- **Mindestsicherheit für Auslöser** (50 %): Darunter löst der Auslöser „vor / nach der erwarteten Uhrzeit“ nicht aus.

**Nur bei Zustand an/aus**

- **Bestätigungszeit** (5 min): So lange muss „an“ anhalten.
- **Mindestpause** (2 h): So lange muss vorher „aus“ gewesen sein.

**Nur bei Zeitpunkt**

- **Zeitfenster von / bis** (je nach Vorlage): Nur Meldungen darin zählen. 4:00 bis 4:00 ist der ganze Tag.
- **Welche Meldung zählt** (erste oder letzte): erste z. B. für Aufstehen, letzte für Schlafengehen.

### Erweitert

Seltener gebrauchte Felder sind eingeklappt. Neben „Erweitert“ siehst du „Standard“ oder „angepasst (n)“, und ein Knopf setzt sie auf die Werte der Vorlage zurück.

- **Anzahl gleicher Wochentage** (4): 3 bis 8, siehe [Kapitel 5](#5-so-lernt-die-app).
- **Mindestanzahl Treffer** (3): ab wann ein Wochentag eine eigene Vorhersage bekommt.
- **Toleranzfenster** (30 min): ± um die erwartete Uhrzeit. So lange gilt ein „vor“-Auslöser noch als rechtzeitig.
- **Ähnliche Wochentage einbeziehen** (an): siehe [Kapitel 5](#5-so-lernt-die-app).

Nur bei Zustand:

- **„Aus“ in der Ruhezeit zählt nicht als Pause** (aus) und **Ruhezeit von / bis** (22:00 / 06:00): siehe [Kapitel 5](#5-so-lernt-die-app).
- **Lange „aus“ ist Urlaub für alle Ereignisse** (bei Ankunft an) und **Urlaub ab** (36 h): siehe [Kapitel 9](#9-urlaub-freie-tage-und-ausnahmen).

[↑ Zum Inhalt](#inhalt)

## 7. Flow-Karten

Bei allen Karten mit „…“ wählst du das Ereignis aus der Liste.

### Wenn …

- **…: … Minuten vor / nach der erwarteten Uhrzeit, nur wenn noch nicht passiert / immer:**
  - Löst einmal je Vorkommen in diesem Abstand zur erwarteten Uhrzeit aus, 0 bis 1440 Minuten, auch über Mitternacht und 4:00 hinweg.
  - **vor + nur wenn noch nicht passiert:** der Vorlauf, z. B. Vorheizen. Bei Zustand-Ereignissen nur, solange der Zustand „aus“ ist. Warst du zu dem Zeitpunkt noch zuhause und gehst später, löst die Karte beim Weggehen aus.
  - **nach + nur wenn noch nicht passiert:** „ist bis dahin nicht passiert“, z. B. Vorheizen beenden, wenn du 45 Minuten nach der üblichen Zeit noch nicht da bist.
  - **nach + immer:** X Minuten nach der erwarteten Uhrzeit, egal ob das Ereignis passiert ist.
  - Unter der Mindestsicherheit des Ereignisses, bei Pause, Urlaub, „heute aussetzen“ oder an einem Ausnahmetag ohne Auslöser löst sie nicht aus.
  - Verpasste Zeitpunkte (z. B. nach einem Neustart) holt sie nach: „vor“ bis zum Ende der Toleranz, „nach“ höchstens 60 Minuten zu spät.
  - Tags: Erwartete Uhrzeit, Sicherheit, typische Abweichung, schon passiert (ja/nein).
- **… erkannt:** Die App hat das Ereignis gezählt. Tags: Uhrzeit, Abweichung von der Vorhersage in Minuten.
- **Zustand für … gemeldet:** löst bei jeder Meldung „an“ oder „aus“ aus, sofort und auch dann, wenn sich der Zustand nicht geändert hat. Anders als „… erkannt“ also auch beim Weggehen. Tags: Zustand (an/aus), „Zustand ist an“ (ja/nein), Uhrzeit. Nur für Ereignisse mit Zustand.
- **Neue Vorhersage für …:** wenn sich die Vorhersage für das nächste Vorkommen ändert: um 4:00 Uhr, bei neuen Daten und direkt nachdem das Ereignis heute erledigt oder ausgeblieben ist (dann für morgen).
- **Urlaub automatisch erkannt** (ab Version 2.1.0): wenn eine Ankunft länger „aus“ ist als unter „Urlaub ab“ eingestellt und deshalb alle Vorhersagen ruhen. Löst nicht bei einer Pause per Flow oder Schalter aus. Tag: „Seit“, der Beginn der Abwesenheit.
- **Urlaub beendet** (ab Version 2.1.0): wenn der erkannte Urlaub nach der bestätigten Ankunft vorbei ist. Tag: „Seit“.

### Und …

- **… wird (nicht) in den nächsten … Minuten erwartet:** erfüllt, solange das nächste Vorkommen noch nicht passiert ist und höchstens so viele Minuten entfernt ist, auch über 4:00 hinweg.
- **… ist heute (noch nicht) passiert**
- **Sicherheit für … ist mindestens / unter … %:** Sicherheit des nächsten Vorkommens, derselbe Wert wie im Tag „Sicherheit“.
- **Vorhersagen sind (nicht) pausiert:** pausiert per Flow oder wegen Urlaub.
- **Heute ist (kein) Ausnahmetag**
- **Tage werden (nicht) wie … behandelt** (ab Version 2.1.0): wahr, solange „Ab heute bis auf Weiteres wie … behandeln“ mit diesem Wochentag läuft. „Heute wie … behandeln“ für einen einzelnen Tag zählt nicht.

### Dann …

- **… melden** (für Zeitpunkte)
- **Zustand für … melden: an / aus** (für Zustände)
- **Vorhersage für … heute aussetzen:** keine Auslöser für das nächste Vorkommen, der Tag wird nicht gelernt. Ist das Ereignis heute schon passiert, gilt es für morgen.
- **Heute wie … behandeln:** für Feiertage, gilt für alle Ereignisse. Zwischen 0:00 und 4:00 Uhr gilt es für den neuen Kalendertag. Mit dem echten Wochentag wieder aufheben.
- **Heute markieren als …:** Ausnahmetag mit weiterlaufenden Auslösern, Ausnahmetag ohne weitere Auslöser oder normaler Tag ([Kapitel 9](#9-urlaub-freie-tage-und-ausnahmen)). Zwischen 0:00 und 4:00 Uhr gilt es für den neuen Kalendertag.
- **Alle Vorhersagen für … Tage pausieren:** ab heute, z. B. vor einem Urlaub. Nach mehr als 90 Tagen Pause beginnt das Lernen von vorn, weil die App Meldungen nur 90 Tage aufhebt.
- **Alle Vorhersagen pausieren bis zur Fortsetzung** (ab Version 2.1.0): ab heute, ohne Enddatum, bis „Pause beenden“.
- **Ab heute bis auf Weiteres wie … behandeln** (ab Version 2.1.0): Jeder Tag gilt für alle Ereignisse als der gewählte Wochentag, z. B. für freie Tage zu Hause ([Kapitel 9](#9-urlaub-freie-tage-und-ausnahmen)).
- **Normale Wochentage wiederherstellen** (ab Version 2.1.0): beendet „bis auf Weiteres wie …“ und hebt auch „Heute wie … behandeln“ auf.
- **Pause beenden:** beendet die Pause und hebt „heute aussetzen“ für alle Ereignisse auf.

### Tags für jeden Flow

Für jedes Ereignis gibt es drei globale Tags: „Ankunft: erwartete Uhrzeit“, „Ankunft: Sicherheit“ und „Ankunft: nächster Tag“ (Wochentag), jeweils mit dem Namen des Ereignisses. Sie gelten für das **nächste** Vorkommen, nach dem Aufstehen also schon für morgen. Du kannst sie in jedem Flow nutzen, z. B. in einer Benachrichtigung.

[↑ Zum Inhalt](#inhalt)

## 8. Beispiele

### Vorheizen vor der Ankunft

Lege eine Logik-Variable **Vorheizen** (ja/nein) an und diese Flows:

| Wenn … | Dann … |
|---|---|
| Ankunft: **120** Minuten **vor** der erwarteten Uhrzeit, nur wenn noch nicht passiert | Vorheizen = ja |
| Ankunft: **45** Minuten **nach** der erwarteten Uhrzeit, nur wenn noch nicht passiert | Vorheizen = nein |
| Wohnungstür wurde aufgesperrt | Vorheizen = nein |

In deinen Heiz-Flows behandelst du „Vorheizen = ja“ wie „jemand ist da“. Kommst du heim, übernimmt die normale Anwesenheit.

### Weitere Ideen

- *Aufstehen: 120 Minuten vor der erwarteten Uhrzeit* → Fußbodenheizung im Bad an (bei Aufstehen um 5:00 also um 3:00).
- *Aufstehen: 60 Minuten nach der erwarteten Uhrzeit, immer* → Bad-Heizung zurück.
- *Schlafengehen: 15 Minuten vor der erwarteten Uhrzeit* → Licht im Wohnzimmer dimmen.
- *Ankunft: 30 Minuten nach der erwarteten Uhrzeit, nur wenn noch nicht passiert* → Benachrichtigung „Heute später?“.

> 💡 Beobachte die App am Anfang ein paar Wochen nur. Auf der Einstellungsseite siehst du, wie gut die Vorhersage zu deinen Gewohnheiten passt.

[↑ Zum Inhalt](#inhalt)

## 9. Urlaub, freie Tage und Ausnahmen

**Was passt zu deiner Lage?**

| Lage | Dafür nimmst du |
|---|---|
| Du bist verreist | nichts, mit einem Ereignis „Ankunft“ erkennt die App es selbst, oder den Schalter **Urlaub** |
| Du hast frei und bist zu Hause | den Schalter **Frei zu Hause** |
| Heute ist ein Feiertag | **Heute wie Sonntag behandeln** |
| Ein Ereignis passt heute nicht, z. B. Homeoffice | **Vorhersage für … heute aussetzen** |
| Der ganze Tag ist anders, z. B. jemand ist krank | **Ausnahmetag** |
| Ein Ereignis gibt es nur an bestimmten Wochentagen | **Prognose an diesen Tagen** |

### Urlaub

**Automatisch:** Bei Ereignissen mit „Lange „aus“ ist Urlaub für alle Ereignisse“ (Vorlage Ankunft) erkennt die App Urlaub selbst, sobald der Zustand länger als 36 Stunden „aus“ ist. Dann ruhen alle Vorhersagen, und diese Tage werden bei keinem Ereignis gelernt. Mit der nächsten Ankunft ist der Urlaub vorbei.

**Selbst pausieren:** Willst du gleich ab der Abreise Ruhe, gibt es drei Wege. Pausierte Tage lösen nichts aus und werden normalerweise nicht gelernt.

- Schalter **Urlaub** einschalten (ab Version 2.1.0, siehe unten)
- Karte **Alle Vorhersagen pausieren bis zur Fortsetzung** (ab Version 2.1.0), beendet mit **Pause beenden**
- Karte **Alle Vorhersagen für … Tage pausieren**, endet von selbst

### Freie Tage zu Hause

Ab Version 2.1.0 macht **Ab heute bis auf Weiteres wie Samstag behandeln** jeden Tag zum Samstag, ohne täglichen Flow. Das gilt für alle Ereignisse, und die Auslöser laufen mit den Samstagszeiten weiter. **Normale Wochentage wiederherstellen** beendet es. Einfacher geht es mit dem Schalter **Frei zu Hause**.

Hast du bei einem Ereignis den Samstag unter „Prognose an diesen Tagen“ abgewählt, löst es in dieser Zeit nichts aus.

### Zwei Schalter: „Urlaub“ und „Frei zu Hause“ (ab Version 2.1.0)

<img src="bilder/device-vacation.png" alt="Gerät Urlaub: Schalter mit Koffer" width="110"> <img src="bilder/device-home.png" alt="Gerät Frei zu Hause: Schalter mit Haus und Tasse" width="110">

Die App bringt zwei Geräte mit, die du wie jeden Schalter antippst, aufs Dashboard legst oder in Flows schaltest. So fügst du sie hinzu: **Geräte → + → Tagesrhythmus**, dann **Schalter Urlaub** oder **Schalter Frei zu Hause**.

- **Urlaub:** an = Pause ohne Enddatum, aus = Pause beenden.
- **Frei zu Hause:** an = jeder Tag wie Samstag, aus = normale Wochentage. Einen anderen Wochentag wählst du in den Einstellungen des Geräts unter **Tage behandeln wie**.

Die Schalter zeigen immer den wirklichen Stand, auch wenn ihn ein Flow geändert hat. Den automatisch erkannten Urlaub zeigt der Schalter „Urlaub“ nicht an, denn der ist keine Pause.

### Modus: Was gilt gerade? (ab Version 2.1.0)

<img src="bilder/mode.png" alt="Bereich Modus: jeder Tag wie Samstag, dazu die zwei Schalter zum Lernen" width="320">

Der Bereich **Modus** in den App-Einstellungen und das Widget „Routinen heute“ zeigen, was gerade gilt und seit wann, z. B. „Jeder Tag wie Samstag seit 12.10.“.

<img src="bilder/widget-mode.png" alt="Widget Routinen heute mit der Zeile Jeder Tag wie Samstag seit 12.10." width="320">

Dort entscheidest du auch, ob die App in dieser Zeit weiterlernt. Beides ist anfangs aus:

- **Tage „bis auf Weiteres wie …“ lernen:** An heißt, die freien Tage zählen für den gewählten Wochentag mit.
- **Pausierte Tage lernen:** An heißt, es löst nichts aus, die Meldungen zählen aber weiter. Lass es aus, wenn du in der Pause verreist bist.

> ⚠️ **Mehr als 90 Tage:** Die App hebt Meldungen 90 Tage auf. Dauert eine Pause länger, beginnt das Lernen danach von vorn. Dasselbe gilt für „bis auf Weiteres wie …“ ohne Lernen. Ab dem 30. Tag nennt dir der Bereich „Modus“ das Datum.

### Feiertage

Löse am Feiertag **Heute wie Sonntag behandeln** aus, z. B. mit einer Kalender-App. Das gilt für alle Ereignisse und nur für heute.

### Ein Ereignis passt nicht

- **Nur heute:** **Vorhersage für … heute aussetzen**, z. B. die Ankunft bei Homeoffice. Der Tag verfälscht dann die Statistik dieses Ereignisses nicht.
- **Feste freie Tage:** Brauchst du z. B. die Ankunft nur unter der Woche, wähle beim Ereignis unter **Prognose an diesen Tagen** nur Mo bis Fr. Am Wochenende löst dann nichts aus, und das nächste Vorkommen am Freitagabend ist Montag. Ein Feiertag mit „Heute wie Sonntag behandeln“ gilt dann ebenfalls als freier Tag.

### Ausnahmetage

<img src="bilder/exceptions.png" alt="Bereich Ausnahmetage mit einem vorgeschlagenen Tag" width="320">

- **Ausnahmetag:** Ist der ganze Tag anders, z. B. weil jemand krank ist, markiere ihn als Ausnahmetag. Er wird dann für **kein** Ereignis gelernt. Das geht in den App-Einstellungen, im Widget „Ausnahmetag“ oder per Flow. Du wählst, ob die Auslöser heute weiterlaufen oder nicht.
- **Auffällige Tage:** Weichen an einem Tag mindestens zwei Ereignisse ab, schlägt die App ihn vor. **Nicht werten** macht ihn nachträglich zum Ausnahmetag, **Ist okay** blendet den Vorschlag aus. Ohne dich passiert nichts.
- **Nachträglich für ein Ereignis:** Unter „Verlauf der letzten 8 Wochen“ nimmst du jeden Tag mit **nicht werten** heraus und holst ihn mit **wieder werten** zurück ([Kapitel 10](#10-einstellungsseite-der-app)).

[↑ Zum Inhalt](#inhalt)

## 10. Einstellungsseite der App

Du öffnest sie unter **Mehr → Apps → Tagesrhythmus → Einstellungen**. Sie hat drei Ebenen: Übersicht, Ereignis und Unterseiten. Die Abbildungen zeigen Beispieldaten.

### Übersicht

<img src="bilder/settings-overview.png" alt="Übersicht mit Ereignissen, Modus, Ausnahmetagen und Protokoll" width="320">

- **Ereignisse:** eine Karte je Ereignis mit erwarteter Uhrzeit, Countdown und Sicherheit, „erledigt“ oder dem Lernfortschritt. Antippen öffnet die Seite des Ereignisses.
- **Modus** und **Ausnahmetage:** siehe [Kapitel 9](#9-urlaub-freie-tage-und-ausnahmen).
- **Protokoll:** schreibt Details ins App-Protokoll, nur zur Fehlersuche. Standard aus.
- **„?“** oben rechts öffnet die **Hilfe** mit elf Kapiteln zum Aufklappen.

### Seite eines Ereignisses

<img src="bilder/settings-event.png" alt="Seite des Ereignisses Ankunft mit nächstem Vorkommen, Woche und Verlauf für Montag" width="320">

- **Nächstes Vorkommen:** Uhrzeit, heute oder morgen, Countdown, Sicherheit und Status
- **Vorhersage je Wochentag:** ein Balken je Tag. Die Höhe zeigt die Sicherheit, darüber steht die erwartete Uhrzeit. Graue Stummel heißen: keine Vorhersage („···“ lernt noch, „–“ kein Muster, „frei“ an abgewählten Tagen).
- **Verlauf für [Wochentag]:** die letzten gleichen Wochentage als Punkte. Der Strich ist die erwartete Uhrzeit, das Feld das Toleranzfenster, ein Ring ein Ausreißer.
- **Einstellungen:** siehe [Kapitel 6](#6-einstellungen-je-ereignis)
- **Gelernte Daten löschen:** löscht Meldungen und Gelerntes, das Ereignis bleibt.
- **Ereignis löschen:** löscht das Ereignis mit allen Daten. Flows mit diesem Ereignis melden danach „Ereignis nicht gefunden“.

### Unterseiten

<img src="bilder/settings-history.png" alt="Verlauf der letzten 8 Wochen im Dunkelmodus, je Tag mit Wertung" width="320">

- **Vorhersage je Wochentag:** Uhrzeit, Sicherheit, Treffer und Hinweis je Wochentag
- **Verlauf der letzten 8 Wochen:** eine Zeile je Tag mit tatsächlicher Uhrzeit, damaliger Vorhersage, Abweichung und Wertung
- **Letzte Meldungen:** die letzten 30 Meldungen mit Uhrzeit

Hell und dunkel folgen deinem Telefon. Auf dem iPhone bleibt im Dunkelmodus unten ein weißer Streifen. Er gehört zur Homey-App.

### Wertung im Verlauf

Für jeden Tag steht, welche Rolle er in der heutigen Vorhersage für seinen Wochentag spielt:

| Wertung | Bedeutung |
|---|---|
| ✓ gewertet | fließt ein und liegt im Toleranzfenster um die Vorhersage |
| ⚠ Ausreißer (gelb) | fließt ein, liegt aber weiter weg. Er verschiebt den Median kaum, senkt aber die Sicherheit. |
| ✗ kein Vorkommen | fließt ein, das Ereignis ist an dem Tag nicht passiert. Senkt die Sicherheit. |
| · zu alt | nicht mehr unter den letzten gleichen Wochentagen |
| ⊘ nicht gewertet (grau) | ausgesetzt, pausiert, Urlaub, Ausnahmetag, „wie anderer Wochentag“ oder von dir herausgenommen |
| · heute | der Tag läuft noch |

Auf der Unterseite „Verlauf der letzten 8 Wochen“ steht bei jedem Tag **nicht werten**. Damit nimmst du ihn ganz aus der Statistik, z. B. einen Tag mit Arzttermin. Stattdessen rückt der nächstältere gleiche Wochentag nach. Mit **wieder werten** holst du ihn zurück; das geht auch für Tage, an denen du „heute aussetzen“ genutzt hast. Pause und Urlaub lassen sich nur über die Pause bzw. die Ankunft beenden, einen Ausnahmetag hebst du auf der Übersicht mit **wieder werten** auf.

### Status eines Ereignisses

- *Wartet auf die erste Meldung*
- *Lernt noch (2 von 3)*
- *Vorläufig: Werktage gemeinsam* bzw. *Wochenende gemeinsam*
- *Vorhersage aktiv*
- *Zu unsicher für Auslöser*
- *Kein regelmäßiges Muster*
- *Heute keine Prognose (freier Tag)*
- *Heute ausgesetzt*, *Pausiert bis einschließlich …*, *Pausiert bis auf Weiteres*, *Urlaub erkannt*, *Ausnahmetag, heute keine Auslöser*, *Heute ausgeblieben*

Gilt heute ein anderer Wochentag, steht dahinter z. B. „· wie Sonntag“.

[↑ Zum Inhalt](#inhalt)

## 11. Widgets fürs Dashboard

Es gibt vier Widgets. Drei davon zeigen nur an, das Widget „Ausnahmetag“ hat Knöpfe.

1. Im Dashboard der Homey-App ein Widget hinzufügen und bei den Apps **Tagesrhythmus** wählen.
2. Eines der Widgets auswählen. Bei „Ereignis“ und „Ereignis-Kachel“ in den Widget-Einstellungen das Ereignis wählen. Ohne Auswahl zeigen sie das erste Ereignis aus den App-Einstellungen.

Die Abbildungen zeigen Beispieldaten.

### Routinen heute

Alle Ereignisse mit erwarteter Uhrzeit, Countdown und Sicherheit. Die Reihenfolge stellst du ein: nach erwarteter Uhrzeit oder wie in den App-Einstellungen.

<img src="bilder/widget-overview.png" alt="Widget Routinen heute mit vier Ereignissen" width="320">

### Ereignis

Ein Ereignis groß, mit Sicherheit in % und der Vorhersage für jeden Wochentag. In der Lernphase zeigt es den Fortschritt.

<img src="bilder/widget-event.png" alt="Widget Ereignis: Ankunft um 17:20 mit Vorhersage für die Woche" width="320">

<img src="bilder/widget-event-learning.png" alt="Widget Ereignis in der Lernphase: 0 von 3 Tagen" width="320">

### Ereignis-Kachel

Ein Ereignis klein.

<img src="bilder/widget-tile.png" alt="Zwei Ereignis-Kacheln: Ankunft und Aufstehen" width="320">

### Ausnahmetag

Zeigt, ob heute ein normaler oder ein Ausnahmetag ist, dazu vorgeschlagene auffällige Tage. Mit den Knöpfen markierst du einen Tag und nimmst es wieder zurück. In den Widget-Einstellungen wählst du, ob die Auslöser am Ausnahmetag weiterlaufen oder für den Rest des Tages stoppen.

<img src="bilder/widget-exception.png" alt="Widget Ausnahmetag mit einem vorgeschlagenen Tag" width="320">

### Was die Anzeigen bedeuten

| Anzeige | Bedeutung |
|---|---|
| **17:20**, „in 2 h 42 min“ | erwartete Uhrzeit heute und die Zeit bis dahin. Ist die Uhrzeit erreicht, steht dort „jetzt fällig“. |
| Balken | Sicherheit. Gelb heißt: unter der Mindestsicherheit, die Auslöser lösen dann nicht aus. |
| grüner Haken mit Uhrzeit | heute schon passiert, darunter die erwartete Uhrzeit und „morgen …“ |
| durchgestrichene Uhrzeit | heute ausgeblieben |
| ● **lernt**, „Montag: 1 von 3 Tagen“ | Lernphase: so viele der nötigen Treffer hat der heutige Wochentag schon |
| „Erste Prognose frühestens Do 1.10.“ | der früheste Tag mit Vorhersage, wenn das Ereignis ab heute jeden Tag passiert |
| grau, „ruht heute“ | Pause oder Urlaub, der Grund steht oben im Widget. Bei „heute ausgesetzt“ steht es direkt beim Ereignis. |
| „Jeder Tag wie Samstag seit 12.10.“ oder „Pause seit …“ | der laufende Modus, oben in „Routinen heute“ (ab Version 2.1.0, [Kapitel 9](#9-urlaub-freie-tage-und-ausnahmen)) |
| „vorläufig“ | die Vorhersage stammt aus den Werktagen bzw. dem Wochenende gemeinsam |
| grau, „Heute keine Prognose (freier Tag) · Mo 17:00“ | der Tag ist beim Ereignis abgewählt, dahinter das nächste Vorkommen. In der Woche steht „frei“. |
| „Wartet auf die erste Meldung“ | für das Ereignis kam noch keine Meldung |

**Symbole:** Tür für Ankunft, Sonne für Aufstehen, Mond für Schlafengehen, Uhr für eigene Ereignisse. Das Symbol richtet sich nach der Vorlage, mit der das Ereignis angelegt wurde.

Die Widgets aktualisieren sich bei jeder Meldung und jede Minute. Hell und dunkel folgen dem Dashboard.

[↑ Zum Inhalt](#inhalt)

## 12. Umzug von der alten App

Seit Version 2.0 ist Tagesrhythmus eine neue App im App Store. Die alte App heißt jetzt **„Tagesrhythmus Legacy“** und hat ein graues Symbol. Sie arbeitet weiter, bis du umgestellt hast, wird aber nicht mehr weiterentwickelt. Alt und neu dürfen gleichzeitig laufen.

**Das übernimmt die neue App von selbst:** Ereignisse mit allen Einstellungen, alles Gelernte, Ausnahmetage, Feiertage und Pausen.

**Das geht nicht automatisch:** Flows und Widgets stellst du von Hand um, denn Homey lässt Apps beides nicht ändern.

### So ziehst du um

1. **Alte App aktualisieren.** Sie braucht mindestens Version 1.2.2, sonst kann sie ihre Daten nicht weitergeben.
2. **Neue App installieren** und ihre Einstellungen öffnen. Hat sie noch keine eigenen Ereignisse, holt sie beim ersten Start alles aus der alten App. Oben erscheint der Bereich **„Umzug von der alten App“** mit dem Datum der Übernahme.
3. **Flows umstellen:** In jedem Flow die Karten der alten App durch die gleichnamigen Karten der neuen App ersetzen, auch die Tags. Für die alten Karten „… in … Minuten erwartet“ und „… ist ausgeblieben“ nimmst du die Karte „… Minuten vor / nach der erwarteten Uhrzeit, nur wenn noch nicht passiert“.
4. **Widgets tauschen:** Auf dem Dashboard die Widgets der neuen App hinzufügen und die alten löschen.
5. **Neuesten Stand holen:** Solange deine Flows noch an die alte App melden, lernt nur sie weiter. Tippe nach dem Umstellen einmal auf **Erneut übernehmen**. Das ersetzt alle Ereignisse der neuen App durch die der alten. Einen laufenden Modus „bis auf Weiteres wie …“, eine Pause ohne Ende und deine Wahl zum Lernen behält die neue App (ab Version 2.1.0).
6. **Alte App entfernen.**

<img src="bilder/move.png" alt="Bereich Umzug von der alten App in den App-Einstellungen" width="320">

> ⚠️ Hast du in der neuen App schon eigene Ereignisse angelegt, übernimmt sie nichts von selbst. Tippe dann auf **Daten übernehmen**. Deine neuen Ereignisse werden dabei ersetzt.

### Wenn du bei der alten App bleibst

Die alte App (Version 1.2.3) lernt und rechnet genauso, der größte Teil dieser Anleitung gilt also auch für sie. Das gibt es nur in der neuen App:

- alles mit dem Zusatz „ab Version 2.1.0“: die Schalter „Urlaub“ und „Frei zu Hause“, Pause ohne Ende, „bis auf Weiteres wie …“ und die Auslöser zum Urlaub
- **Fehlerkorrekturen aus 2.0.3:** In der alten App kann „Vorhersage für … heute aussetzen“ in der Lernphase oder beim zweiten Aufruf zusätzlich den nächsten Tag treffen. Nach einer späten Ankunft bleibt dort außerdem „Heute ausgeblieben“ stehen.

[↑ Zum Inhalt](#inhalt)

## 13. Häufige Fragen

Tippe auf eine Frage, um die Antwort zu sehen.

<details>
<summary><b>Nach ein paar Tagen gibt es noch keine Vorhersage</b></summary>

Für Werktage gemeinsam braucht die App 3 Treffer, für jeden einzelnen Wochentag etwa 3 Wochen. Prüfe unter „Letzte Meldungen“, ob die Meldungen ankommen.

</details>

<details>
<summary><b>In der Karte steht „Noch kein Ereignis“</b></summary>

Lege zuerst in den Einstellungen der App ein Ereignis an.

</details>

<details>
<summary><b>Bei „Zustand melden“ fehlt mein Ereignis</b></summary>

Es ist als Zeitpunkt angelegt. Nimm „… melden“ oder lege ein Ereignis mit Zustand an/aus an.

</details>

<details>
<summary><b>Morgens wird eine Ankunft erkannt, obwohl ich nur aufgesperrt habe</b></summary>

Die Tür wird nachts abgeschlossen. Schalte beim Ereignis die Ruhezeit ein ([Kapitel 5](#5-so-lernt-die-app)).

</details>

<details>
<summary><b>Nach dem Aufstehen zeigt der Tag „erwartete Uhrzeit“ schon die Zeit für morgen</b></summary>

Das ist gewollt: Die Tags gelten für das nächste Vorkommen. Ob es heute schon passiert ist, prüfst du mit „… ist heute schon passiert“.

</details>

<details>
<summary><b>„… vor der erwarteten Uhrzeit“ löst nicht aus</b></summary>

- Das Ereignis ist heute schon passiert, oder der Zustand war zu dem Zeitpunkt „an“. Dann löst die Karte aus, sobald er auf „aus“ wechselt.
- Die Sicherheit liegt unter der Mindestsicherheit (Status „Zu unsicher für Auslöser“).
- Es ist pausiert, Urlaub, ein Ausnahmetag ohne Auslöser, das Ereignis ist heute ausgesetzt, oder der Tag ist unter „Prognose an diesen Tagen“ abgewählt. Was gerade gilt, zeigt der Bereich „Modus“ (ab Version 2.1.0).

</details>

<details>
<summary><b>Der Schalter „Urlaub“ ist aus, obwohl die App Urlaub erkannt hat</b></summary>

Das ist gewollt. Der Schalter zeigt nur eine Pause, die du selbst gestartet hast. Den erkannten Urlaub siehst du im Widget und in den App-Einstellungen, und mit „Urlaub automatisch erkannt“ kannst du einen Flow starten (ab Version 2.1.0).

</details>

<details>
<summary><b>Das Widget „Ereignis“ zeigt ein anderes Ereignis als gewünscht</b></summary>

In den Widget-Einstellungen das Ereignis auswählen. Ohne Auswahl zeigt es das erste Ereignis aus den App-Einstellungen.

</details>

<details>
<summary><b>Im Widget steht „Ereignis nicht gefunden“</b></summary>

Das Ereignis wurde gelöscht. Wähle in den Widget-Einstellungen ein anderes.

</details>

<details>
<summary><b>Die erste Prognose kommt später als im Widget angegeben</b></summary>

Das Widget nennt den frühesten Tag, wenn das Ereignis ab heute jeden Tag passiert. Tage ohne Meldung, Pausen oder Urlaub schieben ihn nach hinten.

</details>

<details>
<summary><b>Ich habe ein Ereignis umbenannt, die Karte zeigt noch den alten Namen</b></summary>

Die Karte funktioniert weiter. Wähl das Ereignis neu aus, damit der neue Name erscheint.

</details>

<details>
<summary><b>Ein einzelner Tag passt gar nicht (Ausreißer)</b></summary>

Im Verlauf ist er gelb markiert. Er verschiebt den Median kaum, senkt aber die Sicherheit. War der Tag eine Ausnahme, nimm ihn mit „nicht werten“ heraus.

</details>

<details>
<summary><b>Ich möchte auch beim Weggehen einen Flow starten</b></summary>

Nimm den Auslöser „Zustand für … gemeldet“ und prüfe im Flow den Tag „Zustand ist an“. „… erkannt“ löst nur bei der Ankunft aus.

</details>

<details>
<summary><b>„Bitte aktualisiere zuerst die alte App auf Version 1.2.2 oder neuer.“</b></summary>

Die alte App ist zu alt für den Umzug. Aktualisiere sie in der Homey-App und öffne die Einstellungen der neuen App noch einmal.

</details>

<details>
<summary><b>„Die alte App antwortet nicht. Läuft sie?“</b></summary>

Die alte App ist installiert, aber angehalten oder startet gerade. Starte sie und tippe auf „Daten übernehmen“.

</details>

<details>
<summary><b>„Die alte App hat keine Ereignisse, es gibt nichts zu übernehmen.“</b></summary>

In der alten App ist kein Ereignis angelegt. Lege deine Ereignisse direkt in der neuen App an ([Kapitel 3](#3-ereignis-anlegen)).

</details>

<details>
<summary><b>Was passiert bei der Zeitumstellung?</b></summary>

Nichts Besonderes. Die App rechnet in Ortszeit, 17:00 bleibt 17:00.

</details>

<details>
<summary><b>Welche Daten speichert die App?</b></summary>

Die Zeitpunkte deiner Meldungen der letzten 90 Tage und deine Ausnahmen, lokal auf dem Homey. Die App schickt nichts in eine Cloud.

</details>

### Hilfe bekommen

Frag im Homey-Forum: [deutsch](https://community.homey.app/t/161783) oder [englisch](https://community.homey.app/t/161782).

Bei einem Fehler hilft ein Diagnosebericht:

1. In den App-Einstellungen ganz unten **Protokoll einschalten** und warten, bis der Fehler wieder auftritt.
2. In der Homey-App **Mehr → Apps → Tagesrhythmus** öffnen und einen **Diagnosebericht** senden.
3. Die angezeigte Protokoll-ID im Forum posten.

[↑ Zum Inhalt](#inhalt)

## 14. Neu in den letzten Versionen

- **2.1.0** (Testversion): Urlaub und freie Tage ohne täglichen Flow, mit Pause ohne Ende, „Ab heute bis auf Weiteres wie …“ und den Schaltern „Urlaub“ und „Frei zu Hause“. Neue Auslöser „Urlaub automatisch erkannt“ und „Urlaub beendet“. Einstellungen und Widget zeigen den Modus und seit wann er gilt ([Kapitel 9](#9-urlaub-freie-tage-und-ausnahmen)).
- **2.0.3:** „Vorhersage für … heute aussetzen“ trifft immer den richtigen Tag. „Daten übernehmen“ löscht deine Ereignisse nicht mehr, wenn die alte App keine hat. Nach einer späten Ankunft stimmt der Status wieder.
- **2.0.1:** „Alle Vorhersagen für … Tage pausieren“ nimmt mehr als 60 Tage an.
- **2.0.0:** Neue App im App Store mit Umzug von der alten ([Kapitel 12](#12-umzug-von-der-alten-app)).

[↑ Zum Inhalt](#inhalt)

[‹ Alle Anleitungen](../README.md)
