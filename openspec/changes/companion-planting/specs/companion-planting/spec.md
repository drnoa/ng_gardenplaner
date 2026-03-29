## ADDED Requirements

### Requirement: Visualisiere ideale Mischkulturen
Das System SOLL die im Beet vorhandenen Pflanzenpaare auf ideale Mischkulturen prüfen und visuell hervorheben.

#### Scenario: Zeige kompatible Mischkultur
- **GIVEN** das Beet enthält bekannte Pflanzenkombinationen
- **WHEN** der Nutzer das Beet öffnet
- **THEN** das System markiert ideale Pflanzenpaarungen als kompatibel

### Requirement: Visualisiere problematische Nachbarn
Das System SOLL problematische oder ungeeignete Pflanzennachbarschaften im Layout anzeigen.

#### Scenario: Zeige ungeeignete Nachbarn
- **GIVEN** eine unpassende Pflanzenkombination liegt nebeneinander im Beet
- **WHEN** das System die Pflanzenbeziehung auswertet
- **THEN** das System kennzeichnet die betroffenen Pflanzen als nicht ideal
