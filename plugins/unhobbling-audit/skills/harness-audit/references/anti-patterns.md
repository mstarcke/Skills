# Anti-Pattern-Katalog

Grundlage: Lance Martin, „Unhobbling agent harnesses", claude.dev, 08.12.2026 (https://claude.dev/blog/unhobbling-agent-harnesses/). Eigene Zusammenfassung. Der Artikel misst die Effekte auf einem kleinen, selbst gebauten Benchmark; die Zahlen sind daher nur Richtwerte.

Leitgedanke: Struktur, die frühere Modelle ausgeglichen hat, kostet bei aktuellen Modellen Tokens und Zeit und kann die Qualität deckeln. Struktur, die eine Grenze durchsetzt (Sicherheit, Freigaben, harte Limits), bleibt.

## A. Lücken flicken, die Claude nicht mehr hat

**A1 Verifikationsrituale** – Pauschale Anweisungen wie „prüfe deine Arbeit doppelt", „schau nach jedem Schritt nochmal nach". Aktuelle Modelle prüfen selbst. Im Benchmark ca. +23 % Kosten ohne Qualitätsgewinn.
Fix: Streichen. Stattdessen klare Abschlusskriterien nennen und das fertige Ergebnis einmal dagegen prüfen.

**A2 Redundante Zwischen-Reviews** – Ein Reviewer/Evaluator, der jede Aktion oder jede Zwischenstufe prüft. Im Benchmark ca. +89 % Kosten ohne Genauigkeitsgewinn.
Fix: Eine Abschlussprüfung des fertigen Ergebnisses; konkrete Fehler zurückgeben, Retries begrenzen.

**A3 Denk-Gerüste** – Anweisungen, laut zu denken, in `<thinking>`/`<brainstorm>`-Tags zu begründen, oder ein eigenes „think"-Tool. Eingebautes (interleaved) Thinking macht das überflüssig; bei neueren Modellen kann eine Aufforderung, die Begründung auszuschreiben, sogar zur Ablehnung führen.
Fix: Streichen. Denktiefe über den effort-Parameter steuern.

## B. Claude vorschreiben, wie es Probleme löst

**B1 Feste Prozessvorgaben** – Starre Schrittfolgen („Schritt 1… Schritt 7"), viele Regeln ohne Begründung, vorab entschiedene Pauschalregeln. Claude Code hat über 80 % seines System-Prompts entfernt, ohne messbaren Verlust.
Fix: Ziel, Gründe und Abschlusskriterien geben. Schritte nur vorschreiben, wenn Reihenfolge oder Vollständigkeit wirklich zählen (z. B. regulatorisch, Freigaben). Veraltete Regeln löschen. Behaltene Regeln mit „wann" und „warum" versehen. Pauschalregeln durch kontextabhängige ersetzen („passe dich dem vorhandenen Stil an" statt „nie X").

**B2 Enge Tools** – Viele überlappende Single-Purpose-Tools, deren Autor vorab festlegt, was möglich ist.
Fix: Allgemeine Tools mit einfacher Schnittstelle (Shell, SQL, Dateizugriff, generische Query). Enge Tools nur behalten, wenn sie eine Grenze durchsetzen (Freigabe, Rechte, irreversible Aktion) oder Tests ihren Nutzen zeigen.

**B3 Falsch kalibrierte Sub-Agents** – Pflicht zur Delegation („du MUSST an Agent X delegieren"), feste Rollen nach Organigramm. Im Benchmark ca. +55 % Kosten, weil doppelt recherchiert wurde.
Fix: Sub-Agents anbieten statt erzwingen; sagen, wann Delegation sich lohnt; Arbeit nach benötigtem Kontext teilen lassen.

## C. Ressourcen-Signale verbergen oder verzerren

**C1 Zu knappe Token-Budgets** – Fest kodierte, für ältere Modelle bemessene Budgets oder max_tokens-Werte. Im Benchmark sank die Erledigungsquote am Ende einer Schicht von 100 % auf 41 %, weil Claude vorzeitig Übergabenotizen schrieb.
Fix: Budgets an Aufgabe und Modell anpassen (Thinking zählt mit). Harte Limits als Backstop behalten.

**C2 Kein Zeitgefühl** – Timeouts, ohne dass Claude die verstrichene Zeit sieht.
Fix: Reale Zeit- und Token-Limits sichtbar machen (verstrichene Zeit / Restbudget). Sagen, ob schnell fertig werden oder Ressourcen ausschöpfen.

**C3 Booster** – IMPORTANT, MUST, CRITICAL, NIEMALS in Großbuchstaben, „sei extra vorsichtig bei allem". Im Benchmark ca. +11 % Kosten durch zusätzliche, unnötige Checks.
Fix: Normal formulieren, Grund nennen. Aufwand über effort steuern. Wenn Ergebnisse flach wirken, erst effort erhöhen, dann Anweisungen ergänzen.

## D. Fehlende Struktur (das Gegenstück)

**D1 Kein Problem-Melde-Tool** – In unbeaufsichtigten Läufen hat Claude keinen Weg, Probleme mit Aufgabe oder Umgebung zu melden (fehlende Datei, kaputte Credentials, still fehlschlagendes Tool).
Fix: Ein `report_problem`-Tool o. ä. ergänzen und die Meldungen aufbewahren.

**D2 Unklare Abschlusskriterien** – Es ist nicht definiert, wann die Aufgabe fertig ist.
Fix: Prüfbare Kriterien ergänzen.

## Was bleibt (nicht als Befund melden)

- Regeln und Tools, die eine Sicherheits-, Rechte- oder Datenschutzgrenze durchsetzen
- Verpflichtende menschliche Freigaben (z. B. vor irreversiblen Aktionen, Buchungen, Versand)
- Harte Limits als Backstop (Kosten, Laufzeit), sofern ausreichend bemessen
- Schrittfolgen, deren Reihenfolge fachlich oder regulatorisch zwingend ist (z. B. GxP/CSV, Vier-Augen-Prinzip)
- Format- und Stilvorgaben, die das gewünschte Ergebnis beschreiben

## Schweregrad

- **Hoch**: erzwingt messbaren Mehraufwand bei jeder Ausführung (A2, B3, C1) oder kann zur Ablehnung führen (A3)
- **Mittel**: pauschaler Mehraufwand oder unnötige Einschränkung (A1, B1, C3, B2)
- **Niedrig**: Stil, fehlende Begründung einer an sich sinnvollen Regel
