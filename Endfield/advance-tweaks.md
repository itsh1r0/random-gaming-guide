These are some advanced tweaks I found online, along with a few I figured out myself.

.
## Unlimited FPS

_Really? Why? Also, use at your own risk._

**DON'T USE ANY RANDOM MODS / DLL INJECTORS / EXE INJECTORS YOU FOUND ONLINE. THEY CAN INFECT YOUR MACHINE WITH MALWARE OR RESULT IN A BAN.**

There are 2 files you have to edit: `boot.config` and `RuntimeInitializeOnLoads.json` in `Arknights Endfield/Endfield_Data/`.

- In `boot.config`: change `enable-hg-framepacing` from `1` to `0`, or if you can't find the option, add `enable-hg-framepacing=0` to the end of the file.

- In `RuntimeInitializeOnLoads.json`: first, make sure you enable word wrap in your editor. Remove these 3 entries (remember to fully remove the entire entry, including trailing comma, 'cause JSON files are very sensitive to syntax):
    - `{"assemblyName":"RuntimeQuality","nameSpace":"Beyond.Scripts.Quality.Components","className":"HgFrameRateControl","methodName":"Init","loadTypes":3,"isUnityClass":false},`
    - `{"assemblyName":"RuntimeQuality","nameSpace":"Beyond.Scripts.Quality.Components","className":"VSyncQuality","methodName":"Init","loadTypes":3,"isUnityClass":false},`
    - `{"assemblyName":"RuntimeQuality","nameSpace":"Beyond.Scripts.Quality.Components","className":"VSyncQualityV2","methodName":"Init","loadTypes":3,"isUnityClass":false},`

These changes need to be re-applied after major updates.

**Revert changes:** Run a file integrity check in the launcher or on Steam.

**Linux:** Use MangoHud to set VSync mode to Mailbox (vsync=2) if VSync is force enabled (mostly happens when you enable FreeSync).

.
## Perfect Frame Pacing (Flat Frametime)

**Windows:** Use RTSS (I don't use Windows anymore, so feel free to open a PR if you know how to set this up properly).

**Linux:** Use MangoHud to limit your FPS slightly below your monitor's refresh rate (ideally a few FPS lower), with Early Limit Mode. I usually use this launch option `MANGOHUD=1 MANGOHUD_CONFIG=vsync=2,fps_limit=60,fps_limit_method=early,no_display` as my laptop can't hit 120 FPS, and setting 60 in-game leaves the frametime very inconsistent.

.
## Proton Setup (Linux-specific)

You can either choose **Proton Experimental** (Steam Default) or **DW-Proton** (a fork of **Proton-CachyOS**). My personal recommendation is **DW-Proton**, not just for Endfield, but for almost any anime gacha game, as it contains patches to help with minor issues and keep the game stable.

You can use either **ProtonPlus** or **ProtonUp-QT** to download those Proton forks. I recommend using ProtonPlus as it offers an auto-update feature.

![](./assets/protonplus.png)

Then restart Steam and change to DW-Proton in **Compatibility** Tab:

![](./assets/compatibility.png)

In case you're using Lutris, change it under **Wine Version** (recommend to apply to both GRYPHLINK Launcher and the game itself, if you split them into 2 entries):

![](./assets/lutris-runner.png)
