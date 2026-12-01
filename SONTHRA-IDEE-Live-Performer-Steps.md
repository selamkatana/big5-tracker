# SONTHRA – Zusatz-Idee: Live-Performer + Step-Player (notiert 01.12.2026)

Für den SONTHRA-Chat ab 4.12. Erst NACH den offenen Punkten vom 28.11. und dem Performance-KI-Plan einplanen.
In `docs/HANDOFF.md` als eigene Idee eintragen. Hinweis: In Figma gibt es schon „Performer“-Entwürfe vom 19.11.
(Performer Kopf, Performer als Dock, Performer leuchtend, Synth & Performer · eigenes Fenster) – darauf aufbauen.

## Idee (Katana)
Vorbild-Prinzip: Ensemble-/Orchestrator-Engines (z. B. EastWest Opus, Sonuscore The Orchestra,
NI Action Strings): Ostinatos, Brass, Holz, Percussion laufen in Patterns, Akkorde wechseln live.
SONTHRA-Version für Film UND Elektronik:
- **Links Akkord** → mehrere Schichten spielen Ostinatos/Patterns dazu (Celli, Brass, Holz, Perc…), einzeln an/aus.
- **Rechts Solo** → eigene Schicht, normal spielbar.
- **Loop-Schicht**: Loop auf 1–2 Tasten legen; startet automatisch mit der DAW (Play) und läuft synchron.
- **Step-Player** für Elektronik: Schritte pro Schicht eingeben.
  Variante A: eigene Step-Oberfläche in SONTHRA. Variante B: externen Step-Sequencer/DAW per MIDI anbinden.
- **Aufnahme in die DAW**: jede Schicht separat und editierbar (Noten + eigene Audio-Ausgänge).
- **Später Rezepte**: fertige Ostinato-/Arp-Rezepte (Film, Elektronik) – passt zu „Rezepte statt Presets“.

## Technische Einschätzung
Machbar und passt zu SONTHRA – baut auf Vorhandenem auf: Multi-Layer, Arp je Schicht mit Hold,
eigene Sequenzen bis 32 Schritte, Balkan-Takte, Rezepte/Rollen.
- **DAW-Sync**: Plug-in liest Play/Stop, Tempo, Taktposition vom Host (AU/VST3 Standard) → Schichten starten synchron.
- **Tastatur-Zonen**: Split links/rechts, pro Schicht Zone + Rolle (Ostinato / Solo / Loop / Step).
- **Akkord-Folge**: Patterns transponieren automatisch nach dem gehaltenen Akkord.
- **Audio separat**: Multi-Output pro Schicht (AU/VST3 Multi-Out, in Logic als Multi-Output-Instrument).
- **Noten separat – Achtung**: Instrument-Plug-ins dürfen in Logic **kein MIDI ausgeben**, VST3-MIDI-Out
  ist je DAW unzuverlässig. Robuste Lösung: **MIDI pro Schicht per Drag & Drop** in die DAW ziehen
  (wie Scaler/Captain-Plug-ins) + optional MIDI-FX-Plug-in-Variante für Logic.
- **Nicht zu viel für den Synth**, wenn als eigener Modus „Performer“ gebaut (eigenes Fenster/Dock),
  nicht in die normale Synth-Ansicht gestopft.

## Reihenfolge (Vorschlag)
1. DAW-Sync + Tastatur-Zonen + Akkord-Folge für vorhandenen Arp
2. Loop-Schicht (Start mit DAW)
3. MIDI-Drag pro Schicht, Multi-Out
4. Step-Oberfläche
5. Ostinato-Rezepte (Film + Elektronik)

## Offene Entscheidungen für Katana
- Eigene Step-Oberfläche oder externe anbinden (oder beides)?
- Performer als eigenes Fenster oder Dock (Figma-Entwürfe 19.11. vergleichen)?
