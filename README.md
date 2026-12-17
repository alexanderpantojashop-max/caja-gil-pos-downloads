# Caja Ágil POS · Descargas

Instaladores oficiales de **Caja Ágil POS**. Aquí solo se publican los archivos de instalación y sus huellas SHA-256; el código fuente es privado.

## Qué se publica en cada versión

Cada versión es un *release* con la etiqueta `vX.Y.Z` y estos archivos:

| Archivo | Para |
| --- | --- |
| `caja-agil-pos-windows-x64-setup.exe` | Windows 10/11 de 64 bits |
| `caja-agil-pos-android.apk` | Celulares y tabletas Android |
| `*.sha256` | Huella para comprobar que el archivo no fue alterado |

Las versiones se registran en el panel administrativo, que indica cuál es la versión actual de cada plataforma.

## Comprobar un archivo descargado (Windows)

```powershell
Get-FileHash .\caja-agil-pos-windows-x64-setup.exe -Algorithm SHA256
```

El resultado debe coincidir con el contenido del archivo `.sha256` de la misma versión.
