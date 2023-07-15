## NOTE: This is unsupported and may break at any point in the future. The recommended way will always be to use Windows.

## This is a very technical guide, so it most likely will be easier to use a Windows VM
--------------------------------------
### **Requirements:**

1) Apple ID/Developer Account
2) MacOS Sonoma Beta 3 or higher
3) Apple Silicon Mac
4) 30GB+ free storage
5) Rosetta2 installed (`softwareupdate --install-rosetta`)
6) x86 VC Redistributables: https://aka.ms/vs/17/release/vc_redist.x86.exe
7) Flash player 11: https://archive.org/download/flashplayerarchive/get/flashplayer/installers/archive/fp_11.3.300.257_archive.zip/fp_11.3.300.257_archive%2F11_3r300_257%2Fflashplayer11_3r300_257_winax.exe
8) HKO_Launcher: https://github.com/HelloKittyOnline/HKO-re/releases

### **Install steps:**

**1)** Download the Game Porting toolkit from here: `https://developer.apple.com/games/`

You may be asked to create a developer account using your Apple ID. It’s free and allows you to install other tools as needed.

**2)** Follow the instructions here for installing homebrew: `https://www.applegamingwiki.com/wiki/Game_Porting_Toolkit`

Make sure that you also follow the `Optionally retain both ARM64 and x86 versions of Brew` instructions. It makes things easier later on.

**3)** Follow the `build` instructions on the same page.

This should take anywhere between an hour and three hours depending on your internet speed and which processor you have. On my M2 MacBook Air, it took about 90 minutes, but a Mac Studio with an M1 Max took about 40 minutes.

**4)** Mount the Game Porting Toolkit dmg and run the following two commands in the same terminal you’ve been using:
```
ditto /Volumes/Game\ Porting\ Toolkit-1.0/lib/ `brew --prefix game-porting-toolkit`/lib/
cp /Volumes/Game\ Porting\ Toolkit*/gameportingtoolkit* /usr/local/bin
```

**5)** Exit the terminal window

**6)** Open a new terminal window

**7)** Run arch -x86_64 zsh to move back into an intel shell
**8)** Run the following:
```
WINEPREFIX=~/hko `brew --prefix game-porting-toolkit`/bin/wine64 winecfg
```
This will bring up the wine config menu (We will be coming back to this).

**9)** Change the Windows version to Windows 10

**10)** Close the terminal so your changes take effect

**11)** Open a new terminal window and run arch -x86_64 zsh

**12)** Install the x86 redistributables you previously downloaded with the following command:
```
gameportingtoolkit ~/hko ~/Downloads/VC_redist.x86.exe
```
If the redist installer is not in your Downloads folder, change the path.

**13)** Open the wine config from before (step 8), and change the Windows version to Windows 7:

**14)** Close the terminal so the changes take effect

**15)** Open a new terminal window and run arch -x86_64 zsh

**16)** Install Flash Player 11 that you downloaded previously with the command:
```
gameportingtoolkit ~/hko ~/Downloads/flashplayer11_3r300_257_winax.exe
```
**17)** (Presuming the Launcher is in your Downloads folder) Run the following to launch the HKO_Launcher:
```
gameportingtoolkit ~/hko ~/Downloads/HKO_Launcher.exe
```
Install any of the necessary components the launcher asks for.

**18)** Wait for it to install the game

**19)** Launch the game and login!

From now on, when you want to run HKO, you will need to open a terminal and run:
```
arch -x86_64 zsh
gameportingtoolkit ~/hko ~/Downloads/HKO_Launcher.exe
```
### **Limitations:** 
* You need to use Flash Player 11 instead of Clean Flash since Clean Flash fails to install with the game porting toolkit
* Anything that opens a browser window in game (item mall and flash games), will result in a black screen. So any quests requiring you to complete minigames, are not completable on MacOS.
* Probably other issues

Overall, the recommended way to run HKO is to use Windows. Creating a VM with UTM (https://mac.getutm.app/) or VMWare Fusion is a lot simpler, and if you have 16GB of RAM or more, that is the recommended route instead.

No official support will be provided for this, but if you have questions, best effort support will be provided in `#macos-questions` in our discord