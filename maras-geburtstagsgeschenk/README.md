# 🌺 Mein Hawaii-Leben

Ein 3D-Spiel im Browser: Du lebst auf Hawaii, bist Reitlehrerin, hast einen Reitladen, viele Tiere und drei kleine Geschwister. Mit dem Zug fährst du durch die Stadtteile, mit dem Flugzeug zur Vergnügungsinsel und mit der Yacht zur Safari-Insel.

## Spielen

Wisch über den Bildschirm zum Laufen (am Computer: Pfeiltasten oder WASD). Lauf in Türen und in die leuchtenden Kreise – dann passiert etwas.

Der Spielstand wird im Browser gespeichert (localStorage), also auf jedem Gerät getrennt.

## Auf GitHub Pages veröffentlichen

1. Auf github.com ein neues Repository anlegen, z. B. `mein-hawaii-leben` (öffentlich).
2. Alle Dateien aus diesem Ordner hochladen („Add file“ → „Upload files“): `index.html`, `README.md`, `.nojekyll`.
3. Im Repository: **Settings → Pages → Branch: `main`, Ordner `/ (root)` → Save**.
4. Nach ein bis zwei Minuten läuft das Spiel unter
   `https://DEIN-NAME.github.io/mein-hawaii-leben/`

**Tipp fürs iPhone:** Die Seite in Safari öffnen → Teilen → „Zum Home-Bildschirm“. Dann startet das Spiel wie eine App im Vollbild.

## Technik

- Eine einzige Datei `index.html`, kein Build nötig.
- [three.js r128](https://threejs.org/) wird von cdnjs geladen.
- `.nojekyll` sorgt dafür, dass GitHub Pages die Dateien unverändert ausliefert.
