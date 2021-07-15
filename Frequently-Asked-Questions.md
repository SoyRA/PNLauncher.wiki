## Should I always run PNLauncher.bat?
- The first few times may be the best, so you can make sure that everything is OK (because the console will say more info than the Launcher itself).
  - But if you already saw that everything works fine, you can run it using the `.jar` file.

## How to save my name, ID, etc?
- The text field is saved when you press the <kbd>Enter</kbd> key and the console tells you that it was saved ([example](https://i.imgur.com/ds555P2.png)).

## Where is my data saved?
- Player Name : `Ayria\Assets\Platformwrapper\Username.txt`
- Player ID : `Ayria\Assets\Platformwrapper\UserID.txt`
- Game Path and Game Args : `PNLauncher.ini`
- Auto-Backup (if `Symlinks = 1`) : `Ayria\PNL\GameCodename`
- Other things : `Ayria\Assets\Alwaysoffline\GameID`

## What is GameCodename and GameID?
- [My way of abbreviating it] Game name -> Official codename -> Official Game ID / Demonware ID
  - [CoD: MW 3] Call of Duty: Modern Warfare 3 -> IW5 -> 18409
  - [CoD: BO II] Call of Duty: Black Ops II -> T6 -> 18397
  - [CoD: G] Call of Duty: Ghosts -> IW6 -> 5344
  - [CoD: AW] Call of Duty: Advanced Warfare -> S1 -> 5416
  - [CoD: MW R] Call of Duty: Modern Warfare Remastered -> H1 -> 5636

## What is PrtlUpd?
- It's used for CoD: MW R, the idea is that you have the Steam files updated and put a few 1.4 Update files in `Ayria\PNL\H1\PrtlUpd`.
  - This way, you'll have your original game untouched while using ~170 MB for 1.4 Update.
