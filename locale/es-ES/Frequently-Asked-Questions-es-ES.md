## ¿Debo iniciar siempre el PNLauncher.bat?
- Las primeras veces puede ser lo mejor, así puedes asegurarte de que todo está bien (porque la consola dirá más información que el propio Lanzador).
  - Pero si ya has visto que todo funciona bien, puedes iniciarlo usando el archivo `.jar`.

## ¿Cómo guardo mi nombre, ID, etc?
- El campo de texto se guarda cuando pulsas la tecla <kbd>Entrar</kbd> y la consola te dice que se ha guardado ([ejemplo](https://i.imgur.com/ds555P2.png)).

## ¿Dónde se guardan mis datos?
- Player Name : `Ayria\Assets\Platformwrapper\Username.txt`
- Player ID : `Ayria\Assets\Platformwrapper\UserID.txt`
- Game Path y Game Args : `PNLauncher.ini`
- Auto-Backup (si `Symlinks = 1`) : `Ayria\PNL\GameCodename`
- Otras cosas : `Ayria\Assets\Alwaysoffline\GameID`

## ¿Qué es GameCodename y GameID?
- [Mi forma de abreviar] Nombre del juego -> Nombre en clave oficial -> ID oficial del juego / ID de Demonware
  - [CoD: MW 3] Call of Duty: Modern Warfare 3 -> IW5 -> 18409
  - [CoD: BO II] Call of Duty: Black Ops II -> T6 -> 18397
  - [CoD: G] Call of Duty: Ghosts -> IW6 -> 5344
  - [CoD: AW] Call of Duty: Advanced Warfare -> S1 -> 5416
  - [CoD: MW R] Call of Duty: Modern Warfare Remastered -> H1 -> 5636

## ¿Qué es PrtlUpd?
- Se utiliza para CoD: MW R, la idea es que tengas los archivos de Steam actualizados y pongas unos cuantos archivos de la Actualización 1.4 en `Ayria\PNL\H1\PrtlUpd`.
  - De esta forma, tendrás tu juego original intacto mientras usas ~170 MB para la Actualización 1.4.
