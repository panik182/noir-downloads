# NOIR — downloads

Aplicativos para Windows. Este repositório tem só os arquivos para baixar; não contém código-fonte.

## NOIR Viewer 1.1.1

Player de galerias de fotos e vídeos com saída independente para um segundo monitor ou projetor. Interface em português, funciona offline e sem conta.

**[Baixar NOIR-Viewer-1.1.1.exe](https://github.com/panik182/noir-downloads/releases/download/viewer-v1.1.1/NOIR-Viewer-1.1.1.exe)** (111,5 MB)

- **Requisitos:** Windows 10 ou 11, 64 bits. Não precisa instalar .NET nem VLC.
- **Como abrir:** baixe o `.exe` e dê duplo clique. É um arquivo único, sem instalação (na primeira abertura ele extrai os componentes para a pasta temporária do Windows).
- **Uso básico:** arraste fotos, vídeos ou pastas para a janela e clique em **Play**. **Tela Extra** abre a saída independente (F11 alterna tela cheia, Esc volta). Organize o conteúdo em SETs e cenas; tudo é salvo automaticamente em `%APPDATA%\NOIR Viewer`.
- **Formatos:** JPG, PNG, BMP, WebP estático; MP4, MOV, MKV, AVI, WebM, WMV (conforme o codec do arquivo).

SHA-256: `0476976e6538ee09ddc0114a53fc3f85d9bcf19477df65890f6b6afb2b13c8cd`

## Noir Visualizer 1.19.4

Gera vídeos de visualizador de música (MP4) para YouTube e redes: preset, mídia, ajustes, preview e exportação em até 4K, em 16:9, 9:16, 1:1 ou 4:5.

**[Baixar Noir-Visualizer-1.19.4-portable.exe](https://github.com/panik182/noir-downloads/releases/download/visualizer-v1.19.4/Noir-Visualizer-1.19.4-portable.exe)** (92,4 MB)

- **Requisitos:** Windows 10 ou 11, 64 bits, e **[FFmpeg](https://ffmpeg.org/download.html) instalado à parte** (não vem junto). O app procura no PATH ou você aponta o executável.
- **Opcional:** [whisper.cpp](https://github.com/ggml-org/whisper.cpp) e um modelo `ggml-*.bin`, só para sincronizar letra pela voz.
- **Como abrir:** baixe o `.exe` e dê duplo clique. É portátil, sem instalação.

SHA-256: `17392e5c3db8c4d69f0dd987cbe00a53ada41809b3f5bec225e30cbb073a5141`

## Aviso do Windows SmartScreen

Os executáveis **não têm assinatura digital**, então o Windows pode exibir "O Windows protegeu o computador". Se você baixou daqui e o SHA-256 confere, clique em **Mais informações → Executar assim mesmo**. Para conferir, no PowerShell:

```powershell
Get-FileHash .\nome-do-arquivo.exe -Algorithm SHA256
```

## Componentes de terceiros

Cada componente pertence aos seus autores e segue a própria licença. Os apps não são afiliados a esses projetos.

### NOIR Viewer

| Componente | Versão | Licença |
| --- | --- | --- |
| [LibVLCSharp](https://github.com/videolan/libvlcsharp) | 3.10.2 | [LGPL-2.1-or-later](https://github.com/videolan/libvlcsharp/blob/3.x/LICENSE) |
| [LibVLC e plugins (VideoLAN.LibVLC.Windows)](https://code.videolan.org/videolan/vlc/-/tree/3.0.24) | 3.0.24 | [LGPL-2.1-or-later](https://github.com/videolan/vlc/blob/3.0.24/COPYING.LIB); alguns módulos (ex.: x264) são [GPL-2.0-or-later](https://github.com/videolan/vlc/blob/3.0.24/COPYING) |
| [SkiaSharp](https://github.com/mono/SkiaSharp) / [Skia](https://skia.org) | 3.119.4 | [MIT](https://github.com/mono/SkiaSharp/blob/main/LICENSE.md) / [BSD-3-Clause](https://github.com/google/skia/blob/main/LICENSE) |
| [.NET Runtime](https://github.com/dotnet/runtime/tree/v8.0.34), [WPF](https://github.com/dotnet/wpf/tree/v8.0.34), [Windows Forms](https://github.com/dotnet/winforms/tree/v8.0.34) | 8.0.34 | MIT |

Código-fonte do VLC 3.0.24 e das bibliotecas que ele usa: [vlc](https://github.com/videolan/vlc/tree/3.0.24), [contrib](https://github.com/videolan/vlc/tree/3.0.24/contrib/src), [empacotamento NuGet](https://code.videolan.org/videolan/libvlc-nuget).

### Noir Visualizer

| Componente | Versão | Licença |
| --- | --- | --- |
| [Electron](https://github.com/electron/electron) | 44.0.0 | [MIT](https://github.com/electron/electron/blob/main/LICENSE) |
| [Chromium e Node.js](https://www.chromium.org) (dentro do Electron, inclui `ffmpeg.dll` sob LGPL-2.1) | — | BSD e outras; lista completa em `LICENSES.chromium.html`, incluído no pacote |
| [React, React DOM](https://github.com/facebook/react) e scheduler | 19.2.8 / 0.27.0 | [MIT](https://github.com/facebook/react/blob/main/LICENSE) |
| [fourier-transform](https://www.npmjs.com/package/fourier-transform) | 2.4.1 | MIT |
