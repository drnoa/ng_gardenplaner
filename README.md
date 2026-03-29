# Gardenplaner

Eine Open-Source-Webanwendung zur visuellen Gartenplanung, Mischkultur- und Düngungsübersicht. Dieses Repository enthält derzeit das OpenSpec-Setup zur Spezifikation von Funktionen und Änderungen.

## Überblick

Gardenplaner unterstützt:
- visuelle Anlage und Bearbeitung von Beeten
- Anordnung mehrerer Kulturen pro Beet, sowohl in Reihen als auch als größere Einzelpflanzen
- automatische Pflanzabstandsempfehlungen
- Modellierung von Nährstoffbedarf als Schwachzehrer, Mittelzehrer oder Starkzehrer
- Pflanzenauswahl aus einem Zollinger.ch-Katalog
- Düngungskarten mit Bedarf, Anwendung und Abdeckungsstatus
- grafische Darstellung idealer Mischkulturen und ungeeigneter Nachbarn

## Architektur und Technologie

Der Projektkontext nutzt folgende Technologien:
- Frontend: TypeScript, React
- Backend: Go
- Datenbank: MongoDB
- API: RESTful JSON
- Testen: Vitest für Unit-Tests, Playwright für End-to-End-Tests
- Codequalität: ESLint und Prettier mit strengem TypeScript

## Projektstruktur

Aktuell befindet sich die Spezifikation im Ordner `openspec/`.

- `openspec/config.yaml` — Projektkontext und Artefaktrichtlinien
- `openspec/changes/` — Änderungsentwürfe mit Proposal-, Design-, Spec- und Task-Dateien

## Installation

> Hinweis: Das aktuelle Repository enthält noch keine implementierten Quellcode-Dateien. Die folgende Anleitung beschreibt die erwartete Entwicklungsumgebung.

1. Repository klonen

```bash
git clone <repository-url>
cd gardenplaner
```

2. Voraussetzungen installieren

- Node.js (16+)
- npm oder Yarn
- Go (1.20+)
- MongoDB

3. Abhängigkeiten installieren

Falls implementierte Pakete vorhanden sind, führen Sie folgenden Befehl aus:

```bash
npm install
# oder
# yarn install
```

4. Datenbank starten

```bash
mongod --dbpath ./data/db
```

## Entwicklung

Das Projekt verwendet OpenSpec für die Änderungsspezifikation. Ein typischer Workflow:

1. Neue Änderung erstellen

```bash
openspec new change "<name>"
```

2. Status abfragen

```bash
openspec status --change "<name>" --json
```

3. Artefakte erzeugen

- `proposal.md`
- `design.md`
- `specs/*.md`
- `tasks.md`

4. Implementierung beginnen, wenn alle Artefakte fertig sind.

## Verwendung der Anwendung

Die Gardenplaner-Anwendung soll folgende Benutzerflüsse unterstützen:

- Beete anlegen, Größe und Form definieren
- Kulturen pro Beet in Reihen oder als größere Pflanzen platzieren
- Pflanzabstände automatisch prüfen lassen
- Pflanzen aus einem Zollinger.ch-Katalog wählen
- Nährstoffbedarf eines Beetes als Düngungskarte anzeigen
- Düngungsanwendungen pro Beet protokollieren und Abdeckung prüfen
- Mischkulturverträglichkeit anzeigen und unpassende Nachbarn kennzeichnen

## Testen

Geplant ist die Nutzung folgender Testwerkzeuge:

- Unit-Tests mit Vitest
- End-to-End-Tests mit Playwright

## Beitrag leisten

Beiträge sind willkommen. Bitte folge diesen Schritten:

1. Forke das Repository.
2. Erstelle eine neue Branch.
3. Füge Änderungen hinzu oder erweitere `openspec/changes/`.
4. Öffne eine Pull Request mit einer klaren Beschreibung deiner Änderung.

## Lizenz

Dieses Projekt wird unter der GNU General Public License v3.0 veröffentlicht.

Weitere Informationen findest du in der Datei `LICENSE` (falls vorhanden) oder auf [https://www.gnu.org/licenses/gpl-3.0.de.html](https://www.gnu.org/licenses/gpl-3.0.de.html).
# ng_gardenplaner
