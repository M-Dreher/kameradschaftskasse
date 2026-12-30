<p align="center"><img src="images/logo.svg" alt="Kameradschaftskasse" width="420"></p>

# Kameradschaftskasse – Informationen für die Gemeinde

Diese Seite stellt das Programm „Kameradschaftskasse“ der Gemeindeverwaltung, dem Gemeinderat und den Feuerwehrabteilungen vor. Sie erklärt, was die App leistet, wie sie arbeitet und was sie für die Gemeinde bedeutet.

## 1. Worum es geht

Feuerwehren in Baden-Württemberg führen eine Kameradschaftskasse als Sondervermögen nach § 18 Feuerwehrgesetz. Seit die Gemeinden Umsatzsteuer auf öffentliche Feste der Kameradschaftskassen abführen müssen, kommen zur Kassenführung weitere Aufgaben hinzu: Belege sauber ablegen, Umsätze und Vorsteuer je Veranstaltung ermitteln, die Meldung fristgerecht an die Gemeinde schicken.

Die Kameradschaftskasse unterstützt die Kassierer dabei mit einem Programm für Windows und Android. Sie wurde zuerst für die Freiwillige Feuerwehr Weiterdingen entwickelt (Gemeinde Hilzingen) und orientiert sich am Meldeformular der Gemeinde und an der Handreichung „Kameradschaftskassen“ des Landesfeuerwehrverbands Baden-Württemberg (2. Auflage, 2026).

![Ablauf von Beleg bis Umsatzsteuermeldung](images/ablauf.svg)

## 2. Was die Gemeinde davon hat

| Nutzen | Wie |
|---|---|
| Einheitliche, vollständige Meldungen | Die Umsatzsteuermeldung entsteht als PDF im Aufbau des Gemeindeformulars, mit Einzelnachweis aller Buchungen der Veranstaltung. |
| Weniger Rückfragen | Umsätze 19 % und 7 %, Vorsteuer und Ergebnis werden einheitlich berechnet. Die Meldung ist rechnerisch geprüft. |
| Belege lückenlos | Keine Buchung ohne Beleg. Die App weist Buchungen ohne Beleg aus. |
| Nachvollziehbarkeit | Buchungen werden nie gelöscht, sondern storniert. Abgeschlossene Jahre sind unveränderbar und mit einem Prüfwert versehen. |
| Fristen im Blick | Die Meldefrist richtet sich nach dem Meldeturnus der Gemeinde. Die App erinnert an offene und überfällige Meldungen. |
| Prüfbare Kasse | Jahresabschluss mit Einzelnachweis, Vermögensübersicht, Wirtschaftsplan, Inventar und Kassenprüfprotokoll lassen sich als PDF ausgeben. Für die Kassenprüfer gibt es alle Unterlagen eines Jahres samt Belegen als eine ZIP-Datei. |

## 3. So funktioniert die Umsatzsteuermeldung

1. Der Kassier ordnet jede Veranstaltung einer **Art** zu. Öffentliche Feste, Verkäufe und Sammlungen mit Entgelt gelten als umsatzsteuerpflichtig. Interne Veranstaltungen, Ausflüge und die Floriansstube nicht.
2. Bei jeder Buchung einer pflichtigen Veranstaltung gibt er an, wie viel vom Betrag mit **19 %** (Getränke) und **7 %** (Speisen) besteuert wird. Der Rest, etwa Spenden oder Pfand, ist nicht steuerbar.
3. Bei Ausgaben trägt er die **Vorsteuer** laut Rechnung ein. Die App weist darauf hin, dass über 250 € eine Rechnung mit ausgewiesener Steuer nötig ist.
4. Die App berechnet für jede Veranstaltung:
   - Umsätze 19 % und 7 %: netto, Mehrwertsteuer, brutto
   - Vorsteuer 19 % und 7 %
   - **Steuerlast an die Gemeinde** oder **Steuererstattung**
5. Sie erstellt das **PDF der Meldung** und eine **fertige E-Mail** an das Steueramt. Der Kassier sendet sie selbst aus seinem Postfach.
6. Der Kassier markiert die Veranstaltung als gemeldet. Der Verlauf bleibt gespeichert.

![Veranstaltung mit Umsatzsteuer in der App](images/windows/04_veranstaltungen.png)

*So sieht der Kassier ein Fest in der App: Gewinn ohne und mit Abführung der Umsatzsteuer, die Umsatzsteuer und alle zugehörigen Buchungen (Beispieldaten).*

**Was die Gemeinde erhält:** ein PDF mit zwei Seiten, im Aufbau des Gemeindeformulars.

<table>
<tr>
<td width="50%"><img src="images/berichte/ust_meldung_1.png" alt="Umsatzsteuermeldung, Seite 1"></td>
<td width="50%"><img src="images/berichte/ust_meldung_2.png" alt="Umsatzsteuermeldung, Seite 2"></td>
</tr>
<tr>
<td>Seite 1: Meldeformular mit Umsätzen 19 % und 7 %, Vorsteuer und Steuerlast</td>
<td>Seite 2: Einzelnachweis aller Buchungen der Veranstaltung</td>
</tr>
</table>

**Rechenweg:** netto = brutto / (1 + Satz), kaufmännisch auf den Cent gerundet. Steuer = brutto − netto. Zwischenrundungen entfallen, damit keine Differenzen entstehen. Das entspricht der Rechnung im Excel-Formular der Gemeinde (netto × Satz). Die Handreichung des LFV rundet in einem Beispiel zwischendurch. Dadurch kann ein Ergebnis um wenige Cent abweichen.

**Hinweis zur Helferverpflegung:**
- **Kostenlos ausgegebene Verpflegung** wird getrennt eingekauft und ohne Vorsteuer gebucht. Es gibt dann weder Vorsteuerabzug noch Besteuerung.
- **Eigenverzehr gegen Eigenanteil:** Zahlen die Kameraden für ihren Verzehr am Fest einen Eigenanteil, wird dieser wie ein Verkauf an Gäste als Einnahme der Veranstaltung mit 19 % (Getränke) bzw. 7 % (Speisen) gebucht. Er erscheint damit in der Umsatzsteuermeldung, und die Vorsteuer aus dem gemeinsamen Einkauf bleibt abziehbar. Liegt der Eigenanteil deutlich unter dem Einkaufspreis, stimmt die Feuerwehr mit der Gemeinde ab, ob der Einkaufspreis als Mindestwert anzusetzen ist.

### Einstellungen für die Gemeinde

Die Gemeinde muss nichts installieren. Der Kassier trägt in der App ein:

- E-Mail-Adresse des Steueramts
- Meldeturnus der Gemeinde (monatlich, vierteljährlich, jährlich), daraus ergibt sich die Meldefrist
- Anschrift für die Rücksendung und Kontaktdaten im Formular
- Bankverbindung der Gemeinde für die Steuerlast

Für die Gemeinde Hilzingen gibt es eine Schaltfläche, die die Werte übernimmt. Andere Gemeinden tragen ihre Werte einmalig selbst ein.

## 4. Was die Kasse sonst noch abbildet

![Kassenjahr](images/jahreslauf.svg)

- **Kassenbuch** mit mehreren Konten (z. B. Girokonto, Sparbuch, Barkasse), Kostenstellen und laufendem Kassenstand. Die Kostenstellen sind konfigurierbar, es gibt Vorlagen nach Weiterdingen und nach der LFV-Handreichung.
- **Belege** per Scan, Foto oder Datei. Eigenbelege für Ausgaben ohne Quittung und zur nachvollziehbaren Ermittlung von Einnahmen, z. B. des Festerlöses aus einer Bargeldeinzahlung. E-Rechnungen (XRechnung, ZUGFeRD) werden angezeigt.
- **Kontoauszug-Import:** Die Umsätze der Bank (CAMT, CSV, MT940) werden mit dem Kassenbuch abgeglichen. Die App zeigt, was noch nicht gebucht ist. Der Kontoauszug wird als Beleg zu den Buchungen abgelegt.
- **Vier-Augen-Prinzip:** Bei Ausgaben wird festgehalten, wer sie angeordnet hat.
- **Wirtschaftsplan** vor Jahresbeginn, im Jahresabschluss neben dem Ist.
- **Vermögensübersicht** zum 31.12. nach dem Muster der LFV-Handreichung: Kassenstand und Rücklagenbestand.
- **Inventar** der Kasse mit Zu- und Abgängen.
- **Sachspenden** nachrichtlich, mit Kaufbelegen als Wertnachweis. Spenden über 50 € kann der Kassier aus der App per E-Mail zur Freigabe bei der Gemeinde einreichen.
- **Kassenprüfung** mit Protokoll als PDF.
- **Festschreiben** des Wirtschaftsjahres nach der Prüfung (GoBD-orientiert): Ein SHA-256-Prüfwert verkettet Buchungen und Belege des Jahres mit dem Vorjahr. Spätere Änderungen fallen bei der Prüfung auf.

<table>
<tr>
<td width="33%"><img src="images/berichte/jahresabschluss.png" alt="Jahresabschluss als PDF"></td>
<td width="33%"><img src="images/berichte/wirtschaftsplan.png" alt="Wirtschaftsplan als PDF"></td>
<td width="33%"><img src="images/berichte/kassenpruefung.png" alt="Kassenprüfungsprotokoll als PDF"></td>
</tr>
<tr>
<td>Jahresabschluss mit Plan und Ist</td>
<td>Wirtschaftsplan für das Folgejahr</td>
<td>Protokoll der Kassenprüfung</td>
</tr>
</table>

Weitere Ausdrucke und Bildschirme zeigt der [Rundgang in Bildern](BILDER.md).

## 5. Datenschutz und Sicherheit

![Datenfluss](images/datenfluss.svg)

- Alle Daten bleiben **lokal** auf den Geräten des Kassiers. Es gibt keinen Server, keine Cloud, kein Benutzerkonto und kein Tracking.
- Der Entwickler und die Gemeinde erhalten **keine** Daten automatisch. Die Gemeinde bekommt nur die Meldung, die der Kassier selbst per E-Mail verschickt.
- Der Abgleich zwischen Handy und PC läuft **verschlüsselt im lokalen WLAN**, nur zwischen vorher gekoppelten Geräten.
- Einzige Verbindung ins Internet ist die Update-Prüfung der Windows-App bei GitHub. Sie lässt sich abschalten.
- Die Mitgliederliste kann freiwillig IBANs für die Erstattung von Auslagen enthalten. Die Kasse sollte den PC entsprechend schützen (Anmeldung, Festplattenverschlüsselung).

Details: [Datenschutzerklärung](DATENSCHUTZ.md).

## 6. Was die App nicht ersetzt

- Die App ersetzt **keine steuerliche Beratung** und keine Entscheidung der Gemeinde. Es gilt der [Haftungsausschluss](#haftungsausschluss) am Ende dieses Dokuments. Wie die Kasse geführt und die Umsatzsteuer gemeldet wird, stimmt jede Feuerwehr mit ihrer Gemeinde ab.
- Die Meldung geht nicht automatisch an die Gemeinde. Der Kassier prüft sie und sendet sie selbst.
- Die App ist kein Buchhaltungs-System der Gemeinde und hat keine Schnittstelle dorthin. Die Gemeinde meldet weiterhin selbst an das Finanzamt.
- Spendenbescheinigungen stellt die Kasse nicht aus. Sponsoring ist nur mit Vertrag der Gemeinde möglich.

## 7. Einführung bei der Feuerwehr

| Schritt | Wer | Was |
|---|---|---|
| 1 | Gemeinde | Meldeturnus, Empfängeradresse und Bankverbindung für die Steuerlast mitteilen |
| 2 | Kassier | App installieren, Einrichtungsassistent durchlaufen, Gemeindewerte eintragen |
| 3 | Kassier | Anfangsbestände und Kostenstellen anlegen, Mitgliederliste einfügen |
| 4 | Kassier und Kommandant | Wirtschaftsplan erfassen, Zustimmung der Gemeinde einholen |
| 5 | Kassier | Laufend buchen, Belege ablegen, nach öffentlichen Festen die Meldung versenden |
| 6 | Kassenprüfer | Kasse prüfen, Protokoll als PDF |
| 7 | Kassier | Jahr festschreiben |

## 8. Kosten, Betrieb und Verfügbarkeit

- Die App ist **kostenlos**, werbefrei und ohne Einschränkungen. Es gibt keine Lizenzgebühren für die Gemeinde.
- Das Projekt ist in der Freizeit entstanden. Es soll dauerhaft kostenlos bleiben und gepflegt werden, etwa bei neuen Vorgaben oder Formularen. Das gelingt, wenn es sich über freiwillige Unterstützung trägt, idealerweise über regelmäßige Beiträge vieler Wehren. Näheres steht in der [Kurzübersicht](KURZUEBERSICHT.md#unterstützen).
- **Windows:** Installationsdatei im öffentlichen GitHub-Repository unter [Releases](https://github.com/M-Dreher/kameradschaftskasse/releases/latest). **Android:** Google Play, zurzeit noch in der Testphase. Den Zugang zur Testversion gibt es per E-Mail an [info.mdreher@gmx.de](mailto:info.mdreher@gmx.de).
- Der Quellcode ist nicht öffentlich. Veröffentlicht werden die Installationsdateien und diese Dokumente.
- Für den Betrieb braucht die Gemeinde keine IT. Die App läuft auf dem PC bzw. Handy des Kassiers.

## 9. Ansprechpartner

Martin Dreher, E-Mail: [info.mdreher@gmx.de](mailto:info.mdreher@gmx.de)

Änderungswünsche und Anfragen nach neuen Funktionen nehme ich gern per E-Mail entgegen. Ich versuche, sie nach Möglichkeit umzusetzen. Das gilt auch für Anpassungen an das Meldeformular oder die Abläufe einer Gemeinde.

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
