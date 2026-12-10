# Leitbild – Technische Risiken und Projekt-Setup

Modul 245 · PoC-Projekt · Aufgabe 11
Stand: erste Fassung vom 10.12.2026

## 1 Projektbeschreibung

**Problem:** Marketing-Mitarbeitende in Schweizer KMU brauchen laufend Bilder für Social Media und Kampagnen. Allgemeine Bild-KIs wie ChatGPT kennen das Brand-Manual der Firma nicht. Die Bilder haben falsche Farben, ein zu kleines Logo oder zeigen ein erfundenes Produkt. Eine Agentur ist für jedes einzelne Bild zu teuer und zu langsam.

**Zielgruppe:** Marketing-Mitarbeitende ohne Prompt-Kenntnisse (Persona «Lea») und das Brand-Team, das über den Auftritt der Marke wacht (Persona «Marco»). Fallbeispiel ist der fiktive E-Bike-Händler Velotto AG.

**Lösung:** Lea beschreibt ihre Bildidee in einem Satz. Leitbild fragt nach, welches Velotto-Modell gezeigt werden soll, und erzeugt das Bild mit dem echten Produktfoto. Ein automatischer Brand-Check prüft das Bild gegen die Regeln aus dem Brand-Manual und gibt einen Score von 0 bis 100 aus. Fällt das Bild durch, verbessert Leitbild es selbst und prüft es erneut. Danach wählt Lea das Format (Post, Story oder Banner). Exportieren kann sie erst, wenn Marco das Bild freigegeben hat.

**Rollen im Team:**

| Person | Rolle im Start-up | Verantwortung im PoC |
| --- | --- | --- |
| Janne Chartron | CTO / Techlead | Architektur, Backend, CI/CD und Deployment |
| Joel Trachsler | AI-Manager | Anbindung der Bild-KI, Regeln des Brand-Checks |
| Neo Stutz | CEO / UX | Frontend und UX, Product Owner (Prioritäten) |
| Valentin Ruetz | Marketing | Freigabe- und Export-Ablauf, Nutzertests, Doku |

**Was der PoC beweisen soll:**

1. Eine Bild-KI erzeugt aus einer Textidee ein Bild, auf dem das **echte, unveränderte Produkt** zu sehen ist.
2. Ein **automatischer Brand-Check** erkennt Verstösse gegen das Brand-Manual nachvollziehbar und macht aus einem schlechten Bild in einem zweiten Versuch ein besseres.
3. Der ganze Ablauf von der Idee bis zum freigegebenen Export funktioniert **online** und wird **automatisch getestet**.

Wenn Punkt 1 oder 2 nicht machbar ist, lohnt sich die grössere Investition in Leitbild nicht.

## 2 Technische Ausgangslage

- **Stack:** React (Frontend), Spring Boot mit REST-API (Backend), MySQL (Datenbank). Den gleichen Stack haben wir im Testkonzept für M450 festgelegt.
- **Design-Sprint-Prototyp:** Den klickbaren Prototyp aus dem Design Sprint hat Neo als HTML/JS-Seite gebaut. Er liegt als [`index.html`](../index.html) im Repo und läuft auf [GitHub Pages](https://jannechartron.github.io/leitbild-prototyp/). Er zeigt den ganzen Ablauf: Idee, Rückfrage zum Produkt, Brand-Check, Studio mit Versionen und Formaten, Freigabe durch Marco und Export. Die Bilder sind fest hinterlegte Beispielfotos, Prompt und Score (71 → 94 von 100) sind nur simuliert. Ein Backend und echte KI-Aufrufe gibt es noch nicht.
- **Noch offen:** der Anbieter der Bild-KI und das Hosting für Backend und Datenbank. Beides entscheiden wir in der ersten Prototyp-Lektion (siehe R1 und R6).

## 3 Risikotabelle

Bewertung: Wahrscheinlichkeit und Auswirkung je **niedrig / mittel / hoch**.

| ID | Risiko | Wahrscheinlichkeit | Auswirkung | Massnahme | Verantwortlich |
| --- | --- | --- | --- | --- | --- |
| R1 | Die Bild-KI verändert das Produkt (Rahmenform, Farbe, Logo am Velo) oder erfindet ein neues. Unser Kernversprechen «echtes Produkt» ist dann gebrochen. | hoch | hoch | Spike in Lektion 1: Velotto Trail als Referenzfoto an 2 Anbieter schicken, je 10 Bilder erzeugen und die Treffer zählen. Plan B: Die KI erzeugt nur die Szene, das Backend setzt das freigestellte Produktfoto (PNG) und das Logo selbst ein. | Joel, Janne |
| R2 | Der Brand-Check lässt sich nicht messen. Für «Logo gut sichtbar» oder «Licht warm» gibt es keine eindeutige Zahl, der Score wirkt dann willkürlich. | hoch | hoch | Jedes Kriterium als Regel im Code, die man nachrechnen kann: Anteil Dunkelgrün und Senfgelb im Bild, Breite des Logos (Regel aus dem Brand-Manual: mind. 8 % der Bildbreite), mittlere Helligkeit und Verhältnis Rot zu Blau für «warmes Licht». Den Grenzwert für «besteht» mit 10 Referenzbildern (gute und schlechte) festlegen. | Joel |
| R3 | Automatische Tests laufen nicht deterministisch, weil die KI bei jedem Aufruf ein anderes Bild liefert. Tests würden zufällig rot. | hoch | hoch | KI-Aufruf hinter ein eigenes Interface (`ImageGenerator`). In Unit- und E2E-Tests liefert ein Fake (WireMock) immer die gleichen Testbilder. Der Brand-Check ist eine reine Funktion «Bild rein, Score raus» und damit direkt testbar. | Janne |
| R4 | Der API-Key der Bild-KI landet im Frontend oder im öffentlichen Repo und wird missbraucht. | mittel | hoch | Nur das Spring-Backend ruft die KI auf. Der Key steht als Umgebungsvariable auf dem Server und als GitHub-Secret im CI, nie im Code. `.env` in die `.gitignore`. Secret Scanning und Push Protection auf GitHub aktivieren. | Janne |
| R5 | Kosten, Rate-Limit oder Wartezeit der Bild-API laufen aus dem Ruder. Jede automatische Verbesserung ist ein weiterer bezahlter Aufruf. | mittel | hoch | Höchstens 2 Versuche pro Auftrag. Ausgabenlimit beim Anbieter setzen. Während der Entwicklung mit dem Fake aus R3 arbeiten, echte Aufrufe nur gezielt. Timeout und Fortschrittsanzeige im Frontend. | Joel |
| R6 | Das Deployment von Frontend, Backend und Datenbank scheitert. GitHub Pages reicht nicht mehr, weil es nur statische Seiten ausliefert. | mittel | hoch | In Lektion 1 Hosting festlegen und ein «Hello World» mit Backend und Datenbankverbindung online bringen, bevor Funktionen entstehen. Danach deployt jeder Push auf `main` automatisch aus dem CI. | Janne |
| R7 | Die Generierung dauert länger, als ein normaler HTTP-Request offen bleibt. Der Browser oder der Hoster bricht ab. | mittel | mittel | Asynchroner Ablauf: `POST /auftraege` legt einen Auftrag an und antwortet sofort, das Frontend fragt den Status regelmässig ab. | Janne, Neo |
| R8 | Niemand im Team hat bisher eine Bild-KI-API aus eigenem Code angesprochen. Die Einarbeitung kostet mehr Zeit als geplant. | hoch | mittel | Den Spike aus R1 als Erstes machen: kleinster möglicher Aufruf, Ergebnis im Repo dokumentieren. Wissen im Review an alle weitergeben. | Joel |
| R9 | Die API unterstützt nicht alle Formate (Post 1:1, Story 9:16, Banner 16:9). | mittel | niedrig | Im Spike aus R1 mitprüfen. Sonst im Backend auf das Format zuschneiden. | Neo |
| R10 | Produktfotos und Brand-Regeln gehen an einen externen KI-Anbieter. Echte Firmen geben vertrauliche Daten nicht einfach heraus. | mittel | mittel | Im PoC nur fiktive Velotto-Daten verwenden. Im Spike aus R1 die Nutzungs- und Datenschutzbedingungen beider Anbieter prüfen (Werden hochgeladene Bilder gespeichert oder fürs Training genutzt? Wo liegen die Daten?) und in den Entscheid einbeziehen. Ergebnis im PoC-Fazit festhalten. | Valentin |

## 4 Priorisierung

| | Auswirkung niedrig | Auswirkung mittel | Auswirkung hoch |
| --- | --- | --- | --- |
| **Wahrscheinlichkeit hoch** | | R8 | **R1, R2, R3** |
| **Wahrscheinlichkeit mittel** | R9 | R7, R10 | R4, R5, R6 |
| **Wahrscheinlichkeit niedrig** | | | |

Reihenfolge in Aufgabe 12:

1. **R1, R2, R3 (hoch/hoch):** Diese Teile bauen wir zuerst und echt. Wenn R1 oder R2 scheitert, ist die Idee in dieser Form technisch nicht machbar. Das ist dann ein Ergebnis für das PoC-Fazit.
2. **R4, R5, R6:** Diese Risiken sichern wir von Anfang an ab (Key nur im Backend, Ausgabenlimit, Deployment in Lektion 1). Sie kosten wenig Zeit und verhindern teure Fehler.
3. **R7 bis R10:** Diese lösen wir, sobald der Ablauf steht.

## 5 Kritische Umsetzungspunkte

Diese drei Punkte muss der Prototyp in Aufgabe 12 auf jeden Fall echt zeigen:

| # | Kritischer Punkt | Was echt funktionieren muss | Deckt ab |
| --- | --- | --- | --- |
| K1 | Bildgenerierung mit echtem Produkt | Idee, Format und Produkt gehen ans Backend. Das Backend ruft die Bild-KI auf und liefert ein Bild mit dem unveränderten Velotto-Produkt. | R1, R5, R8, R9 |
| K2 | Brand-Check mit Score | Das Backend berechnet den Score aus den Regeln (Farben, Logo, Licht, Produkt). Liegt der Score unter dem Grenzwert aus R2, startet genau eine automatische Verbesserung. Der Check ist mit festen Testbildern automatisch getestet. | R2, R3 |
| K3 | Durchgehender Datenfluss, deployt | Der Auftrag wird in MySQL gespeichert und durchläuft die Status `ENTWURF` → `ZUR_FREIGABE` → `FREIGEGEBEN` → `EXPORTIERT`. Export ist gesperrt, bis Marco freigibt. Alles ist öffentlich erreichbar und wird bei jedem Push auf `main` getestet und deployt. | R4, R6, R7 |

## 6 Was im PoC wegfällt

| Weggelassen | Begründung |
| --- | --- |
| Login und Registrierung | Kein Kernrisiko. Die Rollen Lea und Marco wählt man mit einem Umschalter, damit der Freigabe-Ablauf trotzdem testbar ist. |
| Upload des Brand-Manuals als PDF | Das Auslesen von PDFs ist ein eigenes Problem. Die Velotto-Regeln liegen im PoC als JSON-Datei vor. Ob die Regeln funktionieren, prüfen wir in K2. |
| Briefing-Modus, Moodboard und Briefing-PDF als Anhang | Erleichtern die Eingabe, sind aber kein technisches Kernrisiko. Im PoC reicht die Texteingabe. |
| Mehrere Firmen (Mandanten) | Für den Beweis reicht Velotto. |
| Add-on «Text & Slogan», Lizenzmodell | Gehört zum Geschäftsmodell, nicht zur technischen Machbarkeit. |
| Feinschliff am Design | Kommt erst, wenn K1 bis K3 laufen. |

## 7 Offene Annahmen

- Wir nehmen an, dass mindestens ein Anbieter ein Referenzbild als Vorgabe akzeptiert. Wenn nicht, gilt Plan B aus R1.
- Wir nehmen an, dass ein Hoster Spring Boot und MySQL ohne grosse Kosten betreiben kann. Das klären wir in R6.
- Die Bewertungen in der Tabelle prüfen wir nach dem Spike in Lektion 1 und passen sie hier an.
