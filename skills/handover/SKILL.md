---
name: "handover"
description: Fasst die aktuelle Unterhaltung zu einem kompakten Handover-Text zusammen, mit dem eine neue Unterhaltung ohne Kontextverlust gestartet werden kann (spart Tokens). Use this skill whenever the user says "handover", "Übergabe", "Übergabe-Zusammenfassung", "fasse den Chat für einen neuen zusammen", "neuer Chat", "Kontext sichern", "Chat wird zu lang", "continue in a new chat", "summarize so I can continue elsewhere" or wants to move the current work into a fresh conversation, even if they do not say the word "handover".
---

# Handover

Erzeugt aus der laufenden Unterhaltung einen kopierbaren Übergabetext. Ein frisches Claude ohne jeden Vorkontext muss damit nahtlos weiterarbeiten können. Ziel: Vollständigkeit bei dem, was zählt, ohne Ballast. Im Zweifel lieber etwas mehr aufnehmen als etwas Wichtiges verlieren.

## Ablauf

1. Gehe die gesamte Unterhaltung durch und bestimme, was für die Fortsetzung wirklich zählt.
2. Schreibe das Handover nach der Vorlage unten.
3. Gib es **direkt im Chat** als **einen einzigen Codeblock** (```markdown, bei enthaltenen Codeblöcken mit vier Backticks) aus, damit es per Klick kopiert werden kann. Keine Datei erzeugen, außer der Nutzer verlangt es ausdrücklich.
4. Davor und danach höchstens ein kurzer Satz (z. B. "In einen neuen Chat einfügen"). Keine Erklärungen zum Inhalt.

Keine Rückfragen stellen, außer die Unterhaltung enthält offensichtlich nichts Übergabewürdiges. Dann kurz sagen, dass es nichts zu übergeben gibt.

## Sprache

Schreibe das Handover, inklusive Überschriften, in der Sprache der Unterhaltung. Bei gemischten Sprachen gilt die Sprache, in der der Nutzer seine eigenen Worte schreibt. Fachbegriffe, Code, Dateinamen und Zitate bleiben im Original.

## Vorlage

Lasse Abschnitte weg, die leer wären. Keine Platzhalter.

```markdown
# Handover

Du setzt eine Arbeit aus einer früheren Unterhaltung fort. Nutze nur den Stand unten und frage nicht nach bereits Geklärtem. Bestätige in ein bis zwei Sätzen, dass du den Stand verstanden hast. Steht unten ein Abschnitt "Benötigte Uploads", fordere den Nutzer als Erstes auf, diese Dateien hochzuladen, und warte darauf, bevor du mit den "Nächsten Schritten" beginnst. Gibt es den Abschnitt nicht, leg direkt los.

## Ziel
1–3 Sätze: Was soll am Ende herauskommen und wozu.

## Aktueller Stand
Was ist fertig, was ist in Arbeit. Konkret, nicht erzählerisch.

## Entscheidungen
- Entscheidung, kurze Begründung (nur wenn die Begründung für spätere Entscheidungen relevant ist)

## Vorgaben und Präferenzen
Constraints, gewünschtes Format, Ton, Länge, Tabus, Tools, Umgebung. Alles, was der Nutzer als Regel genannt oder nach Korrektur bestätigt hat.

## Wichtige Fakten und Daten
Namen, Zahlen, IDs, Pfade, Begriffe, Zwischenergebnisse, die man sonst neu erfragen oder herleiten müsste. Exakte Werte im Wortlaut.

## Dateien und Referenzen
Alles, was für die Fortsetzung wichtig ist: hochgeladene und erstellte Dateien, Texte, Code, Links, Quellen, Dokumente, Ticket- oder Objekt-IDs. Pro Eintrag: Name bzw. Pfad bzw. URL, Zweck, relevanter Inhalt (siehe Regeln unten).

## Benötigte Uploads
Nur wenn nötig: Dateien, die der Nutzer in der neuen Unterhaltung erneut hochladen muss, weil die Fortsetzung sie braucht. Pro Datei: Dateiname und wozu sie gebraucht wird.

## Offene Punkte
Ungeklärte Fragen, Annahmen, die der Nutzer noch bestätigen muss.

## Nächste Schritte
Nummerierte, direkt ausführbare Schritte. Der erste Schritt ist der, mit dem die neue Unterhaltung beginnt.
```

## Auswahlregeln

**Aufnehmen:** Ziel, aktueller Stand, getroffene Entscheidungen, explizite Vorgaben, Fakten und Zahlen, die der Nutzer geliefert hat, Ergebnisse, die Aufwand gekostet haben, offene Fragen, nächste Schritte.

**Weglassen:**
- Höflichkeiten, Zwischenfragen, Rückfragen, die beantwortet sind
- Verworfene Ansätze, außer die Lehre daraus verhindert einen Fehler ("X funktioniert nicht, weil Y")
- Allgemeinwissen, das Claude ohnehin hat
- Den Verlauf ("zuerst haben wir..., dann..."). Nur der Endstand zählt
- Wiederholungen. Jede Information steht genau einmal

**Dateien und Referenzen übernehmen, wenn sie wichtig sind.** Wichtig heißt: Die Fortsetzung hängt davon ab oder wäre ohne sie deutlich aufwendiger.
- Eine Datei kann nicht im Text transportiert werden. Darum steht im Handover ihr Name bzw. Pfad, ihr Zweck und der für die Fortsetzung relevante Inhalt.
- Kurze oder zentrale Inhalte (Code-Snippets, Konfigurationen, fertige Textpassagen, Tabellenauszüge, Kernaussagen eines Dokuments) werden im Wortlaut in einen eigenen Codeblock innerhalb des Handovers übernommen. Achte darauf, dass Verschachtelung der Codeblöcke das Kopieren nicht zerstört, nutze dafür im äußeren Block vier Backticks.
- Lange Dateien: Struktur, relevante Stellen und Kernergebnisse zusammenfassen und relevante Auszüge im Wortlaut zitieren.
- Dateien, die die Fortsetzung wirklich braucht und die sich nicht sinnvoll im Text abbilden lassen (Originaldokumente, Tabellen, Bilder, größere Codebasen), kommen zusätzlich in den Abschnitt "Benötigte Uploads". Dort steht der Dateiname, damit das neue Claude den Nutzer gezielt zum Hochladen auffordern kann. Reicht der Text im Handover aus, braucht es keinen Upload-Eintrag.
- Links, Quellen und Fundstellen vollständig und exakt übernehmen, mit einem Halbsatz, wofür sie gebraucht werden.
- Unwichtige oder rein vorübergehende Dateien (Zwischenstände, Testausgaben) weglassen.

**Wortlaut statt Paraphrase** bei allem, was exakt stimmen muss: Zahlen, Bezeichner, Dateinamen, Fehlermeldungen, Formulierungen, die der Nutzer freigegeben hat.

**Unsicheres kennzeichnen:** Was nur angenommen wurde oder unklar blieb, steht mit "(Annahme)" bzw. "(unklar)" im Text oder unter "Offene Punkte". Nichts erfinden, nichts glätten.

**Datenminimierung:** Personenbezogene Daten nur aufnehmen, wenn die Fortsetzung sie zwingend braucht. Sonst Rollen statt Namen verwenden ("der Kunde", "Kollege A"). Keine Zugangsdaten, Passwörter, Schlüssel oder Token übernehmen, stattdessen vermerken, dass sie neu bereitgestellt werden müssen.

**Nur die Unterhaltung zählt.** Keine Informationen aus Memory oder anderen Chats einmischen, die in dieser Unterhaltung nicht vorkamen.

## Länge

Der Umfang richtet sich nach dem Inhalt. Im Zweifel darf das Handover länger sein. Bei kurzen Unterhaltungen reichen wenige Zeilen, bei umfangreichen Projekten mit Dateien, Code oder vielen Entscheidungen auch mehrere Seiten. Es bleibt aber ein Zustandsbericht und nie ein Protokoll des Verlaufs. Stilmittel: Stichpunkte und kurze Sätze, keine Füllwörter.

## Qualitätscheck vor der Ausgabe

- Kann ein Claude ohne Vorwissen mit dem ersten "Nächsten Schritt" sofort loslegen?
- Steht alles Exakte im Wortlaut da?
- Sind alle wichtigen Dateien und Referenzen mit Name, Zweck und relevantem Inhalt drin?
- Stehen alle Dateien, die erneut hochgeladen werden müssen, unter "Benötigte Uploads"?
- Ist jede Zeile für die Fortsetzung nötig?
- Sind Annahmen als solche markiert und sensible Daten entfernt?
