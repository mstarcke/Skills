---
name: instructions-audit
description: "This skill should be used when the user wants to audit their own Claude instructions in Chat or Cowork for outdated or counterproductive patterns: their skills (SKILL.md), plugin skills, Project instructions, user preferences, styles or CLAUDE.md. Triggers: \"prüfe meine Skills\", \"audit meine Anweisungen\", \"instructions audit\", \"prompt-audit für meine Skills\", \"doctor prompt-audit\", \"sind meine Project-Instructions noch gut\", \"unhobbling check\". Chat/Cowork counterpart of Claude Code's /doctor prompt-audit.\n"
metadata:
  version: "0.1.0"
---

# Instructions Audit

Ziel: Die Anweisungen, mit denen der Nutzer Claude in Chat oder Cowork steuert, auf die Anti-Patterns aus `references/anti-patterns.md` prüfen und konkrete, minimale Änderungen vorschlagen. Ergebnis sind schlankere Anweisungen, die weniger Tokens kosten und Claude mehr Urteil überlassen, ohne Grenzen aufzuweichen.

Lies zuerst `references/anti-patterns.md`. Der Katalog ist der Prüfmaßstab.

## Material finden

Prüfe, was der Nutzer genannt oder angehängt hat. Ohne konkrete Angabe:

- In Chat/Cowork liegen installierte Skills unter `/mnt/skills/user/` und `/mnt/skills/plugins/`. Liste die Ordner und biete die eigenen Skills zur Auswahl an. Skills von Anthropic (`/mnt/skills/public/`, `/mnt/skills/examples/`) nur auf ausdrücklichen Wunsch prüfen, da der Nutzer sie nicht ändern kann.
- Project-Instructions, Präferenzen und Styles kann Claude nicht selbst lesen; bitte den Nutzer, sie einzufügen.
- In Cowork mit Ordnerzugriff: nach `CLAUDE.md`, `SKILL.md` und `*.md` in `.claude/` suchen.

Bei mehr als fünf Skills vorher fragen, welche zuerst geprüft werden sollen.

## Prüfen

Lies jede Datei vollständig, inklusive `references/` des Skills. Bewerte jede Fundstelle im Kontext: Eine Regel ist nur dann ein Befund, wenn sie Mehraufwand oder eine unnötige Einschränkung erzeugt. Was laut Katalog unter „Was bleibt" fällt, nicht melden, sondern bei Bedarf in der Zusammenfassung kurz als „bewusst behalten" nennen.

Achte bei Skills zusätzlich auf:
- Description (Frontmatter): Sie wird immer geladen. Booster oder lange Regelwerke dort kosten in jeder Unterhaltung Tokens.
- Starre „Schritt 1–n"-Abläufe, die eigentlich ein Ziel mit Kriterien sein könnten.
- Pflicht-Rückfragen oder Pflicht-Prüfschleifen, die bei klaren Anfragen nur Zeit kosten.
- Regeln ohne Begründung: Begründung ergänzen statt Regel löschen, wenn die Regel fachlich sinnvoll ist.

Erfinde keine Befunde. Wenn eine Datei sauber ist, sag das.

## Ausgabe

Pro Datei:

1. Ein Satz Gesamturteil.
2. Tabelle: Fundstelle (kurzes Zitat oder Zeilennummer) | Anti-Pattern (Code aus dem Katalog) | Schwere | Vorschlag.
3. Die vorgeschlagenen Änderungen als konkrete Vorher/Nachher-Textstellen, damit der Nutzer sie übernehmen kann.

Zum Schluss eine kurze Gesamtliste der wichtigsten drei Änderungen über alle Dateien.

Ändere Dateien nur, wenn der Nutzer es verlangt. Dateien unter `/mnt/skills/` sind schreibgeschützt; überarbeitete Versionen dann als neue Datei oder neues Plugin ausgeben.

Weise einmal darauf hin, dass die Wirkung am eigenen Anwendungsfall vorher/nachher getestet werden sollte, weil die Zahlen im Quellartikel aus einem kleinen Benchmark stammen.
