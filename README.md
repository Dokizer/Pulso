# SimpMusic TV

Fork open source do [SimpMusic](https://github.com/maxrave-dev/SimpMusic) sendo adaptado de app de celular para **Android TV**.

## Correção do player de música (dez/2026)

O player parou de tocar porque o primeiro cliente InnerTube usado pelo app, o `ANDROID_VR`, passou a receber **HTTP 403** do YouTube (desde ~17/08/2026), do primeiro byte ou depois de ~1 MiB. O probe do app só validava o começo do arquivo, então o stream "passava" e depois morria.

O patch em [`patches/fix-player-visionos.patch`](patches/fix-player-visionos.patch) corrige isso:

- usa o cliente `VISIONOS` primeiro (e remove o `ANDROID_VR`);
- probe profundo (lê uma janela depois de 1 MiB, ou a cauda em arquivos curtos);
- timeouts realistas para TV box;
- `MAX_BACKEND_RETRIES = 2` com retomada da posição, e o fallback WebView deixa de ser permanente na sessão;
- `visitorData` buscado fora da thread principal;
- 5 testes novos de regressão em `PlaybackExtractionTest`.

### Como aplicar

```bash
git apply --check patches/fix-player-visionos.patch
git apply patches/fix-player-visionos.patch
./gradlew testDebugUnitTest
```

### Observações

- Os parâmetros do cliente `VISIONOS` (versão, `osVersion`, client-name 101) vêm do `_base.py` do yt-dlp e envelhecem; podem precisar de atualização periódica.
- O patch foi validado apenas quanto à sintaxe (`kotlinc`); os testes ainda precisam ser executados localmente com Gradle e o app testado na TV.
- Se ainda falhar, use `logcat` com as tags `SimpMusicStreamResolver` e `SimpMusicPlayer`.
