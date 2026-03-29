## ADDED Requirements

### Requirement: Berechne Düngungsabdeckung für den Nährstoffbedarf von Beeten
Das System SOLL berechnen, ob Düngungsanwendungen den Nährstoffbedarf eines Beetes abdecken.

#### Scenario: Berechne Abdeckung nach Anwendung
- **GIVEN** eine Düngungsanwendung für ein Beet erfasst wurde
- **WHEN** das System den Nährstoffbedarf des Beetes aktualisiert
- **THEN** das System die Düngungsabdeckung des Beetes neu berechnet

### Requirement: Zeige nicht gedeckten Düngungsbedarf an
Das System SOLL anzeigen, wenn Düngungsanwendungen den Bedarf eines Beetes nicht decken.

#### Scenario: Zeige nicht gedeckten Bedarf
- **GIVEN** ein Beet hat weniger angewendeten Dünger als benötigt
- **WHEN** das System die Abdeckungsbewertung vornimmt
- **THEN** das System markiert das Beet als nicht vollständig gedüngt
