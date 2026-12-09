---
name: manuskript-pruefen
description: Orchestriert die drei Manuskript-Prüfer (Faktencheck, Ton & Stil, Strategie & roter Faden) parallel. Use when the user says "Manuskript prüfen", "Manuskript testen", "alle drei Prüfungen", "Gesamtcheck" or uploads a manuscript for review.
---

Prüfe das Manuskript mit allen drei Agents parallel.

1. Lokalisiere das Manuskript (Upload, Ordner). Falls mehrere Dateien: Reihenfolge klären. Falls kein Manuskript vorliegt, bitte den Nutzer, es hochzuladen.
2. Fehlen Zielgruppe oder Prüfumfang, kurz in einer Frage nachfragen; sonst direkt starten. Ohne Angabe gilt: ganzes Manuskript, Ton leitet der ton-stil-pruefer selbst ab.
3. Starte in einer einzigen Nachricht parallel die Agents `faktenpruefer`, `ton-stil-pruefer` und `strategie-pruefer`, jeweils mit Dateipfad, Zielgruppe und Umfang. Will der Nutzer nur einen Aspekt geprüft haben, nur den passenden Agent starten.
4. Fasse die drei Berichte zusammen: Gesamtampel (Fakten / Ton / Strategie), Top-5-Maßnahmen priorisiert, Konflikte zwischen Empfehlungen (z. B. Kürzung vs. Ton) markiert.
5. Biete an, die Berichte als Dokument zu speichern.

Gib keine personenbezogenen Daten aus dem Manuskript unnötig weiter (Datenminimierung).
