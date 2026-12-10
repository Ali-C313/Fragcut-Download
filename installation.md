# Installation von Fragcut

<p align="center">
  <img src="images/icon.png" alt="Fragcut" width="96">
</p>

<p align="center">
  <a href="https://github.com/Ali-C313/Fragcut-Download/releases/latest/download/Fragcut-Setup.msi">
    <img src="https://img.shields.io/badge/Installer%20herunterladen-Fragcut--Setup.msi-2F8CFF?style=for-the-badge&logo=windows&logoColor=white" alt="Fragcut-Setup.msi herunterladen">
  </a>
</p>

## Voraussetzungen

- Windows 10 oder Windows 11 (64 Bit)
- Eine Internetverbindung für den Download und für FFmpeg
- Etwa 1 GB freier Speicher

## Installation unter Windows

1. Öffne die Seite [Latest Release](https://github.com/Ali-C313/Fragcut-Download/releases/latest).
2. Lade ausschließlich die Datei **Fragcut-Setup.msi** herunter. Oder klicke direkt auf den blauen Knopf oben, dann startet der Download sofort.
3. Starte den heruntergeladenen Installer mit einem Doppelklick.
4. Lege im Installationsassistenten den gewünschten Installationsordner fest.
5. Schließe die Installation ab und starte Fragcut über das Startmenü oder die Desktop-Verknüpfung.

Für die Installation sind in der Regel keine Administratorrechte nötig. Falls Windows trotzdem nachfragt, bestätige die Benutzerkontensteuerung.

### Hinweis zu Windows Defender SmartScreen

Fragcut besitzt derzeit noch kein kostenpflichtiges Code-Signing-Zertifikat. Windows kann deshalb beim Start des Installers folgende Meldung zeigen:

2. **Importordner:** Öffne **Einstellungen → Importordner → + Ordner hinzufügen** und wähle den Ordner mit deinen Aufnahmen.
3. **Exportordner:** Wähle unter **Exportordner** den Zielordner für die fertigen Clips.
4. **Mediathek:** Dort erscheinen deine Videos, das neueste zuerst.

## Updates

Fragcut sucht beim Start nach neuen Versionen. Klicke im Hinweis auf **Jetzt aktualisieren**. Fragcut lädt die Version, schließt sich und startet die Installation. Danach öffnest du Fragcut wieder. Deine Einstellungen bleiben erhalten.

Wenn das nicht klappt, lade die neueste `Fragcut-Setup.msi` über den Knopf oben herunter und starte sie.

## Bugs melden

Öffne in Fragcut links unten **Feedback**, wähle Bug, Idee oder Frage und beschreibe das Problem. Die Nachricht kommt direkt beim Entwickler an. Alternativ: [Issue auf GitHub eröffnen](https://github.com/Ali-C313/Fragcut-Download/issues/new) (öffentlich sichtbar).

## Deinstallation

Windows-Einstellungen → Apps → Installierte Apps → **Fragcut** → Deinstallieren.
Deine Einstellungen liegen unter `%APPDATA%\Fragcut` und bleiben erhalten, bis du den Ordner löschst.

## Probleme

| Problem | Lösung |
|---|---|
| Windows blockiert die Datei | **Weitere Informationen → Trotzdem ausführen** (siehe oben) |
| Mein Virenscanner meldet Fragcut | Nicht ausschalten. Datei prüfen (siehe oben) und mir den Namen der Meldung schicken |
| Export schlägt fehl | FFmpeg installieren (siehe „Erster Start“) |
| Mediathek ist leer | Importordner unter Einstellungen hinzufügen |
| Update startet nicht | Neueste `Fragcut-Setup.msi` herunterladen und starten |