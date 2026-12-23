# Seaside Sisters

Ein 3D-Inselspiel im Browser. Du bist **Lene** – Zwilling, Strubbelkopf und Nachwuchsjournalistin – und lebst mit deiner Schwester **Elsa** auf einer kleinen Nordseeinsel. Zusammen mit **Amba** und **Frieda** seid ihr die *Seaside Sisters*.

## Was es im Spiel gibt

- **Begehbare Häuser:** Zuhause, Hotel Silbermöwe, Eisperle, Inselschule, Bücherschmöker, Friedas Haus, Ambas Haus, Omi Almis Haus, Seehundstation, Redaktionsbus, Vogelwarte – und die Strandkörbe
- **Geschichte:** Frieda will nicht neben Imkes Fischstand wohnen. Hilf beim Umzug und muntere sie auf
- **Abenteuer:** Lieselotte läuft weg, eine Flaschenpost führt zu einem Schatz, ein Heuler liegt am Strand, Omi Almis Hut fliegt weg
- **Tag und Nacht, Ebbe und Flut, Wetter:** Bei Ebbe wird das Watt begehbar, bei Sturm müssen die Strandkörbe gesichert werden
- **Fähre zur Möweninsel** mit Vogelwart Hinnerk
- **Handy:** Gruppenchat „Seaside Sisters“, Inselzeitung, Fotos, Karte, Deko-Shop, Aufgaben, Figurenwechsel
- **Figuren wechseln:** Als Elsa backen und zeichnen, als Amba nähen, als Frieda Schmuck machen

## Steuerung

| | iPad / Handy | Computer |
|---|---|---|
| Laufen | Joystick unten links | WASD oder Pfeiltasten (Shift = rennen) |
| Umschauen | Über den Bildschirm wischen | Mit der Maus ziehen |
| Aktion | Roter Knopf unten rechts | E, Leertaste oder Enter |
| Handy | Knopf „Handy“ | H |
| Haare bürsten | Knopf „Bürste“ | B |

Der Spielstand wird automatisch im Browser gespeichert (pro Gerät und Browser).

## Auf GitHub Pages veröffentlichen

1. Auf github.com ein neues Repository anlegen, z. B. `seaside-sisters`.
2. Alle Dateien aus diesem Ordner hochladen („Add file“ → „Upload files“), inklusive der versteckten Datei `.nojekyll`.
3. Im Repository unter **Settings → Pages** bei „Source“ den Branch `main` und den Ordner `/ (root)` wählen und speichern.
4. Nach ein bis zwei Minuten läuft das Spiel unter `https://<dein-benutzername>.github.io/seaside-sisters/`.

Tipp fürs iPad: Seite in Safari öffnen → Teilen → „Zum Home-Bildschirm“. Dann startet das Spiel wie eine App.

## Lokal starten

Die Datei `index.html` braucht keinen Build-Schritt. Zum Testen reicht ein kleiner Webserver im Ordner, z. B.:

```bash
python3 -m http.server 8000
```

Dann `http://localhost:8000` im Browser öffnen.

## Technik

- Eine einzige Datei `index.html` (HTML, CSS und JavaScript)
- 3D mit [three.js](https://threejs.org/) r128, geladen von cdnjs
- Schrift „Fredoka“ von Google Fonts
- Töne werden live mit der Web Audio API erzeugt, es gibt keine Audiodateien
- Eine Internetverbindung ist nötig, weil three.js und die Schrift aus dem Netz geladen werden

## Dateien

```
index.html             das komplette Spiel
favicon.svg            Symbol im Browser-Tab
apple-touch-icon.png   Symbol auf dem iPad-/iPhone-Home-Bildschirm
.nojekyll              sorgt dafür, dass GitHub Pages die Dateien unverändert ausliefert
README.md              diese Beschreibung
```
