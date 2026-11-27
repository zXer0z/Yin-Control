<div align="center">

<img src="docs/assets/yin-icon.png" width="96" alt="Yin Control">

# Yin Control

Motor de audio y consola DSP para [Yang Player](https://github.com/zXer0z/Yang-Player). Recibe el audio de Yang, lo procesa con FFmpeg en coma flotante de 64 bits y lo envía directo a la salida. Necesita root.

[![Release](https://img.shields.io/github/v/release/zXer0z/Yin-Control?style=flat-square&color=22C55E&label=release)](https://github.com/zXer0z/Yin-Control/releases/latest)
[![Descargas](https://img.shields.io/github/downloads/zXer0z/Yin-Control/total?style=flat-square&color=4C566A&label=descargas)](https://github.com/zXer0z/Yin-Control/releases)
![Android 12+](https://img.shields.io/badge/Android-12%2B-3DDC84?style=flat-square&logo=android&logoColor=white)
![ARM64](https://img.shields.io/badge/ARM64-only-4C566A?style=flat-square)
![Root](https://img.shields.io/badge/root-Magisk-00AF9C?style=flat-square&logo=magisk&logoColor=white)
[![Licencia](https://img.shields.io/badge/licencia-GPL--3.0-4C566A?style=flat-square)](LICENSE)

[**Descargar APK**](https://github.com/zXer0z/Yin-Control/releases/latest) · [Web del proyecto](https://zxer0z.github.io/Yin-Control/) · [Yang Player](https://github.com/zXer0z/Yang-Player)

</div>

<br>

<p align="center">
  <img src="docs/screenshots/sound.png" width="32%" alt="Pestaña Salida con selección de códec Bluetooth">
  <img src="docs/screenshots/eq.png" width="32%" alt="Ecualizador de 10 bandas">
  <img src="docs/screenshots/dynamics.png" width="32%" alt="Pestaña Dinámica con Sound Color FX">
</p>
<p align="center">
  <img src="docs/screenshots/space.png" width="32%" alt="Pestaña Espacio con crossfeed y surround">
  <img src="docs/screenshots/route.png" width="32%" alt="Pestaña Ruta con la telemetría de audio">
  <img src="docs/screenshots/configuration.png" width="32%" alt="Pestaña Sistema con temas y diagnóstico root">
</p>

## Cómo funciona

Yang decodifica la canción y le pasa el PCM a Yin por un canal local autenticado (Binder y socket Unix). Yin solo acepta la conexión si la firma del APK de Yang coincide con la esperada. Después aplica la cadena de efectos y reproduce por AudioTrack o en modo PCM directo, ya sea por altavoz, jack, USB o Bluetooth.

## Funciones

La app se divide en seis pestañas:

- **Salida**: perfiles distintos para altavoz, jack, Bluetooth y USB, con opción de perfil automático por dispositivo. Elige el códec Bluetooth (LDAC, aptX Adaptive, aptX o SBC), el motor de audio y la frecuencia de muestreo.
- **EQ**: ecualizador de 10 bandas (±12 dB) con faders, curva editable y modo paramétrico (frecuencia, Q, tipo de filtro y canal). Importa perfiles de AutoEQ o Equalizer APO y carga respuestas de impulso (`.wav` / `.irs`) para convolución.
- **Dinámica**: seis presets de un toque (Pure Hi-Fi, Bass Club, Vocal Studio, 3D Stage, Tube Warmth y Night Lounge), refuerzo de graves, claridad, compresor, limitador y saturación tipo válvula o cinta.
- **Espacio**: pensada para auriculares. Incluye crossfeed para reducir la fatiga, surround por efecto Haas, balance, ancho estéreo (mid/side) y ajuste de nivel y retardo por oído.
- **Ruta**: muestra por dónde pasa el audio, desde el archivo en Yang hasta el hardware (AudioTrack, AudioFlinger y parámetros ALSA). Sirve para comprobar si de verdad sale en modo directo y a qué formato.
- **Sistema**: temas, estado del root y diagnóstico.

Los medidores muestran niveles digitales en dBFS, no volumen real en dB SPL.

## Requisitos y compatibilidad

- Android 12 o superior, ARM64.
- Root con Magisk. LSPosed es opcional y habilita el modo directo por hook.
- Yang Player instalado y firmado con la clave que Yin espera (ver [Compilar](#compilar)).

Yin se desarrolla y prueba en un LG V60 ThinQ, y parte de sus funciones depende de ese hardware, como la ganancia del Quad DAC ESS (Normal, Alta impedancia, AUX). En otros teléfonos no está garantizado que funcionen el modo directo, las mismas rutas de audio ni el control del DAC. La salida USB todavía no se ha probado. Los detalles están en [límites del dispositivo](docs/yin-device-limits.md).

Yin solo procesa el audio que le envía Yang; no es un ecualizador para todo el sistema.

## Compilar

Necesitas JDK 17, Android SDK 36 (Build Tools 36.0.0) y NDK r27c (`27.2.12479018`). Define `JAVA_HOME` y `ANDROID_HOME`, o usa un `local.properties` con `sdk.dir`.

```powershell
git clone https://github.com/zXer0z/Yin-Control.git
cd Yin-Control
./tools/Prepare-DebugSigning.ps1
./tools/Fetch-Ndk.ps1          # solo si no tienes el NDK
./gradlew.bat :app:assembleRelease
```

El APK queda en `app/build/outputs/apk/release/`. En Linux/macOS usa `./gradlew`; si el NDK está en otra ruta, pasa `-PndkPath=...`.

El build se firma con `~/.android/debug.keystore`. Para que Yang y Yin se conecten, compila los dos con el mismo keystore o indica las huellas con `-PyangCertSha256=...` y `-PyinCertSha256=...`.

Más detalle en [docs/](docs): [cadena DSP](docs/yin-dsp.md), [ruta de audio](docs/yin-route.md) y [puente con Yang](docs/yin-bridge.md). La web, con un simulador de la consola, está en [`website/`](website) (Astro).

## Licencia

[GPL-3.0](LICENSE). Incluye FFmpegKit Audio 8.1.7 y Smart Exception 0.2.1 con sus propias licencias; la API de Xposed solo se usa al compilar. Ver [THIRD_PARTY.md](docs/THIRD_PARTY.md), [hashes de dependencias](docs/dependency-sha256.json) y [avisos incluidos en el APK](app/src/main/assets/licenses).
