# Pulso

App de música para **Android TV**, fork open source do [SimpMusic](https://github.com/maxrave-dev/SimpMusic) adaptado de app de celular para TV (projeto antes chamado SimpMusic TV).

## Download

Última versão de teste: **[Pulso TV v0.1.0 (debug)](https://github.com/Dokizer/Pulso/releases/tag/v0.1.0)**, APK direto [aqui](https://github.com/Dokizer/Pulso/raw/apk/pulso-tv-v0.1.0-debug.apk).

## Patches (aplicar nesta ordem)

### 1. `patches/fix-player-visionos.patch` — correção do player (dez/2026)

O player parou de tocar porque o primeiro cliente InnerTube usado pelo app, o `ANDROID_VR`, passou a receber **HTTP 403** do YouTube (desde ~17/08/2026), do primeiro byte ou depois de ~1 MiB. O probe do app só validava o começo do arquivo, então o stream "passava" e depois morria.

- usa o cliente `VISIONOS` primeiro (e remove o `ANDROID_VR`);
- probe profundo (lê uma janela depois de 1 MiB, ou a cauda em arquivos curtos);
- timeouts realistas para TV box;
- `MAX_BACKEND_RETRIES = 2` com retomada da posição, e o fallback WebView deixa de ser permanente na sessão;
- `visitorData` buscado fora da thread principal;
- testes de regressão em `PlaybackExtractionTest`.

### 2. `patches/02-faster-start.patch` — início de reprodução mais rápido

- partida otimista: sem probe de rede para o cliente preferido na 1ª tentativa (re-tentativas continuam validando a fundo);
- cache de streams por `videoId` (TTL a partir do `expire=` da URL) e pré-busca da próxima faixa da fila;
- buffer inicial do ExoPlayer de 1 s (antes 2,5 s);
- logs `[timing]` no logcat (tag `SimpMusicPlayer`) para medir cada fase.

### Como aplicar

```bash
git apply --check patches/fix-player-visionos.patch && git apply patches/fix-player-visionos.patch
git apply --check patches/02-faster-start.patch && git apply patches/02-faster-start.patch
./gradlew testDebugUnitTest
```

### Observações

- Os parâmetros do cliente `VISIONOS` (versão, `osVersion`, client-name 101) vêm do `_base.py` do yt-dlp e envelhecem; podem precisar de atualização periódica.
- Os patches foram validados apenas quanto à sintaxe (`kotlinc`) e a aplicação limpa (`git apply --check`); os testes precisam ser executados localmente com Gradle e o app testado na TV.
- Se ainda falhar, use `logcat` com as tags `SimpMusicStreamResolver` e `SimpMusicPlayer`.

## Telas

Interface atual, "Pulso" (tema escuro com verde-limão, navegação por D-pad, 1920x1080).

| Início | Buscar |
| --- | --- |
| ![Início](screenshots/01-inicio.png) | ![Buscar](screenshots/02-buscar.png) |

| Detalhes da playlist | Em reprodução |
| --- | --- |
| ![Detalhes da playlist](screenshots/03-detalhes-playlist.png) | ![Em reprodução](screenshots/04-em-reproducao.png) |

| Conectar contas |
| --- |
| ![Conectar contas](screenshots/05-conectar-contas.png) |
