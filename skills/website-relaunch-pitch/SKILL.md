---
name: "website-relaunch-pitch"
description: "Verkauft einen fertigen Website-Relaunch an ein fremdes Unternehmen: Vorher/Nachher-Belege, Demo-Video, Folien (voll und verdeckt), Pitch-Mail, Angebot und Übergabe-Anleitung. Use after website-design-library built a pitch demo."
---

# Website-Relaunch pitchen und übergeben

Voraussetzung: Die neue Website wurde mit `website-design-library` als Pitch-Demo gebaut (Ordner mit HTML, `assets/`, `photos/`). Antworte auf Deutsch, knapp. Alles Material landet am Ende in einem Ordner `Final`. Steig bei dem Schritt ein, den der Nutzer braucht; die Reihenfolge unten gilt, weil spätere Schritte auf früheren aufbauen (Analyse → Belege → Folien → Mail).

## Grundsätze

- **Nie die HTML-Dateien vorab herausgeben.** Demo nur live zeigen (Bildschirmfreigabe/vor Ort) oder als Video/Bild. Dateien erst nach Auftrag/Zahlung.
- **Nur belegbare Kritik.** Jede Aussage über die alte Seite am DOM/Quelltext prüfen, nicht an der Optik (Handschrift-Fonts verfälschen Groß-/Kleinschreibung). Mobil-Tauglichkeit der alten Seite ehrlich testen – ist sie responsiv, das nicht behaupten.
- **Kein Rechtsrat:** bei Datenschutz/Cookies (§ 25 TDDDG), Nutzungsrechten, Umsatzsteuer und Nebentätigkeit (Arbeitsvertrag des Nutzers) auf Prüfung hinweisen.
- **Verdeckt verschicken:** Der Empfänger soll sehen, dass es Probleme gibt, aber sie nicht selbst beheben können.
- **Dateien auf dem Gerät gegenprüfen**, einmal nach dem Übertragen des Final-Ordners (Größe, `pdftotext`, Seitenzahl) – frisch geschriebene Dateien kommen sonst gelegentlich als Vorversion an.
- **Anti-Slop-Regeln** aus `website-design-library` gelten für alle Unterlagen dieses Skills: Folien, FAQ-PDF, Präsentationen, Video-Beschriftungen, Mockups.

## Ablauf

### 1. Alte Seite analysieren (im eingebauten Browser)

- Messen per `performance.getEntriesByType('resource')`: übertragene Datenmenge, Anzahl Anfragen, größtes Bild, externe Hosts (z. B. Analyse-Skripte), Cookies (`document.cookie`), Cookie-Banner-Kategorien.
- Alle Unterseiten per `fetch` + `DOMParser`: `meta description` vorhanden? Seitentitel, doppelte Absätze (gleicher Text mehrfach), Du/Sie-Mix, Tippfehler, fehlerhafte Links (`tel:`/`mailto:` mit falscher Nummer), veraltete Jahreszahlen, Silbentrennung (`hyphens:auto`).
- Neue Seite genauso messen (Playwright, frischer Kontext): Datenmenge, 0 Cookies, nur eigene Domain.
- Kennzahlen wählen, die Laien verstehen (Datenmenge, größtes Bild, „Seiten mit Google-Beschreibung: 0 von 7 → alle 9“), nicht „Dateianfragen“.

### 2. Belege-Screenshots mit Leuchtmarker

- Screenshots der alten Seite im eingebauten Browser: Viewport mit `resize_window` so klein setzen, dass die Stelle 1:1 und scharf im Bild ist; Element per JS an eine feste Position scrollen und Text-Rechtecke per `Range.getClientRects()` auslesen. Eigene Screenshots des Nutzers bevorzugen, wenn schärfer.
- Markierung als **weicher Textmarker** (Multiply-Füllung + leichtes Leuchten), keine Kästen mit Rahmen. Ränder an den echten Buchstaben einrasten (Spalten mit Tinte im Bild erkennen, Wortlücken suchen), mehrzeilige Stellen als **eine durchgehende Fläche** ohne Trennstriche. Grün = Formatierung/Trennung, Orange = Fehler. Auf dunklem Grund den markierten Text hell hinterlegen und dunkel umfärben.
- Jede Markierung **vergrößert prüfen**: beginnt und endet sie genau am Wort, kein Satzzeichen davor/dahinter?
- Doppelte Absätze: Ausschnitt + **verbundene Lupe** (Kreis im Kontext, Tangentenlinien, vergrößerter Kreis), Text auf die Spalte begrenzen.
- Fenster ohne Browserleiste, mit Schatten, leicht überlappend angeordnet; Herkunft als kleine Zeile darunter.

### 3. Folien als PowerPoint (pptx-Skill), dann PDF-Export

- pptxgenjs, `LAYOUT_WIDE`, Calibri (Kundenschrift ist meist nicht installiert), Kundenfarben als Theme.
- **Startblatt:** Mockup Laptop + Handy (transparentes PNG, ohne eigenen Hintergrund), Kicker „Entwurf · neue Website“, Slogan, ein Satz. Sind die alten Fotos zu alt oder zu klein, eine Zeile wie „Fotos: Aktuelle Aufnahmen Ihres [Betriebs] ließen sich sehr gut einbauen.“ – nie „Fotos folgen“.
- **3 Belege-Folien, je 2 Karten** (breit + schmal): Titel, Screenshot(s), Ortszeile, Bildtext, grüner „Neu:“-Kasten. Alle Elemente auf festen Höhen, gleicher Abstand Kopf → Inhalt auf allen Karten. Keine Fußzeile mit Quellen/Hinweisen.
- Build-Skript mit Schalter `BLUR=1` erzeugt beide Fassungen:
  - **vollständig** – alles lesbar (für den Termin)
  - **verdeckt** – je Folie ca. die Hälfte der Karten: Inhalt komplett unscharf (aus gerendertem Bild ausgeschnitten, Gauß-Blur ~16 px bei 200 dpi, als Bild eingesetzt, damit nichts extrahierbar ist), nur eine **neutrale Überschrift** lesbar (z. B. „Struktur & Aufbau“ statt „Derselbe Absatz zweimal“), Badge mit Schloss „Details bei Beauftragung“. Auch Folientitel neutralisieren, wenn sie den Fehler verraten.
- Validieren (`validate.py`), über LibreOffice rendern, jede Folie ansehen.

### 4. Demo-Video und Bilder

- **Deterministische Aufnahme** mit Playwright: CSS-Animationen per CDP `Animation.setPlaybackRate` verlangsamen (z. B. 0,12), Frame für Frame bei 30 fps scrollen und screenshotten, Zeitplan mit Ease-Kurven und Halten an jedem Abschnitt. Mit ffmpeg zu MP4 (libx264, crf 18–19, faststart).
- Desktop 1920×1080 mit **eingeblendetem Mauszeiger**, der über Buttons, Karten und Karte fährt (`page.mouse.move` löst Hover aus; Cursor-Element erst nach `DOMContentLoaded` einfügen). Handy-Version 390 px ohne Cursor, im **realistischen Handy-Rahmen** (Gehäuse, Kamera-Insel, Seitentasten, Schatten; Bildschirm per Maske eingesetzt) auf ruhigem Hintergrund in Markenfarbe. Je Szene eine kurze animierte Beschriftung in der Website-Schrift (Schrift von einer Seite derselben Origin laden, sonst rendert eine Ersatzschrift); Übergänge als Blende zur Hintergrundfarbe. Videos vor der Ablage prüfen: Einzelbilder an Anfang, Ende und jedem Szenenwechsel ansehen (jedes Bild einzeln zu lesen kostet viel und findet kaum mehr).
- **Mail-Version:** 1280 px, crf 26 → ca. 1,5 MB. Optional GIF (12 s, 720 px, Palette) für den Mailtext – Outlook zeigt teils nur das erste Bild.
- Screenshots (Desktop, Handy, Leistungen, eine Unterseite) und das Mockup als Vorschaubild.

### 5. Final-Ordner

`Final/` enthält: `…_belege_vollstaendig.pptx/.pdf`, `…_belege_verdeckt.pptx/.pdf`, `…_demo_mail.mp4` (und ggf. Desktop-Video, GIF), `…_haeufige-fragen.pdf` (Schritt 6a) sowie die Mail-Texte. Zwischenstände bleiben in `Pitch-Material/`, alle Build-Skripte (Video, Folien, FAQ) in `Pitch-Material/skripte/`, damit der nächste Pitch sie wiederverwenden kann; dem Nutzer sagen, nur aus `Final` zu verschicken.

### 6. Pitch-Mail

Als **.txt-Datei** (UTF-8 mit BOM, CRLF) in den Kontakt-Ordner neben Video und PDF legen (`Mail_Erstkontakt.txt`, 1. Zeile Betreff), damit der Nutzer nur noch einfügen muss. Zusätzlich auf Wunsch als message_compose.

**Vorab klären (AskUserQuestion, falls unklar):** Gibt es eine persönliche Verbindung (Empfehlung, Bekannte)? Sie/Du? Welcher Festpreis? Wer ist Empfänger (Leitung, Öffentlichkeitsarbeit)? Welcher Hosting-Weg ist realistisch (bestimmt, ob „keine neuen monatlichen Kosten“ stimmt)?

**Regeln (Cold-Mail-Praxis 2025/26):**
- **Länge:** Text 75–125 Wörter, nie über 150. Kurze Absätze, auf dem Handy lesbar.
- **Betreff:** 3–6 Wörter, nennt ihre Domain oder ihren Namen, keine Werbewörter, keine Frage, kein „Angebot“. Zuerst den Text schreiben, Betreff zuletzt.
- **Erster Satz über sie, nicht über mich.** Wenn es eine persönliche Verbindung gibt, steht sie im ersten Satz – das wirkt stärker als jede Personalisierung.
- **Zeigen statt beschreiben:** Das Video ist der Kern. Die Mail leitet nur dorthin („Im angehängten Video sehen Sie den Entwurf am Computer und auf dem Handy.“) und danach zur PDF.
- **Kein Demo-Link in der Mail.** Keine Claude-Seite, kein Netlify- oder sonstiger Link zum Durchklicken: Ein claude.ai-Link öffnet sich für Externe nur bei Freigabe „Anyone with the link“, die in Team-/Enterprise-Organisationen oft gesperrt ist, und ein öffentlicher Link gibt den Entwurf vor Auftrag heraus. Das Video muss allein überzeugen; die Demo erst nach Interesse live zeigen (Bildschirmfreigabe/vor Ort).
- **Eine konkrete, nachprüfbare Beobachtung** im Text (z. B. ein Link, der die falsche Nummer wählt), nicht die ganze Liste. Der Rest steht in der verdeckten PDF.
- **Ein Ziel, ein leichter Abschluss:** Interesse abfragen, das man mit Ja/Nein beantworten kann. Kein Terminvorschlag in der ersten Mail.
- **Preis und Leistungsumfang – immer in der ersten Mail:** Festpreis plus in einem Satz, was enthalten ist: fertige Website mit eigenen Fotos des Kunden, eine Korrekturrunde, das Online-Stellen und eine kurze Anleitung zum Ändern von Texten. Dazu ein Satz zu Domain und laufenden Kosten („Ihre Adresse und E-Mail bleiben, neue monatliche Kosten entstehen nicht“), aber nur, wenn das für den geplanten Hosting-Weg stimmt. Kein Preis ohne diesen Umfang.

**Taktvoll formulieren – die Seite des Empfängers nie abwerten:**
- Nie „alt“, „veraltet“, „nicht mehr zeitgemäß“, „schlecht“, „Fehler“ für ihre Seite. Stattdessen: „wie Ihre Website auch aussehen könnte“, „ein Entwurf mit Ihren bestehenden Inhalten“, „ein paar Kleinigkeiten, die man leicht übersieht“.
- Ihre Inhalte und Arbeit anerkennen; der Entwurf baut darauf auf.
- Als Angebot formulieren, nicht als Kritik: „Ich war so frei …“, „Vielleicht ist das eine Anregung für Sie.“
- Datenschutz vorsichtig: „bindet keine Tracking- oder Drittanbieter-Dienste ein, sodass in der jetzigen Form kein Cookie-Banner erforderlich ist“.

**Vorlage (Sie-Form; für Du/ihr anpassen):**

```
Betreff: Idee für [domain.de] – ein Entwurf

Guten Tag [Anrede Nachname],

[Persönliche Verbindung, falls vorhanden: „ich bin [Bezug zu Person X]“.] Ich beschäftige mich viel mit Webdesign und habe mir dabei auch Ihre Website angesehen.

Ich war so frei, einen Entwurf zu erstellen, wie Ihre Seite mit Ihren bestehenden Inhalten auf Handy, Tablet und Computer aussehen könnte. Am besten überzeugen Sie sich selbst: Im angehängten Video (knapp 40 Sekunden) sehen Sie den Entwurf am Computer und auf dem Handy.

Beim Durchsehen sind mir außerdem ein paar Kleinigkeiten aufgefallen, die man leicht übersieht – zum Beispiel [eine konkrete Beobachtung]. Eine kurze Übersicht liegt als PDF bei.

Die Umsetzung biete ich zum Festpreis von [Preis] an: fertige Website mit Ihren Fotos, eine Korrekturrunde, das Online-Stellen und eine kurze Anleitung zum Ändern von Texten. Ihre Adresse und E-Mail bleiben, neue monatliche Kosten entstehen nicht. Antworten auf häufige Fragen liegen als PDF bei.

Wenn das grundsätzlich interessant für Sie ist, freue ich mich über eine kurze Rückmeldung.

Viele Grüße
[Name]
```

**Anhänge und Zustellung:** Die **erste Mail enthält immer direkt** das Mail-Video, das **verdeckte** PDF und das PDF **Häufige Fragen** (Schritt 6a), zusammen < 3 MB – auch ohne persönliche Verbindung. Keine Vorab-Mail, die erst um Erlaubnis zum Schicken fragt. Damit die Mail nicht im Spam landet: kleine Anhänge (Video ca. 1,5 MB), sprechende Dateinamen, von der eigenen Adresse senden, keine Serienmail-Tools, keine Tracking-Pixel, keine Links auf Download-Dienste.

**Dateien im Final-Ordner:** `Mail_1_Erstkontakt.txt` (mit Anhängen, Liste der Anhänge unter der Grußformel), `Mail_2_Erinnerung.txt` und `Mail_3_Info_Kosten_und_Livegang.txt` (Antwort bei Interesse: was es kostet, was sich für den Kunden ändert, wie der Livegang abläuft, Wahl „ich mache es“ oder „Sie mit Anleitung“).

**Versand-Checkliste (Claude Doc, immer):** `- [ ]`-Aufgaben in vier Abschnitten: 1. offene Zusagen prüfen (Endbetrag nur mit Kleinunternehmerregelung, Dauer, Fehlerbehebung, „keine monatlichen Kosten“ passt zum Hosting-Weg); 2. Mailtext (Empfänger aus dem Impressum, Betreff, alle Platzhalter ersetzt, Anhangs-Zeile gelöscht); 3. Anhänge als Tabelle mit Größe (nur das **verdeckte** PDF, keine pptx); 4. Testmail an sich selbst, Versanddatum notieren, Nachfassen nach den Fristen unten.

### 6a. Häufige Fragen (Kundendokument, immer)

Zu jedem Pitch ein Dokument „Ihre neue Website – Häufige Fragen“ in der Anrede der Mail (Sie/Du). Inhalt zuerst als Claude Doc (zum Abstimmen mit dem Nutzer, ohne Byline-Zeile), das **verschickte PDF aber immer gestaltet im Design der vorgeschlagenen Website** – nie der schlichte Doc-Export:

- **Technik:** HTML-Seite im Format A4, Druck zu PDF mit Playwright (`printBackground`, `preferCSSPageSize`); Schriften der Website lokal als data:-URI eingebettet; Seitenränder per `qpdf --underlay` mit einer Seite in der Hintergrundfarbe füllen, damit keine weißen Streifen bleiben. Ziel: 4 Seiten, unter 400 KB (Anhänge zusammen < 3 MB).
- **Gestaltung:** Kopfbereich in der dunklen Markenfarbe mit Logo/Wortmarke und dem Signatur-Element der Website (z. B. Streifen-Grafik); Titel in der Display-Schrift der Website; „Das Wichtigste vorweg“ als hervorgehobene Fläche in Markenfarbe; Abschnitte über große Überschrift und Farbe getrennt, ohne Nummern; Fragen in zwei Spalten, durch Abstand getrennt statt in Karten (`break-inside: avoid`); Hintergrund weiß, Stein- oder Markenton, nie Creme; Fußzeile mit „Entwurf von [Name]“ und dem Farbband der Website.
- **Ablage:** gestaltetes PDF als `…_haeufige-fragen.pdf` in `Final/`, das Skript (`make_faq.py`) in `Pitch-Material/skripte/`. Vor dem Versand alle Seiten als Bild ansehen (Überlauf, fast leere letzte Seite, Ränder).

Inhalt: Erster Satz = die wichtigste Antwort (Domain und E-Mail bleiben, laufende Kosten). Je Frage eine fette Frage und 1–3 kurze Sätze, gruppiert nach:

- **Kosten:** Festpreis und Umfang, monatliche Kosten je Hosting-Weg, was mit dem bisherigen Vertrag passiert, versteckte Kosten, Endbetrag
- **Domain und E-Mail:** Domain bleibt im Konto des Kunden, Postfächer bleiben, weitere Domains (z. B. aus dem alten Impressum), muss er etwas kündigen
- **Umstellung:** Wahl zwischen „ich mache es“ (gemeinsamer Termin) und „Sie machen es selbst“ (einfache Klick-für-Klick-Anleitung), keine Passwörter per Mail, Ausfallzeit, Notfall/Zurückschalten, Zeitpunkt
- **Google und alte Links:** Weiterleitungen, Search Console im Kundenkonto, keine Ranking-Garantie
- **Inhalte:** was gebraucht wird, Fotos (auch später), Texte selbst ändern (Anleitung im Paket), Korrekturrunde, Handy, Wartung
- **Recht und Sicherheit:** Cookie-Banner (nur „in der jetzigen Form“), Impressum/Datenschutz vom Kunden und rechtlich prüfen lassen, Formulare, HTTPS
- **Eigentum, Ablauf, Zahlung:** Rechte nach Zahlung, keine Anbieter-Abhängigkeit, Dauer, Zahlung erst nach Abnahme, spätere Fehler, nächster Schritt

Nur zusagen, was der Nutzer bestätigt hat (Dauer, Fehlerbehebung, Kleinunternehmer/Endbetrag); offene Punkte dem Nutzer vor dem Versand nennen. Keine Behauptung zum Hosting ohne Prüfung des bisherigen Anbieters (z. B. erlaubt ein Baukasten oft keinen Upload eigener Dateien).

**Nachfassen:** höchstens ein bis zwei kurze Erinnerungen (nach ca. 4–5 und 10–14 Tagen, 2–3 Sätze, Bezug auf die erste Mail, kein neuer Druck), z. B. „Ich wollte kurz nachhören, ob Sie das Video anschauen konnten. Wenn das Thema gerade nicht passt, ist das völlig in Ordnung.“

**Rechtlicher Hinweis an den Nutzer (keine Rechtsberatung):** In Deutschland gilt Werbung per E-Mail ohne vorherige Einwilligung nach § 7 UWG auch gegenüber Unternehmen als unzumutbare Belästigung. Am sichersten ist eine persönliche Verbindung oder ein vorheriger Anruf, in dem der Empfänger der Zusendung zustimmt. Darauf einmal kurz hinweisen.

Platzhalter für Anrede, Namen Dritter und Kontaktdaten lassen.

### 7. Angebot und Übergabe-Anleitung (Claude Docs)

**Angebot** (einmaliges Projekt, Nutzer will danach raus): Ausgangslage · Leistungsumfang als Tabelle (Seiten, Design, Texte, SEO, Weiterleitungen, Search Console im Kundenkonto, Livegang auf Kunden-Hosting, Übergabe) · Nicht enthalten (Hosting/Domain, Wartung, Support, Inhalt der Rechtstexte, Formular-Dienst, Analyse) · Ablauf (Vorstellung → Fertigstellung mit einer Korrekturrunde → schriftliche Abnahme → Livegang → Übergabe, Zugänge entfernt) · Mitwirkung des Kunden · Festpreis-Platzhalter, optionale datensparsame Statistik, Zahlung, Nutzungsrechte nach vollständiger Zahlung, Gültigkeit, Hinweis auf rechtliche Prüfung.

**Ablauf nach Auftrag (Claude Doc + Slides-Präsentation im Look der neuen Website):** 1:1-Anleitung, idiotensicher, Klick für Klick für den Livegang. Vorher prüfen, wo die alte Seite liegt (Baukasten wie IONOS MyWebsite, Wix, Jimdo erlauben meist keinen Upload eigener Dateien). Beide Hosting-Wege gleich ausführlich:
- **A: Netlify im Konto des Kunden (kostenlos)** – Ordner hochladen, Domain in Netlify eintragen, beim bisherigen Anbieter nur DNS ändern (A-Record `@` → Netlify-Load-Balancer, CNAME `www` → `<name>.netlify.app`; aktuelle Werte in der Netlify-Doku prüfen), HTTPS abwarten. Domain und E-Mail bleiben beim bisherigen Anbieter, MX-Einträge nicht anfassen; den Baukasten-Vertrag erst kündigen, wenn die neue Seite stabil läuft, und dabei Domain und Postfächer ausdrücklich behalten.
- **B: Webhosting beim bisherigen Anbieter** – Webspace-Paket, Dateien als ZIP hochladen und entpacken, Domain vom Baukasten lösen und mit dem Webspace-Verzeichnis verbinden.
Dazu: Sicherung der alten Seite, Weiterleitungen testen, Search Console im Kundenkonto, Notfall/Zurückschalten, `noindex` vor Livegang entfernen.

**Übergabe-Anleitung** für den Kunden: Dateien und Ordner (Tabelle) · Text ändern in HTML (Editor, Strg+F, nur zwischen den Tags, Sicherung) · Bild tauschen (gleicher Dateiname) · größere Änderungen an Agentur/KI · Hosting, Domain, Search Console liegen beim Kunden · Datenschutz-Hinweis bei späteren Einbindungen · Checkliste (Durchklicken, Passwörter ändern, fremde Zugänge entfernen, Rechtstexte prüfen, nach 2–4 Wochen Search Console kontrollieren).

## Analyse-Tools – Beratungslinie

Kein Muss. Im Gespräch fragen, ob die alten Statistikdaten genutzt werden. Stufen: Google Search Console (kein Code, kein Banner, im Grundpaket) → Server-Statistik des Hosters → cookielose Analyse (Plausible, Simple Analytics, Matomo ohne Cookies; rechtlich nicht ganz einheitlich bewertet, Entscheidung beim Kunden).