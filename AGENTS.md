# AGENTS.md – Regeln für KI-Assistenten

Diese Datei geben wir jedem KI-Assistenten (Claude, ChatGPT, Copilot) mit, bevor er im Projekt Leitbild Code oder Doku schreibt. Sie ist eine Bitte an die KI und **kein Guardrail**. Die harten Prüfungen stehen in [docs/arbeitsweise.md](docs/arbeitsweise.md#guardrails).

## Projekt

Leitbild erzeugt Marketingbilder, die sich an das Brand-Manual einer Firma halten. Fallbeispiel ist der fiktive E-Bike-Händler Velotto AG. Risiken und kritische Umsetzungspunkte (K1 bis K3) stehen in [docs/risiken.md](docs/risiken.md).

## Stack

- Frontend: React
- Backend: Spring Boot mit REST-API
- Datenbank: MySQL
- Tests: JUnit (Backend), Jest (Frontend), Playwright (E2E), WireMock als Fake für die Bild-KI

## Ordnerstruktur (ab Aufgabe 12)

| Ordner | Inhalt |
| --- | --- |
| `frontend/` | React-App |
| `backend/` | Spring-Boot-App |
| `docs/` | Projektdokumentation als Markdown |
| `.github/workflows/` | CI mit GitHub Actions |
| `index.html` | Design-Sprint-Prototyp (nur Referenz, wird nicht weiterentwickelt) |

## Namensregeln

- Branches: `feature/<thema>`, zum Beispiel `feature/brand-check`
- REST-Endpunkte auf Deutsch und im Plural, zum Beispiel `POST /auftraege`
- Status eines Auftrags: `ENTWURF`, `ZUR_FREIGABE`, `FREIGEGEBEN`, `EXPORTIERT`
- Der Aufruf der Bild-KI läuft immer über das Interface `ImageGenerator`
- Commit-Nachrichten auf Deutsch, kurz und mit dem, was sich ändert

## Verbote

- Keine API-Keys, Passwörter oder Tokens im Code. Secrets nur als Umgebungsvariable oder GitHub-Secret (R4).
- Die Bild-KI nur aus dem Backend aufrufen, nie aus dem Frontend.
- Keine neuen Abhängigkeiten ohne Absprache im Team.
- Nur fiktive Velotto-Daten verwenden, keine echten Firmendaten.
- Keine `Co-Authored-By`-Zeilen in Commits. Den KI-Einsatz beschreibt die Person im Pull Request.
- Nicht direkt auf `main` committen und nie einen Force-Push auf `main` machen.

## Erwartung an Antworten

- Kleine Schritte, die man in einer Lektion versteht und reviewen kann.
- Zu jeder Änderung am Brand-Check einen Test mit festen Testbildern.
- Erklären, warum eine Lösung so gebaut ist. Wer den Pull Request öffnet, muss jede Zeile erklären können.
