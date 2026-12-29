# Trickfilm 4K 🎬

Stop-Motion-App für den Browser. Bild für Bild aufnehmen, zoomen und als 4K-Video ohne Wasserzeichen exportieren. Für Android und Windows, ohne Installation.

**[Programm herunterladen (ZIP)](https://joy24321.github.io/Trickfilm-4K/Trickfilm-4K.zip)**

**[App direkt im Browser öffnen](https://joy24321.github.io/Trickfilm-4K/Trickfilm-4K.html)**

## Funktionen 😀

- **Aufnahme** mit Webcam, Handykamera oder geladenen Fotos
- **Export** als MP4 oder als ZIP mit allen Einzelbildern (JPG oder PNG), in Full HD, 2K oder 4K
- **Zoom bis 8×:** auf eine Stelle tippen, mit zwei Fingern, Mausrad oder Regler
- **Zoom im fertigen Film:** für ein Bild, für alle Bilder oder als langsame Zoomfahrt
- **Hilfen:** vorige Bilder durchscheinen lassen, Raster, Unterschied, Selbstauslöser
- **Licht und Fokus fixieren**, falls die Kamera das unterstützt
- **Fernauslöser** mit Bluetooth-Knopf oder zweitem Gerät (siehe unten)
- **Bearbeiten:** Bilder verschieben, verdoppeln, löschen, rückgängig machen
- **Formate:** 16:9, 9:16 und 1:1, mit 4 bis 30 Bildern pro Sekunde

## Starten 🚀

**Unter Windows**

1. [ZIP herunterladen](https://joy24321.github.io/Trickfilm-4K/Trickfilm-4K.zip) und entpacken (Rechtsklick → «Alle extrahieren»).
2. `Trickfilm-4K.html` mit Chrome oder Edge öffnen.
3. Auf «Kamera starten» klicken und die Kamera erlauben.

**Auf Android**

Die [App in Chrome öffnen](https://joy24321.github.io/Trickfilm-4K/Trickfilm-4K.html) und die Kamera erlauben. In der heruntergeladenen Datei gibt Android die Live-Kamera meist nicht frei.

## Bedienung

| Taste | Funktion |
|---|---|
| Leertaste | Bild aufnehmen |
| P | Abspielen oder anhalten |
| ← → | Blättern |
| Entf | Bild löschen |
| + − 0 | Zoomen, Zoom zurücksetzen |
| Strg + Z | Rückgängig |

Mit dem Fernauslöser: einmal drücken macht ein Bild, gedrückt halten zoomt hinein, viermal schnell drücken wechselt zwischen 1×, 2× und 4×.

## Gut zu wissen

- Echtes 4K gibt es nur, wenn die Kamera 4K liefert. Sonst wird das Bild hochgerechnet, und die App zeigt das an.
- Der Videoexport braucht WebCodecs, also ein aktuelles Chrome oder Edge. Ob 4K geht, hängt auch vom Gerät ab.
- Die Bilder werden nur im Browser auf dem Gerät gespeichert und nicht hochgeladen. Wer die Browserdaten löscht, löscht auch den Film.
- Ein zweites Gerät als Fernauslöser funktioniert nur in der Version auf claude.ai, nicht hier und nicht in der ZIP.
- Viele Bluetooth-Knöpfe senden nur «Lautstärke». Android gibt das meist nicht an den Browser weiter.
- Die App wurde bisher in Chrome mit einer simulierten Kamera getestet. Rückmeldungen zu echten Geräten sind willkommen.

## Technik

HTML, CSS und JavaScript ohne Framework. Genutzt werden `getUserMedia`, Canvas, IndexedDB und WebCodecs. Die Schrift Rubik wird von Google Fonts geladen.

Das MP4 schreibt [mp4-muxer](https://github.com/Vanilagy/mp4-muxer) von Vanilagy (MIT-Lizenz, Lizenztext in der ZIP).

Die App wurde mit Hilfe von Claude programmiert.
