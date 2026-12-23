# Painel de live

[English version](README.en.md)

App Flutter estilo **Stream Deck** para controlar o OBS pelo celular durante a live: troca de cenas com um toque, mixer de áudio e (em breve) macros. Feito para rodar num celular velho ao lado do teclado, falando com o OBS pela rede local via obs-websocket v5.

![Telas do app: Conectar, Cenas, Áudio, Macros e Ajustes](docs/images/telas.png)

> As imagens deste README são o **design do app** (canvas de design), não capturas de tela. O que já está implementado está na tabela de [status](#status).

O projeto nasceu do template [`base_clean_arch_bloc`](https://github.com/tecrodrigocastro/base_clean_arch_bloc) (Clean Architecture + BLoC) e é desenvolvido em live no canal [@redrodrigoc](https://www.youtube.com/@redrodrigoc).

## Status

| Tela | Rota | Estado |
|---|---|---|
| Conectar ao OBS | `/conectar` | Pronta: endereço, porta e senha, reconexão automática |
| Cenas | `/cenas` | Pronta: grade de cenas, troca no ar, atualiza por evento |
| Áudio | `/audio` | Pronta: mute, volume em dB e medidor por fonte |
| Macros | `/macros` | Em breve |
| Ajustes | `/ajustes` | Parcial: desconectar do OBS e catálogo do design system (debug) |

Ainda fora do app, mas já desenhado: card "Ao vivo" com timer e Encerrar, teclas rápidas (mic, gravar), "Procurar OBS na rede" e o layout em paisagem.

> **Atenção:** o fluxo com o OBS ainda não foi exercitado contra um OBS real em todas as telas. Se algo não aparecer (por exemplo a captura do PS5 ou do Mac na aba Áudio), abra uma issue ou veja [Áudio](#áudio).

## Telas

<table>
  <tr>
    <td align="center" width="20%"><img src="docs/images/conectar.png" alt="Tela Conectar ao OBS"><br><b>Conectar</b></td>
    <td align="center" width="20%"><img src="docs/images/cenas.png" alt="Tela de cenas com card Ao vivo"><br><b>Cenas</b></td>
    <td align="center" width="20%"><img src="docs/images/audio.png" alt="Tela de áudio com faders"><br><b>Áudio</b></td>
    <td align="center" width="20%"><img src="docs/images/macros.png" alt="Tela de macros"><br><b>Macros</b></td>
    <td align="center" width="20%"><img src="docs/images/ajustes.png" alt="Tela de ajustes"><br><b>Ajustes</b></td>
  </tr>
</table>

Na horizontal o app vira um Stream Deck de bolso: cenas em teclas grandes e o estado da live sempre visível ao lado.

![Cenas em paisagem](docs/images/cenas-paisagem.png)

## Como usar

1. No OBS, abra **Ferramentas > Configurações do servidor WebSocket** e ative o servidor (porta padrão `4455`). Defina uma senha.
2. Celular e PC precisam estar **na mesma rede Wi-Fi**.
3. Abra o app, informe o endereço do PC (ex.: `192.168.0.12`), a porta e a senha, e toque em **Conectar**.
4. Nas próximas vezes o app conecta sozinho. Para desligar isso, use **Desconectar** nos Ajustes.

> **Segurança:** use só em rede local e nunca exponha a porta `4455` na internet. A última conexão (endereço, porta e senha) fica salva em texto simples no armazenamento do app (`shared_preferences`).

### Áudio

O OBS não informa se uma fonte tem áudio, então a aba filtra pelo tipo da fonte (microfone, áudio do desktop, placas de captura, mídia e navegador). Se uma fonte não aparecer, inclua o tipo dela em `lib/src/app/features/audio/data/datasources/audio_input_kinds.dart`.

## Rodando o projeto

Requisitos: Flutter SDK `^3.5.1`.

```bash
git clone https://github.com/tecrodrigocastro/stream_deck_flutter.git
cd stream_deck_flutter
flutter pub get
flutter run
```

Plataformas e permissões para falar `ws://` na rede local:

- **Android:** `INTERNET` e `usesCleartextTraffic` no manifest.
- **iOS:** `NSAllowsLocalNetworking` e o texto de uso da rede local no `Info.plist`. Deployment target 15.0.

Build:

```bash
flutter build apk     # Android
flutter build ios     # iOS
```

## Design system RED

Escuro, vermelho "ao vivo" e rosa de destaque, com corte diagonal no canto superior direito. Fontes Chakra Petch (títulos e números) e Barlow (corpo), empacotadas em `assets/fonts/`, então funciona offline. Tokens, tema e 15 componentes `Red*Widget` ficam em `lib/src/core/design_system/` (veja o [README da pasta](lib/src/core/design_system/README.md)). Com o app em debug, **Ajustes > Design system** abre o catálogo na rota `/design-system`.

<table>
  <tr>
    <td><img src="docs/images/ds-cores.png" alt="Design system: cores"></td>
    <td><img src="docs/images/ds-tipografia.png" alt="Design system: tipografia"></td>
  </tr>
  <tr>
    <td><img src="docs/images/ds-componentes.png" alt="Design system: componentes"></td>
    <td><img src="docs/images/ds-icones.png" alt="Design system: ícones"></td>
  </tr>
</table>

## Arquitetura

Clean Architecture com BLoC, uma pasta por feature:

```
lib/
├── src/
│   ├── app/features/
│   │   ├── obs_connection/   # Conexão, handshake e reconexão automática
│   │   ├── scenes/           # Lista e troca de cenas
│   │   ├── audio/            # Mixer: mute, volume e medidor
│   │   ├── settings/         # Ajustes
│   │   ├── base/             # Shell com a barra de navegação
│   │   └── auth/             # Feature de referência do template (sem uso no app)
│   └── core/
│       ├── DI/               # get_it
│       ├── obs/              # IObsRequester: pedidos e eventos do OBS
│       ├── design_system/    # Tokens, tema e componentes Red*
│       ├── cache/ client_http/ errors/ extensions/ interfaces/ services/ utils/
├── app_widget.dart
├── main.dart
└── routes.dart
```

Cada feature segue `domain/` (entidades, DTOs, interfaces de repositório, usecases, validators), `data/` (models, datasources, repositórios) e `presentation/` (BLoC, páginas, widgets). O fluxo é:

```
UI -> BLoC -> UseCase -> Repository (interface) -> Repository (impl) -> DataSource -> OBS / armazenamento local
```

Pontos que valem conhecer:

- **Protocolo obs-websocket v5** em `obs_connection/`: Hello, Identify e Identified, com senha por SHA-256. As features `scenes` e `audio` dependem só de `IObsRequester` (`core/obs/`), nunca do WebSocket.
- **Result pattern:** repositórios e usecases retornam `AsyncResult<T>` (`result_dart`); só a camada `data` captura exceções.
- **DI central** em `lib/src/core/DI/dependency_injector.dart`.
- Convenções completas (nomes, SOLID, regra de dependência) em `.claude/rules/`.

### Stack

`flutter_bloc`, `equatable`, `get_it`, `go_router`, `result_dart`, `lucid_validation`, `shared_preferences`, `web_socket_channel`, `crypto`, `dio` (atrás de `core/client_http/`).

## Testes

```bash
flutter analyze
flutter test
flutter test --coverage
flutter test test/unit/audio/presentation/bloc/audio_bloc_test.dart   # um arquivo
```

Há testes unitários e de widget para `obs_connection`, `scenes`, `audio`, `auth` e o design system. O CI (`.github/workflows/integration.yaml`) roda análise e testes a cada push e PR; build e release só nas tags `v*.*.*` (detalhes em [`.github/README_CICD.pt-BR.md`](.github/README_CICD.pt-BR.md)).

## Trabalhando com IA

O projeto traz `CLAUDE.md`, `.claude/rules/` e a skill `new-feature` para o Claude Code (ou qualquer assistente que leia `CLAUDE.md`) conhecer a arquitetura. Novas features podem ser geradas com o [Mason](https://pub.dev/packages/mason_cli):

```bash
dart pub global activate mason_cli
mason get
mason make feature --feature_name macros --action_name run --fields "id:String,name:String" -o .
```

O app também tem o [Marionette MCP](https://github.com/leancodepl/marionette_mcp) ligado (só em debug): depois de `flutter run`, um agente conecta na URI `ws://` impressa no console e toca, digita, tira screenshot e lê logs. Veja a [documentação](https://github.com/leancodepl/marionette_mcp/blob/main/docs/getting-started.md).

## Contribuindo

1. Faça um fork
2. Crie uma branch (`git checkout -b feat/minha-feature`)
3. Faça os commits
4. Dê push na branch
5. Abra um Pull Request para a `main`

## Licença

MIT, veja [LICENSE](LICENSE).
