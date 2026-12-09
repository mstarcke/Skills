---
name: prompt-audit
description: "This skill should be used when the user wants to audit the prompts of an agent or app they build on the Claude API / Claude Platform or as an MCP server: system prompts, tool descriptions, tool schemas, MCP server instructions or agent skills. Triggers: \"prüfe meinen System-Prompt\", \"audit meine Tool-Beschreibungen\", \"prompt-audit\", \"claude-api prompt-audit\", \"MCP-Server Tool-Descriptions prüfen\", \"Agent-Prompt checken\". Chat/Cowork counterpart of Claude Code's /claude-api prompt-audit.\n"
metadata:
  version: "0.1.0"
---

# Prompt Audit

Ziel: Den Text, den ein selbst gebauter Agent oder MCP-Server an Claude schickt, auf die Anti-Patterns aus `references/anti-patterns.md` prüfen. Gemeint ist Text, kein Code. Für die Agent-Schleife selbst (Budgets, Reviewer, Timeouts) ist der Skill `harness-audit` zuständig; verweise darauf, wenn solche Befunde auftauchen.

Lies zuerst `references/anti-patterns.md`.

## Material finden

Nimm, was angehängt oder eingefügt ist. In Cowork mit Ordnerzugriff: im Projektordner nach System-Prompts (`*prompt*`, `system*.md`, String-Konstanten im Code), Tool-Definitionen (`tools`, `inputSchema`, `@mcp.tool`, `server.tool(`, Docstrings von Tool-Funktionen), `instructions` von MCP-Servern und Skill-Ordnern suchen. Prompts aus dem Code herausziehen und als Text prüfen.

Fehlt Material, frag einmal gezielt danach (z. B. „Füg die Tool-Definitionen deines MCP-Servers ein").

## Prüfen

System-Prompt: alle Kategorien A–C des Katalogs, besonders A1, A3, B1, B3, C3 und fehlende Abschlusskriterien (D2).

Tool-Beschreibungen und Schemas:
- Booster und Pflichtformulierungen („ALWAYS call this tool first", „MUST") → C3
- Vorgeschriebene Aufrufreihenfolgen zwischen Tools, die nicht technisch nötig sind → B1
- Viele überlappende Tools mit fast gleicher Funktion, die ein allgemeines Tool mit Parameter ersetzen könnte → B2. Tools, die Rechte, Freigaben oder irreversible Aktionen kapseln, bleiben.
- Gute Beschreibung sagt: was das Tool tut, wann es passt, was zurückkommt, Grenzen. Fehlt das, als Niedrig melden.

Skills des Agents: wie im Skill `instructions-audit`, besonders Description und starre Abläufe.

Bewerte im Kontext. Erfinde keine Befunde.

## Ausgabe

1. Ein Satz Gesamturteil.
2. Tabelle: Fundstelle | Anti-Pattern | Schwere | Vorschlag.
3. Überarbeiteter Text der betroffenen Stellen (Vorher/Nachher). Bei kurzen Tool-Beschreibungen die komplette neue Beschreibung.
4. Empfehlung, die Änderungen mit eigenen Evals vorher/nachher zu messen (Qualität und Kosten).

Ändere Dateien nur auf Wunsch.
