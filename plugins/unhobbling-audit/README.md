# unhobbling-audit

Drei Skills für Claude Chat und Cowork, die Anweisungen und Agents auf die Anti-Patterns aus „Unhobbling agent harnesses" (Lance Martin, claude.dev, 08.12.2026) prüfen. Nachbau der Claude-Code-Befehle, kein offizielles Anthropic-Plugin.

| Skill | Entspricht | Prüft |
|---|---|---|
| instructions-audit | `/doctor prompt-audit` | eigene Skills, Project-Instructions, Präferenzen, CLAUDE.md |
| prompt-audit | `/claude-api prompt-audit` | System-Prompts, Tool-Beschreibungen, MCP-Server, Agent-Skills |
| harness-audit | `/claude-api harness-audit` | Agent-Code: Reviewer, Delegation, Budgets, Timeouts, Problem-Meldung |

Aufruf per Satz, z. B. „Prüf meinen Skill cr-generator-dsm", „Audit die Tool-Beschreibungen meines MCP-Servers" oder „Harness-Audit für diesen Code".

Der Katalog in `references/anti-patterns.md` ist in allen drei Skills identisch. Wenn Anthropic die Empfehlungen aktualisiert, dort anpassen.

Die Benchmark-Zahlen im Quellartikel sind illustrativ. Änderungen am eigenen Anwendungsfall vorher/nachher messen.
