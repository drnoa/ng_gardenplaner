## ADDED Requirements

### Requirement: Zeige Nährstoffbedarf pro Beet in einer Düngungskarte
Das System SOLL eine Düngungskarte anzeigen, die den Nährstoffbedarf jedes Beets darstellt.

#### Scenario: Öffne die Düngungskarte
- **GIVEN** der Nutzer die Düngungskarte öffnet
- **WHEN** das System die aktuelle Beet-Nährstoffsituation lädt
- **THEN** das System jedes Beet mit Bedarf und Status anzeigt

### Requirement: Zeige Abdeckungsstatus für Beete
Das System SOLL anzeigen, ob die aktuelle Düngung den Nährstoffbedarf eines Beetes abdeckt.

#### Scenario: Zeige Abdeckungsstatus
- **GIVEN** ein Beet hat aufgezeichnete Düngungsanwendungen
- **WHEN** das System den Abdeckungsstatus berechnet
- **THEN** das System anzeigt, ob der Bedarf gedeckt ist
