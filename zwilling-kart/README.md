# Zwilling Kart

Buntes 3D-Kart-Rennen für 1 bis 4 Spieler auf einem Handy im Querformat – mit geteiltem Bildschirm, Konsolen-Knöpfen auf dem Display und fünf Welten.

## Spielen

Handy quer halten, Spieleranzahl wählen, Welt wählen, Figur und Fahrzeug aussuchen – los geht's.

- **Steuerkreuz** ◀ ▶: lenken (Gas gibt das Fahrzeug von selbst)
- **Item**: Banane, Bombe oder Kanone (Turbo) einsetzen – gibt es in den Fragezeichen-Würfeln
- **Sprung** / **Segel**: über Hindernisse springen, in der Windwelt mit dem Segel fliegen

Am Computer geht es auch mit der Tastatur:

| Spieler | Lenken | Item | Sprung |
|---|---|---|---|
| 1 | A / D | Q | E oder W |
| 2 | ← / → | ↓ | ↑ |
| 3 | J / L | U | I |

## Figuren und Welten

Figuren: Tiro von Ex (T-Rex), Mylink, Frieda Flitz, Kumu.
Fahrzeuge: Kart, Motorrad, Monstertruck.
Welten: Zuckerwelt, Straßenwelt, Unterwasserwelt, Windwelt, Pferdewelt – jede Strecke 20 km.

## Veröffentlichen mit GitHub Pages

1. Neues Repository auf GitHub anlegen, z. B. `zwilling-kart`.
2. Alle Dateien aus diesem Ordner hochladen (*Add file → Upload files*), auch `.nojekyll`.
3. *Settings → Pages → Build and deployment*: Source „Deploy from a branch“, Branch `main`, Ordner `/ (root)`, speichern.
4. Nach etwa einer Minute läuft das Spiel unter `https://<dein-name>.github.io/zwilling-kart/`.

Tipp: Auf dem Handy über *Teilen → Zum Home-Bildschirm* hinzufügen – dann startet es wie eine App im Vollbild.

## Technik

Eine einzige `index.html` ohne Build-Schritt. Die 3D-Grafik kommt von [three.js](https://threejs.org) r128 über cdnjs, die Schriften von Google Fonts – das Spiel braucht also eine Internetverbindung.
