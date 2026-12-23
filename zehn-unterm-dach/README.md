# Zehn unterm Dach

Ein Lauf-Spiel im Browser: Du bist das fünfte von zehn Kindern und lebst auf einer Insel neben dem Bauernhof deiner Eltern.

## Spielen

`index.html` im Browser öffnen – fertig. Das Spiel braucht keine Installation und keinen Server.

- **Handy/Tablet:** irgendwohin tippen, die Figur läuft dorthin.
- **Computer:** Pfeiltasten oder mit der Maus klicken.

## Was es gibt

- Haus mit 3 Stockwerken – jedes Kind hat ein eigenes großes Zimmer
- Morgens Geschwister wecken (ins Zimmer gehen, ans Bett stellen)
- Kleiderschrank zum Umziehen, eigene Frisur und Farben
- iPad, Laptop, Computer, Tablet und Handy im eigenen Zimmer – die Kleinen wollen immer ran
- Handy: alle Geschwister, Mama, Papa und Oma anrufen
- Bauernhof: Eier, Milch, Gemüse, Hofladen – und das eigene Pferd Blitz zum Ausreiten
- Oma fragt nach Ausflügen oder Kontrolle beim Arzt (man darf auch Nein sagen)
- Es klingelt an der Tür, Notfälle im Krankenhaus, Geburtstage mit Party

Der Spielstand wird im Browser gespeichert (`localStorage`).

## Auf GitHub Pages veröffentlichen

1. Neues Repository anlegen und diese Dateien hochladen (`index.html`, `README.md`, `.nojekyll`).
2. Im Repository: **Settings → Pages → Branch: `main`, Ordner `/ (root)`** → Save.
3. Nach ein bis zwei Minuten läuft das Spiel unter `https://<dein-name>.github.io/<repo-name>/`.

## Technik

Eine einzige HTML-Datei mit Canvas und JavaScript, keine Bibliotheken. Nur die Schrift „Fredoka“ wird von Google Fonts geladen.
