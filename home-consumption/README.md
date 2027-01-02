<!-- Diese Seite wird automatisch übernommen, bitte nicht hier ändern. -->

[‹ Alle Anleitungen](../README.md)

# Zählerportal für Homey – Anleitung

🌐 **Deutsch** · [English](README.en.md)

<img src="bilder/large.png" alt="Hand am Thermostat eines Heizkörpers, auf der Fensterbank steht Wasser" width="500">

**Version 0.6.0** (Testversion) · Stand Januar 2027 · [Testversion installieren](https://homey.app/a/com.andresensoft.meterportal/test/) · [Fragen im Forum](https://community.homey.app/t/164322)

**Zählerportal** zeigt dir in Homey, was deine Wohnung im Monat an **Heizung, Warmwasser und Kaltwasser** verbraucht, und vergleicht es mit dem Vorjahr. Die App holt die Werte einmal im Monat aus dem Onlineportal deines Messdienstes. Das geht mit **PROHKA-Portalen**, mit dem **uVI-Portal von BFW** und mit dem **Mieterportal von Techem**. Sieben weitere Portale kannst du ausprobieren, siehe [Kapitel 1](#1-voraussetzungen).

> ℹ️ **Hinweis:** Die App ist inoffiziell und stammt von keinem der genannten Messdienste und Portale. Sie zeigt nur an, was im Portal steht. Für die Abrechnung gelten allein die Zahlen deines Messdienstes.

## Inhalt

1. [Voraussetzungen](#1-voraussetzungen)
2. [Installation](#2-installation)
3. [Zugangsdaten eintragen](#3-zugangsdaten-eintragen)
4. [Geräte hinzufügen](#4-geräte-hinzufügen)
5. [Was die Geräte anzeigen](#5-was-die-geräte-anzeigen)
6. [Werte ansehen](#6-werte-ansehen)
7. [Widget fürs Dashboard](#7-widget-fürs-dashboard)
8. [Wann die App abruft](#8-wann-die-app-abruft)
9. [Unplausible Werte](#9-unplausible-werte)
10. [Datenschutz](#10-datenschutz)
11. [Häufige Fragen und Fehler](#11-häufige-fragen-und-fehler)
12. [Diagnose und Hilfe](#12-diagnose-und-hilfe)
13. [Neu in den letzten Versionen](#13-neu-in-den-letzten-versionen)

**Schnelle Hilfe:** [Zugangsdaten eintragen](#3-zugangsdaten-eintragen) · [Geräte hinzufügen](#4-geräte-hinzufügen) · [Unplausible Werte](#9-unplausible-werte) · [Fehler beim Abruf](#11-häufige-fragen-und-fehler) · [Hilfe](#12-diagnose-und-hilfe)

Bilder kannst du antippen, um sie größer zu sehen.

## 1. Voraussetzungen

- **Homey Pro** mit Homey 12.4.5 oder neuer
- Ein Zugang zum **Portal deines Messdienstes**, siehe Listen unten. Seine Adresse steht in der Nachricht, mit der dich der Messdienst über neue Verbrauchswerte informiert.
- Die **E-Mail-Adresse** und der **Code** oder das **Passwort**, mit denen du dich dort im Browser anmeldest

**Diese Portale gehen:**

- **PROHKA:** Die Adresse endet auf **prohka-cloud.de**.
- **BFW** (uVI-Portal): **www.bfwka.de**, ohne Kaltwasser
- **Techem** (Mieterportal): **mieter.techem.de**

**Zum Ausprobieren:** Diese Portale sind eingebaut, aber noch niemand hat sie mit einem echten Zugang bestätigt.

- **ista EcoTrend:** **ecotrend.ista.de**, ohne Zwei-Faktor-Anmeldung
- **KALO:** **meine.kalo.de**
- **Minol:** **webservices.minol.com**
- **BRUNATA München** (BRUdirekt): **nutzerportal.brunata-muenchen.de**. Kaltwasser ist dort das gesamte Wasser, das Warmwasser zählt mit.
- **Aareon**, Portal vieler Vermieter: Die Adresse endet auf **aareon.com**, bei der LEG ist es **portal.leg-wohnen.de**. Hat dein Vermieter eine andere Adresse, schreib sie ins Forum.
- **araApp:** **ara-app.de**
- **Portal24** von Immoware24: **www.portal24.com**

Du hast eins davon? Dann probier es aus und schreib ins [Forum](https://community.homey.app/t/164322), ob es klappt. Klappt es nicht, hilft die Diagnose ([Kapitel 12](#12-diagnose-und-hilfe)).

> 💡 Melde dich zuerst einmal im Browser am Portal an. Klappt es dort und siehst du deine Werte, hat auch die App alles, was sie braucht.

> ⚠️ Die App meldet sich einmal im Monat automatisch mit deinem Zugang an. Prüfe bitte selbst in den Nutzungsbedingungen deines Portals, ob das erlaubt ist.

Dein Messdienst hat ein ganz anderes Portal? Weitere Anbieter können dazukommen, wenn jemand mit passenden Daten hilft. Schreib dazu gern ins [Forum](https://community.homey.app/t/164322).

[↑ Zum Inhalt](#inhalt)

## 2. Installation

Die App ist noch eine Testversion und nicht im App Store zu finden.

1. Diesen Link öffnen: https://homey.app/a/com.andresensoft.meterportal/test/
2. **Installieren** tippen und deinen Homey auswählen.

Ist die App schon installiert, aktualisiert sie sich über denselben Link auf die neueste Testversion.

Die App erkennst du an diesem Symbol:

<img src="bilder/icon-app.png" alt="App-Symbol von Zählerportal: Dach mit Balken auf Blau" width="72">

Die App gibt es auf Deutsch und Englisch. Auf Englisch heißt sie „Home Consumption“.

[↑ Zum Inhalt](#inhalt)

## 3. Zugangsdaten eintragen

1. In der Homey-App **Mehr → Apps → Zählerportal → Einstellungen** öffnen.
2. Unter **Zugang zum Portal** den Link, die E-Mail-Adresse und den Code oder das Passwort eintragen.
3. **Speichern** tippen.
4. **Jetzt abrufen** tippen. Der Knopf erscheint nach dem Speichern weiter oben. Nach kurzer Zeit stehen dort deine Werte. Bei BFW liest die App beim ersten Mal bis zu zwölf PDFs, das kann etwas dauern.

<img src="bilder/settings-access.png" alt="Zugang zum Portal: Link, E-Mail-Adresse, Code oder Passwort und Tag des Abrufs" width="320">

- **Link zum Portal:** Es reicht die Startseite, so wie sie in der Nachricht des Messdienstes steht. Die App sucht deine Wohnung nach der Anmeldung selbst. Die Adressen stehen in [Kapitel 1](#1-voraussetzungen), davor gehört **https://**.
- **Code oder Passwort:** Es wird nach dem Speichern nicht mehr angezeigt. Willst du nur etwas anderes ändern, lass das Feld leer, dann bleibt der alte Eintrag.
- **Abruf am Tag des Monats:** siehe [Kapitel 8](#8-wann-die-app-abruft).

> ⚠️ Code und Passwort bleiben auf deinem Homey und gehen nur an das Portal. Poste sie nie im Forum.

> 💡 Ganz oben in den Einstellungen öffnet der Knopf **Anleitung** diese Seite.

[↑ Zum Inhalt](#inhalt)

## 4. Geräte hinzufügen

Erst wenn der erste Abruf geklappt hat, kennt die App deine Verbrauchsarten. Danach:

1. In der Homey-App auf **Geräte → + → Zählerportal** tippen.
2. Die gewünschten Geräte auswählen und hinzufügen.

| Symbol | Gerät |
|---|---|
| <img src="bilder/device-heating.png" alt="Symbol Heizung: Heizkörper" width="48"> | **Heizung** |
| <img src="bilder/device-hot-water.png" alt="Symbol Warmwasser: Tropfen mit Dampf" width="48"> | **Warmwasser** |
| <img src="bilder/device-cold-water.png" alt="Symbol Kaltwasser: Tropfen mit Schneeflocke" width="48"> | **Kaltwasser** |

Kaltwasser gibt es nur, wenn es im Portal steht. Bei BFW fehlt es bisher.

Geräte sind nicht Pflicht. Die Einstellungsseite und das Widget funktionieren auch ohne sie.

[↑ Zum Inhalt](#inhalt)

## 5. Was die Geräte anzeigen

| Wert | Bedeutung |
|---|---|
| **Letzter Monat** | Verbrauch im letzten vollständigen Monat |
| **Monat** | welcher Monat das ist, z. B. „November 2026“ |
| **Jahr bisher** | Summe von Januar bis zu diesem Monat |
| **Jahr zum Vorjahr** | Änderung gegenüber denselben Monaten des Vorjahrs in Prozent. Minus heißt: weniger verbraucht. |

Heizung und Warmwasser stehen in **kWh**, Kaltwasser in **m³**, so wie im Portal. Bei BFW sind es kWh-Äquivalente, die der Messdienst aus den Heizkostenverteilern berechnet.

- **Nur einmal im Monat neu:** Das Portal liefert Monatswerte, keine aktuellen Zählerstände.
- **Nicht in Homey Energie:** Die Geräte erscheinen dort absichtlich nicht. Ein Wert im Monat passt nicht zu den Tageswerten in Homey Energie.
- **Verlauf:** Homey zeichnet die Werte in **Insights** auf.
- **Keine Flow-Karten:** Eigene Karten hat die App nicht.

[↑ Zum Inhalt](#inhalt)

## 6. Werte ansehen

Unter **Mehr → Apps → Zählerportal → Einstellungen** siehst du für jede Verbrauchsart ein Diagramm mit zwölf Monaten. Die Abbildungen zeigen erfundene Werte.

<img src="bilder/settings-values.png" alt="Einstellungsseite: Heizung mit letztem Monat, Jahr bisher und Diagramm" width="320">

- **Links** steht der letzte vollständige Monat, **rechts** die Summe des Jahres bis dahin. Darunter siehst du den Unterschied zum gleichen Zeitraum im Vorjahr. Grün heißt weniger, Gelb mehr.
- **Diagramm:** Blau ist das laufende Jahr, Grau das Vorjahr. Ein heller Balken ist der laufende Monat, der noch nicht mitzählt.
- **Einen Monat antippen** zeigt beide Werte unter dem Diagramm.
- **Stand im Portal** ist das Datum der letzten Ablesung, bei allen Portalen außer PROHKA das Ende des letzten Monats, für den es Werte gibt.
- **Alle Monate** klappt eine Tabelle mit beiden Jahren auf.

<img src="bilder/settings-months.png" alt="Tabelle Alle Monate mit zwei Jahren" width="320">

[↑ Zum Inhalt](#inhalt)

## 7. Widget fürs Dashboard

Das Widget **Verbrauch nach Monaten** zeigt eine Verbrauchsart mit Diagramm und Vorjahresvergleich.

1. Im Dashboard der Homey-App ein Widget hinzufügen und **Zählerportal** wählen.
2. In den Widget-Einstellungen unter **Verbrauch** Heizung, Warmwasser oder Kaltwasser wählen.

Für alle drei legst du das Widget dreimal an.

<img src="bilder/widget.png" alt="Widget Heizung mit angetipptem Oktober" width="320">

Tippe auf einen Monat, um seine Werte zu sehen. Im Bild ist es der Oktober.

[↑ Zum Inhalt](#inhalt)

## 8. Wann die App abruft

Die App ruft **einmal im Monat** von selbst ab, am eingestellten Tag ab 6 Uhr. War Homey da gerade aus, holt sie es später nach. Voreingestellt ist der **20.**, möglich ist der 1. bis 28.

> 💡 Wähle einen Tag, an dem die neuen Werte schon im Portal stehen, also ein paar Tage nach der Nachricht deines Messdienstes.

- **Klappt ein Abruf nicht,** versucht es die App am nächsten Tag wieder, höchstens dreimal im Monat.
- **Fehlt der letzte Monat noch,** sieht die App alle drei Tage wieder nach, höchstens dreimal im Monat. Nur bei PROHKA geht das nicht.
- **Lehnt das Portal die Anmeldung ab,** versucht sie es erst wieder, wenn du die Zugangsdaten geändert hast. So wird dein Zugang nicht wegen falscher Versuche gesperrt.
- Klappt der Abruf auch dann nicht oder ist die Anmeldung abgelehnt, bekommst du eine Mitteilung in der **Zeitleiste** von Homey.
- **Von Hand:** **Jetzt abrufen** in den App-Einstellungen. Mehr als einmal im Monat bringt meist nichts Neues.

**Frühere Monate:** PROHKA-Portale zeigen nur das laufende und das vorige Jahr, dieselbe Zeit holt die App auch bei den anderen Portalen. Nur bei BFW liest sie die letzten zwölf PDFs, in jeder steht auch der gleiche Monat des Vorjahrs. Was die App einmal geholt hat, bleibt gespeichert, auch wenn es im Portal verschwindet. Korrigiert das Portal einen Wert, übernimmt ihn die App beim nächsten Abruf.

[↑ Zum Inhalt](#inhalt)

## 9. Unplausible Werte

Manchmal steht im Portal für einen Monat ein tausendfach zu hoher Wert. Die App erkennt das und rechnet ihn nicht mit, weder in der Summe noch im Vergleich.

<img src="bilder/widget-implausible.png" alt="Widget Warmwasser: statt des Balkens für August steht ein Ausrufezeichen" width="320">

- Im Diagramm steht dann **!** statt eines Balkens, in der Tabelle „unplausibel“.
- Darunter steht, welcher Monat fehlt, z. B. „Ohne August 2026“.
- Ist es der letzte Monat, bleibt der Wert am Gerät leer.

Sobald das Portal den Wert korrigiert, zählt er nach dem nächsten Abruf mit. Bleibt er falsch, frag bei deinem Messdienst nach.

[↑ Zum Inhalt](#inhalt)

## 10. Datenschutz

- **Link, E-Mail-Adresse, Code und Verbrauchswerte** speichert die App nur auf deinem Homey.
- **Anmelden** kann sie sich nur am Portal, das du eingetragen hast. Leitet es auf eine fremde Adresse um, bricht sie ab. Bei Techem, Minol, ista und araApp läuft die Anmeldung wie im Browser über den Anmeldedienst, den das Portal selbst nutzt. Die App kennt dessen Adresse und sendet dein Passwort nur dorthin.
- **Zugangsdaten löschen** entfernt Link, E-Mail-Adresse und Code. Die Werte bleiben sichtbar, abgerufen wird nichts mehr.
- **PDFs von BFW** liest die App direkt auf deinem Homey. Sie merkt sich nur die Verbrauchswerte, nicht die Datei, deinen Namen oder deine Adresse.
- **Alles löschen:** die App deinstallieren.

[↑ Zum Inhalt](#inhalt)

## 11. Häufige Fragen und Fehler

Tippe auf eine Frage, um die Antwort zu sehen.

<details>
<summary><b>„Der Link passt zu keinem Portal“</b></summary>

Trag die Adresse deines Portals mit **https://** am Anfang ein, so wie sie in [Kapitel 1](#1-voraussetzungen) steht. Andere Portale kennt die App noch nicht.

</details>

<details>
<summary><b>„Das Portal hat die Anmeldung abgelehnt“</b></summary>

Prüfe E-Mail-Adresse und Code oder Passwort, am besten mit einer Anmeldung im Browser. Trag beides neu ein, tippe auf **Speichern** und dann auf **Jetzt abrufen**. Bis dahin versucht es die App nicht von selbst.

</details>

<details>
<summary><b>„Das Portal verlangt nach der Anmeldung noch einen Schritt“</b></summary>

Vielleicht will das Portal, dass du neuen Bedingungen zustimmst, oder es fragt nach einem zweiten Code. Das macht die App nicht für dich. Melde dich einmal im Browser an, erledige den Schritt dort und tippe danach auf **Jetzt abrufen**. Mit einer dauerhaften Zwei-Faktor-Anmeldung kann die App nicht abrufen.

</details>

<details>
<summary><b>„Deine Wohnung war nicht eindeutig zu finden“</b></summary>

Das betrifft nur PROHKA. Die Anmeldung hat geklappt, aber die App hat keine oder mehrere Wohnungen gefunden. Öffne deine Wohnung im Browser und kopiere die Adresse aus der Adresszeile. Sie enthält **/flat/**. Trag sie als **Link zum Portal** ein.

</details>

<details>
<summary><b>„Zu deinem Zugang gehören mehrere Wohnungen“</b></summary>

Die App kann bisher nur eine Wohnung zeigen und rät nicht, welche du meinst. Schreib bitte ins [Forum](https://community.homey.app/t/164322), welches Portal du hast.

</details>

<details>
<summary><b>„Das Portal ist nicht erreichbar“ oder „meldet eine Störung“</b></summary>

Meist liegt es am Portal oder an deiner Internetverbindung. Beim monatlichen Abruf versucht es die App am nächsten Tag wieder. Von Hand geht es mit **Jetzt abrufen**.

</details>

<details>
<summary><b>„Keine Verbrauchswerte gefunden“ oder „anders geantwortet als erwartet“</b></summary>

Prüfe im Browser, ob deine Werte dort stehen. Heizung kann die App nur zeigen, wenn das Portal sie in kWh nennt. Reine „Einheiten“ der Heizkostenverteiler gehen nicht. Stehen dort Werte in kWh oder m³, hat sich das Portal vielleicht geändert. Schick dann die Diagnose ins Forum ([Kapitel 12](#12-diagnose-und-hilfe)).

</details>

<details>
<summary><b>„Die App konnte die neueste PDF im Portal nicht sicher lesen“</b></summary>

Das betrifft nur BFW. Die App sucht in der PDF nach den Monaten und nach „Heizung“ und „Warmwasser“, kleine Änderungen stören sie nicht. Passen die Zahlen nicht zusammen oder ist die PDF ganz anders aufgebaut, übernimmt sie nichts, damit keine falschen Werte erscheinen. Deine bisherigen Werte bleiben. Schick dann die Diagnose ins Forum ([Kapitel 12](#12-diagnose-und-hilfe)).

</details>

<details>
<summary><b>Beim Hinzufügen steht „Trag zuerst … deine Zugangsdaten ein“</b></summary>

Die App braucht erst einen erfolgreichen Abruf, siehe [Kapitel 3](#3-zugangsdaten-eintragen).

</details>

<details>
<summary><b>Der laufende Monat fehlt</b></summary>

Er steht im Diagramm als heller Balken und in der Tabelle mit „läuft noch“. In „Letzter Monat“ und in die Summe kommt er erst, wenn er vorbei ist.

</details>

<details>
<summary><b>Die Werte weichen vom Portal ab</b></summary>

Die App lässt den laufenden Monat und unplausible Monate weg, das Portal rechnet sie in seine Summe ein. Deshalb können Summe und Prozentwert anders aussehen.

</details>

<details>
<summary><b>Bei Techem oder Minol fehlen einzelne Monate</b></summary>

Techem hält manche Werte selbst für unplausibel und blendet sie im Portal aus. Minol kennzeichnet Monate, für die nicht alle Zähler Werte gesendet haben. Die App lässt beide weg, damit nichts Falsches im Vergleich steht. Korrigiert das Portal sie, kommen sie mit einem späteren Abruf.

</details>

<details>
<summary><b>Alle Werte sind weg, nachdem ich den Link geändert habe</b></summary>

Bei einem anderen Portal oder einer anderen Wohnung, außer bei PROHKA auch bei einer anderen E-Mail-Adresse, beginnt die App neu, damit sich nichts vermischt. **Jetzt abrufen** holt die Werte der neuen Wohnung.

</details>

<details>
<summary><b>Ich hatte vorher „PROHKA Verbrauch“ oder „Wohnungsverbrauch“</b></summary>

So hießen frühere Testversionen. Für Homey ist Zählerportal eine andere App: Trag die Zugangsdaten neu ein und füge Geräte und Widget neu hinzu. Lösche danach die alte App, sonst rufen beide jeden Monat ab.

</details>

Nichts Passendes dabei? So bekommst du Hilfe: [Kapitel 12](#12-diagnose-und-hilfe).

[↑ Zum Inhalt](#inhalt)

## 12. Diagnose und Hilfe

Frag im [Homey-Forum](https://community.homey.app/t/164322). Klappt der Abruf nicht, hilft die Diagnose:

1. In den App-Einstellungen **Jetzt abrufen** tippen, damit sie aktuell ist.
2. Ganz unten **Diagnose anzeigen** tippen.
3. Den Text kopieren und im Forum einfügen. Schreib dazu, was passiert ist.

Die Diagnose zeigt nur, wie das Portal und die PDF aufgebaut waren. Verbrauchswerte, Name, Adresse und Zugangsdaten stehen nicht darin.

[↑ Zum Inhalt](#inhalt)

## 13. Neu in den letzten Versionen

- **0.6.0:** Sieben weitere Portale zum Ausprobieren: ista EcoTrend, KALO, Minol, BRUNATA München, Aareon, araApp und Portal24. Mit einem echten Zugang hat sie noch niemand bestätigt.
- **0.5.1:** Die Einstellungen zeigen die unterstützten Portale als Liste. Techem ist von einem Nutzer bestätigt.
- **0.5.0:** Neu ist das Mieterportal von Techem (mieter.techem.de). Die App sagt, wenn das Portal nach der Anmeldung noch einen Schritt verlangt.
- **0.4.2:** Behoben: Bei BFW konnte die App die monatliche PDF noch nicht öffnen.
- **0.4.1:** Behoben: Bei BFW konnte die App im Portal keinen Monat auswählen und zeigte keine Werte.
- **0.4.0:** Neu ist das uVI-Portal von BFW (www.bfwka.de). Die App liest Heizung und Warmwasser aus der monatlichen PDF. In den Einstellungen gibt es einen Knopf zur Anleitung.
- **0.3.1:** Link zum Forum auf der Seite der App. Auf Englisch heißt sie „Home Consumption“.
- **0.3.0:** Erste Version unter dem Namen „Zählerportal“. Sie ersetzt „PROHKA Verbrauch“.

[↑ Zum Inhalt](#inhalt)

[‹ Alle Anleitungen](../README.md)
