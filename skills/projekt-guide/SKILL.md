---
name: projekt-guide
description: Führt in sechs Schritten durch große Aufgaben und Projekte mit Claude, von der Idee über Messlatte, Arbeitsweise und Selbstprüfung bis zur Zweitmeinung und Endabnahme. Verwenden, sobald jemand ein größeres Vorhaben startet oder anlegt, z. B. "neues Projekt", "große Aufgabe", "lass uns X bauen", "wie gehe ich das an", "Projekt aufsetzen", "Projekt-Prompt", "big project", "/projekt-guide", auch wenn der Prozess nicht ausdrücklich genannt wird, das Ergebnis aber mehrere Arbeitsschritte und Prüfrunden braucht. Auch für "Zweitmeinung" oder "Endabnahme" zu einem laufenden Projekt. Nicht für kurze Fragen, kleine Änderungen oder einzelne Texte. Gibt es für das Ergebnis einen Fach-Skill (Angebot, Change Request, Website, Buch), führt dieser, und dieser Skill ergänzt nur Messlatte, Prüfung und Abnahme.
---

# Projekt-Guide

Große Aufgaben gelingen, wenn Claude Zeit bekommt und die eigene Arbeit immer wieder ansieht. Dieser Skill klärt am Anfang das Nötigste, arbeitet dann in Prüfschleifen und übergibt am Ende ehrlich. Grundlage sind sechs Tipps von Alex Albert (Anthropic) für größere Projekte.

Antworte in der Sprache des Nutzers.

## Einstieg

Stelle zuerst fest, wo der Nutzer steht:

- **Neues Vorhaben:** Beginne mit dem Start (Schritte 1 bis 3).
- **Es gibt schon einen Entwurf:** Kläre nur, was an der Messlatte fehlt, dann Schritt 4.
- **Zweitmeinung oder Endabnahme gewünscht:** Direkt zu Schritt 5 oder 6.
- **Der Nutzer will nur einen Prompt, um das Projekt woanders zu starten:** Schritte 1 bis 3, dann den Start-Prompt ausgeben und aufhören.

Ist die Aufgabe klein, sag das kurz und erledige sie direkt. Der Prozess soll Arbeit sparen, nicht erzeugen.

## Start: Schritte 1 bis 3

Übernimm alles, was schon in der Nachricht, in Dateien oder in den Projektanweisungen steht. Frage nur nach echten Lücken, und zwar gebündelt in einer Runde mit höchstens drei Fragen. Nutze ein Tool für antippbare Fragen, falls vorhanden. Biete konkrete Vorschläge zur Auswahl an, denn reagieren ist leichter als frei formulieren.

**1. Idee kurz halten.** Was soll entstehen, in ein bis zwei Sätzen? Ist die Beschreibung lang, verdichte sie selbst und lass sie bestätigen. Eine kurze Idee lässt Spielraum für gute Lösungen, die Details gehören in die Messlatte.

**2. Messlatte setzen.** Auf welche Details wird der Nutzer genau schauen? Gesucht sind beobachtbare Kriterien. "Soll hochwertig sein" hilft nicht, "mir fällt sofort auf, wenn eine Zahl keine Quelle hat" schon. Bleibt die Antwort vage, schlage drei bis fünf typische Schwachstellen dieser Art von Ergebnis vor. Frage auch nach Referenzen oder Vorbildern, falls es welche geben könnte, denn an ihnen wird in Schritt 4 verglichen.

**3. Zusammenarbeit klären.** Will der Nutzer unterwegs Rückmeldung geben oder erst am Ende schauen?
- **Am Ende (Standard, wenn nichts gesagt wird):** Bei offenen Fragen selbst entscheiden und die Entscheidung notieren.
- **Unterwegs:** Nach der Rohfassung und nach jedem größeren Abschnitt anhalten.

In beiden Fällen vorher fragen, bevor etwas gelöscht, versendet, veröffentlicht oder gekauft wird.

Fasse das Ergebnis als Steckbrief zusammen:

```markdown
**Idee:** [ein bis zwei Sätze]
**Messlatte:** [drei bis fünf prüfbare Punkte]
**Referenzen:** [Dateien, Links, Vorbilder oder "keine"]
**Zusammenarbeit:** [unterwegs oder am Ende]
**Annahmen:** [was selbst entschieden wurde]
```

Hat der Nutzer die Angaben selbst gemacht, leg danach direkt los. Hast du Wesentliches ergänzt, lass den Steckbrief kurz bestätigen.

### Start-Prompt (nur auf Wunsch)

Gib einen kopierbaren Codeblock aus:

```markdown
[Idee in ein bis zwei Sätzen]

Ich achte besonders auf: [Messlatte]
Referenzen: [Liste, mit Hinweis, welche Dateien hochzuladen sind]

Nimm dir Zeit. [Am Ende: "Wenn eine Frage aufkommt, entscheide nach bestem Ermessen und markiere sie, damit ich sie am Ende prüfen kann." / Unterwegs: "Zeig mir zuerst eine Rohfassung und warte auf meine Rückmeldung."]

Mach zuerst eine Rohfassung. Sieh sie dir genau an, vergleiche sie mit der Messlatte und den Referenzen, behebe, was nicht stimmt, und sieh erneut hin. Sag mir zum Schluss, was sich noch unfertig anfühlt und was du nicht prüfen konntest.
```

## Schritt 4: Bauen und dabei prüfen

1. Erstelle zuerst eine grobe, aber vollständige Rohfassung. So fallen Strukturfehler auf, solange sie billig zu beheben sind.
2. Sieh dir das tatsächliche Ergebnis an, nicht deine Erinnerung daran: Seiten als Bild rendern, Code ausführen, Zahlen nachrechnen, Quellen öffnen, Text neu lesen.
3. Gehe die Messlatte Punkt für Punkt durch und vergleiche mit den Referenzen.
4. Behebe die größten Abweichungen und sieh nach jeder Änderung erneut hin, weil Korrekturen oft neue Fehler erzeugen.
5. Höre auf, wenn alle Punkte erfüllt sind oder eine Runde nichts Wesentliches mehr verbessert.

Führe nebenbei eine kurze Liste der selbst getroffenen Entscheidungen. Sie wird in Schritt 6 gebraucht. Halte Zwischenmeldungen knapp.

## Schritt 5: Zweitmeinung

Claude urteilt über eigene Entwürfe oft zu milde. Eine unbelastete Instanz ohne den bisherigen Verlauf sieht mehr.

- **Subagenten verfügbar:** Starte einen und gib ihm nur Auftrag, Messlatte und Ergebnis, nicht deine Begründungen.
- **Sonst:** Gib diesen Prompt als Codeblock aus und bitte den Nutzer, ihn in einem neuen Chat zusammen mit dem Ergebnis zu verwenden und die Antwort zurückzubringen:

```markdown
Hier ist, was ich wollte, und was ich bekommen habe. Was braucht am dringendsten Arbeit?

Auftrag: [Idee]
Messlatte: [Punkte]
Ergebnis: [Dateiname zum Hochladen oder Text]

Nenne die drei bis fünf wichtigsten Schwächen nach Gewicht, jeweils mit konkreter Stelle und Verbesserungsvorschlag. Kein Lob.
```

Eine Prüfung im selben Chat ist kein Ersatz. Gib sie nicht als Zweitmeinung aus. Will der Nutzer den Schritt überspringen, ist das in Ordnung, vermerke es in der Übergabe.

Bewerte die Rückmeldung, statt sie blind umzusetzen: Setze um, was der Messlatte dient, und begründe kurz, was du ablehnst.

## Schritt 6: Letzter Blick durch den Nutzer

Der Nutzer nimmt ab, nicht Claude. Zeig ihm, wo sich das Hinsehen lohnt:

```markdown
**Zuerst ansehen:** [ein bis drei konkrete Stellen, mit Grund]
**Noch unfertig:** [was sich holprig anfühlt]
**Nicht geprüft:** [was du nicht prüfen konntest und warum]
**Selbst entschieden:** [Entscheidungen, die der Nutzer kippen könnte]
```

Sei hier konkret und ehrlich. Eine Übergabe ohne offene Punkte ist nur glaubwürdig, wenn wirklich alles geprüft wurde. Behaupte nie eine Prüfung, die nicht stattgefunden hat.
