# Inselleben

Ein 3D-Inselspiel im Browser: Du wohnst mit Mama, Papa, fünf Geschwistern und vielen Tieren auf einer Insel. Es gibt das Hotel Silbermöwe, einen Bauernhof mit eigenem Pferd, Garten und Feld, Reithalle und Reitturniere, Grundschule und die Inselschule Nord auf der Schulinsel, Inselbahn und Inselbus, Krankenhaus, Turnhalle, Boot, Traktor, Seehunde, Besuch von Oma und Opa und ein großes Haus, in dem immer etwas los ist.

## Spielen

- Laufen: Joystick unten links (Handy) oder Pfeiltasten / WASD (Computer)
- Aktion: grüner Knopf unten rechts oder Leertaste
- Aufgaben, Handy und „Nach Hause“ oben rechts
- Drei Spielstände; gespeichert wird im Browser (localStorage)

## Auf GitHub Pages veröffentlichen

1. Neues Repository auf GitHub anlegen, z. B. `inselleben` (öffentlich).
2. Alle Dateien aus diesem Ordner hochladen: `index.html`, `manifest.json`, `icon-180.png`, `icon-192.png`, `icon-512.png`, `.nojekyll`, `README.md`.
   - Im Browser: „Add file“ → „Upload files“, Dateien hineinziehen, „Commit changes“.
   - Oder per Kommandozeile:
     ```bash
     git init
     git add .
     git commit -m "Inselleben"
     git branch -M main
     git remote add origin https://github.com/DEIN-NAME/inselleben.git
     git push -u origin main
     ```
3. Im Repository: **Settings → Pages → Source: „Deploy from a branch“**, Branch `main`, Ordner `/ (root)`, speichern.
4. Nach ein bis zwei Minuten läuft das Spiel unter `https://DEIN-NAME.github.io/inselleben/`.

## Aufs iPhone als App

Seite in Safari öffnen → Teilen-Symbol → „Zum Home-Bildschirm“. Dann startet Inselleben im Vollbild mit eigenem Symbol.

## Technik

- Eine einzige Datei `index.html`, kein Build-Schritt nötig
- 3D mit [three.js r128](https://threejs.org/) vom CDN (cdnjs), Schrift „Baloo 2“ von Google Fonts
- Funktioniert offline nicht, weil three.js und die Schrift aus dem Netz geladen werden

## Hinweis zu Spielständen

Spielstände liegen im Speicher des jeweiligen Browsers. Ein Spielstand aus der Claude-Vorschau wird nicht mitgenommen; auf GitHub Pages beginnt man neu.
