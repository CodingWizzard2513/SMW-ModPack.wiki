##  **Installing SMW-ModPack**

_**Warning:**_ If the following steps are not done correctly, there is a small chance you will corrupt your rom.

---------------------------------------------------------------------------------------------------------------------------------------------

**What You Need**

---------------------------------------------------------------------------------------------------------------------------------------------

SMW ModPack V0.0.1 Beta Hotfix 2([Download](https://github.com/CodingWizzard2513/SMW-ModPack/releases/download/V.0.0.1-Beta-Hotfix-2/SMW.ModPack.V0.0.1BetaHotfix2.zip))

Asar V1.81 ([Download](https://dl.smwcentral.net/25953/asar181.zip))

Lunar Magic V3.33 ([Download](https://dl.smwcentral.net/32211/lm333.zip))

And a Super Mario World rom

---------------------------------------------------------------------------------------------------------------------------------------------

**Installation**

---------------------------------------------------------------------------------------------------------------------------------------------

**_Before installing, please make sure you've made a backup of your rom just in case anything goes wrong_**


1. To Install, open your fresh, new SMW rom in Lunar Magic. Go to file > Expand Rom > and then expand your rom to at least 2mb.

2. Then, save your rom and close out of lunar magic. 

3. Next, open the "modpack_defs.asm" file in any text editor and configure (Configuration instructions here [(Click Here)](https://github.com/CodingWizzard2513/SMW-ModPack/wiki/Configuring-%22modpack_defs.asm%22)). Remember to set "!iRead" to one or the patch won't work. 

4. If you want to use the music mods, also configure the "Important Music Settings" in the same file.

5. Save the file and close out of notepad. Launch Asar and patch your rom with the file "modpack.asm".

6. Congratulations! You have successfully installed SMW ModPack. Have fun!
-------------------------------------------------------------------------------------------------------------------------------------------

## **Bug Fixes**

-------------------------------------------------------------------------------------------------------------------------------------------

**Please make sure you read this page because it could mean the difference on a successful install and a corrupted rom**

-------------------------------------------------------------------------------------------------------------------------------------------
### **Error 1. A black screen with corrupted audio pops up after the Nintendo logo fades out.**

![SMW000](https://github.com/CodingWizzard2513/SMW-ModPack/assets/114874022/7f4a331c-8e17-4d85-b2b5-88a27e8286df)

-------------------------------------------------------------------------------------------------------------------------------------------

Fix 1: Make sure you downloaded SMW-ModPack V0.0.1 Beta Hotfix 2, and not SMW-ModPack V0.0.1 Beta.

Fix 2: Open up "modpack_defs.asm" in any text editor and head into the "Main Settings" Section. Enable !DebugCodes.

-------------------------------------------------------------------------------------------------------------------------------------------

### Error 2. Asar keeps telling me to "Please read the Readme file included in the zip file."

![Error2](https://github.com/CodingWizzard2513/SMW-ModPack/assets/114874022/6802b911-1441-49ce-b5cb-9c702043ea85)

-------------------------------------------------------------------------------------------------------------------------------------------

Fix 1: Open up "modpack_defs.asm" in any text editor and head into the "Main Settings" Section. Enable !iRead.

-------------------------------------------------------------------------------------------------------------------------------------------

### Error 3. Title Screen Has No Music

-------------------------------------------------------------------------------------------------------------------------------------------

Fix 1. Make sure you downloaded V0.0.1 Beta Hotfix 2

Fix 2. Open up "modpack_defs.asm" in any text editor and head into the "Main Settings" Section. Enable !MusicMods

Fix 3. Patch your rom with AddmusicK. Then open up "modpack_defs.asm" in any text editor and head into the "Important Music Settings" Section. Enable !CustomMusic

-------------------------------------------------------------------------------------------------------------------------------------------
If your problem still persist or was not on this page, please post more information under the SMW-ModPack Issue Page (You can find that [here](https://github.com/CodingWizzard2513/SMW-ModPack/issues).)

