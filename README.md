# EchoPlay

**Audio drama library for Windows:** collect series, keep your listening position and catch new releases.

**[Deutsche Fassung](README.de.md)**

![Start page with favourites, continue listening and the current series](docs/bilder/home.png)

## Why

With hundreds of audio drama episodes you lose track of where you stopped, what is missing and what is new.
EchoPlay scans your local collection, adds series from Spotify and Apple Music, remembers the position in
every episode and shows gaps and new releases.

## Features

| Area | Scope |
|------|-------|
| Library | Local audio files plus series from Spotify and Apple Music, search, filters, letter bar |
| Playback | Eight audio formats, resume where you left off, progress across the whole episode |
| Overview | New releases, announced episodes, missing episodes, statistics |
| Maintenance | Tag manager with MusicBrainz lookup, renaming and arranging episode folders |
| Several PCs | Sync through a shared folder, data package and library archive |
| Interface | Six colour themes, German and English, signature-checked updates |

Details on features, security and architecture are in [docs/details.md](docs/details.md) (German).

![Local library with series tiles](docs/bilder/library.png)

![Expanded series with its episodes](docs/bilder/episodes.png)

The screenshots show a demo collection of public domain titles with the German interface.

## Requirements

- Windows 10 (build 19041) or later
- For development: .NET 10 SDK and Visual Studio with the WinUI workload

## Installation

Download `EchoPlay-Setup-vX.Y.Z.exe` of the latest version from
[GitHub Releases](https://github.com/ReneSchustek/EchoPlay/releases) and run it. EchoPlay installs to
`C:\Program Files\EchoPlay` and asks for administrator rights once. .NET and the Windows App SDK are included.

SmartScreen warns because the setup has no Windows code signing certificate. If you download it by hand,
compare the hash with the value in the release notes:

```powershell
Get-FileHash .\EchoPlay-Setup-vX.Y.Z.exe -Algorithm SHA256
```

The built-in updater checks signature and hash itself.

## Development

```powershell
git clone https://github.com/ReneSchustek/EchoPlay.git
cd EchoPlay
dotnet build EchoPlay.slnx
dotnet test EchoPlay.slnx
dotnet build src/EchoPlay.App/EchoPlay.App.csproj -p:Platform=x64 -p:WindowsPackageType=None
```

Then start `EchoPlay.App.exe` from `src/EchoPlay.App/bin/x64/Debug/net10.0-windows10.0.19041.0/win-x64/`.
Spotify credentials are entered in the app under **Settings → Online**.

## Limitations

- Windows only.
- EchoPlay does not play provider episodes itself, it opens them in Spotify or Apple Music.

## License

MIT, see [LICENSE](LICENSE). The bundled fonts Roboto Flex and Roboto Mono are licensed under the SIL Open
Font License 1.1, license texts in `src/EchoPlay.App/Assets/Fonts/`.
