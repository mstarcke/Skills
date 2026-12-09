---
name: "colorbook-create"
description: "Erstellt ein Malbuch (Coloring Book) fuer Amazon KDP: fragt zuerst Zielgruppe und Thema, dann Motivplanung, Bild-KI-Prompts, Line-Art-Pruefung, Innenteil-PDF, Cover und Upload. Nutzen bei Malbuch, Ausmalbuch, Coloring Book oder Colorbook."
---

# Colorbook Create (Malbuch bis KDP-Veröffentlichung)

Wiederholbarer Prozess für ein Malbuch im Self-Publishing auf Amazon KDP. Aufbau und Grundregeln folgen dem Skill `buch-projekt-workflow`; ist er verfügbar, gelten seine Phasen 5–6 (KDP-Details, Kategorien, Pseudonym, KI-Angabe, Launch, Rezensionen) zusätzlich. Hier steht nur, was beim Malbuch anders ist. Steig in der Phase ein, die zur Anfrage passt (z. B. direkt Phase 4, wenn die Bilder schon fertig sind), und arbeite von dort der Reihe nach weiter. Ergebnisse, auf denen spätere Phasen aufbauen (Positionierung, Motivliste, Bildauswahl), mit dem Nutzer bestätigen; führe eine kurze Liste offener Punkte.

Malbücher werden nicht gelesen, sondern benutzt. Fast alle schlechten Rezensionen der Referenzbücher drehen sich um das Erlebnis beim Ausmalen (Papier, Durchbluten, Bindung, Linien, zu wenig Motive für den Preis), kaum um die Motive selbst. Deshalb liegt der Schwerpunkt dieses Skills auf Druck- und Nutzungsqualität, nicht nur auf hübschen Bildern. Die gesammelten Kritikpunkte stehen in Anhang A; lies ihn vor Phase 2.

## Schritt 0: Startfragen

Zielgruppe und Thema bestimmen Format, Linienstärke und Motivanzahl. Fehlt eines davon, frage zuerst mit dem AskUserQuestion-Tool (falls nicht verfügbar: im Chat), alle offenen in einem Aufruf. Was der Nutzer schon genannt hat, nicht erneut fragen:

1. **Zielgruppe** – Optionen:
   - Teens & Erwachsene, „Bold & Easy / Cozy“ (wie die Referenzbücher)
   - Kinder 3–6 Jahre
   - Kinder 6–10 Jahre
   - Erwachsene detailliert (feine Linien, Muster) / Senioren Large Print über „Other“
2. **Thema** – Optionen als Denkanstoß, Freitext über „Other“ erwünscht:
   - Cozy Alltag mit süßen Tieren (Café, Lesen, Backen)
   - Saison/Feiertag (Herbst, Halloween, Weihnachten, Ostern)
   - Tiere/Natur (Ozean, Wald, Garten)
   - Eigene Idee

Danach, falls noch offen, kurz klären: Sprache/Marktplatz (Referenzbücher sind englisch, verkauft auf amazon.de/.com), Zeitpunkt (Saisonthema → rückwärts planen, siehe Phase 1) und womit die Bilder entstehen (eigene Zeichnungen, Illustrator, Bild-KI wie Midjourney/Ideogram/ChatGPT). Die Antworten bestimmen Format, Linienstärke und Motivanzahl über das Zielgruppen-Profil unten.

## Zielgruppen-Profile

Die Referenzbücher gehören zum Profil A. Die anderen Profile sind Ableitungen aus allgemeinen Gestaltungsregeln für die jeweilige Altersgruppe, nicht aus den Referenzbüchern; im Kaufbeweis (Phase 1) mit 2–3 aktuellen Bestsellern der Zielgruppe gegenprüfen.

| | A: Teens & Erw. Bold & Easy | B: Kinder 3–6 | C: Kinder 6–10 | D: Erw. detailliert | E: Senioren Large Print |
|---|---|---|---|---|---|
| Format | 8,5 × 8,5 in (21,59 cm) | 8,5 × 11 in | 8,5 × 11 in | 8,5 × 11 in | 8,5 × 11 in |
| Motive | 40–50 | 40–50 | 40–50 | 30–40 | 40–50 |
| Linie (bei Druckgröße) | ca. 1,5–2,5 mm, gleichmäßig | 3–4 mm | 2–3 mm | 0,5–1 mm | 3+ mm |
| Kleinste Fläche | ca. Fingernagel (≥ 5 mm) | ≥ 15 mm | ≥ 8 mm | frei | ≥ 15 mm |
| Bildaufbau | Figur(en) in Szene mit Hintergrund-Details | 1 Motiv, kaum Hintergrund | Figur + einfache Szene | Muster, Mandalas, Szenen | 1 Motiv, große Flächen |
| Typische Kritik | Papier, zu wenig Motive | „zu detailliert für mein Kind“ | „zu einfach / zu schwer“ | „Flächen zu klein“ | „Linien zu dünn“ |

## Referenzbücher (Stand Nov. 2026, aus Nutzer-Screenshots und Händlerseiten)

| Buch | Abmessungen | Seiten | Motive | Bewertungen | Preis |
|---|---|---|---|---|---|
| Cozy Days (Coco Wyo, Penguin, 11/2025) | 20,1 × 1 × 20,3 cm | 96 | 45, einseitig | 4,8★ / 1.657, Bestseller Nr. 1 | 7,18 € (UVP 13,99 €) |
| Fuzzy Hygge (Vivi Tinta) | 21,59 × 0,51 × 21,59 cm | 88 | ca. 40 + Testseite | 4,7★ / 7.933, Rang 474 Bücher | – |
| Spooky Cozy (Amelia Green, 10/2024) | 8,5 × 8,5 in | 98 | 45, einseitig | 4,5★ / 1.429 | 11,89 € |
| Cozy Friends (Coco Wyo) | ca. 8 × 8 in | – | 40 | 405 | 9,39 € |
| Fluffy Hygge (Didi Plums) / Cozy Hygge (Amelia Green) | – | – | – | 190 / 33 | je 11,89 € |
| Fuzzy Hygge Christmas Vibes / Fuzzy Friends (Vivi Tinta) | – | – | – | 1.884 / 2.063 | 10,59 € / 8,37 € |

**Abgeleiteter Standard (Profil A):** 8,5 × 8,5 in quadratisch (KDP-Standardformat; die 8 × 8 in von Coco Wyo sind ein Verlagsformat, das KDP nicht anbietet), Schwarz-Weiß-Innenteil, weißes Papier, 40–50 Motive einseitig, insgesamt 88–110 Seiten, glänzendes Cover. Gemeinsame Muster der Bestseller: wiederkehrende Figuren-Gang (z. B. 4–5 Tierfreunde), Alltagsszenen „Tiere tun Menschendinge“, Serienbildung (gleiche Marke, wechselnde Themen/Saisons), Altersangabe „ab 12“, Kategorie „Malbücher für Erwachsene“.

**Seitenzahl bewusst ≤ 110 halten:** Bei KDP kosten Schwarz-Weiß-Taschenbücher mit 24–110 Seiten nur die Fixkosten (amazon.com, Large Trim: 2,84 USD pro Buch, Stand KDP-Hilfe). Darüber kommt pro Seite etwas dazu. 45 Motive einseitig plus Vorspann ergibt ca. 96–100 Seiten und passt genau in diese Spanne.

## Grundregeln (gelten in allen Phasen)

1. **Nutzer-Dateien sind Master.** Vor jeder Änderung klären, welcher Motiv-Ordner und welche Version gilt. Neue Version pro Bauschritt (`interior_v01.pdf`, `v02` …), nie still überschreiben.
2. **Nichts behaupten, was nicht geprüft ist.** KDP-Preise, Druckkosten und Regeln ändern sich: im KDP-Rechner bzw. in der KDP-Hilfe gegenprüfen und das Datum nennen. Amazon-Ränge kann Claude nicht live abfragen; der Nutzer prüft sie.
3. **Nicht kopieren.** Bestseller sind Muster für Format und Aufbau, nie für Figuren, Stil-Details, Titel oder Cover. Keine fremden Marken- oder Autorennamen (Coco Wyo, Bobbie Goods, Vivi Tinta …) in Titel, Untertitel, Keywords oder Bild-Prompts; das verstößt gegen KDP-Regeln und kann Markenrecht verletzen. Auch Prompts nicht „im Stil von <Künstler>“ formulieren.
4. **Datenschutz.** Keine personenbezogenen Daten in Dateien oder Prompts an externe Dienste.
5. **Kein Rechtsrat.** Bei Urheberrecht an KI-Bildern, Marken und Steuern auf Fachperson verweisen.

## Phase 1: Positionierung und Kaufbeweis

1. **Zielgruppe und Thema** aus Schritt 0 übernehmen und in einem Satz schärfen: Zahl + Leser + Ergebnis, z. B. „45 gemütliche Herbstszenen mit süßen Tieren für Teens und Erwachsene – einfach auszumalen, zum Entspannen“. Käufer sollen in 2 Sekunden sehen, ob das Buch für sie ist.
2. **Kaufbeweis** (Nutzer prüft auf Amazon): 5–10 Bücher zum Thema suchen, Bestseller-Rang notieren. Faustregeln aus `buch-projekt-workflow`: unter 100.000 verkauft sich; mehrere Bücher bei 20.000–100.000 = gesunde Nachfrage; fast alle über 500.000 = Warnzeichen. Bei Saisonthemen Ränge zur Saison prüfen. Malbuch-Spezifisch: Ist das Thema schon von großen Serien (Coco Wyo, Vivi Tinta, Amelia Green) besetzt, braucht es einen klaren Unterschied (Untersegment, Figurenwelt, Zielgruppe, Sprache).
3. **Rezensions-Lücke**: Die Grundliste in Anhang A gilt immer. Zusätzlich den Nutzer bitten, von 2–3 direkten Konkurrenten die 1–3-Sterne-Rezensionen als Screenshot oder Text zu liefern (Amazon-Rezensionsseiten lassen sich nicht zuverlässig automatisch abrufen). Neue Punkte in die Datei `rezensionen_<thema>.md` im Projektordner übernehmen, jeweils mit Gegenmaßnahme.
4. **Wirtschaftlichkeit** früh rechnen (Phase 5, Preis) – die Zielmarge aus `buch-projekt-workflow` (ca. 5 USD netto pro Taschenbuch) ist bei Malbüchern nur mit höherem Preis erreichbar. Konflikt offen mit dem Nutzer besprechen.
5. **Saisonthema:** rückwärts planen. Für Halloween spätestens Mitte September, für Weihnachten spätestens Mitte November live (KDP-Prüfung bis 72 h, plus Probedruck-Puffer). Sonst auf die nächste Saison verschieben.
6. Entscheidung dokumentieren in `projekt.md`: Zielgruppe, Profil, Thema, Versprechen-Satz, Sprache, Marktplätze, Format, Motivanzahl, Bildquelle, Zeitplan.

## Phase 2: Motivplanung und Figurenwelt

1. **Figurenwelt festlegen** (Profil A und C besonders wichtig): 3–5 wiederkehrende Figuren mit Name, Tierart, festen Erkennungsmerkmalen (Schal, Ohrenform, Accessoire). Wiedererkennbare Figuren sind ein Hauptgrund, warum Käufer die nächste Serie kaufen; inkonsistente Figuren wirken nach KI und billig.
2. **Motivliste** als Tabelle `motivliste.md`: Nr., Szene (eine Zeile), Figuren, Hintergrund-Elemente, Schwierigkeit (leicht/mittel), Saison-Bezug. Abwechslung prüfen: Innen/außen, Tageszeiten, Aktivitäten, nie zwei fast gleiche Szenen (Duplikate sind ein konkreter Kritikpunkt). Ca. 10 % mehr Motive planen als gebraucht, damit schwache aussortiert werden können.
3. Liste mit dem Nutzer abstimmen, bevor Bilder entstehen.

## Phase 3: Bilder erstellen

Claude zeichnet keine druckfertige Line-Art selbst. Bilder entstehen durch den Nutzer, einen Illustrator oder eine Bild-KI. Claude liefert die Prompts und prüft das Ergebnis.

**Bild-KI-Prompts** (ein Prompt pro Motiv, als `prompts.md`): festes Grundgerüst plus Szene. Grundgerüst für Profil A, auf Englisch, weil die gängigen Tools damit besser arbeiten:

> black and white coloring book page, clean bold uniform outlines, thick lines, no shading, no gray, no hatching, no filled black areas, pure white background, large simple shapes, cute kawaii style, square composition, full scene with simple background, [SZENE], [FIGUREN mit Merkmalen]

Für andere Profile Linienstärke und Detailgrad anpassen (Kinder 3–6: „very thick lines, single large subject, no background“; Detailliert: „fine intricate line art“). Keine Künstler- oder Markennamen. Text im Bild vermeiden (KI erzeugt Kauderwelsch auf Schildern/Büchern).

**Rechte und KI:** Nutzungsbedingungen des Tools zur kommerziellen Nutzung prüfen. Rein KI-generierte Bilder sind je nach Rechtsordnung nicht urheberrechtlich geschützt, also auch für Nachahmer frei – mit dem Nutzer besprechen. KI-Nutzung bei KDP wahrheitsgemäß angeben.

**Line-Art-Prüfung je Bild** (mit `prep_lineart.py` aus Anhang B vorbereiten, dann sichtprüfen – Read zeigt Bilder an):
- Auflösung: mindestens 300 DPI bei Druckgröße (8,5 in ≈ 2.550 px Kantenlänge). Kleinere Bilder nicht einfach hochskalieren, sonst werden Linien unscharf.
- Reines Schwarz-Weiß, keine Grauflächen, keine Schraffur, keine großen schwarzen Flächen (fressen Farbe, wirken beim Ausmalen störend).
- Geschlossene Linien, keine Lücken; gleichmäßige Linienstärke passend zum Profil; keine Flächen kleiner als die Profil-Grenze.
- KI-Fehler: falsche Pfotenzahl, verschmolzene Gegenstände, Kauderwelsch-Text, inkonsistente Figurenmerkmale.
- Nichts Wichtiges im Sicherheitsrand oder Bund (siehe Phase 4).
- Duplikate: das Skript meldet nahezu identische Bilder.

Ergebnis als Liste: Bild, Status (ok / nacharbeiten / verwerfen), Grund. Erst weiter, wenn genug Motive „ok“ sind.

## Phase 4: Innenteil und Cover bauen

**Innenteil** mit `build_interior.py` aus Anhang B (Aufruf und Optionen im Skript-Kopf). Standard-Aufbau für Profil A:

1. Titelseite
2. Copyright-Seite (Rechte, Pseudonym/Verlag, KI-Hinweis falls gewollt, Hinweis „Bitte ein Blatt Papier oder Karton unterlegen“)
3. „This book belongs to …“-Seite (Geschenk-Anlass, wird in Rezensionen gelobt)
4. Farbtestseite (Felder zum Ausprobieren von Stiften; Fuzzy Hygge macht das, beugt Durchblut-Frust vor)
5. Motive einseitig: jedes Motiv auf einer rechten Seite, Rückseite leer oder mit dezentem dunklem Muster („bleed-through blocker“, damit durchschlagende Farbe nicht das nächste Motiv ruiniert). Option mit dem Nutzer entscheiden.
6. Schluss: Danke-Seite mit Bitte um ehrliche Rezension und Hinweis auf die Serie, optional 1–2 Bonusmotive.

Technische Regeln:
- Seitenformat mit Beschnitt (Bleed) bauen, wenn Muster oder Motive bis an den Rand gehen: 8,625 × 8,75 in für 8,5 × 8,5 in. Ohne randlose Elemente geht es ohne Bleed.
- **Bundsteg großzügig:** KDP-Minimum innen sind 0,375 in (bis 150 Seiten); für Malbücher mindestens 0,5–0,6 in innen, weil Klebebindung nicht flach liegt und Motive am Bund schwer auszumalen sind (häufiger Kritikpunkt). Außen mindestens 0,375 in.
- Gerade Gesamtseitenzahl, alle Schriften eingebettet, Bilder 300 DPI, reines Schwarz.
- KDP-Papier ist 74–90 g/m² – dünner als die 120–160 g/m², die Marker-Nutzer erwarten. Das lässt sich bei KDP nicht ändern; deshalb einseitiger Druck, Blocker-Rückseite, Testseite, ehrlicher Hinweis in der Beschreibung.

**Cover:**
- Muster der Bestseller: großer, runder, fetter Titel; kurzer Untertitel mit Leser und Nutzen; farbig ausgemalte Szene mit der Figuren-Gang; warme, zur Saison passende Palette; Autor-/Markenname oben klein. In Thumbnail-Größe auf Lesbarkeit prüfen.
- Rückseite: 3–4 farbig ausgemalte Beispielmotive aus dem Buch (zeigt, was drin ist) und eine Zeile Nutzen.
- Technisch: KDP Cover Calculator mit realer Seitenzahl. Rückenbreite weißes Papier ≈ Seitenzahl × 0,002252 in (96 Seiten ≈ 0,216 in). Unter 79 Seiten kein Rückentext. Cover als PDF, 300 DPI, Barcode-Fläche frei.

**Ordner pro Release** (z. B. `release_v1/`): `interior_KDP.pdf`, `cover_KDP.pdf`, `beschreibung.md`, `kdp-angaben.md`, `LIESMICH.md`. Nutzer bitten, den Ordner lokal zu sichern.

## Phase 5: KDP-Veröffentlichung (Malbuch-Abweichungen)

Allgemeine Schritte wie in `buch-projekt-workflow` Phase 5. Speziell für Malbücher:

- **Nur Taschenbuch.** Kein E-Book (Malbuch im Kindle ergibt keinen Sinn und erzeugt 1-Stern-Rezensionen). Hardcover optional später.
- **Titel/Untertitel:** Muster „<Markentitel>: <Zielgruppe> Coloring Book featuring <Inhalt> for Relaxation“. Keine fremden Marken, keine irreführenden Seitenangaben.
- **Beschreibung (Pflichtpunkte, um Rezensions-Ärger vorzubeugen):** Anzahl der Motive klar nennen und erklären, dass die Seitenzahl wegen einseitigen Drucks höher ist; Format nennen („8.5 x 8.5 inches“); Papier ehrlich („single-sided, place a sheet behind when using markers“); Zielgruppe und Schwierigkeitsgrad („bold and easy – not intricate“). Ton warm und einladend, keine Heilversprechen (kein „reduziert Angst nachweislich“).
- **Kategorien/Lesealter:** z. B. Malbücher für Erwachsene, Hobbys & Spiele für junge Erwachsene, Wellness & Entspannung; Lesealter passend zur Zielgruppe (Referenzbücher: ab 12).
- **KI-Angabe:** ehrlich ausfüllen (Bilder mit KI erzeugt → angeben, Bearbeitungsgrad nach Realität).
- **Preis:** Druckkosten amazon.com für 24–110 Seiten, Schwarz-Weiß, Large Trim: 2,84 USD fix (KDP-Hilfe, im Rechner prüfen). Tantieme 60 % des Listenpreises minus Druckkosten; unter 9,99 USD gilt auf manchen Marktplätzen nur 50 % – im KDP-Rechner prüfen. Beispiele bei 60 %: 9,99 USD → ca. 3,15 USD; 12,99 USD → ca. 4,95 USD. Indie-Referenzbücher liegen bei 11,89 €, Verlagsbücher (Coco Wyo/Penguin) werden auf 7–10 € rabattiert, damit kann ein KDP-Buch nicht mithalten. Empfehlung abwägen, Entscheidung beim Nutzer.
- **Probedruck vor Freigabe dringend empfehlen:** Linienqualität, Bund, Durchbluten mit echten Stiften testen.

## Phase 6: Launch und Serie

- Launch wie in `buch-projekt-workflow` Phase 6 (nur ehrliche Rezensionen, keine Gegenleistung).
- Malbuch-Kanäle: Fotos/Videos von ausgemalten Seiten (TikTok, Instagram, Pinterest) sind der Hauptmotor der Bestseller; 2–3 kostenlose Probeseiten als PDF für die Community.
- **Serie planen:** Gleiche Figuren, gleiche Marke, wechselnde Themen/Saisons. Alle Referenz-Autoren verkaufen über Serien.
- Nach 4–8 Wochen Rezensionen auswerten und Learnings in Anhang A zurückführen.

## Abschluss jeder Sitzung

Kurze Liste: erledigt, offen, nächster Schritt, aktueller Motiv-Ordner und Release-Version.

## Anhang A: Rezensions-Learnings (Kritik an den Referenzbüchern)

Gesammelt im November 2026 aus öffentlich zugänglichen Rezensionen und Berichten zu den Referenzbüchern (Coco Wyo Cozy Days/Cozy Friends/Cozy Cuties/Cozy Corner, Vivi Tinta Fuzzy Hygge, Amelia Green Spooky Cozy, Coco Wyo Spooky Cutie) und zum Bold-&-Easy-Segment insgesamt. Amazon-Rezensionsseiten selbst ließen sich nicht direkt abrufen; Quellen waren Händler-Spiegel von Amazon-Rezensionen (desertcart), Target, Bewertungsanalysen (Kimola), Book Riot und Community-Seiten. Häufigkeiten sind daher nicht belegt, nur die Themen.

Die Bücher haben 4,5–4,8 Sterne: Motive und Stil überzeugen. Die Kritik betrifft fast immer das Nutzungserlebnis. Genau dort kann ein neues Buch besser sein.

| # | Kritikpunkt (Quelle) | Gegenmaßnahme im eigenen Buch |
|---|---|---|
| 1 | Papier zu dünn, Marker bluten durch (mehrere Coco-Wyo-Ausgaben, Spooky Cutie, allgemein Segment) | Einseitiger Druck; Rückseiten mit dunklem „Blocker“-Muster oder leer; Farbtestseite; Hinweis „Blatt unterlegen“ im Buch und in der Beschreibung. KDP-Papier (74–90 g/m²) ist nicht änderbar – also ehrlich kommunizieren statt „premium paper“ versprechen. |
| 2 | „Durstiges“ Papier: Alkoholmarker wirken fleckig, körnig, verlaufen nicht (Penguin-Neuauflage Cozy Corner/Cozy Cuties) | In der Beschreibung empfohlene Stifte nennen (Buntstifte, Gelstifte, wasserbasierte Marker); Probedruck mit Alkoholmarkern testen und Ergebnis ehrlich angeben. |
| 3 | Papierqualität wechselt zwischen Auflagen | Nach jeder Neuauflage/Änderung Probedruck bestellen; Rezensionen nach Launch beobachten. |
| 4 | Acrylstifte drücken durch | Hinweis auf geeignete Stifte (siehe 2). |
| 5 | Zu wenig Motive für die Seitenzahl, Seiten doppelt (Etsy-/Digitalversion Fuzzy Friends: Motive dupliziert) | Motivanzahl klar in Titel/Beschreibung; Duplikat-Prüfung per Skript; keine zwei fast gleichen Szenen. |
| 6 | Buch kleiner als erwartet / Formatwechsel (Coco Wyo wechselte von 8,5 × 11 auf quadratisch) | Format in cm und Zoll in der Beschreibung; Größenvergleich-Foto in den Produktbildern. |
| 7 | Lieferschäden, geknickte Ecken (Spooky Cutie) | Nicht beeinflussbar bei KDP-Druck; glänzendes Cover wählen, Rückmeldungen beobachten. |
| 8 | Unscharfe oder pixelige Linien, „wie vom Bildschirm fotokopiert“ (Berichte zu Fälschungen/Billigkopien von Cozy Days) | Bilder mit ≥ 300 DPI bei Druckgröße, reines Schwarz, keine hochskalierten Bilder; Probedruck. |
| 9 | KI-Verdacht und Misstrauen gegenüber anonymen Marken (Book Riot zu Coco Wyo; Community-Listen „Non-AI coloring books“) | KI-Nutzung bei KDP ehrlich angeben; Figuren konsistent halten; KI-Fehler (Pfoten, Kauderwelsch-Text) konsequent aussortieren. Wenn ohne KI gezeichnet: das ist ein Verkaufsargument. |
| 10 | Wiederholung im Segment: gleiche Themen, gleiche „Tiere tun Menschendinge“-Bilder, Nachahmung von Covern (Book Riot) | Eigene Figurenwelt und klarer Themen-Dreh; Cover nicht nachbauen; Motivliste auf Abwechslung prüfen. |
| 11 | Zu einfach für erfahrene Ausmaler bzw. zu detailliert für Kinder (allgemein Segment) | Zielgruppe und Schwierigkeitsgrad klar benennen („bold and easy“, Altersangabe); Profil-Grenzen für Linien und Flächen einhalten. |
| 12 | Motive zu nah am Bund, schwer auszumalen (allgemeiner Kritikpunkt bei klebegebundenen Malbüchern) | Innenrand mindestens 0,5–0,6 in; nichts Wichtiges am Bund. |

### Pflege

Neue Rezensionen der eigenen und der Konkurrenzbücher hier ergänzen: Kritikpunkt wörtlich kurz, Buch, Gegenmaßnahme. Punkte, die im eigenen Buch gelöst sind, in der Beschreibung aktiv ansprechen.

## Anhang B: Hilfsskripte

Vor der ersten Nutzung beide Skripte unverändert als Dateien ins Arbeitsverzeichnis schreiben (Python 3 mit Pillow, numpy, reportlab; fehlende Pakete installieren). Getestet: 46 Testbilder → 100-seitiges PDF, Schrift eingebettet, Duplikat-, DPI- und Schwarzflächen-Erkennung greifen.

### prep_lineart.py

```python
#!/usr/bin/env python3
"""Prueft und bereinigt Malbuch-Line-Art fuer den KDP-Druck.

Aufruf:
  python prep_lineart.py <eingabe_ordner> <ausgabe_ordner> [--size 7.5] [--threshold 160]

--size     Kantenlaenge des Druckbereichs fuer das Motiv in Zoll (Seitenbreite minus Raender).
           Fuer 8.5x8.5 in mit 0.6 innen / 0.375 aussen ca. 7.5. Standard: 7.5
--threshold Grauwert (0-255), unter dem ein Pixel schwarz wird. Standard: 160

Ergebnis:
  - Bereinigte PNGs (reines Schwarz/Weiss, 1 Bit) im Ausgabeordner, gleicher Dateiname
  - bericht.md mit Status je Bild: Aufloesung (DPI bei Druckgroesse), Grauanteil vorher,
    Schwarzanteil, grosse schwarze Flaechen, Duplikat-Verdacht
Die Sichtpruefung (KI-Fehler, Linienluecken, kleine Flaechen) ersetzt das Skript nicht.
"""
import argparse
import sys
from pathlib import Path

import numpy as np
from PIL import Image

EXT = {".png", ".jpg", ".jpeg", ".webp", ".tif", ".tiff"}


def ahash(img, n=16):
    small = img.convert("L").resize((n, n), Image.LANCZOS)
    a = np.asarray(small, dtype=np.float32)
    return (a > a.mean()).flatten()


def large_black_blobs(bw, block=40, fill=0.9):
    """Anteil von Bloecken, die fast komplett schwarz sind (grosse Fuellflaechen)."""
    h, w = bw.shape
    hits = total = 0
    for y in range(0, h - block, block):
        for x in range(0, w - block, block):
            total += 1
            if bw[y:y + block, x:x + block].mean() > fill:
                hits += 1
    return hits / max(total, 1)


def main():
    p = argparse.ArgumentParser()
    p.add_argument("src")
    p.add_argument("dst")
    p.add_argument("--size", type=float, default=7.5)
    p.add_argument("--threshold", type=int, default=160)
    a = p.parse_args()

    src, dst = Path(a.src), Path(a.dst)
    dst.mkdir(parents=True, exist_ok=True)
    files = sorted(f for f in src.iterdir() if f.suffix.lower() in EXT)
    if not files:
        sys.exit(f"Keine Bilder in {src}")

    rows, hashes = [], []
    for f in files:
        img = Image.open(f)
        if img.mode in ("RGBA", "LA"):
            bg = Image.new("RGB", img.size, "white")
            bg.paste(img, mask=img.split()[-1])
            img = bg
        gray = np.asarray(img.convert("L"))
        dpi = min(img.size) / a.size
        gray_share = float(((gray > 40) & (gray < 215)).mean())
        bw = gray < a.threshold
        black_share = float(bw.mean())
        blobs = large_black_blobs(bw)
        Image.fromarray(np.where(bw, 0, 255).astype(np.uint8)).convert("1").save(
            dst / (f.stem + ".png"), dpi=(round(dpi), round(dpi)))
        h = ahash(img)
        dup = [files[i].name for i, hh in enumerate(hashes) if (h != hh).mean() < 0.06]
        hashes.append(h)

        issues = []
        if dpi < 300:
            issues.append(f"nur {dpi:.0f} DPI (<300)")
        if gray_share > 0.08:
            issues.append(f"viel Grau/Schattierung ({gray_share:.0%})")
        if black_share > 0.30:
            issues.append(f"sehr viel Schwarz ({black_share:.0%})")
        if blobs > 0.02:
            issues.append(f"grosse schwarze Flaechen ({blobs:.1%} der Bloecke)")
        if dup:
            issues.append("Duplikat-Verdacht zu " + ", ".join(dup))
        status = "ok" if not issues else "pruefen"
        rows.append((f.name, f"{img.size[0]}x{img.size[1]}", f"{dpi:.0f}", status, "; ".join(issues) or "-"))

    lines = ["# Line-Art-Bericht", "", f"Druckgroesse Motiv: {a.size} in, Schwelle: {a.threshold}", "",
             "| Datei | Pixel | DPI | Status | Hinweise |", "|---|---|---|---|---|"]
    lines += ["| " + " | ".join(r) + " |" for r in rows]
    ok = sum(r[3] == "ok" for r in rows)
    lines += ["", f"{ok} von {len(rows)} ohne automatische Auffaelligkeit. Sichtpruefung trotzdem fuer alle Bilder."]
    (dst / "bericht.md").write_text("\n".join(lines), encoding="utf-8")
    print("\n".join(lines))


if __name__ == "__main__":
    main()
```

### build_interior.py

```python
#!/usr/bin/env python3
"""Baut den KDP-Innenteil (PDF) eines Malbuchs: einseitige Motive, Vorspann, Schluss.

Aufruf (Beispiel Profil A, 8.5x8.5 in):
  python build_interior.py <motiv_ordner> interior_v01.pdf \
      --title "Cozy Forest Friends" --author "Name/Pseudonym" --year 2027 \
      --trim 8.5x8.5 --bleed --backs dots --lang en

Optionen:
  --trim WxH        Endformat in Zoll (8.5x8.5, 8.5x11 ...). Standard 8.5x8.5
  --bleed           Mit Beschnitt bauen (+0.125 in aussen, +0.125 oben/unten). Noetig bei --backs black
  --inner / --outer Innen- (Bund) und Aussenrand in Zoll. Standard 0.6 / 0.375
  --backs           Rueckseiten der Motive: blank | dots (dezentes Punktmuster) | black (voll schwarz, nur mit --bleed)
  --lang            en | de (Texte der Vorspannseiten)
  --font            TTF-Schrift zum Einbetten (Standard DejaVu Sans Bold)
  --no-testpage     Farbtestseite weglassen

Seitenfolge: Titel | Copyright | "This book belongs to" | (Rueckseite) | Farbtest | (Rueckseite)
             | je Motiv: rechte Seite Motiv, linke Seite Rueckseite | Danke-Seite | leere Schlussseite.
Motive werden alphabetisch sortiert (Dateinamen 01_, 02_ ... verwenden).
Alle Schriften werden eingebettet (KDP-Pflicht). Ausgabe: PDF + Zusammenfassung auf stdout.
"""
import argparse
import sys
from pathlib import Path

from PIL import Image
from reportlab.lib.colors import black, Color
from reportlab.lib.units import inch
from reportlab.pdfbase import pdfmetrics
from reportlab.pdfbase.ttfonts import TTFont
from reportlab.pdfgen import canvas

EXT = {".png", ".jpg", ".jpeg", ".webp", ".tif", ".tiff"}
TEXT = {
    "en": {"belongs": "This book belongs to", "test": "Color test page",
           "testsub": "Try your pens, pencils and markers here first.",
           "thanks": "Thank you for coloring with us!",
           "thanks2": "If you enjoyed this book, an honest review on Amazon helps us a lot.",
           "copy": "All rights reserved. No part of this book may be reproduced without permission.",
           "tip": "Tip: place a sheet of paper or card behind the page when using markers."},
    "de": {"belongs": "Dieses Buch gehört", "test": "Farbtest-Seite",
           "testsub": "Probiere deine Stifte zuerst hier aus.",
           "thanks": "Danke fürs Ausmalen!",
           "thanks2": "Wenn dir das Buch gefällt, hilft uns eine ehrliche Rezension auf Amazon sehr.",
           "copy": "Alle Rechte vorbehalten. Vervielfältigung nur mit Genehmigung.",
           "tip": "Tipp: Bei Markern ein Blatt Papier oder Karton unterlegen."},
}


def main():
    p = argparse.ArgumentParser()
    p.add_argument("images")
    p.add_argument("out")
    p.add_argument("--title", required=True)
    p.add_argument("--author", required=True)
    p.add_argument("--year", default="2027")
    p.add_argument("--trim", default="8.5x8.5")
    p.add_argument("--bleed", action="store_true")
    p.add_argument("--inner", type=float, default=0.6)
    p.add_argument("--outer", type=float, default=0.375)
    p.add_argument("--backs", choices=["blank", "dots", "black"], default="blank")
    p.add_argument("--lang", choices=["en", "de"], default="en")
    p.add_argument("--font", default="/usr/share/fonts/truetype/dejavu/DejaVuSans-Bold.ttf")
    p.add_argument("--no-testpage", action="store_true")
    a = p.parse_args()

    if a.backs == "black" and not a.bleed:
        sys.exit("--backs black braucht --bleed (sonst weisse Blitzer am Rand).")
    tw, th = (float(x) for x in a.trim.lower().split("x"))
    b = 0.125 if a.bleed else 0.0
    pw, ph = (tw + b) * inch, (th + 2 * b) * inch
    t = TEXT[a.lang]

    pdfmetrics.registerFont(TTFont("F", a.font))
    imgs = sorted(f for f in Path(a.images).iterdir() if f.suffix.lower() in EXT)
    if not imgs:
        sys.exit("Keine Motive gefunden.")

    c = canvas.Canvas(a.out, pagesize=(pw, ph), initialFontName="F", initialFontSize=10)
    c.setTitle(a.title)
    c.setAuthor(a.author)
    state = {"n": 0}
    warnings = []

    def box(recto):
        """Sicherer Inhaltsbereich (x, y, w, h) in Punkt. recto = rechte Seite, Bund links."""
        x0 = 0 if recto else b  # Trim-Ursprung: Beschnitt liegt nur aussen
        left = a.inner if recto else a.outer
        right = a.outer if recto else a.inner
        x = (x0 + left) * inch
        y = (b + a.outer) * inch
        return x, y, (tw - left - right) * inch, (th - 2 * a.outer) * inch

    def new_page():
        c.showPage()
        state["n"] += 1

    def recto():
        return (state["n"] + 1) % 2 == 1  # Seite 1 ist rechts

    def centered(text, size, y):
        x, _, w, _ = box(recto())
        c.setFont("F", size)
        c.drawCentredString(x + w / 2, y, text)

    def back_page():
        if a.backs == "black":
            c.setFillColor(black)
            c.rect(0, 0, pw, ph, stroke=0, fill=1)
        elif a.backs == "dots":
            x, y, w, h = box(False)
            c.setFillColor(Color(0, 0, 0, alpha=1))
            step = 0.25 * inch
            yy = y
            while yy < y + h:
                xx = x
                while xx < x + w:
                    c.circle(xx, yy, 0.6, stroke=0, fill=1)
                    xx += step
                yy += step
        new_page()

    # 1 Titel (rechts)
    _, y, _, h = box(True)
    centered(a.title, 26, y + h * 0.6)
    centered(a.author, 14, y + h * 0.45)
    new_page()
    # 2 Copyright (links)
    x, y, w, h = box(False)
    c.setFont("F", 8)
    for i, line in enumerate([f"{a.title}", f"© {a.year} {a.author}", t["copy"], t["tip"]]):
        c.drawString(x, y + 60 - i * 12, line)
    new_page()
    # 3 Gehoert (rechts)
    x, y, w, h = box(True)
    centered(t["belongs"], 20, y + h * 0.6)
    c.setLineWidth(1.5)
    c.line(x + w * 0.15, y + h * 0.45, x + w * 0.85, y + h * 0.45)
    new_page()
    back_page()  # 4
    # 5 Farbtest (rechts) + 6 Rueckseite
    if not a.no_testpage:
        x, y, w, h = box(True)
        centered(t["test"], 18, y + h - 30)
        centered(t["testsub"], 10, y + h - 50)
        c.setLineWidth(2)
        cols, rows = 5, 6
        cw, rh = w / cols, (h - 90) / rows
        for r in range(rows):
            for k in range(cols):
                c.roundRect(x + k * cw + 6, y + r * rh + 6, cw - 12, rh - 12, 8)
        new_page()
        back_page()

    # Motive: immer rechte Seite, danach Rueckseite
    for f in imgs:
        if not recto():
            back_page()
        x, y, w, h = box(True)
        with Image.open(f) as im:
            iw, ih = im.size
        dpi = min(iw / (w / inch), ih / (h / inch))
        if dpi < 300:
            warnings.append(f"{f.name}: nur {dpi:.0f} DPI bei Druckgroesse")
        s = min(w / iw, h / ih)
        dw, dh = iw * s, ih * s
        c.drawImage(str(f), x + (w - dw) / 2, y + (h - dh) / 2, dw, dh)
        new_page()
        back_page()

    # Danke (rechts) + leere Schlussseite
    if not recto():
        back_page()
    _, y, _, h = box(True)
    centered(t["thanks"], 18, y + h * 0.6)
    centered(t["thanks2"], 9, y + h * 0.52)
    new_page()
    if state["n"] % 2:
        new_page()
    c.save()

    pages = state["n"]
    spine = pages * 0.002252
    print(f"PDF: {a.out}")
    print(f"Seiten: {pages} | Motive: {len(imgs)} | Format {a.trim} in, Bleed: {'ja' if a.bleed else 'nein'}")
    print(f"Rueckenbreite (weisses Papier, Schaetzung): {spine:.3f} in -> im KDP Cover Calculator pruefen")
    if pages > 110:
        print("Hinweis: ueber 110 Seiten -> Druckkosten steigen pro Seite (KDP).")
    if pages < 79:
        print("Hinweis: unter 79 Seiten ist kein Rueckentext erlaubt.")
    for w_ in warnings:
        print("WARNUNG:", w_)


if __name__ == "__main__":
    main()
```