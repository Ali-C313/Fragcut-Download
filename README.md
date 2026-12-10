# Fragcut

**Fragcut** schneidet aus deinen Gameplay-Aufnahmen automatisch die Kill-Clips heraus.
Du wählst ein Video, Fragcut sucht die Kills, und du exportierst jeden Kill als kurzen Clip:
standardmäßig 10 Sekunden davor und 5 Sekunden danach, also 15 Sekunden lang.

Alles läuft **lokal auf deinem PC**. Deine Videos werden nirgendwo hochgeladen.

Gebaut von **ali.dev** · läuft nur unter **Windows 10 und 11**.

---

## Funktionen

- Automatische Kill-Erkennung über den QR-Marker (Kills über das Fadenkreuz sind noch in Bearbeitung)
- Einstellbarer Erkennungsbereich direkt im Videobild
- Einstellbare Empfindlichkeit, Vorlauf und Nachlauf, dazu eigene Presets
- Mediathek für Importvideos und exportierte Clips mit Vorschau, Löschen (in den Papierkorb) und Öffnen im Kill Finder
- Mehrere Importordner, ein Exportordner
- Export als MP4 mit optionaler Größenbegrenzung (Standard: unter 20 MB), mit Bestätigung und Erfolgsmeldung
- Clips lassen sich vor dem Export benennen, zum Beispiel `-1 (Wer/Wenn)`
- Programmfarbe einstellbar, das Fenster-Icon passt sich an
- Einstellungen und Ordner werden gespeichert

---

## Installation

1. Öffne die **Releases**-Seite dieses Projekts (rechts auf der Startseite) und lade die neueste Datei `Fragcut-x.y.z.msi` herunter.
2. Starte die Datei mit einem Doppelklick.
3. Wenn Windows meldet **„Der Computer wurde durch Windows geschützt“**, klicke auf **Weitere Informationen** und dann auf **Trotzdem ausführen**.
   Das passiert, weil die App nicht mit einem bezahlten Zertifikat signiert ist. Das ist normal.
4. Folge dem Installationsassistenten. Du kannst den Installationsordner selbst wählen. Es sind keine Administratorrechte nötig.
5. Starte Fragcut über das Startmenü oder die Desktop-Verknüpfung.

### Update

Lade die neue MSI-Datei herunter und starte sie. Die alte Version wird ersetzt, deine Einstellungen bleiben erhalten.

### Deinstallation

Windows-Einstellungen → Apps → Installierte Apps → Fragcut → Deinstallieren.

---

## FFmpeg (für den Export)

Für den Export als MP4 braucht Fragcut einen Video-Encoder. Der einfachste Weg:

- Klicke beim ersten Export auf den Knopf **„FFmpeg installieren“**, oder
- öffne PowerShell und gib `winget install Gyan.FFmpeg` ein.

Das musst du nur einmal machen.

---

## Erste Schritte

1. Öffne **Einstellungen** und klicke bei **Importordner** auf **+ Ordner hinzufügen**.
   Wähle den Ordner, in dem deine Aufnahmen liegen. Klicke dich in den Ordner und dann auf **Diesen Ordner verwenden**.
2. Wähle bei **Exportordner** den Ordner, in dem die fertigen Clips landen sollen.
3. Öffne die **Mediathek**. Dort siehst du deine Videos, das neueste steht oben.
   Ein Klick auf das Bild öffnet eine Vorschau. Mit **Im Kill Finder öffnen** lädst du das Video.
4. Im **Kill Finder** stellst du den **QR-Marker** ein (siehe unten) und klickst auf **Kills finden**.
5. Die gefundenen Kills erscheinen rechts. Gib den Clips Namen, wähle aus und klicke auf **Clips exportieren**.
   Bestätige im Fenster mit **Exportieren**. Danach erscheint die Erfolgsmeldung, und mit **Fertig** geht es zurück zum Start.

---

## Den QR-Marker einstellen

Fragcut erkennt Kills am Marker, den dein Server im Bild einblendet (der QR- oder Barcode-Marker unten in der Bildmitte).

1. Ziehe den Playhead an eine Stelle, an der der Marker sichtbar ist.
2. Lege das **Viereck** um den Marker. Du kannst es mit der Maus verschieben und an der Ecke unten rechts vergrößern.
3. Klicke auf **Marker testen**. Es sollte **„Marker erkannt“** erscheinen.
4. Ein Bild ohne Marker sollte **„Kein Code im Bereich gefunden“** zeigen.
5. Dann **Kills finden**.

Der Bereich wird gespeichert.

---

## Tipps

- **Zu viele Clips?** Mache das Viereck kleiner und genauer.
- **Kills fehlen?** Das Viereck größer ziehen oder die Empfindlichkeit erhöhen.
- **Pause:** Die Analyse lässt sich pausieren und stoppen.
- **Von vorn:** Mit dem Pfeil im Player spielst du das Video von Anfang an ab.
- **Video schließen:** Mit dem ✕ im Player entfernst du das Video wieder aus dem Kill Finder.
- Die Wiedergabe im Programm hat **keinen Ton**.

---

## Häufige Probleme

**Beim Export kommt „Es fehlt ein H.264-Encoder“.**
Klicke auf „FFmpeg installieren“ oder gib `winget install Gyan.FFmpeg` in PowerShell ein.

**Die Mediathek ist leer.**
Prüfe in den Einstellungen, ob ein Importordner hinzugefügt ist. Fragcut sucht auch in Unterordnern.

**Windows blockiert die Installation.**
Siehe Installation, Schritt 3.

---

## Datenschutz

Fragcut verarbeitet alle Videos ausschließlich lokal. Es werden keine Daten gesendet.
Einstellungen werden unter `%APPDATA%\Fragcut` gespeichert.

---

## Verwendete Software

- FFmpeg (über JavaCV und als separates Programm) · LGPL/GPL
- OpenCV (über JavaCV) · Apache License 2.0
- JavaCV / JavaCPP · Apache License 2.0
- ZXing · Apache License 2.0
- Kotlin und Compose Multiplatform · Apache License 2.0

---

## Rechtliches

© 2026 ali.dev. Alle Rechte vorbehalten.
Die App darf privat genutzt werden. Der Quellcode ist nicht öffentlich. Eine Weitergabe der App oder des Quellcodes ohne Erlaubnis ist nicht gestattet.
