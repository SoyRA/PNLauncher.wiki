## Ayria folder not found or incomplete
- Tienes que descargar e instalar [ProjectNova](https://projectnova.us/community/resources/projectnova-core-system.2/).
  - Tu carpeta debería tener [este](https://i.imgur.com/3hygVh8.png) aspecto.

## PNLauncher.ini not found or incomplete
- El `PNLauncher.jar` tiene el `PNLauncher.ini` dentro, puedes intentar extraerlo manualmente (necesitarás [7-Zip](https://www.7-zip.org/), [WinRAR](https://www.winrar.es/) u otro) o copiar esto, pegarlo en el Bloc de notas y guardarlo como `PNLauncher.ini` en la misma carpeta donde tienes el `PNLauncher.jar`.
```ini
[GamePath]
IW5 = 
T6  = 
IW6 = 
S1  = 
H1  = 

[GameArgs]
IW5 = 
T6  = 
IW6 = 
S1  = 
H1  = 

[ExperimentalFeatures]
x64ID    = 0
Symlinks = 0
```

## Username.txt / UserID.txt not found
- Si has borrado ambos archivos, sólo tienes que crearlos manualmente: `Ayria\Assets\Platformwrapper\Username.txt` y `Ayria\Assets\Platformwrapper\UserID.txt`.

## Hago clic en PLAY pero no pasa nada
- Cierra todo e inicia `PNLauncher.bat`, luego revisa la consola para ver si hay algún mensaje de error.

## It will not be possible to generate Ayria/PNL/Logs/ln.exe.log
- Puedes intentar crear las carpetas, pero este error significaría que PNLauncher no tiene permisos para hacerlo por sí mismo.
  - Puedes iniciar `PNLauncher.bat` como administrador y probar qué sucede.

## Uhh we'll need that to live
- El `PNLauncher.jar` tiene `ln.exe`, `ExclFileList.txt` y `ExclFlrList.txt` dentro. Puedes intentar extraerlos manualmente o ejecutar `PNLauncher.bat` como administrador.
  - Los 3 archivos se extraen en `Ayria\PNL`.

## ExclFileList.txt and/or ExclFlrList.txt are modified
- Puedes hacer literalmente lo mismo que [arriba](#uhh-well-need-that-to-live), pero también puedes comprobar que ambos archivos tienen lo mismo que ves en [Ayria\PNL](../../PNLauncher/tree/main/PNLauncher/src/Ayria/PNL).

## No files have been detected in Ayria/PNL/H1/PrtlUpd
- Si tu CoD: MW R ya tiene la Actualización 1.4, puedes ignorar este mensaje.
  - De lo contrario, puedes leer [¿Qué es PrtlUpd?](../wiki/Frequently-Asked-Questions-es-ES#qué-es-prtlupd)
