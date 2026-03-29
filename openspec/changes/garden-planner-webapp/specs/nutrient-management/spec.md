## ADDED Requirements

### Requirement: Ernährungsanforderungen von Pflanzen werden modelliert
Das System SOLL jede Pflanze mit einer Nährstoffbedarfskategorie als Schwachzehrer, Mittelzehrer oder Starkzehrer speichern.

#### Scenario: Ordne einer Pflanze eine Nährstoffkategorie zu
- **GIVEN** der Nutzer eine Pflanze aus dem Katalog auswählt
- **WHEN** das System das Pflanzenprofil lädt
- **THEN** das System die korrekte Nährstoffbedarfskategorie zuweist

### Requirement: Nährstoffkategorien werden im Planer sichtbar
Das System SOLL Nährstoffbedarfskategorien für Pflanzen im Beetlayout und in den Pflanzendetails anzeigen.

#### Scenario: Zeige Nährstoffkategorie in Pflanzendetails
- **GIVEN** der Nutzer eine Pflanze im Layout oder Katalog betrachtet
- **WHEN** das System die Pflanzendetails anzeigt
- **THEN** das System zeigt, ob es ein Schwachzehrer, Mittelzehrer oder Starkzehrer ist
