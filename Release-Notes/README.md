# Release Notes | Faktura

> [!NOTE]
> Die Aktuelle Version kann [hier](https://github.com/cobra-computer-s-brainware-AG/Faktura/releases) heruntergeladen werden.

> [!IMPORTANT]
> - Bitte notieren Sie vor dem Update die aktuelle Faktura-Version.
> - Erstellen Sie vor dem Update ein Backup der cobra-Datenbank.
> - Beim ersten Start wird die Faktura-Konfiguration automatisch auf das neue Speicherformat umgestellt. Vorher wird eine Sicherung der Einstellungen als `SettingBackup-<Datum>.sql` im Ordner `Schnittstellen\Faktura` erstellt.
> - Nach der Umstellung kann die Datenbank nicht mehr mit einer älteren Faktura-Version verwendet werden.

## 6.4.0.24

* ### Bugfixes und Diverse

  Der Fehler beim RaiseNow-Import wurde behoben. #CH-228

  Beim CAMT-Import werden bereits eingelesene Dateien nicht mehr angezeigt. #CH-227

## 6.4.0.23

* ### Bugfixes und Diverse

  Beim CAMT-Import wird bei einem Fehler neu die genaue Fehlermeldung ausgegeben.

## 6.4.0.22

* ### Bugfixes und Diverse

  Beim RaiseNow-Import wird als Startdatum wieder der Tag des letzten Imports vorgeschlagen.

  Die Verbindungen zu RaiseNow, Twingle und eBill wurden optimiert.

## 6.4.0.21

* ### Bugfixes und Diverse

  Der RaiseNow-Import bricht bei Zahlungen, die RaiseNow von der bisherigen Plattform übernommen hat, nicht mehr mit einem Fehler ab.

  Beim RaiseNow-Import und beim Auslesen der Custom Parameter und Metadaten bleibt Faktura nicht mehr hängen. Bei einem Fehler von RaiseNow erscheint neu eine Meldung.

## 6.4.0.2

* ### NEU: Pflichtfelder in den Einstellungen
  Nicht befüllte Pflichtfelder werden direkt am jeweiligen Tab angezeigt.

* ### NEU: RaiseNow – bisherige Einstellungen übernehmen
  Bisherige RaiseNow-Einstellungen können mit `Bisherige Einstellungen übernehmen` in die neue Konfiguration konvertiert werden.

* ### NEU: PlugInCAMT.053 wieder unterstützt
  Das Kundenplugin PlugInCAMT.053 kann wieder verwendet werden.

* ### Bugfixes und Diverse

  Im History-Fenster kann jede Spalte gefiltert werden.

  Der Fehler beim CSV-Import mit falsch eingelesenem Datum wurde behoben. #CH-221

  Beim RaiseNow-Import wird keine Adresse mehr angelegt, wenn keine Importfelder dafür befüllt sind.

  Der eBill-Import beim cobra-Start wurde optimiert.

  Ein Update von Faktura-Versionen vor 6.0 wird vom Installer abgewiesen.

## 6.4.0.0 (Loader ab 6.2.0.0)

* ### NEU: Neue Fenster für Konfiguration und Aktivierung
  Die Konfiguration der Formate wurde vollständig überarbeitet: Dokument, Zahlungsteil und Zusatz sind übersichtlich aufgeteilt, Vorlagen werden direkt geprüft und pro Format können Berechtigungen vergeben werden. Auch die Produktaktivierung und die Verwaltung der lizenzierten Benutzer erfolgen neu in einem eigenen Fenster.

* ### NEU: Produkt-Info
  Unter `Mehr > Info` werden die Faktura-Version und die Systemdaten angezeigt und können für den Support gespeichert werden.

* ### NEU: Bessere Performance
  Faktura wurde für mehr Geschwindigkeit optimiert. Einstellungen werden effizienter gespeichert und Daten seltener abgefragt. Das macht sich vor allem bemerkbar, wenn Sie über VPN oder Remote mit cobra arbeiten. Zudem öffnen sich die Faktura-Fenster beim ersten Aufruf schneller.
 
* ### NEU: Neue Symbole für cobra 2026
  Passend zum neuen Design von cobra 2026 erhält das Faktura-Menü neue, moderne Symbole. Die Menüpunkte heissen neu `Serienrechnung`, `CAMT.054 Import` und `RaiseNow`.

* ### Bugfixes und Diverse
 
  Die Kundenplugins BESRPlugIn und PlugInCAMT.053 werden nicht mehr unterstützt. Ist eines davon installiert, erscheint beim Start ein Hinweis.
 

## 6.3.0.93

* ### Bugfixes und Diverse

  Der Fehler beim CAMT-Import von DD-Lastschriften ohne Referenznummer wurde behoben. Diese Zahlungen werden neu wieder importiert und über die EndToEndId zugeordnet.

## 6.3.0.92

* ### Bugfixes und Diverse

  CAMT-Dateien im alten Format (camt.054.001.04) werden noch bis zum 30.11.2026 unterstützt. Ab dem 14.11.2026 erscheint beim Import ein Hinweis, dass ab dem 01.12.2026 ausschliesslich das neue ISO-20022-Format (camt.054.001.08) unterstützt wird.

## 6.3.0.91

* ### Bugfixes und Diverse

  Der Fehler beim RaiseNow-Import bei fehlender Gebühr wurde behoben.

## 6.3.0.9

* ### Bugfixes und Diverse

  Neue eBill-Subscriptions erhalten automatisch ein Stichwort, damit sie in cobra gefiltert werden können.

  Der Fehler, dass eBill in einer Endlosschleife hängen blieb, wurde behoben.

  Tritt beim beim Ablegen von eBill im DMS ein Fehler auf, wird der Vorgang fortgesetzt, damit die Rechnung nicht mehrfach versendet wird.

## 6.3.0.7

* ### Bugfixes und Diverse

  Der Fehler beim eBill-Adressabgleich wurde behoben: Ungültige E-Mail-Adressen werden vor der API-Anfrage herausgefiltert. #CH-144

## 6.3.0.6

* ### Bugfixes und Diverse

  Der Datumsfehler in der Fundraising-Excel-Datei wurde behoben. #CH-134

## 6.3.0.5

* ### Bugfixes und Diverse

  Der Fehler bei mehrzeiligen, unstrukturierten CAMT-Mitteilungen wurde behoben. #CH-128

## 6.3.0.4

* ### NEU: Hausnummer und Land
  Neu können in den Einstellungen die Hausnummer und das Land konfiguriert werden.

* ### NEU: eBill Status
  Neu wird der eBill-Status beim cobra-Start synchronisiert. 

## 6.3.0.3

* ### Bugfixes und Diverse

  Der Fehler beim CSV-Worksheet-Namen wurde behoben.
  
## 6.3.0.2

* ### NEU: Faktura ist auch mit cobra Classic 2026 R1 kompatibel.

* ### Bugfixes und Diverse

  Der RaiseNow Customparameter und Transaction Gebühr Fehler wurde behoben.


## 6.2.0.122

* ### NEU: Faktura ist auch mit cobra 2025 R4 kompatibel.
  Bitte führen Sie auf jeder Arbeitsstation das Update ClientSetup.64.25R4.msi aus, um den Client zu aktualisieren.

* ### NEU: CAMT-Import unterstützt nur noch ISO-20022-Standard Version 2019
  Der CAMT-Import unterstützt nur noch ISO-20022-Standard Version 2019, da dies der vorgegebene Standard ab November 2026 ist.

* ### NEU: Buchungstext
  In den CAMT.054-Einstellungen kann der Buchungstext konfiguriert werden
 
* ### Bugfixes und Diverse
  
  .NET Framework Version von 4.7.2 auf 4.8 angehoben

  Es können nur noch CAMT.054 mit Referenznummer importiert werden. 
  
## 6.2.0.115

* ### Bugfixes und Diverse

  Der Endlosschleifen Fehler bei eBill wurde behoben

  RaiseNow Excel wird nicht mehr supportet, verwenden Sie hierfür den Faktura Excel/Csv Import. 

  Die Kundenplugins wurden überarbeitet und werden neu mit MEF geladen

  Die Storno und Datenaufbereitung Funktion wurde entfernt. 

  Der IBAN Fehler bei eBill wurde behoben 

  Einzeldruck wurde aus der Sammelrechnung entfernt. Bitte verwenden Sie hierfür die Einzelrechnung 
  
  Twingle und Excel Import wurden optimiert
  

## 6.2.0.107

* ### RaiseNow
  Die Konfiguration für RaiseNow wurde vollständig überarbeitet und bietet neue, komplexe Möglichkeiten. 

* ### Fundraising DE
  RaiseNow, Twingle und Excel sind Standalone verfügbar

* ### Bugfixes und Diverse

  eBill Donation wird mit dem heutigen DueDate gesetzt

  SMG wird nicht mehr supportet  

## 6.0.2.102

* ### NEU: eBill Integration
  Neu unterstützt das Faktura den Versand von Rechnungen als eBill sowie von Spendenaufrufen als eBill Donation.

* ### Bugfixes und Diverse
  Camt.054: neue Logik für Dublettenerkennung für Camt.053
  
  Camt.054: Neu wird die strukturierte Message importiert
  
  Camt.053 Plugin: Adressgenerierung nur für Positive Beträge
  
## 6.0.1.107

* ### NEU: Twingle API (Fundraising)
  Neu können Spenden via Twingle API konfiguriert und importiert werden.

* ### NEU: Excel und CSV Import (Fundraising)
  Neu können Spenden via Excel und CSV konfiguriert und importiert werden. 

* ### NEU: Neuer Client-Setup für cobra 25.2 oder neuer
  Für cobra 25.2 oder neuer verwenden Sie das neue `Cobra.Faktura.ClientSetup.64.v2.msi`. Zudem wurde das Installer Bild überarbeitet. 

* ### NEU: Nur noch Sammelmappe im Ausgabeort
  Wird das Dokumentenfeld konfiguriert, wird nur noch die Sammelmappe am Ausgabeort abgelegt. Alle Rechnungen werden im DMS gespeichert.

* ### NEU: Schaltflächenbefehl mit vordefiniertem Format
  Neu gibt es in den Schaltflächenbefehlen `Sammelrechung mit vordefiniertem Format`.

* ### NEU: Geburtsdatum, Gebühr, Netto, Source_url und CustomParameter
  Neu lassen sich das Geburtsdatum, Gebühr, Netto, Source_url sowie CustomParameter in RaiseNow konfigurieren.

* ### NEU: RaiseNow Adressen Recherchieren
  Neu können angelegte RaiseNow-Adressen recherchiert werden. Ausserdem kann ausgewählt werden, dass Dubletten nicht überschrieben werden.

* ### NEU: RaiseNow Standard Werte   
  Neu können für (Insert Only) Standardwerte für die Adresse konfiguriert werden. Zudem stehen 

* ### Bugfixes und Diverse
  Der RaiseNow Bug wurde behoben.

  Der Lizensierung Bug wurde behoben.

  Der Referenznummer Bug mit Adressfeldern wurde behoben. 

  Performance Optimierung.

  Die ProgressBar wurde optimiert.

  Die PDF-Bereinigung lässt sich in der Faktura.ini über CleanOutput = False unterbinden

  Kunden Plugin wurde in BESR Plugin umbenannt. 
 
  
## 6.0.0.9

* ### NEU: History
  Neu gibt es für den RaiseNow- und Camt-Import eine Historie-Protokollierung.

* ### NEU: Weitere Kontakt Felder
  In den Einstellungen unter Kontakteintrag können weitere Kontaktfelder befüllt werden. 

* ### Bugfixes und Diverse

  Der Fehler bei den Folgebefehlen der Schaltflächen wurde behoben. (1.0.0.7)

  Die Anzahl der CAMT-Dateien wurde optimiert. 

  Div. Performance Optimierungen.

  Die Installer für cobra Faktura wurden signiert.

  CAMT053 Adresslogik wurde angepasst. 

## 6.0.0.8

* ### Bugfixes und Diverse

  Die Funktion `Fakturieren` wurde in `Serienrechnung` umbenannt.

  Der Block für die Referenznummer wurde überarbeitet.

  Das Feld `Nicht verrechnen` für die Datenaufbereitung wurde in die Filterfunktion integriert.

  Beim CAMT Importer wurde ein neues Feld `EndToEndId` für CH-DD ergänzt.

## 6.0.0.7

* ### NEU: Einzelrechnung
  Neu lässt sich eine Einzelrechnung aus dem aktuellen Datensatz erstellen.

* ### NEU: Punkt Platzhalter-Trennzeichen
  Neu wird als Platzhalter-Trennzeichen neben dem Doppelpunkt auch ein Punkt unterstützt.
 
* ### Bugfixes und Diverse

  Der Filter Bug wurde behoben. 

## 6.0.0.6

* ### Bugfixes und Diverse 

  Die Rechnungsnummer kann wieder konfiguriert werden.

  Der UserManagement Bug bei Neuinstallationen wurde behoben. 

  Der Auswahldruck wird abgekündigt und ist kein Pflichtfeld mehr. 

  Div. Performance Optimierungen.


## 6.0.0.5

* ### Bugfixes und Diverse
 
  Der Bug mit öffentlichen Gruppenkontakten wurde behoben.  


## 6.0.0.4

* ### Bugfixes und Diverse

  Die Faktura Fenster wurden optisch überarbeitet.  


## 6.0.0.3

* ### Bugfixes und Diverse

  Der Bug bei der Zuweisung der Benutzerlizenz wurde behoben.

  Die Faktura Fenster wurden optisch überarbeitet.  


## 6.0.0.2

* ### NEU: RaiseNow Excel
  Neu kann RaiseNow auch als Excel importiert werden. 

* ### Bugfixes und Diverse

  Der MessageBox Bug wurde behoben. 

  Die Faktura Fenster wurden optisch überarbeitet. 


## 6.0.0.0

* ### NEU: RaiseNow API  
  Neu kann RaiseNow via API importiert werden. 

* ### NEU: Neue Platzhalter  
  Neu sind die Platzhalter `CurUserName` und `CurUserShortName` verfügbar.

* ### NEU: Cobra-Feldformate  
  Neu werden die Cobra-Feldformate unterstützt.

* ### Bugfixes und Diverse

  Ablösung von Cobra CRM PRO 2020 durch eine neue Version.
 
  Die Validierung wurde optimiert.

  Alle Fenster wurden auf WPF umgestellt.

  


 

  
