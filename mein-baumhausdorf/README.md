# Mein Baumhausdorf

Ein 3D-Spiel im Browser: Du lebst in großen Baumhäusern mitten im Wald. Es gibt keine Knöpfe – du legst einen Finger auf den Bildschirm und ziehst in eine Richtung. Alles andere passiert von allein, wenn du irgendwo hingehst.

## Was es gibt

- Große Baumhäuser: Wohnen & Küche, Mein Baumhaus (mit Bad und langer Rutsche), Party & Spiel, Geschwister, Pferdestall
- Seilbahnen, Hängebrücke, Leitern und Rampe
- Kochen mit 20 Rezepten, Garten auf dem Deck, Supermarkt
- Pferd, Fohlen, Katze Mimi und Katzenbabys, Tierpflege
- Auto mit Tankstelle und Waschanlage, See, Spielplatz, Eisdiele, Reitverein mit Abzeichen
- Briefkasten, Stempelkarte, Geheimtür, Schätze, Sticker-Album, Fotoalbum
- Wetter, Tag und Nacht, Feste je nach Jahreszeit, Tagesaufgaben

Der Spielstand wird im Browser auf dem jeweiligen Gerät gespeichert (localStorage).

## Steuerung

- **Handy/Tablet:** Finger auflegen und ziehen
- **Computer:** Pfeiltasten oder W/A/S/D

## Auf GitHub Pages veröffentlichen

1. Auf github.com ein neues Repository anlegen, zum Beispiel `mein-baumhausdorf`.
2. Alle Dateien aus diesem Ordner hochladen („Add file“ → „Upload files“). Wichtig: auch die Ordner `js` und `icons` sowie die Datei `.nojekyll`.
3. Unter **Settings → Pages** bei „Source“ den Branch `main` und den Ordner `/ (root)` wählen und speichern.
4. Nach ein bis zwei Minuten läuft das Spiel unter `https://DEIN-NAME.github.io/mein-baumhausdorf/`.

Auf dem iPhone: Seite in Safari öffnen → Teilen → „Zum Home-Bildschirm“. Dann startet das Spiel wie eine App im Vollbild.

## Dateien

| Datei | Wofür |
|---|---|
| `index.html` | Das ganze Spiel |
| `js/three.min.js` | 3D-Bibliothek three.js (r128, MIT-Lizenz, siehe `js/three-LICENSE.txt`) |
| `manifest.webmanifest` | Name und Symbol für den Home-Bildschirm |
| `icons/` | App-Symbole |
| `.nojekyll` | Sagt GitHub Pages, dass die Dateien unverändert ausgeliefert werden |

Die Schrift „Baloo 2“ wird von Google Fonts geladen. Ohne Internet nimmt das Spiel automatisch eine Ersatzschrift.
