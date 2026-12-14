# cubo-studio-ffmpeg

Cópia fixa dos builds estáticos do FFmpeg usados pela imagem do motor de vídeos do Cubo Studio.

Os autobuilds do [BtbN/FFmpeg-Builds](https://github.com/BtbN/FFmpeg-Builds) são apagados depois de cerca de duas
semanas, e o `Dockerfile` do motor fixa um build pela URL e pelo SHA-256. Quando o build sumia, a imagem deixava de ser
montada (404). Aqui cada build usado fica guardado como asset de uma release, sem alteração nos binários.

| Release | Origem | Arquivo |
|---|---|---|
| `n8.1.3-20261128` | BtbN `autobuild-2026-11-28-13-45` | `ffmpeg-n8.1.3-1004-g8524289d26-linux64-gpl-8.1.tar.xz` |

## Licença

FFmpeg com `--enable-gpl`: GPL v3 (veja `LICENSE.txt` dentro do pacote). O código-fonte correspondente está no
[FFmpeg](https://github.com/FFmpeg/FFmpeg) (commit `8524289d26`) e as receitas de build no
[BtbN/FFmpeg-Builds](https://github.com/BtbN/FFmpeg-Builds).
