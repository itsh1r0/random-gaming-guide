This guide will help you cleanly reinstall your graphics driver on Windows. This can help fix graphical issues, instability, or cases where you accidentally (or intentionally) messed up your driver settings.

.
## Please Understand
- Reinstalling your graphics driver this way will clear all your driver settings.
- The first time you open your games, you'll have to wait for shaders to recompile. That's normal and happens whenever you update/downgrade your driver.
- This can only resolve problems related to graphics drivers. If the root cause is your Windows installation or a hardware problem, this guide cannot help you.

.
## Prepare
- **DDU - Display Driver Uninstaller** from **Guru3D**. Make sure you download it from the official Guru3D mirror. I'm gonna put the link here in case you forgot how to use Google: [https://www.guru3d.com/download/display-driver-uninstaller-download](https://www.guru3d.com/download/display-driver-uninstaller-download). <del>dont trust me, I may infect you with malware =)))</del>
- Your preferred driver version, or an app that allows you to download it.
    - If you are using an NVIDIA GPU, I recommend **NOT** using the NVIDIA App to update your driver, just use it for configuration. For updating, you can either download the driver installer from NVIDIA's website, or use NVCleanstall from TechPowerUp to strip down unnecessary components.
    - For AMD, just stick with Adrenalin.

***Note:*** You can extract DDU anywhere you want, but I recommend putting it in the `C:\` root folder to prevent issues with Safe Mode, even though I haven't run into any problems without doing that.

.
## Which driver version should you use?
*At the time of writing.*
- AMD / Intel: Stick with the latest.
- NVIDIA: **610.88** for the most stability, or **617.42** to avoid issues in some games (both have identical performance, though 617.42 may include some flags for newer games). Whether it's Game Ready Driver or Studio Driver doesn't really matter once you've already picked an exact version.

.
## Boot into Safe Mode

Once you're done preparing, open the **Start Menu**, **hold Shift**, click **Power**, then **Restart**, and release Shift. If you see the text ***Please wait...***, yeah, you did it right.

When your PC restarts, you should be in the Windows Recovery Environment (blue screen). Choose: **Troubleshoot** -> **Advanced options** -> **Startup Settings** -> **Restart**.

Now a list of numbered options will appear. Press **4** on your keyboard to select **4) Enable Safe Mode**.

You should be in Safe Mode after that. To confirm, check:
- If your wallpaper turned black
- You see the Windows version text on the screen
- No apps autostart

If all of those are "Yes," you did it right, you're in Safe Mode.

.
## Run DDU

Run DDU from whichever folder you extracted it to. The first time you run it, you'll see some warnings. You can read them or just click **OK** if you're following this guide. Default settings are fine, only change them if you know what you're doing.

![](./assets/DDU-1.webp)

Now:
- ***Select Device Type***: Choose **GPU**.
- ***Select Device***: Choose NVIDIA/AMD/Intel based on your GPU brand and the one you want to reinstall the driver for (if you have multiple GPUs, like on a gaming laptop).

Click **Clean and restart**, then just wait for DDU to do its job.

![](./assets/DDU-2.webp)

When your PC restarts, if your display looks weird (low resolution, low refresh rate) or only one of your monitors is active, that's normal.

.
## Reinstall your driver

If you've downloaded your desired driver installer file, install it as usual. You may wanna uncheck some unnecessary components, but that's up to you.

In case you're using NVCleanstall, go back to the **[Which driver version should you use?](#which-driver-version-should-you-use)** section and stick with its default settings. Again, you can change them, but make sure you understand what you're doing.

Once you're done, check Task Manager to see if your GPU shows up. If yes, congratulations, you've successfully reinstalled your graphics driver.

.
## Weird things that can happen

I don't have solutions for these, but please note that they shouldn't happen in the first place (and the chance of running into one is unrealistically small) unless something went wrong in the process, the driver file got corrupted, Windows files are corrupted, or some really random stuff that shouldn't happen.

- **Graphics driver failed to install.**

@lotuskailash ran into this when downgrading because he tried to reinstall the driver right inside Safe Mode, which caused conflicts with his network cards (both LAN and Wi-Fi), resulting in no network connection at all. He fixed it by reinstalling Windows.

![](./assets/driver_fails/case-1.jpg)

- **Screen goes black after reinstalling the driver.**

My friend got that problem a long time ago. For some reason, after trying to redo the exact same process like 30 times, the display finally lit up. We never figured out what caused it, though he ended up replacing his GPU later due to another issue.