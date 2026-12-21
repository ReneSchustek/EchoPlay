# EchoPlay

**Hörspiel-Verwaltung für Windows:** Serien sammeln, den Hörstand behalten und Neues nicht verpassen.

**[English version](README.md)**

![Startseite mit Favoriten, Weiterhören und laufender Serie](docs/bilder/home.png)

## Wozu

Wer viele Hörspielfolgen hat, weiß irgendwann nicht mehr, wo er war, was fehlt und was neu erschienen ist.
EchoPlay liest die lokale Sammlung ein, holt Serien aus Spotify und Apple Music dazu, merkt sich die
Position in jeder Folge und zeigt Lücken und Neuerscheinungen.

## Funktionen

| Bereich | Umfang |
|---------|--------|
| Mediathek | Lokale Audiodateien und Serien aus Spotify und Apple Music, Suche, Filter, Sprungleiste |
| Wiedergabe | Acht Audioformate, Fortsetzen an der letzten Stelle, Fortschritt über die ganze Folge |
| Überblick | Neuerscheinungen, angekündigte Folgen, fehlende Folgen, Statistik |
| Pflege | Tag-Manager mit MusicBrainz, Umbenennen und Ordnen der Folgenordner |
| Mehrere Rechner | Abgleich über einen gemeinsamen Ordner, Datenpaket und Mediathek-Archiv |
| Oberfläche | Sechs Farbthemen, Deutsch und Englisch, Updates mit Signaturprüfung |

Alles Weitere, auch zu Sicherheit und Aufbau, steht in [docs/details.md](docs/details.md).

![Lokale Mediathek mit Serienkacheln](docs/bilder/library.png)

![Aufgeklappte Serie mit ihren Folgen](docs/bilder/episodes.png)

Die Aufnahmen zeigen eine Vorführsammlung aus gemeinfreien Titeln.

## Voraussetzungen

- Windows 10 (Build 19041) oder neuer
- Zum Entwickeln: .NET 10 SDK und Visual Studio mit WinUI-Workload

## Installation

Die `EchoPlay-Setup-vX.Y.Z.exe` der neuesten Version von
[GitHub Releases](https://github.com/ReneSchustek/EchoPlay/releases) herunterladen und ausführen. EchoPlay
installiert sich nach `C:\Program Files\EchoPlay` und fragt dafür einmal nach Adminrechten. .NET und das
Windows App SDK sind enthalten.

SmartScreen warnt, weil das Setup kein Windows-Codesignatur-Zertifikat trägt. Bei einem Download von Hand
den Hash mit dem Wert im Release-Text vergleichen:

```powershell
Get-FileHash .\EchoPlay-Setup-vX.Y.Z.exe -Algorithm SHA256
```

Der eingebaute Updater prüft Signatur und Hash selbst.

## Entwicklung

```powershell
git clone https://github.com/ReneSchustek/EchoPlay.git
cd EchoPlay
dotnet build EchoPlay.slnx
dotnet test EchoPlay.slnx
dotnet build src/EchoPlay.App/EchoPlay.App.csproj -p:Platform=x64 -p:WindowsPackageType=None
```

Danach `EchoPlay.App.exe` aus `src/EchoPlay.App/bin/x64/Debug/net10.0-windows10.0.19041.0/win-x64/` starten.
Zugangsdaten für Spotify werden in der App unter **Einstellungen → Online** eingetragen.

## Grenzen

- Nur Windows.
- Folgen beim Anbieter spielt EchoPlay nicht selbst ab, sondern öffnet sie in Spotify oder Apple Music.

## Lizenz

MIT, siehe [LICENSE](LICENSE). Die mitgelieferten Schriften Roboto Flex und Roboto Mono stehen unter der
SIL Open Font License 1.1, Lizenztexte in `src/EchoPlay.App/Assets/Fonts/`.
