<p align="center"><img src="images/logo.svg" alt="Kameradschaftskasse" width="420"></p>

# Kameradschaftskasse – Rundgang in Bildern

Diese Seite zeigt die App und ihre Ausdrucke an einem Beispiel. Alle Namen, Beträge und Kontostände sind **erfunden**: die „Freiwillige Feuerwehr Musterstadt, Abteilung Oberdorf“ gibt es nicht.

**Inhalt**

1. [Windows-App](#1-windows-app)
2. [Android-App](#2-android-app)
3. [Ausdrucke und Berichte](#3-ausdrucke-und-berichte)

---

## 1. Windows-App

Am Windows-PC führt der Kassier die Kasse: Kassenbuch, Belege, Meldungen und Berichte.

### Begrüßung mit offenen Aufgaben

![Startdialog mit offenen Aufgaben](images/windows/08_start_erinnerung.png)

Beim Start zeigt die App, was noch zu tun ist: offene Auslagen, überfällige Meldungen und Buchungen ohne Beleg. **Zu den Aufgaben** springt direkt in die Liste, **Später** schließt den Hinweis.

### Übersicht

![Übersicht](images/windows/01_uebersicht.png)

Die Startseite zeigt den Kassenstand mit allen Konten, die offenen Aufgaben und offene Umsatzsteuermeldungen. Gibt es eine neue Version, erscheint hier auch ein Hinweis zum Herunterladen.

### Kassenbuch

![Kassenbuch](images/windows/02_kassenbuch.png)

Oben stehen Anfangsbestand, Einnahmen, Ausgaben, Kassenstand und die Zahl der Buchungen ohne Belegdatei. Jede Kostenstelle hat eine eigene Spalte. Das Symbol neben der Belegnummer zeigt, ob eine Belegdatei zugeordnet ist (grüne Büroklammer, ein Klick öffnet den Beleg) oder fehlt (oranges Ausrufezeichen). Neue Buchungen legst du rechts unten mit **Buchung** an. Oben rechts liest **Kontoauszug importieren** die Umsätze der Bank ein und zeigt, was im Kassenbuch noch fehlt.

### Belege

![Belege mit geöffnetem Beleg](images/windows/03_belege.png)

Links stehen alle Belege, rechts der gewählte Beleg mit seinen Angaben und dem Dokument. Die grüne Meldung „Datei unverändert“ bestätigt über die Prüfsumme, dass die Datei seit dem Ablegen nicht verändert wurde. **Kassenbucheintrag erstellen** legt aus dem Beleg eine Buchung an.

### Veranstaltung mit Umsatzsteuer

![Veranstaltung Sommerfest](images/windows/04_veranstaltungen.png)

Für jedes Fest berechnet die App Einnahmen, Ausgaben und den Gewinn, einmal ohne und einmal mit Abführung der Umsatzsteuer an die Gemeinde. Die Tabelle **Umsatzsteuer** folgt dem Formular der Gemeinde: Umsätze 19 % und 7 %, Vorsteuer und die Steuerlast an die Gemeinde. Darunter stehen alle Buchungen des Festes mit ihren Steueranteilen. **Meldung als PDF** und **E-Mail an Gemeinde vorbereiten** erstellen die Meldung.

### Aufgaben

![Aufgaben](images/windows/05_aufgaben.png)

Oben stehen die Hinweise, die die App selbst erzeugt, darunter die offenen Aufgaben, etwa die Erstattung von Auslagen. Abgehakte Aufgaben wandern nach **Erledigt**.

### Berichte: Jahresabschluss

![Jahresabschluss](images/windows/06_berichte.png)

Der Jahresabschluss zeigt Anfangsbestand, Einnahmen und Ausgaben je Kostenstelle, den Endbestand je Konto und das Ergebnis der rechnerischen Probe. Über **PDF** entsteht der Kassenbericht, auf Wunsch mit Einzelnachweis der Buchungen. **Kassenbuch als CSV (Excel)** speichert die Buchungen für Excel, **Prüfungsunterlagen (ZIP)** packt Kassenbuch, Bericht, Vermögensübersicht und alle Belege für die Kassenprüfer in eine Datei. Die Reiter oben führen zu Vermögensübersicht, Wirtschaftsplan, Inventar, Sachspenden, Festschreiben, Kassenprüfung und zum Bericht für die Generalversammlung.

### Berichte: Vermögensübersicht

![Vermögensübersicht](images/windows/11_vermoegensuebersicht.png)

Das Geldvermögen der Kasse zum 31.12. nach dem Muster der LFV-Handreichung: der Kassenstand auf Girokonto und Barkasse, der Rücklagenbestand auf dem Sparkonto und die Summe des Sondervermögens. Die rechnerische Probe vergleicht die Summe mit dem Kassenbuch.

### Berichte: Wirtschaftsplan

![Wirtschaftsplan](images/windows/09_wirtschaftsplan.png)

Je Kostenstelle trägst du den Ansatz für das Jahr ein. **Ist als Vorschlag** übernimmt die Werte des Vorjahres. Rücklagenentnahme und Rücklagenzuführung berechnet die App selbst (Zeilen mit „(automatisch)“), sodass die Summe der Einnahmen immer der Summe der Ausgaben entspricht. Der Plan erscheint später im Jahresabschluss neben dem Ist.

### Berichte: Kassenprüfung

![Kassenprüfung](images/windows/10_kassenpruefung.png)

Die beiden Kassenprüfer erfassen hier ihre Prüfung. Daraus entsteht das Prüfprotokoll als PDF.

### Berichte: Bericht Generalversammlung

![Bericht für die Generalversammlung](images/windows/12_gv_bericht.png)

Der Kassenbericht zum Vorlesen: Kostenstellen mit ihren Buchungen. Mit dem Auge blendest du Buchungen aus, mit **+** fügst du eigene Zeilen ein, mit der Sprechblase eine Bemerkung. Im Beispiel steht beim Zuschuss ein Dank an die Gemeinde, unter „Spenden“ stehen die Sachspenden mit dem Kaufbeleg, und unter den Festeinnahmen steht eine eingefügte Zeile zum Gewinn. **PDF exportieren** erzeugt den Bericht.

### Beleg einer Sachspende

![Kaufbeleg mit zugeordneter Sachspende](images/windows/13_beleg_sachspende.png)

Ein Kaufbeleg, der zur Sachspende „Gebrauchter Gasgrill“ gehört. Er braucht keine Buchung, die App weist ihn deshalb nicht als „ohne Buchung“ aus. In der Liste trägt er das Geschenk-Symbol. **Sachspende zuordnen** verbindet einen Beleg mit einer vorhandenen oder neuen Sachspende.

### Kontoauszug importieren

![Kontoauszug importieren mit Detailbereich](images/windows/14_kontoauszug_import.png)

Die Umsätze der Bank im Abgleich mit dem Kassenbuch: Wiederkehrende Posten wie Kontoführung oder Homepage hat eine Regel schon vorbelegt, die Spende fehlt noch, zwei Zeilen sind vermutlich schon gebucht und lassen sich mit der Buchung verknüpfen. Rechts stehen zur gewählten Zeile die Buchungen in der Nähe und die Belege ohne Buchung. **Übernehmen** legt die Buchungen an und hängt den Kontoauszug als Beleg an.

### Kontoauszug als Tabelle

![Kontoauszug als Tabelle](images/windows/15_kontoauszug_tabelle.png)

Ein Klick auf die Büroklammer einer importierten Buchung öffnet den Kontoauszug als Tabelle und springt zur passenden Zeile. Die Originaldatei lässt sich herunterladen oder mit einem anderen Programm öffnen.

### Eigenbeleg für eine Einnahme

![Eigenbeleg als Einnahme-Ermittlung](images/windows/16_eigenbeleg_einnahme.png)

Ein Eigenbeleg kann auch eine Einnahme herleiten, hier den Erlös des Sommerfests aus dem Kassensturz der Festkasse. Schon gebuchte Posten wie Wechselgeld und Tombola übernimmst du mit dem Listen-Symbol, die App zieht sie ab.

### Einstellungen

![Einstellungen](images/windows/07_einstellungen.png)

Hier pflegst du die Angaben zur Kasse, die Konten mit Anfangsbestand und die Kostenstellen. Weiter unten folgen Mitglieder, Gemeinde, Programm und Datensicherung.

---

## 2. Android-App

Das Handy ist der Begleiter für unterwegs. Es zeigt nur Aufgaben, Belege, Sync und Info, aber kein Kassenbuch.

<table>
<tr>
<td width="50%"><img src="images/android/01_aufgaben.png" alt="Aufgaben auf dem Handy"></td>
<td width="50%"><img src="images/android/02_belege.png" alt="Belege auf dem Handy"></td>
</tr>
<tr>
<td><b>Aufgaben:</b> offene Posten mit Betrag und Fälligkeit. Am Fälligkeitstag kommt um 9 Uhr eine Benachrichtigung.</td>
<td><b>Belege:</b> mit <b>Scannen</b>, Kamera oder Büroklammer erfasst du neue Belege. Sie gehen beim nächsten Sync an den PC.</td>
</tr>
<tr>
<td><img src="images/android/03_sync.png" alt="Sync auf dem Handy"></td>
<td><img src="images/android/04_info.png" alt="Info auf dem Handy"></td>
</tr>
<tr>
<td><b>Sync:</b> einmal per QR-Code mit dem PC koppeln, danach im WLAN abgleichen. Nach dem Abgleich zeigt <b>Aktuelle Zahlen</b> Kassenstand und Ergebnisse der Feste.</td>
<td><b>Info:</b> Version, Projektseite, Datenschutz und Haftungsausschluss.</td>
</tr>
<tr>
<td><img src="images/android/05_zahlen.png" alt="Aktuelle Zahlen auf dem Handy"></td>
<td></td>
</tr>
<tr>
<td><b>Aktuelle Zahlen:</b> Kassenstand je Konto, das Jahr und die Feste, so wie sie beim letzten Abgleich am PC standen.</td>
<td></td>
</tr>
</table>

---

## 3. Ausdrucke und Berichte

Alle Ausdrucke entstehen als PDF im Format A4 und lassen sich drucken, ablegen oder per E-Mail weitergeben.

### Umsatzsteuermeldung an die Gemeinde

<table>
<tr>
<td width="50%"><img src="images/berichte/ust_meldung_1.png" alt="Umsatzsteuermeldung, Seite 1"></td>
<td width="50%"><img src="images/berichte/ust_meldung_2.png" alt="Umsatzsteuermeldung, Seite 2"></td>
</tr>
</table>

**Seite 1** ist das Meldeformular: Veranstaltung, Umsätze 19 % und 7 %, Vorsteuer und die Steuerlast mit der Bankverbindung der Gemeinde. **Seite 2** ist der Einzelnachweis mit allen Buchungen der Veranstaltung. Die App legt das PDF unter *Belege* ab und bereitet die E-Mail an das Steueramt vor.

**Solange die Buchungen des Festes nicht abgeschlossen sind**, trägt die Meldung auf beiden Seiten das Wasserzeichen „ENTWURF“. Mit **Buchungen abschließen** in der Veranstaltung verschwindet es.

<p align="center"><img src="images/berichte/ust_meldung_entwurf.png" alt="Umsatzsteuermeldung als Entwurf mit Wasserzeichen" width="420"></p>

*Dieselbe Meldung als Entwurf: Das Wasserzeichen verhindert, dass ein unfertiger Stand versehentlich an die Gemeinde geht.*

### Jahresabschluss (Kassenbericht)

![Jahresabschluss als PDF](images/berichte/jahresabschluss.png)

Der Kassenbericht für den Feuerwehrausschuss und die Hauptversammlung: Bestände am Anfang und Ende, Einnahmen und Ausgaben je Kostenstelle mit Plan und Ist, die Kontostände und die Sachspenden als eigener Abschnitt. Solange das Jahr nicht festgeschrieben ist, trägt der Bericht das Wasserzeichen „ENTWURF“.

### Vermögensübersicht

![Vermögensübersicht als PDF](images/berichte/vermoegensuebersicht.png)

Kassenstand und Rücklagenbestand zum 31.12. mit Kontrollsummen und Feldern für die Unterschriften von Kassenverwalter, Kommandant, beiden Kassenprüfern und den Beschluss der Versammlung. Solange das Jahr nicht festgeschrieben ist, trägt sie das Wasserzeichen „ENTWURF“.

### Kassenbericht für die Generalversammlung

![Kassenbericht für die Generalversammlung](images/berichte/gv_bericht.png)

Der Bericht zum Vorlesen: Einleitung, Einnahmen und Ausgaben je Kostenstelle mit den Buchungen, eigene Zeilen und Bemerkungen. Unter „Spenden“ stehen die Sachspenden nachrichtlich mit ihrem Kaufbeleg. Sie gehen in keine Summe ein.

### Wirtschaftsplan

![Wirtschaftsplan als PDF](images/berichte/wirtschaftsplan.png)

Der Plan für das neue Jahr mit dem Ist des Vorjahres zum Vergleich. Der Plan ist ausgeglichen: Die Summe der Einnahmen entspricht der Summe der Ausgaben. Den Unterschied gleicht die Rücklagenzuführung (oder bei einem Fehlbetrag die Rücklagenentnahme) automatisch aus.

### Kassenprüfungsprotokoll

![Kassenprüfungsprotokoll](images/berichte/kassenpruefung.png)

Soll- und Ist-Bestand je Konto, die geprüften Punkte und das Ergebnis, mit Unterschriftsfeldern für beide Kassenprüfer.

### Eigenbeleg

![Eigenbeleg](images/berichte/eigenbeleg.png)

Für Ausgaben ohne Quittung, etwa Gutscheine oder Trinkgeld: Positionen mit Zweck und Empfänger, Begründung und Unterschriftsfelder.

### Eigenbeleg zur Ermittlung einer Einnahme
![Eigenbeleg zur Ermittlung einer Einnahme](images/berichte/eigenbeleg_einnahme.png)
Der Erlös des Sommerfests: Kassensturz der Festkasse abzüglich Wechselgeld und Tombola. Die Spalte „Gebucht unter“ nennt die Beleg-Nr. der verrechneten Buchungen.

### Inventarverzeichnis

![Inventarverzeichnis](images/berichte/inventar.png)

Alle Gegenstände der Kasse mit Anzahl, Anschaffung, Standort und Wert zum Stichtag.

### Sachspenden

![Sachspenden](images/berichte/sachspenden.png)

Die Liste der Sachspenden des Jahres mit Summe, zum Vorlesen bei der Hauptversammlung. Die Spalte **Beleg** nennt die angehängten Kaufbelege mit Datum und Betrag, im Beispiel beim Gasgrill. Sachspenden stehen nicht im Kassenbuch.

---

Weiterlesen: [Kurzübersicht](KURZUEBERSICHT.md) · [Benutzerhandbuch](BENUTZERHANDBUCH.md) · [Informationen für die Gemeinde](GEMEINDE.md)
