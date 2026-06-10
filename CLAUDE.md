# CLAUDE.md

Anweisungen für Claude Code in diesem Repository (PSC_Haushalts-Tracker).

## Git- & PR-Workflow

- **Niemals direkt auf `main` arbeiten.** Jede Änderung erfolgt auf einem neuen,
  thematisch benannten Branch.
- Für jede Änderung wird ein **Pull Request als Draft** erstellt.
- **Niemals automatisch mergen.** Das Mergen erfolgt ausschließlich durch den
  Repo-Owner nach Review/Approval.
- **Commit-Messages werden auf Deutsch verfasst**, kurz und prägnant, mit Fokus
  auf das "Warum" der Änderung.

## Projekt-Hintergrund

PSC Haushalts-Tracker ist ein einzelnes PowerShell-Skript mit einer Windows-Forms-GUI
zur Erfassung und Verwaltung von Haushaltsdaten (z.B. wiederkehrende Aufgaben/Termine,
Vorräte, Budget für Haushaltsausgaben)
(Hauptdatei: `Haushalts-Tracker_*.ps1`).

- **Zielumgebung:** Windows (PowerShell, Windows Forms, DPAPI, Registry `HKCU`).
- **Funktionsumfang:** *(noch zu definieren – Tabs/Module je nach Feature-Set,
  z.B. Aufgabenplanung, Vorratsverwaltung, Haushaltsbudget, Erinnerungen)*.
- **Daten & Sicherheit:** Konfiguration und Daten werden als JSON lokal
  gespeichert und automatisch per DPAPI (CurrentUser-Scope) verschlüsselt.

## Code-Konventionen (PowerShell)

- **Funktionsnamen:** Verb-Noun in PascalCase (z.B. `Save-Data`,
  `Get-HaushaltsUebersicht`).
- **Einrückung:** 4 Leerzeichen, keine Tabs.
- **Variablen:** Script-weite Variablen mit `$script:`-Prefix und camelCase
  (z.B. `$script:cockpitTimeFilter`).
- **Sprache:** UI-Texte, Meldungen und Kommentare sind auf Deutsch.
- **Strukturierung:** Größere Abschnitte werden mit Kommentar-Headern
  abgegrenzt (`# ---------- Abschnitt ----------`).
- **Dokumentation:** Wichtige Funktionen erhalten Comment-Based-Help
  (`.SYNOPSIS`, `.DESCRIPTION`, `.PARAMETER`).
- **Changelog:** Änderungen werden im Changelog-Kommentarblock am Dateianfang
  dokumentiert (Versionsnummer, Datum, Beschreibung).
