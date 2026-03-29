## ADDED Requirements

### Requirement: Benutzer können Gartenbeete erstellen und konfigurieren
Das System SOLL es Nutzern erlauben, Gartenbeete zu erstellen und deren Größe und Form zu definieren.

#### Scenario: Erstelle ein neues Beet
- **GIVEN** der Nutzer einen neuen Beetbereich anlegt
- **WHEN** der Nutzer das Beet speichert
- **THEN** das System ein leeres Beetlayout erstellt, das mit Kulturen gefüllt werden kann

### Requirement: Beetzusammensetzung unterstützt mehrere Kulturen
Das System SOLL mehrere Pflanzenkulturen innerhalb eines Beetes erlauben, einschließlich reihenorientierter Kulturgruppen und größerer eigenständiger Pflanzen.

#### Scenario: Füge reihenbasierte Kulturen zu einem Beet hinzu
- **GIVEN** der Nutzer ein Beet im Reihenmodus bearbeitet
- **WHEN** der Nutzer eine Kultur hinzufügt
- **THEN** das System die Kultur als Reihenabschnitt im Beet platziert

#### Scenario: Füge eine größere Pflanze zu einem Beet hinzu
- **GIVEN** der Nutzer eine größere Pflanze außerhalb des Reihenmodus platziert
- **WHEN** der Nutzer die Platzierung bestätigt
- **THEN** das System die Pflanze als eigenständiges Layout-Element mit eigener Position speichert
