# JARVIS · v0.6.5

**Windows 10 und 11 · x64** · [Setup herunterladen](https://github.com/UnlegitDr3ihorn/JARVIS-Downloads/raw/refs/tags/v0.6.5/JARVIS-Setup-0.6.5.exe) · [Als ZIP laden](https://github.com/UnlegitDr3ihorn/JARVIS-Downloads/archive/refs/tags/v0.6.5.zip) · [Fehler melden](https://github.com/UnlegitDr3ihorn/JARVIS-Downloads/issues/new/choose)

## Installieren oder aktualisieren

1. Beende eine laufende Version über das JARVIS-Symbol neben der Windows-Uhr. Offene Timer enden dabei.
2. Starte **JARVIS-Setup-0.6.5.exe** mit deinem üblichen Windows-Konto. Das Setup funktioniert nach dem Herunterladen offline. Bei einem Update ist keine vorherige Deinstallation nötig.
3. Öffne JARVIS im Startmenü. **Strg+J** öffnet die Leiste. Drücke **F2** für die Zentrale. Mit `hilfe` siehst du die Befehle.

Eine alte, manuell entpackte Kopie bleibt an ihrem bisherigen Ort. Nach der Umstellung nur die neue Installation verwenden. Der Installer ist nicht digital signiert. Bei unklarer Herkunft bitte nicht starten.

## Eigene Daten

Für die lokalen Funktionen brauchst du weder Phoenix noch BetterDiscord. Die Online-Funktionen brauchen deine eigenen Anmeldungen und die jeweilige Freigabe. Die App schützt die Anmeldedateien beim ersten Start im Windows-Profil. Der Datenordner `%LOCALAPPDATA%\jarvis` bleibt bei Updates und beim Deinstallieren erhalten. Auf einem neuen Gerät ist eine neue Anmeldung nötig.

## Fehler melden

Probleme oder Abstürze kannst du direkt unter [Fehler melden](https://github.com/UnlegitDr3ihorn/JARVIS-Downloads/issues/new/choose) eintragen:

- **Diagnosebericht:** In der Zentrale unter **Steuerung → Diagnose** oder in der Leiste mit `diagnose kopieren` (ohne Tokens, Namen oder Pfade).
- **Laufzeit-Log:** Unter `%LOCALAPPDATA%\jarvis\jarvis.log` (bzw. **Steuerung → Log**, Tray-Menü → **Logdatei öffnen** oder `log` in der Leiste). Vor dem Einfügen bitte prüfen, dass keine privaten Angaben enthalten sind.

## Datei überprüfen

SHA-256 von `JARVIS-Setup-0.6.5.exe`

```text
c14a4cd9c62705987fd124d63f0f5cf0587457e75c8621b58812a4f34f0c5705
```

Für den Vergleich in PowerShell im Downloadordner `Get-FileHash .\JARVIS-Setup-0.6.5.exe` ausführen. Die Prüfsumme erkennt eine veränderte Datei beim Vergleich. Sie ersetzt keine Signatur.
