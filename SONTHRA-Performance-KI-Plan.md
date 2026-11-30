# SONTHRA Performance-KI – Plan (ab 4.12., nach den offenen SONTHRA-Punkten)

Stand des Plans: 30.11.2026. Basis: SONTHRA-Stand der Sicherung 28./29.11.

## Ziel
Eigene Einspielungen/Kompositionen (MIDI) klingen automatisch wie echt gespielt:
richtige Artikulationen, Keyswitches, Dynamik, Legato, Timing, Divisi –
mit den Libraries, die der Kunde selbst besitzt. Verkauf als Abo-Zusatz zu SONTHRA.

## Grundregel (wichtig, Lizenzen)
- Die KI bearbeitet **nur MIDI**. Audio entsteht **lokal beim Kunden** mit **seinen** Libraries.
- Kein Server-Rendering mit gekauften Fremd-Libraries (EULAs verbieten das).
- Server-Rendering nur mit eigenen, selbst aufgenommenen Samples (spätere Option).

## Passt zu SONTHRA
- USI-Datenbank weiß, welche Libraries/Player vorhanden sind → dazu pro Library eine Artikulations-Karte.
- Nutzt geplante Punkte: „Stimmen verteilen“ (Divisi), Auto-Mono/Poly + Portamento, Rezepte/Rollen.

## Phasen
**0. Voraussetzung** – offene SONTHRA-Punkte vom 28.11. zuerst (Logic-Plug-ins testen, usi.db-Fehler, etc.).

**1. Artikulations-Karten**
- Pro Library: Artikulationen + Keyswitches/CC/Kanal als JSON (aus USI/NKI-Daten, sonst manuell für Start-Libraries).
- Export als Logic Articulation Set und Cubase Expression Map.
- Start mit 3 Referenz-Libraries (Streicher, Bläser, Holz).
- Fertig, wenn: Keyswitches der 3 Libraries in Logic korrekt schalten.

**2. Regel-Engine (lokal, ohne Server)**
- MIDI-Analyse → Artikulation (Länge, Überlappung, Tempo, Wiederholung, Lage).
- Dynamik-Kurven CC1/CC11 aus Velocity und Phrasen, Legato-Überlappung, leichtes Timing-Humanize.
- UI im Synth: Knopf „Echt spielen“ pro Spur, Stärke-Regler, A/B-Vergleich.
- Fertig, wenn: 8 Takte Streicherlinie klingen in allen 3 Libraries beim Anhören glaubwürdig.

**3. DAW-Anbindung**
- Zuerst: MIDI-Datei rein ziehen → bearbeitet raus ziehen (geht mit jeder DAW).
- Dann: MIDI-FX-Plug-in AU (Logic), VST3 (Cubase, Reaper, Ableton). AAX (Pro Tools) zuletzt, braucht Avid-Signierung.

**4. Server + Abo**
- Kleine API: MIDI rein/raus, Login, Lizenz. Abo über Stripe oder Paddle.
- Datenschutz CH/EU: nur MIDI, nach Verarbeitung löschen.

**5. Eigenes KI-Modell**
- Trainingsdaten: eigene Einspielungen mit Artikulations-Markierung (nur eigene/lizenzierte Daten).
- Kleines Sequenzmodell; später evtl. lokal per Core ML statt Server.
- Ersetzt/verbessert Regeln aus Phase 2.

**6. Optional: MCP-Server**
- Für Nutzer von KI-Assistenten: „Streicher Takt 12–20 legato und lauter“.
- Nicht nötig fürs Kernprodukt.

## Offene Entscheidungen (für Katana)
- Produktname, Preis/Abo-Modell
- Welche 3 Referenz-Libraries
- Eigene Samples aufnehmen (für späteres Server-Rendering)?

## Risiken
- Library-Lizenzen (siehe Grundregel)
- Uneinheitliche Keyswitches je Library → Karten-Pflege
- Echtzeit schwierig → zuerst offline bearbeiten

## Start-Satz für den SONTHRA-Chat am 4.12.
„Lies SONTHRA-Performance-KI-Plan.md. Erst die offenen Punkte vom 28.11. abschließen, dann Phase 1 starten.“
