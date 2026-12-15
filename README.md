<p align="center">
  <img src="images/banner.png" alt="Fragcut – Kills finden. Clips schneiden. Fertig." width="100%">
</p>

<p align="center">
  <a href="https://github.com/Ali-C313/Fragcut-Download/releases/latest/download/Fragcut-Setup.msi">
    <img src="https://img.shields.io/badge/Download-Fragcut--Setup.msi-2F8CFF?style=for-the-badge&logo=windows&logoColor=white" alt="Fragcut herunterladen">
  </a>
</p>

<p align="center">
  <img src="https://img.shields.io/github/v/release/Ali-C313/Fragcut-Download?style=flat-square&color=2F8CFF&label=Version" alt="Version">
  <img src="https://img.shields.io/github/downloads/Ali-C313/Fragcut-Download/total?style=flat-square&color=2F8CFF&label=Downloads" alt="Downloads">
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2F8CFF?style=flat-square" alt="Windows">
  <img src="https://img.shields.io/badge/läuft-lokal%20auf%20deinem%20PC-2F8CFF?style=flat-square" alt="Lokal">
</p>

**Fragcut** schneidet aus deinen Gameplay-Aufnahmen automatisch die Kill-Clips heraus.
Du wählst ein Video, Fragcut sucht die Kills, und du exportierst jeden Kill als kurzen Clip:
standardmäßig **10 Sekunden davor** und **5 Sekunden danach**, also 15 Sekunden lang.

Alles läuft **lokal auf deinem PC**. Deine Videos werden nirgendwo hochgeladen.

<p align="center">
  <img src="images/steps.png" alt="Video wählen, Kills finden, Clips exportieren" width="100%">
</p>

---

## Download und Installation

**[Fragcut-Setup.msi herunterladen](https://github.com/Ali-C313/Fragcut-Download/releases/latest/download/Fragcut-Setup.msi)** (ein Klick, der Download startet sofort). Alle Versionen findest du unter [Releases](https://github.com/Ali-C313/Fragcut-Download/releases).

Die ausführliche Anleitung steht in **[installation.md](installation.md)**. Kurz:

1. Lade `Fragcut-Setup.msi` herunter und starte sie.
2. Wenn Windows **„Der Computer wurde durch Windows geschützt“** zeigt: **Weitere Informationen → Trotzdem ausführen**.
3. Folge dem Installationsassistenten und starte Fragcut über das Startmenü.

---

## Funktionen

- Kill-Erkennung über den QR-Marker oder über das Kill-X im Fadenkreuz (**Beta**)
- **Aufnahme (Vorschau):** Oberfläche für die spätere Spielaufnahme mit Rückblick auf die letzten Minuten oder Daueraufnahme, Mikrofon und Spielton. Die Aufnahme selbst folgt mit einem späteren Update.
- Einstellbarer Erkennungsbereich direkt im Videobild
- Einstellbare Empfindlichkeit, Vorlauf und Nachlauf, dazu eigene Presets
- Mediathek mit Vorschau (mit Ton und Lautstärkeregler), Löschen in den Papierkorb und Öffnen im Kill Finder
- Mehrere Importordner, ein Exportordner
- Export als MP4 mit optionaler Größenbegrenzung (Standard: unter 20 MB), mit Bestätigung und Erfolgsmeldung
- Clips lassen sich vor dem Export benennen, zum Beispiel `-1 Omerta`
- Programmfarbe und App-Icon einstellbar
- **Automatische Updates**: Fragcut meldet sich beim Start, wenn eine neue Version da ist
- **Feedback aus der App**: Bugs melden, Ideen und Fragen direkt an den Entwickler

---

## Updates

Fragcut sucht beim Start nach einer neuen Version. Wenn es eine gibt, erscheint oben ein Hinweis mit **Jetzt aktualisieren**. Ein Klick lädt die neue Version und startet die Installation. Fragcut schließt sich dabei, danach öffnest du es wieder. Deine Einstellungen bleiben erhalten.
Abschalten oder von Hand prüfen kannst du es unter **Einstellungen → Updates**.

---

## Bugs melden und Feedback

Etwas funktioniert nicht oder du hast eine Idee? Öffne in Fragcut links unten **Feedback**, wähle Bug, Idee oder Frage und schreib, was los ist. Die Nachricht kommt direkt beim Entwickler an. Alternativ kannst du hier auf GitHub ein [Issue eröffnen](https://github.com/Ali-C313/Fragcut-Download/issues/new) (öffentlich sichtbar).

---

## FFmpeg (für den Export)

Für den Export als MP4 braucht Fragcut einen Video-Encoder. Der einfachste Weg:

- Klicke beim ersten Export auf den Knopf **„FFmpeg installieren“**, oder
- öffne PowerShell und gib `winget install Gyan.FFmpeg` ein.

Das musst du nur einmal machen.

---

## Erste Schritte

1. Öffne **Einstellungen** und klicke bei **Importordner** auf **+ Ordner hinzufügen**.
   Klicke dich in den Ordner mit deinen Aufnahmen und dann auf **Diesen Ordner verwenden**.
2. Wähle bei **Exportordner** den Ordner, in dem die fertigen Clips landen sollen.
3. Öffne die **Mediathek**. Ein Klick auf ein Bild öffnet eine Vorschau, mit **Im Kill Finder öffnen** lädst du das Video.
4. Im **Kill Finder** stellst du den **QR-Marker** ein (siehe unten) und klickst auf **Kills finden**.
5. Die gefundenen Kills erscheinen rechts. Gib den Clips Namen, wähle aus und klicke auf **Clips exportieren**.
   Bestätige im Fenster mit **Exportieren**. Mit **Fertig** geht es danach zurück zum Start.

---

## Den QR-Marker einstellen

Fragcut erkennt Kills am Marker, den dein Server im Bild einblendet (der QR- oder Barcode-Marker unten in der Bildmitte).

1. Ziehe den Playhead an eine Stelle, an der der Marker sichtbar ist.
2. Lege das **Viereck** um den Marker. Du kannst es verschieben und an der Ecke unten rechts vergrößern.
3. Klicke auf **Marker testen**. Es sollte **„Marker erkannt“** erscheinen.
4. Ein Bild ohne Marker sollte **„Kein Code im Bereich gefunden“** zeigen.
5. Dann **Kills finden**.

---

## Fadenkreuz-Erkennung (Beta)

Neben dem QR-Marker erkennt Fragcut Kills auch am **Kill-X im Fadenkreuz**. Das ist neu und noch eine **Beta**.

1. Wähle im Kill Finder unter **Erkennung** das **Fadenkreuz**.
2. Wähle die **Farbe**, die du im Spiel für das Kill-X eingestellt hast. Mit der **Pipette** klickst du die Farbe direkt im Bild auf das X.
3. Mit **Marker testen** prüfst du ein Bild mit Kill, dann **Kills finden**.

Das Kill-X wird nur in der Bildmitte gesucht. Prüfe die gefundenen Clips vor dem Export. Wenn Kills fehlen oder falsche Clips entstehen, melde das bitte über **Feedback** in der App (**Bug melden**) und schreibe dazu, welche Farbe du eingestellt hast.

---

## Download überprüfen

Du kannst prüfen, ob deine Datei genau die ist, die veröffentlicht wurde. Das sagt nichts über Schadsoftware aus, es zeigt nur, dass die Datei nicht verändert wurde.
Mehr dazu steht in **[installation.md](installation.md#download-überprüfen)**.

---

## Häufige Probleme

**Beim Export kommt „Es fehlt ein H.264-Encoder“.**
Klicke auf „FFmpeg installieren“ oder gib `winget install Gyan.FFmpeg` in PowerShell ein.

**Die Mediathek ist leer.**
Prüfe in den Einstellungen, ob ein Importordner hinzugefügt ist. Fragcut sucht auch in Unterordnern.

**Windows oder mein Virenscanner meldet etwas.**
Siehe [installation.md](installation.md#hinweis-zu-windows-defender-smartscreen). Schalte den Virenscanner nicht aus.

**Das Update startet nicht.**
Lade die neueste `Fragcut-Setup.msi` herunter und starte sie von Hand. Deine Einstellungen bleiben erhalten.

---

## Datenschutz

Fragcut verarbeitet alle Videos ausschließlich lokal. Es werden keine Videos oder persönlichen Daten gesendet.
Zwei Verbindungen ins Internet gibt es: die Suche nach Updates bei GitHub (abschaltbar unter Einstellungen → Updates) und das Feedback, **nur wenn du es selbst absendest**. Dabei geht nur dein Text, dein optionaler Kontakt und, wenn du es nicht abwählst, Fragcut-, Windows- und Java-Version mit.
Einstellungen werden unter `%APPDATA%\Fragcut` gespeichert.

---

## Verwendete Software

- FFmpeg (über JavaCV und als separates Programm) · LGPL/GPL
- OpenCV (über JavaCV) · Apache License 2.0
- JavaCV / JavaCPP · Apache License 2.0
- ZXing · Apache License 2.0
- JNA · Apache License 2.0 / LGPL
- Kotlin und Compose Multiplatform · Apache License 2.0

---

## Rechtliches

© 2026 ali.dev. Alle Rechte vorbehalten.
Die App darf privat genutzt werden. Der Quellcode ist nicht öffentlich. Eine Weitergabe der App oder des Quellcodes ohne Erlaubnis ist nicht gestattet.