## Context

Der Gartenplaner soll zusätzlich zur Beeterstellung und Düngung nun auch Mischkulturen grafisch bewerten. Nutzer sollen direkt sehen, welche Pflanzen gut zusammenpassen und wo Nachbarn nicht ideal sind.

## Goals / Non-Goals

**Goals:**
- Füge eine Companion-Planting-Ansicht hinzu, die geeignete Mischkulturen visualisiert.
- Erstelle Regeln zur Bewertung von Pflanzenkompatibilität für Nachbarschaften.
- Zeige problematische Nachbarschaften deutlich im Beetlayout an.

**Non-Goals:**
- Keine detaillierte Agrarökologie- oder chemische Bodenanalyse in diesem Schritt.
- Kein vollständiges System zur Mischkulturplanung über mehrere Jahre.
- Keine Erfassung von individuellen Pflanzabständen außerhalb der bestehenden Layout-Engine.

## Decisions

- **Visualisierung:** Verwende eine Overlay-Darstellung im Layout, die kompatible Pflanzenpaare als positiv und inkompatible Nachbarn als Warnung markiert. Dies ist intuitiv für die Nutzer und stört den bestehenden Arbeitsfluss nicht.

- **Kompatibilitätsmodell:** Definiere eine einfache Kompatibilitätsmatrix oder Regelbasis für Pflanzenarten. Jede Pflanze erhält Kompatibilitätsattribute, die zusammen mit ihren direkten Nachbarn geprüft werden.

- **Nachbarschaftsdefinition:** Nutze benachbarte Positionen im Beet sowie direkte Nachbarn entlang von Reihen als Grundlage. Dadurch können sowohl Reihenpflanzungen als auch größere Einzelpflanzen bewertet werden.

- **Feedback:** Zeige nicht passende Nachbarn als visuelle Warnung an und biete eine kurze Erklärung, warum die Beziehung problematisch ist. Dies erhöht die Verständlichkeit ohne zu viele Details.

## Risks / Trade-offs

- [Komplexität der Regeln] → Ein zu detailliertes Kompatibilitätsmodell kann schwer zu pflegen sein. Mitigation: Beginne mit einer einfachen Regelbasis und erweitere sie später.
- [Falsche Warnungen] → Nutzer könnten überwarnte Nachbarn als störend empfinden. Mitigation: Nutze klare Kriterien und ermögliche Kontextinformationen anstelle von zu vielen Markierungen.
- [UI-Überfrachtung] → Zusätzliche Markierungen könnten das Layout überladen. Mitigation: Verwende subtile Visualisierung und nur bei tatsächlichen Konflikten Warnhinweise.

## Open Questions

- Sollen kompatible Mischkulturen als Empfehlung und inkompatible als echte Warnung unterschieden werden?
- Welche Pflanzenpaarungen gelten im Kontext des bestehenden Datenmodells als direkt benachbart?
- Wie werden neue Pflanzen in der Kompatibilitätslogik ergänzt, wenn weitere Kulturarten hinzugefügt werden?
