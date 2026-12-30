<p align="center"><img src="images/logo.svg" alt="Kameradschaftskasse" width="420"></p>

# Kameradschaftskasse – Kurzübersicht

Kassenbuch, Belege, Umsatzsteuermeldung und Jahresabschluss für die Kameradschaftskasse einer Freiwilligen Feuerwehr (Sondervermögen nach § 18 Feuerwehrgesetz Baden-Württemberg).

## Das Wichtigste

- **Kostenlos**, ohne Werbung und ohne Einschränkungen. Das Projekt wird durch freiwillige Unterstützung getragen, siehe [Unterstützen](#unterstützen).
- **Lokal**: alle Daten bleiben auf deinen Geräten. Kein Server, keine Cloud, kein Konto.
- **Windows** ist die Hauptinstanz des Kassiers. **Android** ist der Begleiter für unterwegs.
- Entwickelt für die Feuerwehr Weiterdingen. Kasse, Gemeinde, Kostenstellen und Formular sind einstellbar, damit andere Wehren die App nutzen können.

![Ablauf von Beleg bis Umsatzsteuermeldung](images/ablauf.svg)

## So sieht es aus

![Kassenbuch der Windows-App](images/windows/02_kassenbuch.png)

*Das Kassenbuch: eine Spalte je Kostenstelle, das Symbol neben der Belegnummer zeigt, ob der Beleg vorliegt.*

<table>
<tr>
<td width="50%"><img src="images/windows/04_veranstaltungen.png" alt="Veranstaltung mit Umsatzsteuer"></td>
<td width="25%"><img src="images/android/01_aufgaben.png" alt="Aufgaben auf dem Handy"></td>
<td width="25%"><img src="images/android/02_belege.png" alt="Belege auf dem Handy"></td>
</tr>
<tr>
<td>Ein Fest mit Umsatzsteuer, Vorsteuer und Steuerlast an die Gemeinde</td>
<td>Handy: offene Aufgaben</td>
<td>Handy: Belege scannen</td>
</tr>
</table>

Alle Bildschirme und Ausdrucke mit Erklärungen: [Rundgang in Bildern](BILDER.md). Die Beispieldaten sind erfunden.

## Was die App kann

| Bereich | Funktion |
|---|---|
| Kassenbuch | Einnahmen, Ausgaben, Umbuchungen mit Kostenstellen, mehreren Konten und laufendem Kassenstand. Korrektur nur per Storno. |
| Kontoauszug-Import | Umsätze der Bank einlesen (CAMT-XML, CSV, MT940, alle Sparkassen-Exporte), Abgleich mit dem Kassenbuch, Regeln für wiederkehrende Posten wie Gebühren oder Homepage. Zeigt, was im Kassenbuch noch fehlt. |
| Belege | Scannen und Fotografieren (Android), Datei-Import (PDF, Bild, XML), Eigenbelege als PDF für Ausgaben ohne Quittung und zur Ermittlung von Einnahmen (z. B. Festerlös aus der Bargeldeinzahlung), Prüfsumme gegen Veränderung. |
| E-Rechnungen | XRechnung und ZUGFeRD anzeigen. |
| Veranstaltungen | Je Veranstaltung eigene Buchungen, Art bestimmt die Umsatzsteuerpflicht. Gewinn ohne und mit Abführung der Umsatzsteuer. |
| Umsatzsteuer | Anteile 19 % und 7 % je Buchung, Meldung als PDF im Aufbau des Gemeindeformulars, fertige E-Mail an die Gemeinde. |
| Aufgaben | Offene Posten (z. B. „Kamerad XY bekommt noch 30 €“), Erinnerungen, Hinweise der Kasse. |
| Berichte | Jahresabschluss mit Plan und Ist und Einzelnachweis, Vermögensübersicht, Wirtschaftsplan, Inventar, Sachspenden mit Kaufbelegen, Protokoll der Kassenprüfung mit zwei Prüfern, Bericht zum Vorlesen in der Generalversammlung. Kassenbuch als CSV und Prüfungsunterlagen als ZIP. |
| Daten | Datensicherung als eine Datei, Datenordner wählbar (Windows). |
| Festschreiben | Wirtschaftsjahr unveränderbar abschließen (GoBD), Prüfwert über alle Buchungen und Belege. |
| Sync | Abgleich Handy ↔ PC im WLAN, verschlüsselt, ohne Internet. Das Handy zeigt danach Kassenstand und Ergebnisse der Feste. |

## Installation

**Windows 10/11 (64 Bit):** `Kameradschaftskasse-Setup-x.y.z (build n).exe` unter [Releases](https://github.com/M-Dreher/kameradschaftskasse/releases/latest) herunterladen und starten. Bei der SmartScreen-Meldung auf *Weitere Informationen → Trotzdem ausführen* klicken. Administratorrechte sind nicht nötig. Ein Update installierst du einfach über die vorhandene Installation, die Daten bleiben erhalten.

**Android:** Die App wird über Google Play verfügbar sein, zurzeit läuft noch die Testphase. Für die Testversion schickst du die E-Mail-Adresse deines Google-Kontos an [info.mdreher@gmx.de](mailto:info.mdreher@gmx.de). Ich schalte dich frei und schicke dir den Link zur Teilnahme.

## In fünf Schritten starten

1. App installieren und starten. Der Einrichtungsassistent erscheint.
2. Feuerwehr, Kasse, erstes Konto mit Anfangsbestand und Kostenstellen festlegen.
3. Unter *Einstellungen → Gemeinde* E-Mail-Adresse des Steueramts und Meldeturnus eintragen.
4. Mitgliederliste einfügen (optional) und Handy per QR-Code koppeln (optional).
5. Erste Buchung anlegen und den Beleg zuordnen.

## Wünsche und Ideen

Änderungswünsche oder Anfragen nach neuen Funktionen schickst du gern an [info.mdreher@gmx.de](mailto:info.mdreher@gmx.de). Ich versuche, sie nach Möglichkeit umzusetzen.

## Weiterlesen

- [Rundgang in Bildern](BILDER.md) ([HTML](BILDER.html))
- [Benutzerhandbuch](BENUTZERHANDBUCH.md) ([HTML](BENUTZERHANDBUCH.html))
- [Informationen für die Gemeinde](GEMEINDE.md) ([HTML](GEMEINDE.html))
- [Datenschutzerklärung](DATENSCHUTZ.md) ([HTML](DATENSCHUTZ.html))

## Unterstützen

Die Kameradschaftskasse ist in meiner Freizeit entstanden, an vielen Abenden und Wochenenden. Sie soll Kassiererinnen und Kassierern die Arbeit leichter machen, damit mehr Zeit für die Kameradschaft bleibt.

Mein großer Wunsch ist, dass die App **dauerhaft kostenlos** bleibt und trotzdem gut gepflegt wird: Anpassungen an neue Vorgaben und Formulare, Fehlerbehebungen, neue Versionen von Windows und Android. Das gelingt, wenn sich das Projekt über freiwillige Unterstützung trägt.

Wenn die App eurer Wehr hilft, freue ich mich sehr über eine freiwillige Unterstützung. Am meisten hilft eine regelmäßige, zum Beispiel einmal im Jahr nach dem Jahresabschluss. Schon ein kleiner Betrag macht viel aus, wenn viele Wehren mitmachen.

**Bankverbindung und Hinweise:** [Unterstützen](https://m-dreher.github.io/kameradschaftskasse/)

Eine Spendenquittung kann ich leider nicht ausstellen, da hinter dem Projekt kein gemeinnütziger Verein steht.

Herzlichen Dank an alle, die das Projekt unterstützen!

## Copyright und Nutzung

© 2026 Martin Dreher. Alle Rechte vorbehalten. Die App darf von Feuerwehren kostenlos genutzt und unverändert kostenlos weitergegeben werden. Verkauf und veränderte Fassungen nur mit schriftlicher Erlaubnis. Details: [Benutzerhandbuch](BENUTZERHANDBUCH.md#copyright-und-nutzung).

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
