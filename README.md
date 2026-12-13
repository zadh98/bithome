# BitHome

Launcher Android con reproductor bit-perfect (ExoPlayer + motor DSD nativo DoP).

## Abrir y compilar
1. Android Studio (Ladybug o superior) -> Open -> carpeta `BitHome`.
2. SDK Manager -> SDK Tools: instalar **NDK (Side by side)** y **CMake**.
3. Si pide el Gradle wrapper, aceptar que lo genere (Gradle 8.9 o superior).
4. Ejecutar en un dispositivo con Android 8.0+ (bit-perfect del sistema: Android 14+ y DAC USB).
5. Ajustes -> Apps -> Apps predeterminadas -> App de inicio -> BitHome.

## Notas
- DSD (DSF/DFF) requiere un DAC USB compatible con DoP.
- APE/WavPack: compilar la extensión FFmpeg de Media3 y añadir el .aar en app/libs.
