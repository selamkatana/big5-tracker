# Übergabe an den SONTHRA-Chat (ab 4.12.) – Performance-KI

Von: Planungs-Chat (iPhone), 30.11.2026
Gehört zu: `SONTHRA-Performance-KI-Plan.md` (Katana hat ihn in einen Ordner außerhalb der Sicherung gelegt – Pfad bei Katana erfragen, falls nicht gefunden).

## Auftrag
1. Plan lesen.
2. In den bestehenden Workflow einbauen:
   - In `docs/HANDOFF.md` (bzw. die aktuelle Aufgabenliste) als neuen Block **nach** den offenen Punkten vom 28.11. und nach den ab 4.12. geplanten Punkten (Stimmen verteilen, Auto-Mono/Poly, Sample-Oszillator, Klang-Teig/Morph, Gamepad-Modus, Design „Mischform C“) eintragen.
   - Abhängigkeiten markieren: Phase 2 nutzt „Stimmen verteilen“ (Divisi) und Auto-Mono/Poly + Portamento → diese zuerst fertig machen.
   - Plan-Datei nach `docs/` kopieren, damit sie mit dem Projekt gesichert wird.
3. Nichts davon bauen, bevor Katana die offenen Entscheidungen (unten) getroffen hat. Phase 1 (Artikulations-Karten) darf vorbereitet werden.

## Kernregeln (nicht verhandelbar)
- KI bearbeitet **nur MIDI**; Klang entsteht lokal mit den Libraries des Kunden.
- **Kein** Server-Rendering mit gekauften Fremd-Libraries (Lizenzen).
- Bei SONTHRA bleiben: seriös, Orange nur für aktive Elemente, keine Emojis.

## Konkurrenz: Vienna Performer (VSL, erschienen 9.11.2026)
- KI-Plug-in (VST3/AU/AAX), ca. 9,99 €/Monat, VSL-Konto + Internet nötig, kein Offline-Rendering.
- Macht aus MIDI **Audio in der Cloud** – trainiert und gespielt nur mit **eigenen** Aufnahmen des Vienna Synchron Orchestra.
- Ergänzt Phrasierung, Atmung, Bogenrichtung, Vibrato, Timing, Übergänge.
- Start-Instrumente: Solo Violine, Cello, Flöte, Klarinette, Horn; Ensembles 1./2. Violinen, Bratschen, Celli (Trompete, Kontrabässe folgen).
- Audio wird nach Rückgabe gelöscht, nicht fürs Training genutzt.

## Unsere Abgrenzung (für Plan + Werbung)
| | Vienna Performer | SONTHRA Performance-KI |
|---|---|---|
| Klangquelle | nur VSL-Aufnahmen | **jede** Library des Kunden (207 Player, 890 Kontakt-Libraries) |
| Ergebnis | fertiges Audio | **MIDI mit Artikulationen/CC** – weiter editierbar |
| Internet | Pflicht | Regel-Engine **offline/lokal** |
| Instrumente | ~9 zum Start | alles, wofür es eine Artikulations-Karte gibt |
| Rolle | eigenes Instrument | Teil von SONTHRA (USI, Rezepte, Stimmen verteilen) |

Folge für den Plan:
- VSL Synchron-Libraries als eine der 3 Referenz-Libraries prüfen (Kunden mit VSL sind Zielgruppe).
- Optional später: Vienna Performer als Ausgabeziel unterstützen (unser MIDI → deren Plug-in).
- Qualitätslatte: Vienna Performer anhören und mit unserer Phase 2 vergleichen (A/B, gleiche MIDI-Datei).

## Nachtrag 30.11.: Art Conductor + eigenes System
Katanas Kernproblem: Keyswitches einspielen kostet zu viel Zeit und reißt aus dem Flow.
Ziel: frei einspielen → KI setzt Artikulationen danach automatisch.
- Katana besitzt **Art Conductor** (Babylonwaves) → Phase 1 **zuerst damit testen**:
  vorhandene Maps für Logic/Cubase einlesen statt eigene Karten von Hand bauen.
  Spart Phase-1-Arbeit, Regel-Engine (Phase 2) kann sofort getestet werden.
- Art-Conductor-Daten **nur intern zum Testen**; im verkauften Produkt nicht ohne Erlaubnis mitliefern
  (Lizenz prüfen bzw. Partnerschaft mit Babylonwaves anfragen).
- Langfristig **eigenes Kartenformat**: Import aus Art Conductor (beim Kunden, der es besitzt),
  plus automatische Erkennung über USI/Kontakt-Daten, plus manuelles Nachbessern.

## Offene Entscheidungen für Katana
- Produktname, Preis (Vergleich: VSL 9,99 €/Monat)
- 3 Referenz-Libraries
- Eigene Samples aufnehmen (für späteres Server-Rendering)?

## Start-Satz für Katana am 4.12.
„Lies AGENTS.md, docs/HANDOFF.md und SONTHRA-UEBERGABE-Performance-KI.md. Bau den Plan in den Workflow ein wie beschrieben, dann weiter mit den offenen Punkten vom 28.11.“
