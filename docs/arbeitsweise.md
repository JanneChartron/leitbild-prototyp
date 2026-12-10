# Arbeitsweise im Team

Modul 245 · PoC-Projekt Leitbild
Stand: erste Fassung vom 10.12.2026

## Aufgabenverteilung

| Bereich | Verantwortlich |
| --- | --- |
| Backend, CI/CD, Deployment | Janne |
| Bild-KI-Anbindung, Brand-Check | Joel |
| Frontend und UX, Product Owner (Prioritäten) | Neo |
| Freigabe und Export, Nutzertests, Doku | Valentin |

- Jede Aufgabe ist ein **GitHub-Issue** mit einer verantwortlichen Person. Ein Issue ist so klein, dass es in einer Lektion fertig wird.
- Die Issues liegen auf einem **GitHub-Project-Board** mit den Spalten *Offen*, *In Arbeit*, *Review*, *Fertig*.
- Neo legt als **Product Owner** die Reihenfolge der Issues fest: zuerst die Issues zu K1 bis K3, danach der Rest. Die anderen sagen im Abgleich, wenn etwas blockiert oder länger dauert.
- Jeder kritische Umsetzungspunkt (K1 bis K3 in [risiken.md](risiken.md)) ist ein eigenes Label. So sieht man, was zu welchem Risiko gehört.
- Zu Beginn jeder Lektion kurzer Abgleich (5 Minuten): Was ist fertig, was blockiert, wer übernimmt was.

## Git-Workflow

- **Eigene Identität:** Jede Person committet mit eigenem Namen und eigener E-Mail, die mit ihrem GitHub-Konto verknüpft ist (`git config user.name` und `git config user.email`). Kein Committen über den Laptop oder das Konto einer anderen Person.
- **Feature-Branches:** Gearbeitet wird nur auf `feature/<thema>`, zum Beispiel `feature/brand-check`. Niemand committet direkt auf `main`.
- **Pull Request:** Jede Änderung kommt per Pull Request auf `main`. Die Beschreibung verweist auf das Issue (`Closes #12`) und enthält den Abschnitt «KI-Einsatz» (siehe unten).
- **Review:** Eine andere Person reviewt und genehmigt den Pull Request. Wer den Code geschrieben hat, merged nicht ohne diese Genehmigung.
- **Merge:** Wir mergen mit einem Merge-Commit. Keine Squash-Merges und kein Force-Push auf `main`, damit die Commits jeder Person im Verlauf sichtbar bleiben.
- **Commits:** klein und mit einer Nachricht, die sagt, was sich ändert (z. B. «Brand-Check: Farbanteil berechnen»).

## KI-Einsatz und Review

- **Werkzeuge:** Wir nutzen KI-Assistenten (z. B. Claude, ChatGPT, GitHub Copilot) zum Erklären, für Entwürfe von Code und Tests und zum Finden von Fehlern.
- **Projektregeln für die KI:** In `AGENTS.md` im Repo stehen Stack, Ordnerstruktur, Namensregeln und Verbote (z. B. keine Secrets in den Code, keine neuen Abhängigkeiten ohne Absprache). Alle im Team geben der KI diese Datei mit.
- **Transparenz:** Auch Code und Doku, die mit KI entstanden sind, committet die Person unter ihrem eigenen Namen, denn sie ist dafür verantwortlich. In Commits stehen keine `Co-Authored-By`-Zeilen für KI. Stattdessen steht in jedem Pull Request ein Abschnitt «KI-Einsatz»: welches Werkzeug, wofür und was man selbst geprüft hat.
- **Verstehen vor Mergen:** Wer einen Pull Request öffnet, muss jede Zeile erklären können. Die reviewende Person stellt dazu mindestens eine Verständnisfrage im Pull Request (z. B. «Warum ist der Grenzwert 85 %?»). Wenn die Antwort fehlt, wird nicht gemerged.
- **Daten:** In Prompts kommen keine API-Keys, Passwörter oder echten Firmendaten, nur die fiktiven Velotto-Daten.
- **1:1 Check:** Vor dem Check geht jede Person ihre eigenen Pull Requests und die Risiken durch und erklärt sie einer anderen Person aus dem Team ohne Hilfsmittel.

## Guardrails

Eine `AGENTS.md` ist nur eine Bitte an die KI und prüft nichts. Diese harten Prüfungen richten wir in Aufgabe 12 ein:

| Guardrail | Was sie verhindert | Wo |
| --- | --- | --- |
| Geschützter `main` (Branch-Ruleset) | Direkte Pushes, Force-Pushes und Merges ohne Genehmigung und ohne grüne Checks | GitHub-Einstellungen |
| CI mit GitHub Actions | Merge von Code, der nicht baut, den Linter nicht besteht oder Tests bricht. Läuft bei jedem Pull Request und jedem Push auf `main`. | `.github/workflows/` |
| Linter und Formatierung | Uneinheitlicher und fehleranfälliger Code (ESLint im Frontend, Checkstyle oder Spotless im Backend) | CI und Pre-Commit-Hook |
| Automatische Tests | Fehler im Brand-Check und im Ablauf. JUnit im Backend, Jest im Frontend, Playwright für E2E, die Bild-KI ersetzt ein Fake (siehe R3). | CI |
| Pre-Commit-Hook | Commits mit Linter-Fehlern oder Secrets, bevor sie das Repo erreichen (Linter und Secret-Scan mit gitleaks) | lokal bei allen |
| Secret Scanning und Push Protection | Pushes, die einen API-Key enthalten | GitHub-Einstellungen |
| Automatisches Deployment | Deployt wird nur, wenn alle Checks auf `main` grün sind | CI |
