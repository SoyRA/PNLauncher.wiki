## Requirements
- **Read before doing something**
- Windows 7 or higher
  - Tested with Windows 7 x86 and Windows 10 x64
- Java 8 or higher
  - Tested with Java 8 and Java 16 ([Liberica Full JDK](https://bell-sw.com/pages/downloads/))
- [ProjectNova Core System Beta 1.4](https://projectnova.us/community/resources/2) and the [Original Game](https://store.steampowered.com/)
  - Tested with games installed on `Steam\steamapps\common\Call of Duty XXX` but should work on any simple path and without special permissions (like `C:\Games\CoD XXX`)

## Normal mode
1. Download the latest version by clicking [PNL-Bin.zip](../releases).
2. Extract the contents of the file into the folder where you have the game installed.
3. Edit `PNLauncher.bat` and read what it says (edit Java path if necessary).
4. Run `PNLauncher.bat` and you're done.
    - Of course, edit your name, ID, etc. before clicking PLAY. :P 

## Experimental mode
1. Download the latest version by clicking [PNL-Bin.zip](../releases).
2. Extract the contents of the file into an empty folder (`C:\Games\PNLauncher` would be ideal).
3. Edit `PNLauncher.bat` and read what it says (edit Java path if necessary).
4. Run `PNLauncher.bat` and after seeing that `PNLauncher.ini` was generated, close everything.
5. Edit `PNLauncher.ini`, change `Symlinks = 0` to `1` and take the opportunity to edit the other values as well (such as defining the `[GamePath]` of each game).
6. If everything is OK, you will be able to run `PNLauncher.bat` and when selecting a game you will see a message about running as administrator (you must click YES for it to work) and you're done.
    - Of course, edit your name, ID, etc. before clicking PLAY. :P 
