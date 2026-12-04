# Drohnen-Aufmaß

Web-App zum Vermessen von Luftbildern einer DJI Mini 5 (Pro). Läuft komplett im Browser: Es werden keine Bilder hochgeladen oder gespeichert.

**Öffnen:** `drohnenvermessung/index.html` im Browser öffnen (Chrome, Edge oder Firefox, aktuelle Version). Beim ersten Auswerten wird einmalig OpenCV (ca. 10 MB) von cdn.jsdelivr.net geladen.

## Ablauf

1. **Bilder**: JPEG-Fotos ablegen. Gelesen werden aus EXIF und DJI-XMP: GPS (Breite/Länge), relative Flughöhe, Gimbal-Neigung und -Richtung, Brennweite.
2. **Maßstab**: Die tatsächliche Länge des farbigen Maßstabs eingeben (Pflicht), optional die Farbe wählen.
3. **Auswerten**:
   - In jedem Bild wird der Maßstab automatisch gesucht: farbige, lange, gerade Objekte (auch gestreift), deren Länge zur erwarteten Pixellänge aus Flughöhe und Brennweite passt. Jeder Fund wird in voller Auflösung nachgemessen (Achse aus Bildmomenten, Enden subpixelgenau aus dem Längsprofil).
   - Wird kein Maßstab gefunden, erscheint eine Meldung mit „Maßstab manuell setzen“: auf den Maßstab im Luftbild klicken, dann in der Vollauflösung Anfang und Ende markieren (oder zwei farbige Marken). Der manuelle Maßstab wird genauso in die Berechnung übernommen.
   - Bildmerkmale (ORB) werden zwischen überlappenden Bildern verknüpft (RANSAC, Ähnlichkeitstransformation).
   - Eine Ausgleichsrechnung bestimmt für jedes Bild Lage, Drehung und Maßstab. Eingänge: Verknüpfungspunkte, GPS (±2,5 m), Kamerarichtung, EXIF-Maßstab und **jeder registrierte Maßstab als feste Bedingung**. Die EXIF-Höhe wird über die Maßstäbe korrigiert, auffällige Maßstabsfunde werden verworfen.
4. **Messen** (erst möglich, wenn ein Maßstab registriert ist): Strecke, Polylinie, Fläche in m² mit Umfang, Punkt mit Koordinaten. Jede Messung zeigt eine Unsicherheit (95 %) aus Maßstab, Bildverknüpfung und Klickgenauigkeit, rot über 0,5 m. Export als CSV, GeoJSON, PNG, Projektdatei.

## Für ±0,5 m

- Senkrecht fotografieren (Gimbal −90°), gleiche Höhe, ca. 70 % Überlappung.
- Maßstab ≥ 2 m, kräftige Farbe, flach, nicht am Bildrand; besser zwei Maßstäbe (Kontrolle).
- Ebenes Gelände: die Auswertung ist 2D, Höhenunterschiede verfälschen Strecken.
