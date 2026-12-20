These are some advanced tweaks I found online, along with a few I figured out myself.

.
## Linux-specific Troubleshooting

[Linux troubleshooting guide AKE](https://app.notion.com/p/Linux-troubleshooting-guide-AKE-38c2fce68dc6804fa5adfee39620b442) - maintained by Xomori (@mortem_aeternux) in [#tech-support](https://discord.com/channels/950244160684834837/956086683571462154)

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

.
## Useful Proton Variables (Linux-specific)

*I assume you use DW-Proton. Thanks to Xomori (@mortem_aeternux) in [#tech-support](https://discord.com/channels/950244160684834837/956086683571462154) for most of these.*

- **PROTON_FSR4_UPGRADE=1**: Automatically download amdxcffx64.dll and upgrade games with FSR 3.1 to use FSR 4. For RX 9000 series only.

- **PROTON_FSR4_INDICATOR=1**: Enable the FSR4 watermark at the top left portion of the screen (if FSR4 is active).

- **PROTON_DLSS_UPGRADE=1**: Automatically download and use newer versions of nvngx_dlss(d|g).dll DLLs.

- **PROTON_ENABLE_WAYLAND=1**: Enable native Wayland support. Reduce latency, but lose Steam Overlay on Steam version.

- **PROTON_DXVK_LOWLATENCY=1**: Improve game responsiveness and input lag.

- **DXVK_NVAPI_VKREFLEX=1**: Enable NVIDIA Reflex support in games using Vulkan.

- **PROTON_HIDE_NVIDIA_GPU=0**: Forces Proton to report your NVIDIA GPU, instead of being report as AMD GPUs. 

- **PROTON_LOG=1**: Enable debug logging for troubleshooting.

- **PROTON_DISCORD_BRIDGE**: Allows games to be seen for discord compatibility.

- **WINE_ENABLE_TIMEOUT_FIX=1**: DW-Proton specific, enables a fix for setups struggling to launch GI/ZZZ due to connection issues (May useful for Endfield).

- **WINE_USE_TAKE_FOCUS=1**: DW-Proton specific, enables a fix for games dropping inputs after alt-tab.
