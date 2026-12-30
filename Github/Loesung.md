# Loesung C_TS4FI - Praktische Pruefung 2601

## Allgemeine Ersetzung

- `##` = letzte zwei Stellen des Benutzers, z. B. `TS4FI-01` => `01`
- `TA##` = Beispiel: `TA01`
- `GR##` = Beispiel: `GR01`
- Datum "vorheriges Jahr" = Geschäftsjahr vor dem laufenden Kalenderjahr
- Datum "aktuelles Jahr" = laufendes Geschäftsjahr

## 1. Vorbereitung

1. SAP Fiori Launchpad oeffnen. In der Windows-Suche nach `T41` suchen.
2. Mit `TS4FI-##` und Passwort `Welcome1` anmelden.
3. Unter Fiori-Suche die geforderten Apps suchen.
4. Bei Customizing-Schritten den **SAP Reference IMG** über Transaktion `SPRO`
   öffnen. Die jeweils verwendete Transaktion ist bei jedem IMG-Pfad angegeben;
   wenn kein direkter Transaktionscode genannt ist, `SPRO` starten und dem
   aufgeführten IMG-Pfad folgen.

---

## Aufgabe 3 - Belegart, Nummernkreis, Belegaufteilung und Lieferant

### 3.1 Belegart und Nummernkreis

**Buchungskreis:** `TA##`

1. SAP Reference IMG öffnen. **Transaktion: `SPRO`**
   **Financial Accounting -> General Ledger Accounting -> Document**
2. Nummernkreis pflegen. **Transaktion: `FBN1`** (alternativ über `SPRO`):
   **Document -> Document Number Ranges -> Define Document Number Ranges**
3. `TA##` auswählen.
4. **Change Intervals** öffnen.
5. Die vorhandenen Nummernkreisintervalle auf freie Positionen in der
   Reihenfolge `A1, A2, ... A9, B1, ... Z9` prüfen.
6. Nächste freie Nummernkreisnummer verwenden.
7. Für das laufende Jahr ein externes Intervall anlegen:
   - Von: `FEES##0000`
   - Bis: `FEES##9999`
   - Jahr: aktuelles Jahr
   - Kennzeichen: **Extern**
8. Nummernkreis sichern und die Transport-/Warnmeldungen bestaetigen.

9. Belegarten definieren. **Transaktion: `OBA7`** (alternativ über `SPRO`):
   **Document -> Document Types -> Define Document Types**
10. Neue Eintraege anlegen:
    - Belegart: `##`
    - Bezeichnung: `Toll Fees ##`
    - Nummernkreis: neu angelegte externe Nummernkreisnummer
    - Stornobelegart: `AB`
    - Kunde: nicht markiert
    - Lieferant: markiert
    - Sachkonto: markiert
11. Unter **Required During Entry**:
    - Referenznummer als Mussfeld aktivieren
    - Belegkopftext als Mussfeld aktivieren
12. Sichern.

### 3.2 Belegaufteilung

1. SAP Reference IMG öffnen. **Transaktion: `SPRO`**
   **Financial Accounting -> General Ledger Accounting -> Business Transactions ->
   Document Splitting -> Classify Document Types for Document Splitting**
2. Belegart `##` positionieren.
3. Eintrag fuer eine Lieferantenrechnung anlegen:
   - Transaction: `0300`
   - Variant: `0001`
4. Werte gemaess den Einstellungen der Belegart `KR` übernehmen.
5. Sichern.

### 3.3 Lieferant RTA anlegen

1. Fiori-App **Manage Business Partner** oder **Geschäftspartner pflegen** öffnen.
2. Organisation anlegen.
3. Stammdaten:
   - ID/Geschäftspartner: `RTA##`
   - Name: `Road Transit Authority ##`
   - Straße: `SAP St. ##`
   - Postleitzahl/Ort: `10117 Berlin`
   - Land: `DE`
   - Gruppierung: `BPAB - Ext. Alpha num`
   - Rolle: `FLVN00 - FI Vendor`
4. Buchungskreissegment fuer `TA##` anlegen.
5. Lieferant: Kontoführung:
   - Abstimmkonto: `21100000`
   - Sortierschluessel: `019`
     (`Pstng yr,month,curr.`; falls die Systemversion eine andere Bezeichnung
     fuer den Sortierschlüssel 019 zeigt, den zu dieser Beschreibung passenden
     Wert verwenden)
6. Lieferant: Zahlungsverkehr:
   - Zahlungsbedingung: `0003`
7. Sichern.

### 3.4 Eingangsrechnung testen

1. Fiori-App **Create Incoming Invoices** öffnen.
2. Lieferant: `RTA##`
3. Buchungskreis: `TA##`
4. Belegart: `##`
5. Rechnungsnummer: `FEES##7788`
6. Datum: heutiges Datum
7. Nettobetrag: `500 EUR`
8. Steuerkennzeichen: `1I` oder das korrespondierende 10-%-Vorsteuerkennzeichen
9. Bruttobetrag wird vom System mit `550 EUR` berechnet
10. Gegenkonto: `61005000`
11. Kostenstelle: `TA##1100`
12. Belegkopftext: `##`
13. Buchung simulieren. Das Ergebnis muss 500 EUR Netto, 50 EUR Steuer und 550 EUR Brutto zeigen.
14. Erst nach erfolgreicher Simulation buchen.
15. Belegnummer notieren.

---

## Aufgabe 4 - Pauschale Einzelwertberichtigung

### 4.1 Wertberichtigungsschlüssel

1. SAP Reference IMG öffnen. **Transaktion: `SPRO`**
   **Financial Accounting -> Accounts Receivable and Accounts Payable ->
   Business Transactions -> Closing -> Valuation -> Define Valuation Keys**
   Der genaue englische Pfad kann je nach Systembild leicht abweichen.
2. Neue Eintraege anlegen.
3. Wertberichtigungsschlüssel: `##`
4. Bewertungsart/Valuation Area:
   - Ledger `0L`
   - Die in der Konfiguration zu Ledger 0L angezeigte Bewertungsart fuer `TA##`
     notieren
5. Berechnungsbasis: **posted net amounts** / gebuchte Nettobeträge.
6. Altersstufen:
   - Mindestens 30 Tage: `10 %`
   - Mindestens 60 Tage: `20 %`
7. Sichern.

### 4.2 Geschäftspartner/Kunde

1. Fiori-App **Manage Business Partner Master Data** öffnen.
2. Geschäftspartner `T-AC##` öffnen.
3. Als neuen Geschäftspartner kopieren:
   - Neue Nummer: `TS4FI##`
   - Nachname: `Bike Retailer ##`
4. Allgemeine Daten unverändert aus `T-AC##` übernehmen.
5. Buchungskreissegment fuer `TA##` anlegen bzw. bestehende Debitorendaten vollständig
   übernehmen.
6. Sicherstellen, dass der neue Geschäftspartner als Kunde unter `TA##` vorhanden ist.

### 4.3 Zwei Debitorenrechnungen

Für beide Rechnungen gilt:
- Debitor: `TS4FI##`
- Buchungskreis: `TA##`
- Gegenkonto: `41000500`
- Steuerkennzeichen: `1O`
- Betrag brutto: `11.000 EUR`

**Rechnung 1:**
- Buchungsdatum: 15. November des Vorjahres
- Rechnungsdatum: 15. November des Vorjahres
- Belegart: `DR` oder die fuer Debitorenrechnungen vorgesehene Standardbelegart

**Rechnung 2:**
- Buchungsdatum: 15. September des Vorjahres
- Rechnungsdatum: 15. September des Vorjahres
- gleiche übrigen Daten

Beide Rechnungen buchen und Dokumentnummern notieren. Für die Bewertungspostierung
werden genau diese Dokumentnummern eingegrenzt.

### 4.4 Weitere Wertberichtigungen

1. Fiori-App **Perform Further Valuations** öffnen.
2. Parameter:
   - Run on / Key date: `31.12.Vorjahr`
   - Identification: `##`
   - Valuation Method: `3 - flat-rate individual value adjustment`
   - Valuation Area: notierte Bewertungsart
   - Posting Date: `31.12.Vorjahr`
   - Reversal Posting Date: `01.01.laufendes Jahr`
   - Document Type: `SA`
   - Company Code: `TA##`
3. Dokumentauswahl auf die beiden Rechnungsnummern des Debitors `TS4FI##`
   begrenzen.
4. **Display / Ergebnisliste** öffnen.
5. Prüfen:
   - Rechnung vom 15. November: mindestens 30 Tage ueberfaellig -> 10 %
   - Rechnung vom 15. September: mindestens 60 Tage ueberfaellig -> 20 %
   - Berechnungsbasis: Netto
6. Erst nach Sichtprüfung posten.

---

## Aufgabe 5 - Hausbank und automatischer Zahlungslauf

### 5.1 Bank, Hausbank und Bankkonto

1. Fiori-App **Manage Banks** oeffnen.
2. Neue Bank anlegen:
   - Land: `DE`
   - Bankenschlüssel: `333333##`
   - SWIFT/BIC: `YYYYDE##`
   - Name: `Bank DE ##`
3. Hausbank konfigurieren:
   - Buchungskreis: `TA##`
   - Hausbank-ID: `D-B##`

4. Bankkonto anlegen:
   - Kontotyp: `01 - Current Account`
   - Kontobezeichnung: `Current German Account EUR`
   - Kontonummer: `44444##`
   - Bankenschlüssel: `333333##`
   - Währung: `EUR`
   - Kontoinhaber: `German AH ##`

5. Bankkonto der Hausbank zuordnen:
   - Buchungskreis: `TA##`
   - Hausbank: `D-B##`
   - Hausbankkonten-ID: `GIRO`
   - Verknuepftes Sachkonto: `11001000`

### 5.2 Eingangsrechnung mit Zahlungssperre

1. Fiori-App **Create Incoming Invoices** öffnen.
2. Lieferant: `T-AV##`
3. Buchungskreis: `TA##`
4. Betrag: `3300 EUR`
5. Rechnungsdatum: heute
6. Buchungsdatum: heute
7. Steuerkennzeichen: `1I`
8. Steuer berechnen: Ja
9. Zahlungsbedingung: `0001`
10. Zahlungssperre: `A`
11. Sachkonto: `61003000`
12. Kostenstelle: `TA##1100`
13. Simulieren und buchen.

### 5.3 Bankbestimmung

1. SAP Reference IMG öffnen. **Transaktion: `FBZP`** (alternativ über `SPRO`):
   **Financial Accounting -> Accounts Receivable and Accounts Payable ->
   Business Transactions -> Outgoing Payments -> Automatic Outgoing Payments ->
   Payment Method/Bank Selection for the Payment Program**
2. Sending Company Code und Paying Company Code auf `TA##` setzen.
3. Ranking Order pflegen:
   - Payment method: `T`
   - Währung: `EUR`
   - Rank: `1`
   - Hausbank: `D-B##`
4. Bank Accounts pflegen:
   - Hausbank: `D-B##`
   - Payment method: `T`
   - Währung: `EUR`
   - Account ID: `GIRO`
   - Bank subaccount: `11001020`
5. Verfügbarkeitswerte:
   - Available for outgoing payment: `2.000.000 EUR`
   - Scheduled incoming payment: `2.000.000 EUR`
   - Days: `999`
6. Amount limit: `1.000.000 EUR`
7. Days to value date: `2`
8. Sichern.

### 5.4 Automatischen Zahlungslauf ausführen

1. Fiori-App **Manage Automatic Payments** öffnen.
2. Laufparameter:
   - Run date: heute
   - Identification: `TA##`
   - Posting date: heute
   - Documents entered up to: heute
   - Company Code: `TA##`
   - Next payment date: heute + 7 Tage
   - Payment method: `T`
   - Supplier: `T-AV##`
   - Additional Log: `Yes`
3. Vorschlag erzeugen.
4. Rechnung trotz Zahlungssperre `A` nur fuer diesen Vorschlag freigeben:
   - In der Vorschlagsanzeige die Sperre der Rechnung aufheben bzw. die
     Freigabefunktion des Zahlungsvorschlags verwenden
   - Keine dauerhafte Aenderung am Kreditor/der Rechnung speichern
5. Vorschlag prüfen und anschließend Ausführen/Zahlungslauf buchen.
6. Ergebnis in Vorschlags-/Laufanzeige pruefen.

---

## Aufgabe 6 - Anlagenbuchhaltung

### 6.1 Buchungskreis fuer Anlagenbuchhaltung konfigurieren

1. SAP Reference IMG über **Transaktion `SPRO`** oder **Manage Your Solution**
   öffnen.
2. SAP-Quellpfad fuer Anlagenbuchhaltung:
   **Financial Accounting -> Asset Accounting -> Organizational Structures
   -> Copy Reference Chart of Depreciation/Company Code**
3. Chart of Depreciation `Z000` verwenden.
4. Buchungskreis `TA##` als Ziel anlegen.
5. 1010 als Referenz kopieren.
6. Im Buchungskreissegment setzen:
   - Höchstes Geschäftsjahr: aktuelles Jahr
   - Account assignment objects: wie 1010
   - Zuordnungen zu Kostenstelle/Kostenrechnungskreis vollständig aktivieren
7. Prüfung:
   - AfA-Bereich aus 1010 übernommen
   - Abschreibungsschluessel übernommen
   - Konten für Anlagenzugang und Abschreibung übernommen

### 6.2 Nicht integrierte Anschaffung

1. Fiori-App fuer **Post Unplanned Depreciation / Asset Acquisition** oder
   **Absolutbuchung** verwenden.
2. Anlagenbuchung nicht integrierte Anschaffung erstellen.
3. Buchungsdatum: 1. Januar des laufenden Jahres.
4. Buchungskreis: `TA##`
5. Betrag: `500000 EUR`
6. Kostenstelle: `TA##1100`
7. Asset-Klasse/Buchungsart anlegen/auswaehlen.
8. Buchung simulieren und buchen.
9. Beleg-/Anlagennummer notieren.

### 6.3 Abschreibung Januar

1. Fiori-App **Post Depreciation** oder **AFAB - Anlagenabschreibungen** öffnen.
2. Buchungskreis: `TA##`
3. Geschäftsjahr: aktuelles Jahr
4. Periode: `01`
5. Testlauf ausführen.
6. Ergebnis prüfen.
7. Abschreibungslauf buchen.

---

## Aufgabe 7 - Buchungskreis GR##, Kontengruppe und G/L-Konto

### 7.1 Buchungskreis anlegen

1. SAP Reference IMG öffnen. **Transaktion: `OX02`** (alternativ über `SPRO`):
   **Enterprise Structure -> Definition -> Financial Accounting ->
   Define, Copy, Delete, Check Company Code**
2. Buchungskreis `GR##` anlegen.
3. 1010 als Vorlage verwenden.
4. Daten:
   - Währung: `EUR`
   - Land: `DE`
   - Sprache: `EN`
5. G/L-Konten aus 1010 kopieren.
6. Prüfen, dass der Kontenplan YCOA verwendet wird.

### 7.2 Kontengruppe und Nummernkreis

1. SAP Reference IMG öffnen. **Transaktion: `OBD4`** (alternativ über `SPRO`):
   **Financial Accounting -> General Ledger Accounting -> G/L Accounts ->
   Master Data -> Preparations -> Define Account Groups with Screen Layout**
2. Kontengruppe `AE##` anlegen.
3. Typ: **Nicht betriebliche Erträge/Aufwendungen**
4. Nummernkreis: `AE##0000 - AE##9999`
5. Prüfen, dass das Konto in YCOA geführt wird.

### 7.3 Neues G/L-Konto

1. Fiori-App **Manage G/L Account Master Data** öffnen.
2. Neues Konto aus freiem Nummernkreisbereich anlegen, z. B. `AE##0001`.
3. Kontenplan: `YCOA`
4. Kontengruppe: `AE##`
5. Kontoart: `Primärkosten oder Erlöse`
6. Buchungskreis: `GR##`
7. Währung: `EUR`
8. Kurztext und Langtext frei, aber eindeutig.
9. Sichern.

### 7.4 Buchung und Stornierung

1. Fiori-App **Post General Journal Entries** öffnen.
2. Buchungskreis: `GR##`
3. Journal Entry Date: heutiges Datum
4. Posting Date: heutiges Datum
5. Sachkonto: `AE##0001` (oder die gewaehlte freie Nummer)
6. Gegenkonto: `10010000`
7. Betrag: eigener Betrag, z. B. `100 EUR`
8. G/L-/Ertragsart und Steuerdaten nur falls vom System verlangt.
9. Simulieren und Dokument buchen.
10. Belegnummer notieren.
11. Stornieren mit App **Manage Journal Entries** oder **Reverse Journal Entries**.
12. Originalbeleg suchen und auswaehlen.
13. Reversal Date: 10 Tage nach dem Originalbuchungsdatum
14. Stornogrund: `01`
15. Stornobeleg buchen und Stornobelegnummer notieren.

---

## Abschlusscheck

- [ ] Alle Platzhalter `##` ersetzt
- [ ] Buchungskreis `TA##` und `GR##` korrekt
- [ ] Dokumentnummern bei Rechnungen und Stornierungen notiert
- [ ] Belegaufteilungen/Nummernkreise nicht unbeabsichtigt auf fremde Buchungskreise gesetzt
- [ ] Wertberichtigungsergebnis vor dem Buchen geprüft
- [ ] Zahlungssperre nur im Vorschlag freigegeben, nicht dauerhaft gespeichert
- [ ] Abschreibungslauf fuer Periode 01 ausgeführt
- [ ] Neue G/L-Buchung und 10-Tage-Stornierung vorhanden
