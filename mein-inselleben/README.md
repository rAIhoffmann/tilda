# Mein Inselleben in Grötzing

Ein 3D-Lebensspiel im Browser: Du bist 13, wohnst in Grötzing in einem Haus auf Stelzen und arbeitest als Bademeisterin und Reitlehrerin. Du holst deine Geschwister ab, gehst shoppen, stylst deine Haare im Salon und schipperst zu anderen Inseln.

Das Spiel läuft auf iPad, iPhone und Computer, ganz ohne Installation.

## Steuerung

| | Handy / Tablet | Computer |
|---|---|---|
| Laufen | links auf dem Bildschirm ziehen | WASD oder Pfeiltasten |
| Kamera drehen | rechts auf dem Bildschirm ziehen | Q / E oder Maus ziehen |
| Aktion | pinker Knopf | Leertaste |

## Was es gibt

- **Grötzing:** Zuhause mit Fernseher, Kleiderschrank, Schminktisch, Bad und Küche; Kindergarten, Grundschule, Spielplatz, Bäckerei, Hafen; Hund Bello und Katze Mimi; Fahrrad und Roller
- **Söllingen:** Hallenbad – Kinder zurechtweisen, Schwimmkurs geben, Kinder retten
- **Weilbronn:** Reitstunden in 6 Sprachen, Reitsachen verkaufen, eigenes Pferd, Turniere
- **Ettlingen:** Läden für Kleidung, Bücher, Adventskalender, Schminke, Möbel und den Haarsalon
- **Durlach:** Springbrunnen, Hotels mit Gästen aus 6 Ländern, Sprachschule
- **Berg:** Freundinnen Lea und Mila
- **Flughafen, Palmeninsel, Ponyinsel:** Fliegen, Boot fahren, Tauchen
- **Handy:** Karte, Anrufe, Nachrichten, Kamera, Fotoalbum, Wetter, Kalender, Sammlung

Der Spielstand wird automatisch im Browser gespeichert (pro Gerät).

## Auf GitHub Pages veröffentlichen

1. Auf github.com ein neues Repository anlegen, z. B. `mein-inselleben`.
2. Alle Dateien aus diesem Ordner hochladen (Knopf **Add file → Upload files**, den Inhalt des Ordners hineinziehen, dann **Commit changes**). Wichtig: Auch die Ordner `lib` und `icons` und die Datei `.nojekyll` mit hochladen.
3. Im Repository **Settings → Pages** öffnen, bei **Source** „Deploy from a branch“ wählen, Branch `main` und Ordner `/ (root)`, dann **Save**.
4. Nach ein bis zwei Minuten läuft das Spiel unter `https://DEIN-NAME.github.io/mein-inselleben/`.

Tipp fürs iPad: Seite in Safari öffnen → Teilen → **Zum Home-Bildschirm**. Dann startet das Spiel wie eine App im Vollbild.

Oder per Kommandozeile:

```bash
cd mein-inselleben
git init
git add .
git commit -m "Mein Inselleben in Grötzing"
git branch -M main
git remote add origin https://github.com/DEIN-NAME/mein-inselleben.git
git push -u origin main
```

## Dateien

```
index.html             das ganze Spiel
lib/three.min.js       3D-Bibliothek Three.js r128 (MIT-Lizenz, siehe lib/THREE-LICENSE.txt)
icons/                 App-Symbole für Home-Bildschirm und Browser-Tab
manifest.webmanifest   macht das Spiel als Web-App installierbar
.nojekyll              sagt GitHub Pages, dass die Dateien unverändert ausgeliefert werden
```

Die Schrift „Baloo 2“ wird von Google Fonts geladen; ohne Internet nimmt das Spiel automatisch eine Systemschrift.
