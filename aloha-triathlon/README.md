# Aloha Triathlon

Ein 3D-Inselspiel im Browser: Du lebst auf Hawaii, arbeitest als Reitlehrerin und trainierst für Triathlon und Ironman.

## Was es im Spiel gibt

- **Insel** mit Vulkan, Ringstraße, Strand, Verkehr und Straßen-Navi
- **Villa zum Reingehen** mit Küche (Kühlschrank, Herd, Esstisch), Fitnessraum mit Yogamatte, Wohnzimmer und Schlafzimmer
- **Auto** mit Tank, Tankstelle, Werkstatt und Unfällen
- **Reitstall:** Kinder warten in einer Schlange auf ihre 2-Minuten-Reitstunde (200 € pro Stunde), mit Longe, Gerte, Longierpeitsche und Tonnen; dazu ein eigener Springparcours
- **Eigenes Pferd:** auf- und absteigen, auf allen Straßen reiten in Schritt, Trab und Galopp
- **Sportplatz:** Laufen, Schwimmen, Radfahren, Fußball, Tennis, Golf, Minigolf und Autorennbahn
- **Triathlon-Strand:** Sprint-Triathlon und Ironman gegen drei Gegnerinnen, dazu eine Übungsstation für die Wechselzone
- **Surfstrand:** Bretter reservieren, Freunde per Handy einladen, je nach Tag kleine bis riesige Wellen, surfen so lange man will
- **Mitmenschen:** Trainerin Myla (samstags), Kai, Noelani, Leilani, Keanu und Pua
- **Krankenhaus:** Wer zu Fuß oder zu Pferd angefahren wird, landet bei Dr. Kalani
- **Handy:** Möbel-Shop, Supermarkt, Werkstatt, Anrufen
- **Kleiderschrank** mit täglich neuer Kollektion und Frisuren

## Neu: Inselleben

- Tag und Nacht mit Sternenhimmel, Sonne, Regen und Gewitter mit Blitzen
- Hund, Katze und Papagei auf der Schulter (weitere Tiere aus dem Tierheim im Handy)
- Eigene Koppel vor dem Haus mit Pferden, Eseln, Schafen und Hühnerstall, Pferd selbst satteln
- Boot, zwei Nachbarinseln, Schwimmen, Tauchen mit Tauchschule, Delfine, Fische fürs Aquarium
- Schatzkarte mit Muscheln und Schätzen, Laufstrecken, Bergtour auf den Vulkan mit Aussichtspunkt
- Eisdiele, Blumenstand, Pokale und Medaillen nach dem Triathlon
- Handy: Chat, Anrufen (hingehen oder herholen), Kamera mit Jahresalbum, Musik, Geburtstage

## Steuerung

- **Handy/Tablet:** Joystick unten links, Aktionsknöpfe unten rechts
- **Computer:** WASD oder Pfeiltasten, `E` für Aktion, `F` für Auto ein- und aussteigen, Leertaste zum Springen beim Reiten bzw. für Tricks beim Surfen, `Q` / `Z` zum Auf- und Abtauchen

Der Spielstand wird im Browser gespeichert (localStorage), auf jedem Gerät separat.

## Auf GitHub Pages veröffentlichen

1. Auf GitHub ein neues Repository anlegen, z. B. `aloha-triathlon`.
2. Die Dateien `index.html`, `README.md` und `.nojekyll` hochladen („Add file“ → „Upload files“).
3. Im Repository unter **Settings → Pages** bei „Branch“ `main` und den Ordner `/ (root)` auswählen und speichern.
4. Nach ein bis zwei Minuten läuft das Spiel unter `https://<dein-name>.github.io/aloha-triathlon/`.

## Technik

- Eine einzige Datei (`index.html`), kein Build-Schritt nötig
- 3D mit [three.js r128](https://threejs.org/) (wird von cdnjs geladen)
- Schrift „Baloo 2“ von Google Fonts
- Zum lokalen Testen einfach `index.html` im Browser öffnen
