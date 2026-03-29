## ADDED Requirements

### Requirement: Bewertet Pflanzenkompatibilität
Das System SOLL die Kompatibilität von Pflanzenpaaren anhand einer definierten Regelbasis bestimmen.

#### Scenario: Prüfe Pflanzenkompatibilität
- **GIVEN** der Nutzer platziert zwei Pflanzen als Nachbarn im Beet
- **WHEN** das System die Pflanzenkombination bewertet
- **THEN** das System berechnet, ob diese Kombination als kompatibel gilt

### Requirement: Unterstützt verschiedene Beziehungstypen
Das System SOLL sowohl Reihen-Nachbarn als auch einzelne Pflanznachbarn in der Nähe auswerten.

#### Scenario: Prüfe direkten Nachbarn
- **GIVEN** der Nutzer platziert zwei Pflanzen direkt nebeneinander
- **WHEN** das System diese direkte Nachbarschaft prüft
- **THEN** das System berücksichtigt diese Nachbarschaft bei der Kompatibilitätsbewertung
