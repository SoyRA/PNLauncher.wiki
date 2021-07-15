## Ayria folder not found or incomplete
- You have to download and install [ProjectNova](https://projectnova.us/community/resources/projectnova-core-system.2/).
  - Your folder should look like [this](https://i.imgur.com/3hygVh8.png).

## PNLauncher.ini not found or incomplete
- The `PNLauncher.jar` has the `PNLauncher.ini` inside, you can try to extract it manually (you will need [7-Zip](https://www.7-zip.org/), [WinRAR](https://www.rarlab.com/) or other) or copy this, paste it into Notepad and save it as `PNLauncher.ini` in the same folder where you have the `PNLauncher.jar`.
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
- If you deleted both files, just create them manually: `Ayria\Assets\Platformwrapper\Username.txt` and `Ayria\Assets\Platformwrapper\UserID.txt`.

## I click PLAY but nothing happens
- Close everything and run `PNLauncher.bat`, then check the console for any error messages.

## It will not be possible to generate Ayria/PNL/Logs/ln.exe.log
- You can try to create the folders, but this error would mean that PNLauncher didn't have permissions to do it by itself.
  - You can run `PNLauncher.bat` as administrator and test what happens.

## Uhh we'll need that to live
- The `PNLauncher.jar` has `ln.exe`, `ExclFileList.txt` and `ExclFlrList.txt` inside. You can try to extract them manually or run `PNLauncher.bat` as administrator.
  - The 3 files are extracted in `Ayria\PNL`.

## ExclFileList.txt and/or ExclFlrList.txt are modified
- You can literally do the same as [above](#uhh-well-need-that-to-live), but you can also check that both files have the same thing you see in [Ayria\PNL](../../PNLauncher/tree/main/PNLauncher/src/Ayria/PNL).

## No files have been detected in Ayria/PNL/H1/PrtlUpd
- If your CoD: MW R already has 1.4 Update, you can ignore this message.
  - Otherwise, you can read [What is PrtlUpd?](../wiki/Frequently-Asked-Questions#what-is-prtlupd)
