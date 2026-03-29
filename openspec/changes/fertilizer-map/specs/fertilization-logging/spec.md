## ADDED Requirements

### Requirement: Protokolliere Düngungsanwendungen pro Beet
Das System SOLL es Nutzern erlauben, Düngungsanwendungsevents für ein Beet mit Datum und Menge zu protokollieren.

#### Scenario: Protokolliere eine Düngungsanwendung
- **GIVEN** der Nutzer eine Düngungsanwendung eingibt
- **WHEN** der Nutzer die Anwendung speichert
- **THEN** das System das Event mit Datum und Menge abspeichert

### Requirement: Zeige Düngungshistorie für ein Beet
Das System SOLL kürzliche Düngungsanwendungen für jedes Beet anzeigen.

#### Scenario: Zeige Düngungshistorie eines Betes
- **GIVEN** ein Beet hat gespeicherte Düngungsanwendungen
- **WHEN** der Nutzer die Düngungshistorie des Betes aufruft
- **THEN** das System die gespeicherten Anwendungen und Daten anzeigt
