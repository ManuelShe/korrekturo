<p align="center"><img src="korrekturo-logo.png" width="96" alt="Korrekturo-Logo"></p>

# Korrekturo

Korrekturo ist ein Programm, mit dem du Klausuren und Klassenarbeiten am Bildschirm korrigierst. Du arbeitest direkt auf den gescannten Arbeiten und erzeugst übersichtliche Rückmeldebögen.

**Datenschutz:** Korrekturo läuft komplett im Browser. Scans, Namen und Bewertungen bleiben auf deinem Gerät (im Speicher des Browsers). Es wird nichts auf einen Server hochgeladen.

## Funktionen

1. **Kursarbeit & Erwartungshorizont:** Aufgaben, Erwartungen mit Punkten und Musterlösungen (mit Formeln). Optional erstellt eine KI den Erwartungshorizont aus der Klausur.
2. **Scans aufteilen:** Eine Scan-PDF wird in die einzelnen Arbeiten zerlegt. Seiten lassen sich drehen und verschieben, Namen lassen sich abdecken.
3. **Aufgabenbereiche:** Für jede Aufgabe legst du einmal fest, wo sie auf den Seiten steht.
4. **Bewerten:** Du arbeitest aufgabenweise für alle Arbeiten. Dazu gibt es NRW-Korrekturzeichen, Fehlerkategorien mit Punktabzug, Markierungen, Anmerkungen sowie Stärken und Verbesserungspotential. Optional korrigiert Claude vor.
5. **Übersicht & Export:** Ergebnistabelle, Statistik, Notenschlüssel und Rückmeldebögen als PDF oder ZIP. Auf Wunsch liegt die korrigierte Arbeit bei, und die Zeichen sind mit dem Bogen verlinkt.

## Auf GitHub Pages veröffentlichen

1. Lege auf GitHub ein neues Repository an, z. B. `korrekturo`.
2. Lade **alle Dateien aus der ZIP** in das Repository hoch, also `index.html`, `version.json`, `changelog.json`, `README.md`, `favicon.svg`, `korrekturo-logo.png` und `.nojekyll`. Lade sie nicht als ZIP hoch, sondern entpackt.
3. Öffne **Settings → Pages**. Wähle unter „Build and deployment“ die Quelle **Deploy from a branch**, dann den Branch `main` und den Ordner `/ (root)`. Klicke auf **Save**.
4. Nach ein bis zwei Minuten ist Korrekturo unter `https://<dein-name>.github.io/korrekturo/` erreichbar.

## Update einspielen

1. Lade die Dateien der neuen ZIP hoch und ersetze die alten. Am einfachsten geht das über „Add file → Upload files“.
2. In Korrekturo öffnest du unten „Was ist neu?“ und klickst auf **Nach Update suchen**. Dann **Jetzt aktualisieren** wählen.

Deine Daten bleiben bei einem Update erhalten, weil sie im Browser gespeichert sind. Mach trotzdem vorher eine Sicherung über das 💾-Symbol oben rechts.

## Hinweise

- **Browser:** Korrekturo funktioniert in aktuellen Versionen von Chrome, Edge, Firefox und Safari, auch auf Tablets.
- **Daten:** Die Daten gehören zu dem Browser und zu der Adresse, mit denen du arbeitest. Für einen Gerätewechsel speicherst du eine Sicherung und lädst sie auf dem anderen Gerät.
- **Offline:** `index.html` funktioniert auch ohne Internet als einzelne Datei.
