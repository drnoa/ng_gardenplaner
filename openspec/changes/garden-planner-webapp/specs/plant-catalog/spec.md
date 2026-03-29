## ADDED Requirements

### Requirement: Biete einen Zollinger.ch-Pflanzenkatalog an
Das System SOLL einen Pflanzenkatalog mit Pflanzen von Zollinger.ch zur Auswahl bereitstellen.

#### Scenario: Durchsuche den Pflanzenkatalog
- **GIVEN** der Nutzer das Pflanzen-Auswahlfeld öffnet
- **WHEN** das System die Pflanzenliste lädt
- **THEN** das System eine Liste verfügbarer Zollinger.ch-Pflanzen mit Grundinformationen anzeigt

### Requirement: Wähle eine Pflanze aus dem Katalog aus
Das System SOLL es dem Nutzer ermöglichen, eine Pflanze aus dem Zollinger.ch-Katalog auszuwählen und in ein Beetlayout hinzuzufügen.

#### Scenario: Füge eine Katalogpflanze zu einem Beet hinzu
- **GIVEN** der Nutzer eine Pflanze aus dem Katalog auswählt
- **WHEN** der Nutzer die Pflanze in ein Beet einfügt
- **THEN** das System die Pflanze im Layout mit dem korrekten Pflanzenprofil und Abstandsführung erstellt
