# Mi Portapapeles

Historial local del portapapeles para macOS. Guarda hasta 50 elementos entre textos, imágenes y referencias a archivos, con un límite total de 32 MB.

## Instalación

Descarga [Mi-Portapapeles.zip](https://github.com/eduardomer0408/mi-portapapeles/releases/download/v1.0/Mi-Portapapeles.zip), descomprímelo y mueve **Mi Portapapeles** a Aplicaciones. Esta descarga requiere un Mac con Apple Silicon y macOS 14 o posterior. La app tiene firma local y carece de notarización de Apple.

## Uso

1. Abre la app y copia algo con **⌘C**.
2. Pulsa **Control + Opción + V** o haz clic en **Mis copias** en la barra de menús.
3. Selecciona un elemento y pégalo con **⌘V**.

El historial se guarda en tu Mac. Puedes vaciarlo desde **Mis copias → Borrar historial…**.

## Compilación

En macOS, con las herramientas de línea de comandos de Xcode instaladas, ejecuta desde la raíz del repositorio:

```sh
app="build/Mi Portapapeles.app"
mkdir -p "$app/Contents/MacOS"
cp Info.plist "$app/Contents/"
swiftc -O MiPortapapeles.swift -o "$app/Contents/MacOS/MiPortapapeles"
codesign --force --sign - "$app"
open "$app"
```
