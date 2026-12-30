<p align="center"><img src="images/logo.svg" alt="Kameradschaftskasse" width="420"></p>

# Kameradschaftskasse – Benutzerhandbuch

Dieses Handbuch beschreibt die Windows-App (Hauptinstanz) und die Android-App (Begleiter). Eine kurze Einführung steht in der [Kurzübersicht](KURZUEBERSICHT.md), alle Bildschirme und Ausdrucke zeigt der [Rundgang in Bildern](BILDER.md). Die Bilder in diesem Handbuch zeigen erfundene Beispieldaten.

**Inhalt**

1. [Grundidee](#1-grundidee)
2. [Installation und Update](#2-installation-und-update)
3. [Ersteinrichtung](#3-ersteinrichtung)
4. [Die Oberfläche](#4-die-oberfläche)
5. [Buchen im Kassenbuch](#5-buchen-im-kassenbuch)
6. [Belege](#6-belege)
7. [Veranstaltungen und Umsatzsteuer](#7-veranstaltungen-und-umsatzsteuer)
8. [Aufgaben und Erinnerungen](#8-aufgaben-und-erinnerungen)
9. [Mitglieder](#9-mitglieder)
10. [Sync zwischen Handy und PC](#10-sync-zwischen-handy-und-pc)
11. [Berichte, Jahresabschluss und Festschreiben](#11-berichte-jahresabschluss-und-festschreiben)
12. [Einstellungen](#12-einstellungen)
13. [Häufige Fragen](#13-häufige-fragen)
14. [Copyright und Nutzung](#copyright-und-nutzung)
15. [Haftungsausschluss](#haftungsausschluss)

---

## 1. Grundidee

- **Windows** führt das Kassenbuch verbindlich: Buchen, Meldungen, Berichte, Festschreiben.
- **Android** ist das Werkzeug für unterwegs: Belege scannen, Aufgaben und Erinnerungen, Abgleich mit dem PC. Das Handy zeigt kein vollständiges Kassenbuch.
- Alle Daten liegen lokal auf deinen Geräten. Windows ist beim Sync führend, deshalb gibt es keine Konflikte.

![Datenfluss](images/datenfluss.svg)

Der typische Weg eines Belegs:

![Ablauf](images/ablauf.svg)

## 2. Installation und Update

### Windows 10/11 (64 Bit)

1. Lade `Kameradschaftskasse-Setup-x.y.z (build n).exe` unter [Releases](https://github.com/M-Dreher/kameradschaftskasse/releases/latest) herunter und starte sie.
2. Windows SmartScreen meldet eventuell „Der Computer wurde durch Windows geschützt“. Klicke auf **Weitere Informationen** und dann auf **Trotzdem ausführen**. Die Meldung erscheint, weil die Setup-Datei nicht kostenpflichtig zertifiziert ist.
3. Folge dem Assistenten. Administratorrechte brauchst du nicht.

Prüfung der Datei (optional): `Get-FileHash .\Kameradschaftskasse-Setup-*.exe` und den Wert mit `SHA256SUMS-x.y.z (build n)-windows.txt` vergleichen.

**Update:** Installiere die neue Setup-Datei einfach über die vorhandene Installation. Die Daten bleiben erhalten. Bei einer neuen Version erscheint auf der Übersicht ein Hinweis mit Schaltfläche *Herunterladen*.

### Android

Die App wird über Google Play verfügbar sein und befindet sich noch in der **Testphase**. Für die Testversion schickst du die E-Mail-Adresse deines Google-Kontos (die Adresse, mit der du im Play Store angemeldet bist) an [info.mdreher@gmx.de](mailto:info.mdreher@gmx.de). Ich schalte die Testversion frei und schicke dir den Link zur Teilnahme. Danach installierst du die App über Google Play. Updates kommen automatisch.

## 3. Ersteinrichtung

Beim ersten Start führt dich ein Assistent durch drei Schritte:

1. **Feuerwehr und Kasse:** Name der Feuerwehr, Abteilung, Kassenverwalter und Kommandant.
2. **Erstes Konto:** Name (z. B. Girokonto), Kontoart, Anfangsbestand und Stichtag. Tipp: Nimm den Endbestand des Vorjahres zum 1. Januar. Weitere Konten, etwa Sparbuch oder Barkasse, legst du später unter *Einstellungen* an.
3. **Kostenstellen:** Wähle eine Gliederung (Vorlage Weiterdingen oder Vorlage der LFV-Handreichung 2026). Du kannst sie später anpassen.

Alle Angaben lassen sich später unter *Einstellungen* ändern.

## 4. Die Oberfläche

Links steht die Navigation. Die Windows-App hat diese Bereiche:

![Bereiche der Windows-App](images/navigation.svg)

![Übersicht der Windows-App](images/windows/01_uebersicht.png)

*Die Übersicht nach dem Start: links die Navigation, rechts Kassenstand je Konto, offene Aufgaben und Umsatzsteuermeldungen.*

| Bereich | Zweck |
|---|---|
| Übersicht | Kassenstand, offene Aufgaben, offene Umsatzsteuermeldungen, Hinweis auf neue Version |
| Kassenbuch | Alle Buchungen des Jahres |
| Belege | Ablage aller Belege |
| Veranstaltungen | Feste und Termine mit Umsatzsteuer-Meldung |
| Aufgaben | Offene Posten und Hinweise |
| Berichte | Jahresabschluss, Vermögensübersicht, Wirtschaftsplan, Inventar, Sachspenden, Festschreiben, Kassenprüfung, Bericht für die Generalversammlung |
| Sync | Abgleich mit dem Handy |
| Einstellungen | Kasse, Konten, Kostenstellen, Mitglieder, Gemeinde, Programm |
| Info | Version, Projektseite, Downloads, Datenschutz, Unterstützen |

Die Android-App zeigt nur **Aufgaben**, **Belege**, **Sync** und **Info**. Sie startet mit den Aufgaben. Die Bereiche wählst du unten in der Leiste.

<p align="center"><img src="images/android/01_aufgaben.png" alt="Android-App mit Aufgaben" width="300"></p>

*Die Android-App mit den offenen Aufgaben und der Navigationsleiste unten.*

## 5. Buchen im Kassenbuch

Das Kassenbuch zeigt das gewählte Jahr mit Anfangsbestand, den Buchungen, einer Spalte je Kostenstelle und dem laufenden Kassenstand. Oben wählst du das Jahr und bei Bedarf ein einzelnes Konto. Daneben liest **Kontoauszug importieren** die Umsätze deiner Bank ein, siehe [Kontoauszug importieren](#kontoauszug-importieren).

![Kassenbuch](images/windows/02_kassenbuch.png)

*Oben die Summen des Jahres und die Zahl der Buchungen ohne Belegdatei, rechts daneben „Kontoauszug importieren“. Neben der Belegnummer zeigt eine grüne Büroklammer einen zugeordneten Beleg (anklicken öffnet ihn), ein oranges Ausrufezeichen einen fehlenden. Über die drei Punkte am Zeilenanfang bearbeitest oder stornierst du eine Buchung.*

**Beleg ansehen:** Ein Klick auf die grüne Büroklammer öffnet den Beleg. Hat die Buchung mehrere, wählst du zuerst aus. Ein eingelesener Kontoauszug öffnet sich als Tabelle mit allen Umsätzen: Die Zeile dieser Buchung ist farbig markiert und wird direkt angesprungen. Übernommene oder verknüpfte Zeilen tragen ein Ketten-Symbol. Mit *Herunterladen …* speicherst du die Originaldatei an einem Ort deiner Wahl, mit *Mit Programm öffnen* öffnest du sie z. B. in Excel. Unter *Belege* zeigt die Vorschau eines Kontoauszugs dieselbe Tabelle.

![Kontoauszug als Tabelle](images/windows/15_kontoauszug_tabelle.png)

*Der Kontoauszug zur Homepage-Buchung vom November: Zeile 2 ist markiert, die schon übernommenen Zeilen tragen rechts das Ketten-Symbol.*

**Sortieren:** Klicke auf eine Spaltenüberschrift (Datum, Bezeichnung, Beleg, Konto, eine Kostenstelle oder Kassenstand), um danach zu sortieren. Ein zweiter Klick dreht die Reihenfolge um. Beleg-Nummern werden als Zahlen sortiert (2 vor 10), „Buch“ und leere Felder stehen am Ende. Der Kassenstand jeder Zeile bleibt der zeitlich laufende Stand. Die Summenzeile steht immer unten. Mit einem Klick auf „Datum“ kommst du zur gewohnten zeitlichen Reihenfolge zurück.

### Neue Buchung

Klicke auf **Buchung**. Wähle die Art:

- **Einnahme**: Geld kommt auf ein Konto.
- **Ausgabe**: Geld geht von einem Konto ab.
- **Umbuchung**: Geld wandert zwischen zwei Konten (z. B. Bank → Barkasse). Der Gesamtstand ändert sich nicht.

Pflichtfelder sind mit * markiert: Datum, Bezeichnung, Betrag, Kostenstelle und Konto.

Beim Tippen der **Bezeichnung** schlägt die App passende Bezeichnungen aus früheren Buchungen vor, z. B. „Getränke Müller“ nach Eingabe von „mül“. Zuerst kommen Treffer am Wortanfang, dann Buchungen derselben Art (Einnahme oder Ausgabe), dann häufig und zuletzt verwendete. Tippe auf einen Vorschlag, um ihn zu übernehmen, oder schreib einfach weiter. Übernimmst du einen Vorschlag, setzt die App auch **Kostenstelle und Konto** der letzten Buchung mit dieser Bezeichnung und derselben Art. Das gilt nur für Felder, die noch leer sind bzw. die du nicht selbst gewählt hast. Prüfe die Vorbelegung vor dem Speichern. Weitere Felder:

| Feld | Bedeutung |
|---|---|
| Beleg-Nr. | Fortlaufend, die App schlägt die nächste Nummer vor. Mehrere Buchungen dürfen auf denselben Beleg verweisen. Von Hand erfasste Bankbuchungen ohne eigenen Beleg können „Buch“ bekommen. Der [Kontoauszug-Import](#kontoauszug-importieren) vergibt fortlaufende Nummern. |
| Veranstaltung | Ordnet die Buchung einer Veranstaltung zu, sonst „allgemein“. |
| Angeordnet von | Vier-Augen-Prinzip: Wer hat die Ausgabe angeordnet, z. B. der Kommandant. |
| Bemerkung | Freier Text. |
| Belege | Datei hinzufügen oder einen bereits abgelegten Beleg wählen. Das Kassenbuch weist Buchungen ohne Beleg aus. |

Mit **Speichern und weitere** legst du mehrere Buchungen hintereinander an.

### Umsatzsteuer bei der Buchung

Gehört die Buchung zu einer umsatzsteuerpflichtigen Veranstaltung, gibst du die Steueranteile an:

- Einnahme: *davon Getränke 19 % (brutto)* und *davon Speisen 7 % (brutto)*. Der Rest ist nicht steuerbar, z. B. Spenden oder Pfand. Die Schalter *alles 19 %* und *alles 7 %* füllen das Feld mit dem Gesamtbetrag.
- Ausgabe: *Vorsteuer laut Rechnung* mit 19 % oder 7 %. Nur mit ordnungsgemäßer Rechnung. Über 250 € muss die Steuer ausgewiesen sein.
- Verpflegung der Helfer, die **kostenlos** ausgegeben wird, kaufst du getrennt ein und buchst sie ohne Vorsteuer.
- Zahlen die Kameraden für ihren Verzehr am Fest einen **Eigenanteil**, ist das ein Verkauf wie an Gäste. Wie du das buchst, steht unter [Eigenverzehr der Kameraden](#eigenverzehr-der-kameraden).

Beispiel: Eine Rechnung über 238 € brutto mit 19 % ergibt netto 200 € und Vorsteuer 38 €. Die App rechnet netto = brutto / (1 + Satz) und rundet erst am Ende auf den Cent.

### Ändern und Stornieren

- **Bearbeiten** ist möglich, solange das Jahr nicht festgeschrieben ist.
- Buchungen werden **nie gelöscht**. Eine Korrektur läuft über **Stornieren**. Die App legt eine Gegenbuchung an, beide bleiben im Kassenbuch sichtbar. Gib das Storno-Datum und einen Grund an.

### Kontoauszug importieren

Kontoführungsgebühren, Porto für Kontoauszüge, die monatliche Zahlung für die Homepage und andere Bankposten musst du nicht abtippen. Lade die Umsätze im Online-Banking deiner Bank herunter und lies sie im Kassenbuch über **Kontoauszug importieren** oben rechts ein.

**Unterstützte Formate:** Die App erkennt das Format selbst. Bei der Sparkasse funktionieren alle Exporte:

| Export der Bank | Hinweis |
|---|---|
| XML (CAMT V2 bzw. V8 – gebuchte Umsätze) | Empfohlen, enthält Name, IBAN und Verwendungszweck vollständig. |
| Excel (CSV-CAMT V2/V8, CSV-MT940) | Wird an den Spaltenüberschriften erkannt. |
| Excel (CSV – gefilterte Einträge) und CSV anderer Banken | Werden die Spalten nicht erkannt, ordnest du sie einmal zu. Die App merkt sich die Zuordnung für dieses Format. |
| Text (MT940) | Älteres Format, wird ebenfalls gelesen. |

Vorgemerkte Umsätze und Umsätze in fremder Währung werden übersprungen.

**Ablauf:**

1. **Datei wählen.** Die App wählt das Konto, dessen IBAN bzw. Kontonummer zur Datei passt. Sonst wählst du es selbst.
2. **Vorschau prüfen.** Es wird noch nichts gebucht. Die Zeilen sind in Gruppen sortiert:
   - **Fehlt im Kassenbuch: Regel erkannt** – eine deiner Regeln hat Kostenstelle und Text vorbelegt. Diese Zeilen sind schon zum Buchen abgehakt.
   - **Fehlt im Kassenbuch: bitte zuordnen** – Zeile anklicken, im Detailbereich *Zuordnen …*, Kostenstelle wählen und *Zum Buchen vormerken*. Hier stehen auch Posten, die du sonst vergessen hättest.
   - **Vermutlich schon gebucht** – im Kassenbuch gibt es eine Buchung mit gleichem Betrag und Datum (bis 3 Tage Abstand), etwa von Hand erfasst. Setze das Häkchen (oder *Alle … verknüpfen*), dann wird die Bankzeile beim Übernehmen mit dieser Buchung **verknüpft**: Es wird nichts doppelt gebucht, die Buchung bekommt den Kontoauszug als Beleg, und beim nächsten Import steht die Zeile unter *Bereits übernommen*.
   - **Bereits übernommen** und **Früher übersprungen** – aus einem früheren Import. Ein erneuter Import desselben Zeitraums bucht nichts doppelt.
   - **Im Kassenbuch, aber nicht auf dem Auszug** – Buchungen auf diesem Konto im Zeitraum der Datei ohne passende Zeile. Prüfe, ob das Konto oder das Datum stimmt.
3. **Übernehmen.** Die App sichert vorher die Daten, legt die Buchungen an und vergibt die nächsten fortlaufenden Beleg-Nummern. Die eingelesene Datei wird als Beleg vom Typ *Kontoauszug* abgelegt und allen Buchungen zugeordnet. Danach wählst du *Weiter prüfen* oder *Fertig* (beendet den Import).

**Prüfen mit Kassenbuch und Belegen:** Klickst du eine Zeile an, zeigt der Detailbereich rechts daneben (bei schmalem Fenster als eigenes Fenster):

- die Angaben der Bank (Name, IBAN, Verwendungszweck),
- die **Buchungen im Kassenbuch** auf diesem Konto: alle im Zeitraum von 7 Tagen vor bis 7 Tage nach dem Datum der Bankzeile, dazu Buchungen mit gleichem Betrag bis 60 Tage entfernt. Mit *früher* und *später* erweiterst du den Zeitraum jeweils um eine Woche, *zurücksetzen* stellt ihn wieder auf ±7 Tage. Die Buchung, die die App als passend erkannt hat, ist markiert. Über die Büroklammer siehst du ihren Beleg. Mit dem **Ketten-Symbol** verknüpfst du die Bankzeile mit einer Buchung, statt neu zu buchen. Gehört eine Bankzeile zu **mehreren** Buchungen, klickst du bei jeder das Ketten-Symbol an (**Sammelverknüpfung**). Ein Beispiel ist eine Bargeldeinzahlung, die aus Erlös, Eigenanteil und zurückgelegtem Wechselgeld besteht, abzüglich bar bezahlter Ausgaben. Die App zeigt die laufende Summe und wie viel noch fehlt. Übernommen wird erst, wenn die Buchungen zusammen genau den Betrag der Bankzeile ergeben. Jede Buchung kann nur zu einer Bankzeile gehören.
- die **Belege ohne Buchung** mit gleichem Betrag oder Datum in der Nähe. Ein Klick zeigt das Dokument unten im Detailbereich. Angekreuzte Belege werden der neuen Buchung beim Übernehmen zusätzlich zum Kontoauszug zugeordnet.

![Kontoauszug importieren mit Detailbereich](images/windows/14_kontoauszug_import.png)

*Links die Zeilen des Kontoauszugs nach Gruppen: Kontoführung, Porto und Homepage hat eine Regel erkannt, die Spende fehlt noch im Kassenbuch, zwei Zeilen sind vermutlich schon gebucht. Rechts der Detailbereich zur gewählten Homepage-Zeile mit den Buchungen in der Nähe.*

Passt genau ein offener Beleg (gleicher Betrag, Datum höchstens 14 Tage entfernt) und passt er zu keiner anderen Zeile, kreuzt die App ihn schon vor. Die Zeile zeigt dann eine Büroklammer, im Detailbereich steht „automatisch vorgeschlagen“. Nimm das Kreuz weg, wenn der Beleg nicht dazugehört.

**Zwischendurch woanders nachsehen:** Du kannst die Importseite verlassen, zum Beispiel um im Kassenbuch oder unter *Belege* etwas nachzuschlagen. Der Import bleibt mit allen Zuordnungen erhalten. Die Schaltfläche im Kassenbuch heißt dann *Kontoauszug-Import fortsetzen*. Mit *Import verwerfen* beendest du ihn, ohne etwas zu buchen.

**Regeln für wiederkehrende Posten:** Beim Zuordnen einer Zeile kannst du *Regel für ähnliche Zeilen merken* anhaken. Die App schlägt als Suchtext den Namen der Gegenseite vor, z. B. den Webhoster der Homepage oder „ENTGELTABSCHLUSS“ für die Kontoführung. Eine Regel kann mehrere Suchtexte haben, je Zeile einen: Mit **⊕** neben der letzten Zeile fügst du eine Zeile hinzu, mit **⊖** löschst du eine. Beispiel: Zeile 1 „ENTGELTABSCHLUSS“, Zeile 2 „PORTO“ für alle Bankgebühren. Die Regel greift, wenn einer der Suchtexte vorkommt. Unter **Suchtext steht in** wählst du, wo gesucht wird: *Name*, *Verwendungszweck*, *Art laut Bank* (z. B. „ENTGELTABSCHLUSS“, „SEPA-LASTSCHRIFT“) oder mehrere davon. Dann genügt ein Treffer in einem der gewählten Felder. Mit **Nur bei dieser IBAN** greift die Regel nur bei einem bestimmten Empfänger bzw. Sender. Im Zuordnen-Dialog übernimmst du die IBAN der Zeile per Häkchen. Mit IBAN darf der Suchtext leer bleiben, dann entscheidet die IBAN allein. Regeln mit IBAN gehen anderen Regeln vor, weil sie genauer sind. Passen mehrere Regeln, gewinnt die mit dem längeren Treffer. Die Regel wird mit *Zum Buchen vormerken* sofort gespeichert. Passt sie auf weitere Zeilen des geöffneten Kontoauszugs, fragt die App, ob sie gleich angewandt werden soll. Mit *Ja, anwenden* werden diese Zeilen vorbelegt und zum Buchen vorgemerkt. Bei künftigen Importen greift die Regel automatisch. Dasselbe gilt für Regeln, die du unter **Regeln** neu anlegst oder änderst. Eine Regel kann auf Eingänge oder Ausgänge und auf einen festen Betrag beschränkt werden. Unter **Regeln** siehst, änderst und löschst du alle Regeln.

**Weitere Hinweise:**

- **Dauerhaft überspringen:** Für Zeilen, die nicht ins Kassenbuch gehören. Steht die Zeile schon im Kassenbuch, ist *Verknüpfen* der richtige Weg, nicht Überspringen. Die Zeile wird nicht gebucht und bei späteren Importen nicht mehr als fehlend angezeigt, sondern unter *Früher übersprungen*. Dort lässt sie sich wieder anbieten. *Abbrechen* schließt dagegen nur den Dialog, ohne etwas zu ändern.
- **Umbuchung:** Eine Bargeldeinzahlung oder -abhebung buchst du als Umbuchung zur Barkasse.
- **Fehler korrigieren:** Stornierst du eine importierte Buchung, bietet der nächste Import die Zeile wieder an.
- **Festgeschriebene Jahre** und Daten vor dem Anfangsdatum des Kontos werden nicht gebucht. Die App meldet diese Zeilen, die übrigen werden trotzdem gebucht.
- **Rechnungen:** Der Kontoauszug genügt als Beleg für Gebühren und Daueraufträge. Gibt es eine Rechnung (z. B. für die Homepage), ordnest du sie der Buchung zusätzlich zu.
- Die Datei wird nur auf diesem Rechner gelesen und als Beleg gespeichert. Sie wird nicht ins Internet übertragen.

## 6. Belege

Unter *Belege* findest du alle Dokumente. Die Filter zeigen *Alle*, *Ohne Buchung* und *Zugeordnet*.

![Belege in der Windows-App](images/windows/03_belege.png)

*Links die Belegliste, rechts der gewählte Beleg: Prüfergebnis, Angaben zum Beleg und darunter das Dokument. Das Kettensymbol in der Liste zeigt, dass der Beleg einer Buchung zugeordnet ist.*

### Belege erfassen

| Weg | Gerät | Beschreibung |
|---|---|---|
| Scannen | Android | Dokumentenscanner, mehrseitig, wird als PDF abgelegt |
| Foto aufnehmen | Android | Einzelnes Foto |
| Datei auswählen / Dateien importieren | Windows, Android | PDF, Bild oder XML (E-Rechnung) |
| Eigenbeleg | Windows | Selbst erstellter Beleg als PDF |

<p align="center"><img src="images/android/02_belege.png" alt="Belege auf dem Handy" width="300"></p>

*Auf dem Handy erfasst du Belege mit **Scannen**, dem Kamera-Symbol (Foto) oder der Büroklammer (Datei).*

Beim Erfassen wählst du oben, ob der Beleg zu einer **Ausgabe**, **Einnahme** oder **Umbuchung** gehört. Voreingestellt ist Ausgabe, weil die meisten Belege Rechnungen und Kassenbons sind. Einnahme-Belege sind zum Beispiel die Kassenabrechnung eines Festes oder die Quittung über eine Ausleihgebühr, Umbuchungen zum Beispiel Kontoauszüge. Danach gibst du Belegart, Beschreibung, Belegdatum und Bruttobetrag an. Die Texterkennung auf dem Android-Gerät schlägt Werte vor. Prüfe sie immer.

**Speichern auf dem Handy:** Öffnest du einen Beleg auf dem Handy, stehen unten drei Schaltflächen. **Speichern** sichert die Angaben und lässt den Beleg offen. **Speichern & Schließen** sichert und kehrt zur Liste zurück. **Schließen ohne Speichern** verwirft die Änderungen erst nach einer Rückfrage.

**Beglichen durch** (nur bei Ausgaben): Hat jemand die Ausgabe aus eigener Tasche bezahlt, wähle seinen Namen. Die App legt unter *Aufgaben* eine Erstattung an, bei hinterlegter IBAN mit Betrag und IBAN zum Kopieren.

### Kassenbucheintrag aus einem Beleg erstellen

Gibt es zum Beleg noch keine Buchung, öffne den Beleg und klicke auf **Kassenbucheintrag erstellen** (nur Windows). Der Dialog „Neue Buchung“ öffnet sich mit Art (Ausgabe, Einnahme oder Umbuchung), Betrag, Bezeichnung, Datum und den Steueranteilen 19 % und 7 % aus dem Beleg. Du wählst noch Kostenstelle, Konto und gegebenenfalls die Veranstaltung. Beim Speichern ist der Beleg der neuen Buchung bereits zugeordnet.

### Beleg und Buchung verbinden

Gibt es die Buchung schon, öffne den Beleg und wähle **Buchung zuordnen**. Du kannst nach Text, Beleg-Nr. oder Betrag suchen. Ein Beleg kann mehreren Buchungen zugeordnet sein und umgekehrt. Mit **Zuordnung lösen** hebst du die Verbindung auf. Passt die Art einer zugeordneten Buchung nicht zum Beleg (z. B. Beleg ist Einnahme, Buchung ist Ausgabe), zeigt die App bei der Buchung einen Hinweis. Gesperrt wird dabei nichts.

### Unverändert?

Jeder Beleg erhält beim Ablegen eine Prüfsumme (SHA-256). Beim Öffnen eines Belegs prüft die App automatisch, ob die Datei noch dieselbe ist:

- **Grün „Datei unverändert“:** Alles in Ordnung.
- **Rot „Datei wurde verändert“:** Der Inhalt passt nicht mehr zur Prüfsumme. Die App zeigt die Größe beim Ablegen und jetzt, den Zeitpunkt der letzten Änderung und den Speicherort der Datei.
- **Rot „Datei fehlt“:** Die Datei wurde gelöscht oder verschoben. Die App zeigt, wo sie erwartet wird.

Mit **Erneut prüfen** wiederholst du die Prüfung, z. B. nachdem du eine Sicherung zurückgespielt hast. Doppelte Dateien erkennt die App. Löschen solltest du Belege nur, wenn sie falsch abgelegt wurden.

### Eigenbeleg

Für Ausgaben ohne Rechnung oder Quittung, z. B. Gutscheine, Botenlöhne oder Trinkgeld:

1. Unter *Belege* auf **Eigenbeleg** klicken.
2. Beleg-Nr., Zweck je Position, Empfänger und Bemerkung eintragen. Mehrere Positionen sind möglich. Die Summe berechnet die App.
3. Entweder **Ausgabe gleich buchen** (dann Kostenstelle und Konto wählen) oder offen lassen. Dann entsteht eine Aufgabe „Eigenbeleg auszahlen“.
4. **Erstellen** legt das PDF zum Drucken und Unterschreiben ab.

<p align="center"><img src="images/berichte/eigenbeleg.png" alt="Eigenbeleg als PDF" width="420"></p>

*Ein Eigenbeleg mit zwei Positionen, Begründung und Feldern für die Unterschriften.*

**Einnahme ermitteln:** Oben im Dialog wählst du **Einnahme (Ermittlung)**. Damit belegst du eine Einnahme, die sich erst aus einer Rechnung ergibt, z. B. den Verkaufserlös eines Festes aus der Bargeldeinzahlung:

| Zweck | Betrag |
|---|---|
| Bargeldeinzahlung SPK | 14.027,00 € |
| Abzgl. Wechselgeld (F-23.5) | −2.040,00 € |
| Abzgl. Eigenanteil (F-23.2) | −495,00 € |
| Zzgl. Zitronen (F-5.1) | 8,94 € |
| Zzgl. Gas (F-5.2) | 69,00 € |
| **Ermittelte Einnahme** | **11.569,94 €** |

- Abzüge gibst du mit Minus ein, bar bezahlte Ausgaben mit Plus. Die Summe muss größer als 0 sein.
- Mit dem **Listen-Symbol** neben dem Zweck übernimmst du eine schon gebuchte Buchung. Die App füllt Zweck und Betrag mit dem richtigen Vorzeichen: Einnahmen und Umbuchungen werden abgezogen, Ausgaben hinzugerechnet. Das PDF nennt die Beleg-Nr. in der Spalte „Gebucht unter“.
- Die verrechneten Posten bleiben eigene Buchungen. Gebucht wird nur die ermittelte Summe, als **Einnahme**. Dafür wählst du die Einnahmen-Kostenstelle und die Veranstaltung. Bei einer umsatzsteuerpflichtigen Veranstaltung trägst du die Anteile 19 % und 7 % ein.
- Das ist buchhalterisch sauber: Das Saldierungsverbot gilt für die Buchungen, nicht für die Nebenrechnung auf dem Beleg.

Für Ausgaben bleiben Minusbeträge gesperrt, weil eine Ausgabe nicht mit Einnahmen verrechnet werden darf.

![Eigenbeleg als Einnahme-Ermittlung](images/windows/16_eigenbeleg_einnahme.png)

*Der Erlös des Sommerfests aus dem Kassensturz der Festkasse: Wechselgeld und Tombola sind schon gebucht und werden abgezogen. Unter „Gebucht unter“ steht die Beleg-Nr. der übernommenen Buchung.*

<p align="center"><img src="images/berichte/eigenbeleg_einnahme.png" alt="Eigenbeleg zur Ermittlung einer Einnahme als PDF" width="420"></p>

*Das PDF dazu mit dem Untertitel „Ermittlung der Einnahme“ und der Spalte „Gebucht unter“.*

### E-Rechnungen

XRechnung- und ZUGFeRD-Rechnungen kannst du importieren und im Programm ansehen. Die App zeigt die Rechnungsdaten lesbar an und erzeugt daraus eine PDF-Ansicht.

## 7. Veranstaltungen und Umsatzsteuer

Jede Buchung gehört zu einer Veranstaltung oder zu „allgemein“. Die **Art** der Veranstaltung schlägt vor, ob sie umsatzsteuerpflichtig ist:

| Art | Umsatzsteuerpflichtig | Beispiel |
|---|---|---|
| Öffentliches Fest | ja | Forellenfest, Tag der offenen Tür |
| Verkauf | ja | Festschrift |
| Sammlung | ja | Christbaum-, Altpapiersammlung (mit Entgelt) |
| Interne Veranstaltung | nein | Kameradschaftsabend |
| Ausflug | nein | Jahresausflug mit Eigenanteil |
| Floriansstube | nein | Getränke nur für Feuerwehrleute |
| Sonstiges | nein | |

Du kannst den Vorschlag je Veranstaltung ändern.

### Meldung erstellen und versenden

![Veranstaltung mit Umsatzsteuer](images/windows/04_veranstaltungen.png)

*Ein Sommerfest: oben Einnahmen, Ausgaben und der Gewinn ohne und mit Umsatzsteuer-Abführung, darunter die Umsatzsteuer wie im Gemeindeformular und die Buchungen des Festes mit ihren Steueranteilen.*

1. Öffne die Veranstaltung. Die App zeigt Einnahmen, Ausgaben und die Umsatzsteuer. Bei einem umsatzsteuerpflichtigen Fest stehen zwei Gewinne nebeneinander: **Gewinn ohne USt-Abführung** (Einnahmen minus Ausgaben, brutto) und **Gewinn mit USt-Abführung** (nach Abzug der Steuerlast an die Gemeinde). Der zweite Wert ist das, was der Kasse tatsächlich bleibt. Bei Veranstaltungen ohne Umsatzsteuer heißt die Zahl **Ergebnis**.
2. Die Berechnung folgt dem Formular der Gemeinde: Umsätze 19 % (Getränke) und 7 % (Speisen) mit netto, MwSt und brutto, dazu Vorsteuer 19 % und 7 %. Das Ergebnis ist **Steuerlast an Gemeinde** oder **Steuererstattung**.
3. **Buchungen abschließen:** Sind alle Buchungen des Festes erfasst, klicke auf **Buchungen abschließen**. Solange du das nicht getan hast, trägt die Meldung auf beiden Seiten das Wasserzeichen **ENTWURF** („Buchungen noch nicht abgeschlossen“). So geht kein unfertiger Stand versehentlich an die Gemeinde. Fehlt doch noch eine Buchung, nimmst du den Abschluss mit **Abschluss zurücknehmen** zurück. Ist die Meldung schon als gemeldet markiert, gelten die Buchungen als abgeschlossen.
4. **Meldung als PDF** erzeugt das Formular mit Einzelnachweis. Das PDF wird unter *Belege* abgelegt.
5. **E-Mail an Gemeinde vorbereiten** öffnet dein Mailprogramm mit Empfänger, Betreff, Anschreiben und PDF-Anhang. **Du sendest die E-Mail selbst ab.** Kann dein Programm keinen Anhang übernehmen (z. B. Webmail), öffnet sich eine Nachricht mit Text, und der Explorer markiert das PDF zum Anhängen.
6. **Als gemeldet markieren** setzt den Status. Der Verlauf je Veranstaltung bleibt erhalten. **Meldestatus zurücksetzen** macht das rückgängig.

<table>
<tr>
<td width="50%"><img src="images/berichte/ust_meldung_1.png" alt="Umsatzsteuermeldung, Seite 1"></td>
<td width="50%"><img src="images/berichte/ust_meldung_2.png" alt="Umsatzsteuermeldung, Seite 2"></td>
</tr>
<tr>
<td>Seite 1: das Meldeformular mit Umsätzen, Vorsteuer und Steuerlast</td>
<td>Seite 2: der Einzelnachweis aller Buchungen des Festes</td>
</tr>
</table>

### Eigenverzehr der Kameraden

Was die Kameraden am Fest essen und trinken, kann auf zwei Arten abgerechnet werden.

| Fall | So buchst du es |
|---|---|
| **Durch Eigenanteil gedeckt:** Die Kameraden zahlen für ihren Verzehr, z. B. über Verzehrbons, eine Strichliste oder eine Pauschale je Person. | Die Einnahme ist ein Umsatz des Festes. Buche sie als **Einnahme** bei der Veranstaltung, Kostenstelle „Einnahmen Veranstaltungen“, Bezeichnung z. B. „Eigenanteil Helfer Forellenfest“. Trage den Anteil für Getränke unter **19 %** und für Speisen unter **7 %** ein. Die Ware kaufst du zusammen mit der übrigen Festware ein, die Vorsteuer daraus bleibt abziehbar. Als Beleg dient die Abrechnung (Strichliste, Bon-Abrechnung) oder ein Eigenbeleg. |
| **Kostenlos für die Helfer** | Ware getrennt einkaufen und ohne Vorsteuer buchen, z. B. Kostenstelle „Gemeinschaftspflege“. Dann gibt es weder Vorsteuerabzug noch Umsatzsteuer. |

Bei einer **Pauschale** (z. B. 10 € je Helfer für Essen und Getränke) teilst du den Betrag nach einem nachvollziehbaren Schlüssel auf Getränke (19 %) und Speisen (7 %) auf. Halte den Schlüssel in der Bemerkung fest. Liegt der Eigenanteil deutlich unter dem Einkaufspreis der Ware, kläre mit der Gemeinde, ob der Einkaufspreis als Mindestwert anzusetzen ist.

### Fristen

Die Meldefrist endet mit dem Monat, Quartal oder Jahr der Veranstaltung. Das hängt vom Meldeturnus der Gemeinde ab (*Einstellungen → Gemeinde*). Die Übersicht zeigt offene und überfällige Meldungen. Die Vorsteuer darf nachgereicht werden.

Ist die Steuerlast fällig, legt die App nach der Meldung eine Aufgabe zur Zahlung an.

## 8. Aufgaben und Erinnerungen

Unter *Aufgaben* stehen:

- **Eigene Aufgaben** mit Person, Betrag, Fälligkeit und Notiz, z. B. „Kamerad XY bekommt noch 30 €“. Neu über **Aufgabe**.
- **Hinweise der Kasse**, die die App selbst erzeugt:
  - Umsatzsteuermeldung überfällig oder bald fällig
  - Buchungen ohne Beleg (laufendes und vorheriges Jahr)
  - Belege ohne Buchung. Kaufbelege, die zu einer Sachspende gehören, zählen nicht dazu.
  - Sachspenden, die bei der Gemeinde eingereicht sind und auf die Freigabe warten
  - Datensicherung (nur Windows), wenn es noch keine Sicherung gibt oder die letzte älter als 30 Tage ist

Hat die Person eine IBAN hinterlegt, kannst du sie per **IBAN kopieren** für die Überweisung übernehmen. Erledigte Aufgaben stehen im Reiter *Erledigt*.

![Aufgaben in der Windows-App](images/windows/05_aufgaben.png)

*Oben die Hinweise der Kasse, darunter die offenen Aufgaben. Das Kästchen links hakt eine Aufgabe ab, die drei Punkte rechts öffnen weitere Aktionen.*

![Startdialog mit offenen Aufgaben](images/windows/08_start_erinnerung.png)

*So erinnert die Windows-App beim Start an offene Aufgaben und Hinweise.*

**Erinnerungen:** Windows zeigt offene Aufgaben beim Start und nach jedem Sync. Android zeigt sie in der App und als Benachrichtigung um 9 Uhr am Fälligkeitstag. Dafür musst du Benachrichtigungen erlauben.

## 9. Mitglieder

Unter *Einstellungen → Mitglieder* pflegst du die Namensliste. Die Namen werden als Vorschläge bei „Person“ und „Empfänger“ angeboten.

- **Mitglied** legt eine Person an: Name, Gruppe, optional IBAN (mit Prüfziffer-Kontrolle), Schalter *Ausgeschieden*.
- **Liste einfügen** übernimmt viele Namen auf einmal, z. B. aus Excel oder Word. Eine nicht eingerückte Zeile über eingerückten Namen gilt als Gruppe:

  ```
  Aktive
      Max Mustermann
      Erika Musterfrau
  Altersabteilung
      Hans Beispiel
  ```

  Alternativ funktioniert „Name; Gruppe; IBAN“. Auch eine Textdatei (.txt, .csv) kannst du laden. Vorhandene Namen werden übersprungen, fehlende IBANs ergänzt.

Beim Löschen eines Mitglieds behalten bereits erfasste Aufgaben und Eigenbelege den Namen. Wer die Wehr verlassen hat, markierst du besser als *ausgeschieden*.

## 10. Sync zwischen Handy und PC

Der Sync überträgt Belege, „beglichen durch“ und Aufgaben vom Handy zum PC. Das Handy erhält Aufgaben, die Mitgliederliste mit IBANs und die aktuellen Zahlen der Kasse (siehe [Aktuelle Zahlen auf dem Handy](#aktuelle-zahlen-auf-dem-handy)). Die Daten gehen verschlüsselt und direkt zwischen den Geräten. Beide Geräte müssen im **selben WLAN** sein. Eine Firewall-Freigabe am PC ist nicht nötig.

### Einmal koppeln

1. Am PC: *Sync* → **Handy koppeln**. Ein QR-Code und ein 16-stelliger Kopplungscode erscheinen.
2. Am Handy: *Sync* → im Feld *Mit dem PC koppeln* auf **QR-Code scannen** tippen. Alternativ **Code eintippen** (Format XXXX-XXXX-XXXX-XXXX).
3. Sobald der PC das Handy gefunden hat, gleicht er sofort ab. Du musst nichts weiter anklicken.

<p align="center"><img src="images/android/03_sync.png" alt="Sync-Seite auf dem Handy vor dem Koppeln" width="300"></p>

*Die Sync-Seite auf dem Handy, solange es noch nicht gekoppelt ist.*

### Abgleichen

1. Am Handy *Sync* öffnen. Die Seite zeigt **Bereit zum Abgleich** und muss geöffnet bleiben. Ein Balken zeigt die Restzeit der Bereitschaft (10 Minuten) und läuft langsam leer. Der drehende Kreis erscheint nur, solange ein Abgleich läuft.
2. Am PC auf **Jetzt abgleichen** klicken. Die App sucht das Handy im WLAN und meldet „Abgleich fertig“.

Das Handy zeigt, wie viele Belege noch nicht übertragen sind. Unter *Sync* siehst du den Zeitpunkt des letzten Abgleichs. **Kopplung aufheben** trennt die Geräte. Bereits übertragene Daten bleiben erhalten.

### Aktuelle Zahlen auf dem Handy

Bei jedem Abgleich schickt der PC eine Zusammenfassung der Kasse aufs Handy. Du findest sie unter *Sync* → **Aktuelle Zahlen**:

- **Kassenbuch:** der Kassenstand heute und der Stand je Konto
- **Jahr:** Anfangsbestand am 1.1., Einnahmen, Ausgaben und Gewinn oder Verlust
- **Feste des Jahres:** je Fest Einnahmen, Ausgaben und Gewinn oder Verlust, mit dem Vermerk *abgeschlossen*, wenn die Buchungen abgeschlossen sind

Oben steht, von wann der Stand ist (*Stand vom PC*). Die Zahlen ändern sich erst beim nächsten Abgleich. Vor dem ersten Abgleich steht dort „Kommen beim nächsten Abgleich mit dem PC“.

<p align="center"><img src="images/android/05_zahlen.png" alt="Aktuelle Zahlen auf dem Handy" width="300"></p>

*Die aktuellen Zahlen auf dem Handy nach einem Abgleich.*

## 11. Berichte, Jahresabschluss und Festschreiben

Wähle oben das Jahr. Der Bereich *Berichte* hat acht Reiter: Jahresabschluss, Vermögensübersicht, Wirtschaftsplan, Inventar, Sachspenden, Festschreiben, Kassenprüfung und Bericht Generalversammlung.

![Kassenjahr](images/jahreslauf.svg)

### Jahresabschluss

Zeigt den Kassenbericht: Anfangsbestand, Einnahmen und Ausgaben je Kostenstelle, Endbestand, Überschuss oder Fehlbetrag. Ist ein Wirtschaftsplan hinterlegt, stehen Plan und Ist nebeneinander. Die App prüft rechnerisch, ob die Summen aufgehen.

- **PDF** druckt den Kassenbericht. Ist **PDF mit Einzelnachweis der Buchungen** angehakt (voreingestellt), folgen im PDF die einzelnen Buchungen je Kostenstelle. Ohne Haken enthält es nur die Summen.
- **Kassenbuch als CSV (Excel)** speichert alle Buchungen des Jahres als Datei, die du in Excel öffnen kannst.
- **Prüfungsunterlagen (ZIP)** packt für die Kassenprüfer alles in eine Datei: das Kassenbuch als CSV, den Jahresabschluss mit Einzelnachweis, die Vermögensübersicht und alle Belege des Jahres. Die Belege sind nach Belegnummer benannt. Belege ohne Buchung liegen im Unterordner *ohne Buchung*.

![Jahresabschluss in der App](images/windows/06_berichte.png)

*Der Reiter Jahresabschluss: oben die Schaltflächen für PDF, CSV und Prüfungsunterlagen, darunter Bestände, Konten und die Zeile „Rechnerische Probe stimmt“, dann Einnahmen und Ausgaben je Kostenstelle.*

<p align="center"><img src="images/berichte/jahresabschluss.png" alt="Jahresabschluss als PDF" width="520"></p>

*Der Kassenbericht als PDF mit Plan und Ist und den Sachspenden als eigenem Abschnitt.*

### Vermögensübersicht

Zeigt das Geldvermögen der Kameradschaftskasse zum 31.12. nach dem Muster der LFV-Handreichung, in zwei Gruppen:

1. **Kassenstand – Bankkonten und Barkasse:** Anfangsstand, Überschuss oder Fehlbetrag des Jahres, Überträge in die oder aus der Rücklage, Endstand und der Stand je Konto.
2. **Rücklagenbestand – Sparbuch, Tages- und Festgeld:** Anfangsstand, Erträge wie Zinsen, Zuführungen und Entnahmen, Endstand und der Stand je Konto.

Darunter steht die **Summe Sondervermögen (1) + (2)** mit der rechnerischen Probe gegen das Kassenbuch. Welches Konto zu welcher Gruppe gehört, ergibt sich aus der Kontoart unter *Einstellungen → Konten*: Sparbuch und Tages-/Festgeld zählen zur Rücklage, Girokonto, Barkasse und Sonstiges zum Kassenstand. Über **PDF** druckst du die Übersicht mit Feldern für die Unterschriften von Kassenverwalter, Kommandant und Kassenprüfern. Solange das Jahr nicht festgeschrieben ist, trägt das PDF das Wasserzeichen „ENTWURF“. Ist das Jahr festgeschrieben, zeigt der Reiter das Schloss *festgeschrieben*.

<table>
<tr>
<td width="55%"><img src="images/windows/11_vermoegensuebersicht.png" alt="Vermögensübersicht in der App"></td>
<td width="45%"><img src="images/berichte/vermoegensuebersicht.png" alt="Vermögensübersicht als PDF"></td>
</tr>
<tr>
<td>Der Reiter Vermögensübersicht mit Kassenstand, Rücklagenbestand und Summe</td>
<td>Die Vermögensübersicht als PDF, hier noch als Entwurf</td>
</tr>
</table>

### Wirtschaftsplan

Trage Ansätze für Einnahmen und Ausgaben je Kostenstelle ein. Die Ist-Werte des Vorjahres sind als Vorschlag abrufbar. Der Plan wird vor Jahresbeginn vom Feuerwehrausschuss aufgestellt und ist immer **ausgeglichen**: Die Summe der Einnahmen ist gleich der Summe der Ausgaben. Den Ausgleich übernimmt die App. Du trägst nur die übrigen Ansätze ein. Die Zeilen **Rücklagenentnahme** (bei den Einnahmen) und **Rücklagenzuführung** (bei den Ausgaben) berechnet die App selbst und kennzeichnet sie mit „(automatisch)“:
- Übersteigen die Ausgaben die Einnahmen, deckt die **Rücklagenentnahme** den Fehlbetrag.
- Übersteigen die Einnahmen die Ausgaben, geht der Überschuss als **Rücklagenzuführung** in die Rücklage.

Beide Zeilen ändern sich beim Tippen mit und werden beim Speichern übernommen. Der Plan hat daher keinen Überschuss und keinen Fehlbetrag mehr. Gibt es in deiner Kasse keine Kostenstellen mit „Rücklagenentnahme“ und „Rücklagenzuführung“ im Namen, weist die App darauf hin und gleicht den Plan nicht aus. Auch als PDF.

![Wirtschaftsplan in der App](images/windows/09_wirtschaftsplan.png)

*Je Kostenstelle ein Ansatz, daneben das Ist zum Vergleich. Die Zeilen „(automatisch)“ gleichen den Plan aus, beide Summen sind gleich.*

<p align="center"><img src="images/berichte/wirtschaftsplan.png" alt="Wirtschaftsplan als PDF" width="520"></p>

*Der Wirtschaftsplan für das Folgejahr als PDF mit dem Ist des Vorjahres.*

### Inventar

Erfasse Gegenstände mit Bezeichnung, Anzahl, Wert, Standort, Anschaffungsdatum und Bemerkung, z. B. Zelt, Biertischgarnituren, Kühlschrank, Grill. Abgänge (verkauft, defekt) trägst du mit Datum und Grund ein. Die Liste gibt es als PDF.

<p align="center"><img src="images/berichte/inventar.png" alt="Inventarverzeichnis als PDF" width="520"></p>

*Das Inventarverzeichnis zum Stichtag mit Gesamtwert.*

### Sachspenden

Sachspenden sind kein Geld und gehören deshalb **nicht ins Kassenbuch**. Beispiele sind Kuchen fürs Fest, Preise für die Tombola oder ein gespendeter Grill. Du hältst sie hier nachrichtlich fest.

- **Sachspende erfassen:** Datum, Spender, Gegenstand, geschätzter Wert (freiwillig), Verwendung (z. B. „Tombola Forellenfest“), angenommen durch (z. B. Kommandant), Bemerkung.
- Liegt der Wert über 50 €, weist die App darauf hin, die Annahme mit der Gemeinde abzustimmen. Laut Handreichung nimmt der Kommandant Spenden bis 50 € an.
- **Bei Gemeinde einreichen:** Öffne eine gespeicherte Sachspende und tippe auf **Bei Gemeinde einreichen**. Die App öffnet dein Mailprogramm mit einer Bitte um Freigabe an die Adresse unter *Einstellungen → Gemeinde*. Erst wenn du die E-Mail gesendet hast, gilt die Spende als eingereicht.
- Solange die Gemeinde nicht geantwortet hat, steht die Spende unter **Aufgaben → Hinweise der Kasse** als offen. Kommt die Freigabe, öffnest du die Sachspende und tippst auf **Gemeinde-Freigabe erteilt**. Damit verschwindet der Hinweis. Ein versehentliches Abhaken nimmst du mit **Freigabe zurücknehmen** zurück.
- Bleibende Gegenstände trägst du zusätzlich ins **Inventar** ein.
- **Belege anhängen:** Kaufbelege des gespendeten Gegenstands (Wertnachweis) hängst du an die Sachspende. Eine Sachspende kann mehrere Belege haben, ein Sammelbeleg kann zu mehreren Sachspenden gehören. Es gibt zwei Wege:
  - Im Dialog der Sachspende unter **Belege**: **Datei hinzufügen** oder **Abgelegten Beleg wählen**. Mit dem Kreuz am Beleg entfernst du ihn wieder. Gespeichert wird mit **Speichern**.
  - Unter **Belege**: Beleg öffnen und unter *Zugeordnete Sachspenden* auf **Sachspende zuordnen** tippen. Dort wählst du eine vorhandene Sachspende oder **Neue Sachspende erstellen**. So ordnest du auch einen mit dem Handy gescannten Beleg zu, sobald er per Sync am PC liegt. Ein Beleg, der nur einer Sachspende gehört, trägt in der Liste ein Geschenk-Symbol.
- **Angaben aus dem Beleg:** Beim Anhängen füllt die App leere Felder aus dem Beleg: den geschätzten Wert aus dem Betrag, den Spender aus *Beglichen durch* und den Gegenstand aus der Beschreibung. Bei einer neuen Sachspende übernimmt sie auch das Belegdatum, sofern es im Jahr der Liste liegt und du das Datum nicht selbst gewählt hast. Schon ausgefüllte Felder bleiben unverändert. Ein Hinweis im Dialog nennt die übernommenen Felder. Prüfe sie vor dem Speichern.
- Ein Beleg mit Sachspende lässt sich nicht löschen. Löse vorher die Zuordnung.
- **Für die Generalversammlung:** **PDF** erzeugt die Liste „Sachspenden <Jahr>“ mit Summe zum Vorlesen. Die Spalte **Beleg** nennt je Spende Name, Datum und Betrag der Belege. Im **Jahresabschluss-PDF** stehen die Sachspenden außerdem in einem eigenen Abschnitt „Sachspenden (nachrichtlich, nicht im Kassenbestand)“.
- Im **Bericht Generalversammlung** stehen die Sachspenden als Information unter der Einnahmen-Kostenstelle **Spenden**: je Spende Spender, Gegenstand und geschätzter Wert, darunter die Belege, am Ende die Summe. Sie zählen nicht zu den Einnahmen und ändern keinen Betrag des Berichts. Ist die Kostenstelle *Spenden* ausgeblendet oder fehlt sie, stehen die Sachspenden am Ende der Einnahmen.
- Nach dem Festschreiben sind die Sachspenden des Jahres gesperrt.

<p align="center"><img src="images/berichte/sachspenden.png" alt="Sachspenden als PDF" width="520"></p>

*Die Liste der Sachspenden zum Vorlesen bei der Generalversammlung. Beim Gasgrill nennt die Spalte „Beleg“ den angehängten Kaufbeleg.*

![Kaufbeleg mit zugeordneter Sachspende](images/windows/13_beleg_sachspende.png)

*Ein Kaufbeleg unter Belege: Er gehört zur Sachspende „Gebrauchter Gasgrill“ und braucht deshalb keine Buchung. In der Liste trägt er das Geschenk-Symbol.*

### Kassenprüfung

Die zwei Kassenprüfer prüfen mindestens einmal jährlich vor der Hauptversammlung. Mit **Prüfung erfassen** trägst du Datum, **1. und 2. Kassenprüfer** (beide Pflicht, Vorschläge aus der Mitgliederliste), Soll- und Ist-Bestand je Konto, Prüfpunkte und gegebenenfalls Beanstandungen ein. Das Protokoll entsteht als PDF.

<table>
<tr>
<td width="55%"><img src="images/windows/10_kassenpruefung.png" alt="Kassenprüfung in der App"></td>
<td width="45%"><img src="images/berichte/kassenpruefung.png" alt="Kassenprüfungsprotokoll als PDF"></td>
</tr>
<tr>
<td>Die erfassten Prüfungen im Reiter Kassenprüfung</td>
<td>Das Protokoll mit Soll und Ist je Konto und den geprüften Punkten</td>
</tr>
</table>

### Festschreiben

Nach Kassenprüfung und Entlastung schreibst du das Jahr fest. Danach können Buchungen dieses Jahres weder angelegt noch geändert werden, auch ihre Belegzuordnungen und die Sachspenden des Jahres sind gesperrt. Fehler korrigierst du im laufenden Jahr per Storno.

Die Jahre werden der Reihe nach festgeschrieben. Ist ein früheres Jahr noch offen, nennt die App es unter *Festschreiben ist noch nicht möglich*.

Ein Prüfwert (SHA-256) verkettet alle Buchungen und Belege des Jahres mit dem Vorjahr. **Unveränderbarkeit prüfen** zeigt, ob alles unverändert ist.

> **Achtung:** Festschreiben lässt sich nicht rückgängig machen. Mache es erst nach der Kassenprüfung.

### Bericht Generalversammlung

Der Kassenbericht zum Vorlesen in der Generalversammlung. Er ist aufgebaut wie ein Vortrag: Einleitung, Einnahmen und Ausgaben je Kostenstelle mit ihren Buchungen, Zusammenfassung mit Kassenbestand und Guthaben je Konto, Schlusssatz.

- **Einleitung** und **Schlusssatz** sind vorbelegt und frei änderbar. In der Einleitung steht eine Zeile je Absatz.
- Mit dem **Auge** blendest du einzelne Buchungen oder ganze Kostenstellen aus. Die Summen bleiben vollständig. Ausgeblendete Buchungen fasst die App als „weitere Posten“ zusammen. Das lässt sich unter *Zusammenfassung* abschalten.
- Mit **+** fügst du eine eigene Zeile ein, optional mit Betrag, z. B. „Das entspricht einem Gewinn von …“. Mit der **Sprechblase** schreibst du eine Bemerkung zu einer Buchung.
- Stornierte Buchungen und ihr Storno im selben Jahr zeigt der Bericht nicht, Umbuchungen auch nicht.
- Unter der Einnahmen-Kostenstelle **Spenden** stehen die Sachspenden des Jahres als Information, siehe [Sachspenden](#sachspenden).
- Alle Änderungen speichert die App je Jahr. **PDF exportieren** erzeugt den Bericht zum Ausdrucken.

<table>
<tr>
<td width="55%"><img src="images/windows/12_gv_bericht.png" alt="Bericht Generalversammlung in der App"></td>
<td width="45%"><img src="images/berichte/gv_bericht.png" alt="Kassenbericht für die Generalversammlung als PDF"></td>
</tr>
<tr>
<td>In der App: eine Bemerkung zum Zuschuss, die Sachspenden unter „Spenden“ und eine eingefügte Zeile zum Sommerfest</td>
<td>Derselbe Bericht als PDF zum Vorlesen</td>
</tr>
</table>

## 12. Einstellungen

| Bereich | Inhalt |
|---|---|
| Kasse | Feuerwehr, Abteilung, Kassenverwalter, Kommandant |
| Konten | Konten anlegen mit Name, Kontoart, Kontonummer (IBAN oder Sparbuchnummer), Anfangsbestand, aktiv/inaktiv |
| Kostenstellen | Nummer, Bezeichnung, Richtung (Einnahme/Ausgabe), aktiv/inaktiv |
| Mitglieder | Namensliste, siehe [Abschnitt 9](#9-mitglieder) |
| Gemeinde | Empfänger-E-Mail (Steueramt), Meldeturnus, Anschrift für die Rücksendung, Konto der Gemeinde für die Steuerlast (Bank, IBAN, BIC), Kontaktdaten im Formular. *Werte Gemeinde Hilzingen übernehmen* füllt die Felder vor. |
| Programm | *Beim Start nach Updates suchen* ein- oder ausschalten. **Datenordner** (nur Windows), siehe unten. |
| Datensicherung | *Jetzt sichern* und *Sicherung wiederherstellen* |

![Einstellungen](images/windows/07_einstellungen.png)

*Oben die Angaben zur Kasse, darunter die Konten mit Kontonummer, Anfangsbestand und aktuellem Stand sowie die Kostenstellen.*

### Datenordner (Windows)

Im Datenordner liegen Kassenbuch und Belege. Unter *Einstellungen → Programm → Datenordner* siehst du den Pfad.

- **Verschieben…** kopiert Datenbank und Belege in einen anderen, leeren Ordner. Dabei prüft die App jede Belegdatei per Prüfsumme. Nur wenn alles stimmt, stellt sie um und beendet sich. Starte die App danach neu. Der alte Ordner bleibt als Rückfall erhalten, bis du ihn selbst löschst.
- **Vorhandenen Ordner verwenden…** öffnet einen bestehenden Datenordner, z. B. nach einem PC-Wechsel. Ordner aus einer neueren App-Version lehnt die App ab.
- **Standard wiederherstellen** stellt wieder auf den ursprünglichen Ordner um. Dabei wird nichts zurückkopiert.
- Bei OneDrive, Dropbox, Google Drive, iCloud oder Netzlaufwerken warnt die App: Gleichzeitiger Zugriff oder Synchronisierung kann die Datenbank beschädigen. Öffne die Kasse dort nie auf zwei PCs gleichzeitig.
- Ist der gewählte Ordner beim Start nicht erreichbar (z. B. USB-Stick fehlt), startet die App mit dem Standardordner und zeigt oben einen Warnhinweis.

## 13. Häufige Fragen

### Fragen und Antworten (Q&A)

#### Am Fest wurde etwas mit Beleg direkt aus der Kasse bezahlt. Wie buche ich das?

**Kurz:** Jede Zahlung aus der Festkasse ist eine eigene Ausgabe. Die Einnahmen buchst du in voller Höhe. Verrechne Ausgaben nicht mit den Einnahmen (Bruttoprinzip). Für die Festkasse gibt es ein eigenes Konto „Barkasse“, das vor und nach dem Fest auf 0 € steht.

**Einmalig vorbereiten:** Unter *Einstellungen → Konten* legst du das Konto **Barkasse** an (Kontoart Barkasse, Anfangsbestand 0,00 €).

**Beispiel Forellenfest:** Vor dem Fest steht die Barkasse auf 0 €. Für Wechselgeld werden 300 € vom Girokonto abgehoben. Am Fest kauft jemand für 23,80 € Eis nach und bezahlt aus der Kasse, dafür gibt es einen Kassenbon. Beim Kassensturz nach dem Fest liegen 2.276,20 € in der Kasse. Alles wird auf das Girokonto eingezahlt.

| Schritt | Was passiert | So buchst du es | Barkasse danach |
|---|---|---|---|
| 1 | Wechselgeld vom Girokonto holen | **Umbuchung** von *Girokonto* auf *Barkasse*, 300,00 €, Bezeichnung „Wechselgeld Forellenfest“, Beleg „Buch“ | 300,00 € |
| 2 | Eis am Fest aus der Kasse bezahlt | Bon unter *Belege* erfassen, Art **Ausgabe**, „Beglichen durch“ leer lassen. Dann **Kassenbucheintrag erstellen**: Konto **Barkasse**, Veranstaltung *Forellenfest*, Kostenstelle für Ausgaben bei Veranstaltungen, Vorsteuer 7 % laut Bon | 276,20 € |
| 3 | Einnahmen des Festes | **Einnahme** auf **Barkasse**, Veranstaltung *Forellenfest*, Kostenstelle für Einnahmen bei Veranstaltungen. Betrag = Kasseninhalt beim Kassensturz − Wechselgeld + Ausgaben aus der Kasse, hier 2.276,20 € − 300,00 € + 23,80 € = **2.000,00 €**. Steueranteile 19 % (Getränke) und 7 % (Speisen) eintragen | 2.276,20 € |
| 4 | Kasseninhalt zur Bank bringen | **Umbuchung** von *Barkasse* auf *Girokonto*, 2.276,20 €, Bezeichnung „Einzahlung Forellenfest“, Beleg „Buch“ | **0,00 €** |

**Kontrolle:** Nach Schritt 4 muss die Barkasse im Kassenbuch (oben *Konto: Barkasse* wählen) wieder **0,00 €** zeigen. Steht dort ein anderer Betrag, fehlt eine Buchung oder der Kassensturz war falsch gezählt.

**Gut zu wissen:**
- Die Umbuchungen in Schritt 1 und 4 ändern den Gesamtbestand der Kasse nicht. Sie verschieben nur Geld zwischen den Konten.
- In der Umsatzsteuermeldung stehen die Einnahmen (2.000,00 €) und die Vorsteuer aus dem Bon. So sieht es die Gemeinde auch im Einzelnachweis.
- Mehrere Ausgaben am Fest buchst du jede für sich, mit eigenem Beleg.
- Hat jemand privat bezahlt und bekommt das Geld später zurück, ist das kein Fall für die Barkasse. Dann trägst du beim Beleg **Beglichen durch** ein, und die App merkt die Erstattung unter *Aufgaben* vor.

#### Ich habe ein iPhone oder einen Mac. Was kann ich tun?

**Kurz:** Eine App für iPhone, iPad oder Mac gibt es nicht. Die Kasse führst du am Windows-PC, Belege bringst du ohne App dorthin.

Apple lässt Apps auf dem iPhone nur über den App Store oder über von Apple freigegebene Wege zu. Beides kostet eine jährliche Gebühr und setzt einen Mac zum Bauen voraus. Darauf verzichte ich, damit die App kostenlos bleibt.

**Belege mit dem iPhone erfassen:**
1. Beleg mit der **Kamera** fotografieren oder in der App **Notizen** als PDF scannen (Notiz öffnen → Kamera-Symbol → *Dokumente scannen*). Ein Scan ist besser lesbar als ein Foto.
2. Bild oder PDF auf den Windows-PC bringen, z. B. per E-Mail an dich selbst, über einen Cloud-Ordner (OneDrive, iCloud für Windows) oder per USB-Kabel.
3. Am PC unter *Belege* → **Dateien importieren** ablegen. Danach ergänzt du Beschreibung, Betrag und Steuer und erstellst wie gewohnt den Kassenbucheintrag.

**Was ohne Android-App fehlt:** die Texterkennung auf dem Handy, Erinnerungen an offene Aufgaben auf dem Handy und der Abgleich im WLAN. Offene Aufgaben siehst du am PC beim Start.

**Mit einem Mac:** Die Windows-App läuft nicht direkt auf dem Mac. Nutze für die Kasse einen Windows-PC, z. B. den Rechner im Feuerwehrhaus.

**Tipp:** Hat jemand im Kassenteam ein Android-Handy, kann er die Begleiter-App mit dem PC koppeln und Belege darüber erfassen.

#### Weitere Fragen

**Wo liegen meine Daten?** Lokal auf deinem Gerät. Unter Windows liegen sie im Datenordner, den du unter *Einstellungen → Programm → Datenordner* siehst und verschieben kannst. Unter Android liegen sie im privaten App-Speicher. Sichere sie regelmäßig.

**Kann ich eine Buchung löschen?** Nein. Du stornierst sie, damit die Historie nachvollziehbar bleibt.

**Die App meldet „Buchung ohne Beleg“. Was tun?** Ordne der Buchung einen Beleg zu oder erstelle einen Eigenbeleg.

**Die E-Mail an die Gemeinde wurde nicht gesendet.** Die App öffnet nur eine fertige Nachricht. Du musst sie in deinem Mailprogramm absenden.

**Der Sync findet das Handy nicht.** Prüfe, ob beide Geräte im selben WLAN sind und das Handy auf *Bereit zum Abgleich* steht. Ein WLAN mit Geräteisolierung (Gästenetz) blockiert den Abgleich.

**Gibt es eine Datensicherung?** Ja. Unter *Einstellungen → Datensicherung* erstellt **Jetzt sichern** eine Datei (*.kkasse) mit Kassenbuch, Einstellungen und allen Belegen. **Sicherung wiederherstellen** spielt sie beim nächsten Start wieder ein. Lege die Sicherung auf einen USB-Stick oder ein anderes Laufwerk.

**Wie nehme ich Sachspenden auf?** Unter *Berichte → Sachspenden*, siehe [Sachspenden](#sachspenden). Sachspenden gehören nicht ins Kassenbuch.

**Warum fragt die App nach einer neuen Version, wenn ich für das nächste Jahr buche?** Jede Version unterstützt die Wirtschaftsjahre bis zu einem festen Jahr (diese Version bis 2027). Für spätere Jahre sind übergangsweise 10 Buchungen und Sachspenden erlaubt. Ab der 11. sperrt die App: Ein Fenster „Neue Version erforderlich“ meldet, dass nicht gespeichert wurde, und bietet ebenfalls **Jetzt herunterladen** an. Deine Eingaben bleiben im Dialog stehen. Nach jeder Übergangs-Erfassung erscheint ein Fenster, das du bestätigen musst. **Verstanden, mache ich später** schließt es, **Jetzt herunterladen** öffnet die Download-Seite der neuesten Version im Browser. In beiden Fällen ist die Erfassung gespeichert. Hast du dich im Jahr vertippt, korrigiere die Buchung per Storno.

**Darf ich die App weitergeben?** Ja, die unveränderte Installationsdatei darf kostenlos weitergegeben werden. Details stehen unter [Copyright und Nutzung](#copyright-und-nutzung).

**Ersetzt die App eine Steuerberatung?** Nein. Wie die Kasse geführt und die Umsatzsteuer gemeldet wird, stimmst du mit deiner Gemeinde ab. Siehe auch den [Haftungsausschluss](#haftungsausschluss).

**Mir fehlt eine Funktion oder etwas sollte anders sein.** Änderungswünsche oder Anfragen nach neuen Funktionen schickst du gern an [info.mdreher@gmx.de](mailto:info.mdreher@gmx.de). Ich versuche, sie nach Möglichkeit umzusetzen.

**Was kostet die App?** Nichts. Die App ist in meiner Freizeit entstanden. Damit sie langfristig gepflegt werden kann und kostenlos bleibt, freue ich mich über freiwillige Unterstützung, am liebsten jedes Jahr. Wie du das Projekt unterstützen kannst, steht in der [Kurzübersicht](KURZUEBERSICHT.md#unterstützen).

## Copyright und Nutzung

© 2026 Martin Dreher. Alle Rechte vorbehalten.

- Die App darf von Feuerwehren, ihren Abteilungen und Kassierern kostenlos genutzt werden, auch auf mehreren Geräten.
- Die unveränderte Installationsdatei darf kostenlos weitergegeben werden. Bitte verweise am besten auf die offizielle Download-Seite, damit alle die aktuelle Version bekommen.
- Verkauf, Vermietung, Weitergabe gegen Entgelt sowie veränderte oder umbenannte Fassungen sind nur mit schriftlicher Erlaubnis des Rechteinhabers erlaubt.
- Logo und Name „Kameradschaftskasse“ gehören zur App und dürfen nicht für andere Produkte verwendet werden.
- Die verwendeten Open-Source-Bibliotheken stehen unter ihren eigenen Lizenzen (in der App unter *Info → Lizenzen verwendeter Bibliotheken*).

## Quellen

Die Rechtsangaben in der App stammen aus diesen amtlichen Quellen. Die Kameradschaftskasse ist keine Anwendung einer Behörde und steht in keiner Verbindung zu einer Behörde.

- [§ 12 UStG (Steuersätze 19 % und 7 %)](https://www.gesetze-im-internet.de/ustg_1980/__12.html), Bundesministerium der Justiz
- [§ 2b UStG (Öffentliche Hand)](https://www.gesetze-im-internet.de/ustg_1980/__2b.html), Bundesministerium der Justiz
- [Feuerwehrgesetz Baden-Württemberg, § 18 (Kameradschaftskasse)](https://www.landesrecht-bw.de/perma?d=jlr-FeuerwGBW2010pP18), Landesrecht Baden-Württemberg
- [Gemeinde Hilzingen (Formulare der Gemeindeverwaltung)](https://www.hilzingen.de/wegweiser/formulare/), Gemeinde Hilzingen

## Haftungsausschluss

Die Kameradschaftskasse wird kostenlos und ohne Gewähr bereitgestellt. Sie unterstützt dich bei der Kassenführung, ersetzt aber keine steuerliche, rechtliche oder buchhalterische Beratung und keine Prüfung durch die Gemeinde oder das Finanzamt.

- Die Kameradschaftskasse ist keine Anwendung einer Behörde und steht in keiner Verbindung zu einer Behörde. Der Entwickler ist eine Privatperson und vertritt weder eine Gemeinde noch das Finanzamt oder eine andere staatliche Stelle. Die amtlichen Quellen der Rechtsangaben stehen im Abschnitt [Quellen](#quellen).
- Prüfe Buchungen, Berechnungen, Umsatzsteuermeldungen, Berichte und Exporte vor der Weitergabe selbst auf Richtigkeit und Vollständigkeit. Für den Inhalt der Kassenführung und der Meldungen sind der Kassier und die Feuerwehr bzw. die Gemeinde verantwortlich.
- Die Datensicherung liegt bei dir. Alle Daten liegen nur auf deinen Geräten, es gibt keine Cloud-Kopie.
- Der Entwickler haftet nicht für Schäden, die aus der Nutzung der App, aus Fehlern oder aus Datenverlust entstehen, soweit das gesetzlich zulässig ist. Unberührt bleibt die Haftung bei Vorsatz und grober Fahrlässigkeit, bei Verletzung von Leben, Körper oder Gesundheit sowie nach zwingenden gesetzlichen Vorschriften.
