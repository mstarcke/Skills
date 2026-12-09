---
name: harness-audit
description: "This skill should be used when the user wants to audit the code of an agent harness built on the Claude API, Agent SDK or as an MCP-based workflow: agent loop, reviewer or evaluator steps, sub-agent orchestration, token budgets, max_tokens, timeouts, retries, thinking/effort settings and problem reporting. Triggers: \"prüfe meinen Agent-Code\", \"harness-audit\", \"claude-api harness-audit\", \"Agent-Loop checken\", \"ist mein Harness zu restriktiv\", \"unhobbling\". Chat/Cowork counterpart of Claude Code's /claude-api harness-audit.\n"
metadata:
  version: "0.1.0"
---

# Harness Audit

Ziel: Den Code rund um Claude auf Struktur prüfen, die aktuelle Modelle ausbremst oder verteuert, und konkrete Code-Änderungen vorschlagen. Prompt-Texte prüft der Skill `prompt-audit`; nutze ihn ergänzend, wenn der Code Prompts enthält.

Lies zuerst `references/anti-patterns.md`.

## Material finden

Nimm angehängten oder eingefügten Code. In Cowork mit Ordnerzugriff: Einstiegspunkte suchen (`messages.create`, `client.beta`, Agent-SDK-Aufrufe, MCP-Client-Code, Workflow-Definitionen) und von dort den Ablauf verfolgen. In Chat ohne Code nach den relevanten Dateien fragen.

## Prüfen

Suche im Code gezielt nach:

- Reviewer- oder Evaluator-Aufrufen pro Tool-Call oder pro Zwischenschritt → A2
- Zweitaufrufen „zur Kontrolle" nach jeder Aktion → A1
- Eigenem `think`-Tool, erzwungenen Reasoning-Tags, Parsing von Begründungstext; fehlendem oder sehr niedrigem Thinking/effort → A3
- Fest verdrahteten Schrittfolgen oder State-Machines, wo Claude den Weg selbst wählen könnte; Reihenfolge nur behalten, wenn sie fachlich zwingend ist → B1
- Vielen schmalen, überlappenden Tools; fehlenden allgemeinen Tools (Shell, SQL, Datei, generische Query) → B2
- Erzwungener Delegation, festen Rollen-Agents, doppelten Lookups zwischen Haupt- und Sub-Agent → B3
- `max_tokens`, Token-Budgets oder Countdown-Werten, die für ältere Modelle oder ohne Thinking bemessen sind → C1
- Timeouts, ohne dass Claude verstrichene Zeit oder Restbudget sieht → C2
- Fehlendem Tool zum Melden von Umgebungsproblemen bei unbeaufsichtigten Läufen → D1
- Fehlender Abschlussprüfung gegen klare Kriterien; unbegrenzten Retries → D2

Behalte Strukturen aus „Was bleibt" im Katalog: Freigaben vor irreversiblen Aktionen, Rechteprüfungen, harte Kosten-/Laufzeit-Backstops, regulatorisch zwingende Abläufe. Bei SAP- oder ERP-Anbindungen gehören Buchungs-, Validierungs- und Freigabelogik ausdrücklich dazu.

Bewerte im Kontext. Erfinde keine Befunde.

## Ausgabe

1. Kurzer Überblick, wie der Harness arbeitet (2–4 Sätze), damit der Nutzer prüfen kann, ob Claude den Ablauf richtig verstanden hat.
2. Tabelle: Datei:Zeile | Anti-Pattern | Schwere | Vorschlag.
3. Code-Änderungen als Diff oder Vorher/Nachher für die Befunde mit Schwere Hoch und Mittel.
4. Falls D1 zutrifft: eine minimale Tool-Definition für das Melden von Problemen, passend zur Sprache des Projekts.
5. Messvorschlag: welche Kennzahlen (Kosten pro Aufgabe, Erfolgsquote, Laufzeit) vorher und nachher zu vergleichen sind.

Ändere Dateien nur auf Wunsch.
