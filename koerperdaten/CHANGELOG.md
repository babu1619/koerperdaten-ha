# Änderungen

## 2.10.0

- Start-Popup zeigt links dein letztes Foto von vorn und rechts dein Zielbild

## 2.9.1

- Neuer Leitsatz im Start-Popup

## 2.9.0

- Beim Start erscheint ein Popup mit deinem Zielbild und Leitsatz; es lässt sich erst nach 10 Sekunden schließen

## 2.8.0

- Moderne Übersicht anpassbar: Bereiche ein-/ausblenden, drei Kacheln festlegen, Werte für „Deine Woche“ wählen
- Doppelklick oder langes Drücken auf eine Kachel öffnet den Verlauf mit wählbarem Zeitraum (wird gemerkt) und der Empfehlung
- Tooltips mit Empfehlungen (WHO, DAG, AASM u. a.) auf den Kacheln
- Kalorienbilanz der letzten 7 und 30 Tage zusammengezählt
- BMI für Kinder und Jugendliche nach WHO-Perzentilen (Alter und Geschlecht); neue Messgröße Körpergröße für wachsende Kinder

## 2.7.1

- Wochentage zeigen die Übersicht des gewählten Tages

## 2.7.0

- Offline-Betrieb mit automatischer Synchronisierung und Modernes Design

## 2.5.0

- Fotos: Vorher/Nachher-Vergleich mit Zuschnitt

## 2.4.0

- Neuer Reiter **Fotos**: Vorher/Nachher-Vergleich von vorne, von der Seite und von hinten – nebeneinander, mit Schieberegler oder überblendet, mit Veränderung von Gewicht, Taille und Körperfett
- Fotos per Kamera, aus der Galerie oder von der Festplatte (auch per Ziehen) hinzufügen; Aufnahmedatum aus dem Foto
- Zuschneiden im Format 3:4 mit Zoom, Ausrichten, Drehen, Spiegeln und eingeblendetem Umriss der letzten Aufnahme; Original bleibt erhalten, Zuschnitt später änderbar
- Fotos liegen nur auf dem Server in `fotos.db`, nur für das eigene Konto; Metadaten wie der Aufnahmeort werden entfernt
- `sichern`, `pruefen` und der Umzug berücksichtigen die Fotos

## 2.3.1

- CA-Zertifikat lässt sich auf Android zuverlässig herunterladen; zusätzlich im Ordner `share`

## 2.3.0

- Aktivitätskalorien erfassen; Kalorienverbrauch = Aktivitätskalorien + Grundumsatz (ein gemessener Gesamtverbrauch hat Vorrang)
- **Kalorienbilanz mit neuem Vorzeichen:** negativ = Defizit (mehr verbraucht als gegessen). Auch die CSV-Spalte `kalorienbilanz_kcal` dreht ihr Vorzeichen
- Neues Kalorien-Diagramm: Verbrauch und Aufnahme als Balken hintereinander, darunter die Bilanz
- Farben der Diagramme wählbar
- Ziele je Messgröße mit Fortschritt, Restwert und Prognose aus dem Trend
- Zeitraum „1 Woche“ bei den Diagrammen
- Erfassen: nicht angehakte Messgrößen liegen im einklappbaren Bereich „Weitere Werte“
- Formeln der berechneten Werte bearbeitbar, eigene berechnete Werte möglich
- Als App installierbar (PWA, Chrome auf Android und am PC)
- Eigene kleine Zertifizierungsstelle: Stammzertifikat unter `/ca.crt`, einmal auf dem Handy installieren. Nach dem Update erscheint die Zertifikatswarnung einmal neu, solange das Stammzertifikat nicht installiert ist
- Bestehende Daten und Einstellungen werden automatisch übernommen

## 2.2.0

- Auslieferung über GitHub als App-Repository
- Umzug zwischen zwei Installationen über die Option „Umzugsdaten bereitstellen“
- Import mit Vorschau: neue, ergänzte und abweichende Tage; Wahl zwischen Behalten und Überschreiben
- Kopfbereich mit Tabs bleibt beim Scrollen stehen
- Datenansicht: Kopfzeile sowie Bearbeiten-Knopf und Datum bleiben beim Scrollen stehen
- Nach dem Speichern oder Löschen eines Eintrags öffnet sich die Übersicht

## 2.1.0

- Datenbank mit Versionsnummer und automatischer Sicherung vor jedem Update
- Befehle `sichern`, `pruefen` und `wiederherstellen`
- Datenbank wird beim Stoppen sauber geschlossen

## 2.0.0

- HTTPS, Benutzerkonten und SQLite
