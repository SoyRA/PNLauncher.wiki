## Requisitos
- **Lee antes de hacer algo**
- Windows 7 o superior
  - Probado con Windows 7 x86 y Windows 10 x64
- Java 8 o superior
  - Probado con Java 8 y Java 16 ([Liberica Full JDK](https://bell-sw.com/pages/downloads/))
- [ProjectNova Core System Beta 1.4](https://projectnova.us/community/resources/2) y el [Juego Original](https://store.steampowered.com/)
  - Probado con juegos instalados en `Steam\steamapps\common\Call of Duty XXX` pero debería funcionar en cualquier ruta simple y sin permisos especiales (como `C:\Juegos\CoD XXX`)

## Modo normal
1. Descarga la última versión haciendo click en [PNL-Bin.zip](../releases).
2. Extrae el contenido del archivo en la carpeta donde tengas el juego instalado.
3. Edita `PNLauncher.bat` y lee lo que dice (edita la ruta de Java si fuera necesario).
4. Inicia `PNLauncher.bat` y ya está.
    - Obviamente, edita tu nombre, ID, etc. antes de hacer click en PLAY. :P 

## Modo experimental
1. Descarga la última versión haciendo click en [PNL-Bin.zip](../releases).
2. Extrae el contenido del archivo en una carpeta vacía (`C:\Juegos\PNLauncher` sería lo ideal).
3. Edita `PNLauncher.bat` y lee lo que dice (edita la ruta de Java si fuera necesario).
4. Inicia `PNLauncher.bat` y después de ver que se ha generado `PNLauncher.ini`, cierra todo.
5. Edita `PNLauncher.ini`, cambia `Symlinks = 0` a `1` y aprovecha también para editar los demás valores (como definir el `[GamePath]` de cada juego).
6. Si todo está bien, podrás iniciar `PNLauncher.bat` y al seleccionar un juego verás un mensaje sobre iniciar como administrador (debes hacer click en SI para que funcione) y ya está.
    - Obviamente, edita tu nombre, ID, etc. antes de hacer click en PLAY. :P 
