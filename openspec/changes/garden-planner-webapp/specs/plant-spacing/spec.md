## ADDED Requirements

### Requirement: Der Pflanzabstand wird automatisch bestimmt
Das System SOLL den minimalen Abstand zwischen Pflanzen automatisch anhand jeder Pflanzenkultur und ihrer Nachbarn bestimmen.

#### Scenario: Bestimme Abstand für Reihenpflanzen
- **GIVEN** der Nutzer eine reihenbasierte Kultur in einem Beet platziert
- **WHEN** das System die angrenzenden Reihenabschnitte auswertet
- **THEN** das System den erforderlichen Abstand für diese Kultur berechnet

#### Scenario: Bestimme Abstand für eine größere Pflanze
- **GIVEN** der Nutzer eine größere Pflanze in einem Beet platziert
- **WHEN** das System die umliegenden Pflanzen und Reihenabschnitte prüft
- **THEN** das System den erforderlichen Abstand zur Umgebung berechnet

#### Scenario: Aktualisiere Abstand bei Layoutänderungen
- **GIVEN** der Nutzer verschiebt oder reorganisiert Pflanzen in einem Beet
- **WHEN** das System die Layoutänderung erkennt
- **THEN** das System alle betroffenen Pflanzenabstände neu berechnet
