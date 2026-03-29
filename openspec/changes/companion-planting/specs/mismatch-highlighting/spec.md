## ADDED Requirements

### Requirement: Hebe nicht passende Nachbarn hervor
Das System SOLL im Layout visuell anzeigen, welche Nachbarn zueinander nicht passen.

#### Scenario: Warnung bei ungeeigneten Nachbarn
- **GIVEN** eine Pflanzenkombination als nicht kompatibel bewertet wird
- **WHEN** das System den Layoutzustand darstellt
- **THEN** das System zeigt eine Warnung oder Markierung im Beetlayout an

### Requirement: Biete Erklärungen für Warnungen
Das System SOLL dem Nutzer eine kurze Erklärung liefern, warum eine Nachbarschaft als nicht passend eingestuft wurde.

#### Scenario: Erkläre Unverträglichkeit
- **GIVEN** eine Warnung für eine Pflanzenbeziehung vorliegt
- **WHEN** der Nutzer die Warnung betrachtet oder darauf klickt
- **THEN** das System zeigt den Grund für die Inkompatibilität an
