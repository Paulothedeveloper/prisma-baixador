# PRISMA Baixador

> **Este aplicativo agora faz parte do [PRISMA-showcase](https://github.com/Paulothedeveloper/PRISMA-showcase).** Baixe por lá. Este repositório fica arquivado, só para quem já tem o aplicativo instalado.

Aplicativo Android que salva vídeo ou áudio de um link direto na galeria. Tudo roda no aparelho.

## Como usar

1. Baixe o APK na [versão mais recente](https://github.com/Paulothedeveloper/PRISMA-showcase/releases/tag/android-v1.4.0). Na dúvida, escolha o arquivo `universal`.
2. Abra o arquivo no celular e permita a instalação.
3. Cole o link no aplicativo, ou use Compartilhar em outro aplicativo, e escolha vídeo ou áudio.

O arquivo aparece em `Download/PRISMA`. Precisa do Android 8 ou mais novo.

Baixe apenas o que é seu ou o que você tem permissão para usar.

Este é o companheiro de bolso do [PRISMA](https://paulocodex.com/prisma), o gerenciador de acervo para quem edita vídeo no Windows. Dúvidas: contato@paulocodex.com

## Build

```bash
# JDK 17 (Android Studio JBR) + Android SDK 35
./gradlew.bat assembleDebug        # APK de teste  -> app/build/outputs/apk/debug/
./gradlew.bat assembleRelease      # APK de release (por ABI + universal)
```

APK universal serve pra sideload sem saber a arquitetura. Splits por ABI reduzem tamanho.

## Stack
Kotlin 2.0.21 · Jetpack Compose (Material3) · minSdk 26 / targetSdk 35 · AGP 8.7.3 · Gradle 8.14.

## Estrutura
- `App.kt` — inicializa o motor (yt-dlp/ffmpeg) em background na abertura.
- `Downloader.kt` — envolve o yt-dlp; baixa em pasta do app e exporta pro MediaStore (Download/PRISMA).
- `DownloadService.kt` — foreground service, fila **serial**, notificação com progresso, erros em PT.
- `DownloadRepository.kt` — estado único da fila (StateFlow); UI observa.
- `MainActivity.kt` — UI Compose (campo de link, colar, vídeo/áudio, lista com progresso/cancelar).
- `ui/Theme.kt` — identidade PRISMA dark.
