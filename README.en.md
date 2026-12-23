# Live panel

[Versão em português](README.md)

A **Stream Deck**-style Flutter app that controls OBS from your phone during a live stream: one-tap scene switching, an audio mixer and (soon) macros. Built to run on an old phone next to the keyboard, talking to OBS over the local network through obs-websocket v5.

![App screens: Connect, Scenes, Audio, Macros and Settings](docs/images/telas.png)

> The images in this README are the **app design** (design canvas), not screenshots. What is already implemented is in the [status](#status) table.

The project started from the [`base_clean_arch_bloc`](https://github.com/tecrodrigocastro/base_clean_arch_bloc) template (Clean Architecture + BLoC) and is developed live on [@redrodrigoc](https://www.youtube.com/@redrodrigoc).

## Status

| Screen | Route | State |
|---|---|---|
| Connect to OBS | `/conectar` | Done: host, port and password, automatic reconnection |
| Scenes | `/cenas` | Done: scene grid, switch on air, updates from OBS events |
| Audio | `/audio` | Done: mute, volume in dB and level meter per source |
| Macros | `/macros` | Coming soon |
| Settings | `/ajustes` | Partial: disconnect from OBS and design system catalog (debug) |

Designed but not in the app yet: the "Live" card with timer and End, quick keys (mic, record), "Find OBS on the network" and the landscape layout.

> **Heads up:** the OBS flow has not been exercised against a real OBS on every screen. If something is missing (for example the PS5 or Mac capture on the Audio tab), open an issue or see [Audio](#audio).

## Screens

<table>
  <tr>
    <td align="center" width="20%"><img src="docs/images/conectar.png" alt="Connect to OBS screen"><br><b>Connect</b></td>
    <td align="center" width="20%"><img src="docs/images/cenas.png" alt="Scenes screen with Live card"><br><b>Scenes</b></td>
    <td align="center" width="20%"><img src="docs/images/audio.png" alt="Audio screen with faders"><br><b>Audio</b></td>
    <td align="center" width="20%"><img src="docs/images/macros.png" alt="Macros screen"><br><b>Macros</b></td>
    <td align="center" width="20%"><img src="docs/images/ajustes.png" alt="Settings screen"><br><b>Settings</b></td>
  </tr>
</table>

In landscape the app becomes a pocket Stream Deck: big scene keys with the stream state always visible on the side.

![Scenes in landscape](docs/images/cenas-paisagem.png)

## Usage

1. In OBS, open **Tools > WebSocket Server Settings** and enable the server (default port `4455`). Set a password.
2. Phone and PC must be on the **same Wi-Fi network**.
3. Open the app, enter the PC address (e.g. `192.168.0.12`), the port and the password, then tap **Connect** (*Conectar*).
4. Next time the app connects by itself. To turn that off, use **Disconnect** in Settings.

> **Security:** use it on the local network only and never expose port `4455` to the internet. The last connection (host, port and password) is stored as plain text in the app storage (`shared_preferences`).

### Audio

OBS does not say whether a source has audio, so the tab filters by source kind (microphone, desktop audio, capture cards, media and browser). If a source does not show up, add its kind to `lib/src/app/features/audio/data/datasources/audio_input_kinds.dart`.

## Running the project

Requirements: Flutter SDK `^3.5.1`.

```bash
git clone https://github.com/tecrodrigocastro/stream_deck_flutter.git
cd stream_deck_flutter
flutter pub get
flutter run
```

Platform setup for plain `ws://` on the local network:

- **Android:** `INTERNET` and `usesCleartextTraffic` in the manifest.
- **iOS:** `NSAllowsLocalNetworking` and the local network usage text in `Info.plist`. Deployment target 15.0.

Build:

```bash
flutter build apk     # Android
flutter build ios     # iOS
```

## RED design system

Dark, "live" red and a pink accent, with a diagonal cut on the top-right corner. Chakra Petch (titles and numbers) and Barlow (body) are bundled in `assets/fonts/`, so it works offline. Tokens, theme and 15 `Red*Widget` components live in `lib/src/core/design_system/` (see the [folder README](lib/src/core/design_system/README.md), in Portuguese). In debug, **Settings > Design system** opens the catalog at `/design-system`.

<table>
  <tr>
    <td><img src="docs/images/ds-cores.png" alt="Design system: colors"></td>
    <td><img src="docs/images/ds-tipografia.png" alt="Design system: typography"></td>
  </tr>
  <tr>
    <td><img src="docs/images/ds-componentes.png" alt="Design system: components"></td>
    <td><img src="docs/images/ds-icones.png" alt="Design system: icons"></td>
  </tr>
</table>

## Architecture

Clean Architecture with BLoC, one folder per feature:

```
lib/
├── src/
│   ├── app/features/
│   │   ├── obs_connection/   # Connection, handshake and automatic reconnection
│   │   ├── scenes/           # Scene list and switching
│   │   ├── audio/            # Mixer: mute, volume and meter
│   │   ├── settings/         # Settings
│   │   ├── base/             # Shell with the navigation bar
│   │   └── auth/             # Template reference feature (unused by the app)
│   └── core/
│       ├── DI/               # get_it
│       ├── obs/              # IObsRequester: OBS requests and events
│       ├── design_system/    # Tokens, theme and Red* components
│       ├── cache/ client_http/ errors/ extensions/ interfaces/ services/ utils/
├── app_widget.dart
├── main.dart
└── routes.dart
```

Each feature follows `domain/` (entities, DTOs, repository interfaces, usecases, validators), `data/` (models, datasources, repositories) and `presentation/` (BLoC, pages, widgets). The flow is:

```
UI -> BLoC -> UseCase -> Repository (interface) -> Repository (impl) -> DataSource -> OBS / local storage
```

Worth knowing:

- **obs-websocket v5 protocol** in `obs_connection/`: Hello, Identify and Identified, with SHA-256 password auth. The `scenes` and `audio` features depend only on `IObsRequester` (`core/obs/`), never on the WebSocket.
- **Result pattern:** repositories and usecases return `AsyncResult<T>` (`result_dart`); only the `data` layer catches exceptions.
- **Central DI** in `lib/src/core/DI/dependency_injector.dart`.
- Full conventions (naming, SOLID, dependency rule) in `.claude/rules/`.

### Stack

`flutter_bloc`, `equatable`, `get_it`, `go_router`, `result_dart`, `lucid_validation`, `shared_preferences`, `web_socket_channel`, `crypto`, `dio` (behind `core/client_http/`).

## Tests

```bash
flutter analyze
flutter test
flutter test --coverage
flutter test test/unit/audio/presentation/bloc/audio_bloc_test.dart   # single file
```

There are unit and widget tests for `obs_connection`, `scenes`, `audio`, `auth` and the design system. CI (`.github/workflows/integration.yaml`) runs analysis and tests on every push and PR; build and release only on `v*.*.*` tags (details in [`.github/README_CICD.md`](.github/README_CICD.md)).

## Working with AI

The project ships `CLAUDE.md`, `.claude/rules/` and the `new-feature` skill so Claude Code (or any assistant that reads `CLAUDE.md`) knows the architecture. New features can be generated with [Mason](https://pub.dev/packages/mason_cli):

```bash
dart pub global activate mason_cli
mason get
mason make feature --feature_name macros --action_name run --fields "id:String,name:String" -o .
```

The app also has [Marionette MCP](https://github.com/leancodepl/marionette_mcp) wired in (debug only): after `flutter run`, an agent connects to the `ws://` URI printed in the console and can tap, type, take screenshots and read logs. See the [docs](https://github.com/leancodepl/marionette_mcp/blob/main/docs/getting-started.md).

## Contributing

1. Fork the project
2. Create a branch (`git checkout -b feat/my-feature`)
3. Commit your changes
4. Push to the branch
5. Open a Pull Request against `main`

## License

MIT, see [LICENSE](LICENSE).
