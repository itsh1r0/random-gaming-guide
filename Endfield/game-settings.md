_Content in this guide is based on this video. Plz watch it if you find this guide useful. Most image in this guide are from his video._

[ARKNIGHTS ENDFIELD Optimization by DanteKOG.](https://youtu.be/ifHLwkyzbbI)

_To fully optimize settings based on your need, I recommend skipping the **Graphic Quality** preset and jump straight to other settings. Even though you're the kind of player who doesn't care and just use preset, don't go **Very High** or **Max Settings**. Nowaday games really don't actually optimize for that, both performance and visual. Stay at **High** because there're really small differences in visual, but big differences in performance._

.
## Resolution & FPS settings

I don't think I need to explain these much. Higher Resolution result in lower FPS, but native resolution means less input latency (on paper) because of skipping scaling stuff. I personally recommend leave it at default, meaning native resolution for best quality, unless your GPU can't keep it up. 

If you play the game in Window mode, firstly why? Secondly, resolution now only apply to the size of game windows, so nothing change in term of input latency (again, on paper). 

In case you still wanna play fullscreen with lower resolution, you can either lower it (obviously) or check out the **Upscale & Frame Gen** section.

FPS setting control the maximum fps the game can render (duh). Tbh you don't actually need more than 120fps in a Gacha game like Endfield, but it's up to your preference. If your need more or advance settings for FPS, go [**Advanced Settings**](./advance-tweak.md) guide.

.
## Effect Quality

**Global Effect Quality** control how much detail of environment effect like the the _Speed-boost Vortex_, or the flying stone effect around _Temporary Energy Alluvium_. It also apllied to the detail of controlled OP skill effect.

| High | Low |
| --- | --- |
| ![](./assets/high-setting-1.png) | ![](./assets/low-setting-1.png) |
| ![](./assets/high-setting-2.png) | ![](./assets/low-setting-2.png) |

**Teammate Skill Effect Quality** is basically the same, but applied only to non-controlled OP skill effect. **Teammate Skill Effect Opacity** control how transparent the skill effects being rendered. I personally set it to `1.0`, but if you can't see anything in combat-intensive situation, lower it, it's up to your preference.

_Note:_ **Teammate Skill Effect Quality** can't be set to higher option than **Global Effect Quality**.

.
## VSync

Let's be real, **VSync** or not, it's mostly up to you. **Vsync ON** meaning no screen tearing with a small trade off of input latency (though it's really small, almost negligible in Gacha games.)

Also, normally **VSync ON** meaning the game will try to push FPS to reach the same number with your monitor's refresh rate, ignore **FPS** setting. I have 120 monitor so I'm not sure how the game handle it on 144 or non-60-multiply number, but in mycase when I set **FPS** to 60 with **Vsync ON**, the game run at exactly 60. PR to change this section if you know how it works.

.
## Shadow Quality

This setting apply to the shadow resolution. Higher option mean more detail shadow. That also means lower option = more flicker in case there are moving shadow (most noticable is leaves shadow).

Also, High option retains character shadow at high distance (which mostly unnoticable).

| High | Low |
| --- | --- |
| ![](./assets/high-setting-3.png) | ![](./assets/low-setting-3.png) |

| High | Medium |
| --- | --- |
| ![](./assets/high-setting-4.png) | ![](./assets/low-setting-4.png) |

.
## Texture Quality

This setting **ONLY APPLY TO CHARACTER TEXTURE**, most noticable is clothing texture. It doesn't apply to enviromental texture like walls, terrain or texture of objects. So set it based on your VRAM.

.
## Volumetric Fog & Cloud

**JUST SET VOLUMETRIC FOG TO LOW OR VERY LOW.** Very few place where you can spot the differences between High, Medium or Low setting (which I really doubt you can even find a place like that). And realistically, shouldn't go higher because this is one of the most performance-impact setting.

| Low | OFF |
| --- | --- |
| ![](./assets/high-setting-5.png) | ![](./assets/low-setting-5.png) |

As for the cloud, **Straight up Very Low**. It's apply to... the cloud. Yes, I dont think you even remember Endfield sky have cloud =))), and maybe think it's just a sky map or flat texture. Also, all options are basically the same for me, cant tell the differences. And normally you will, 100%, did look at the sky long enough to tell.

.
## Anisotropic Sampling

Check the image for easiest understand, lower setting on the left, higher setting on the right.

![](./assets/af_sample.png)

Normally this setting have almost zero penalty in performance. But in case your GPU is already running at high usage or your setup is weird enough that it can cause performance penalty (like me lol), maybe try lower it a bit.

.
## Ambient Occlusion

This setting give objects dark, soft shadow around corner to increase the depth of scene. Kinda hard to find a clear sample to demostrate ingame so check out the image below. Med or Very Low (visually, High = Med and Low = Very Low).

![](./assets/ao_comparison.jpg)

.
## Scene Detail

Kinda confusing name, but High setting give you better model of object and terrain (more polygons, hence more "detail" i guess).

| High | Low |
| --- | --- |
| ![](./assets/high-setting-6.png) | ![](./assets/low-setting-6.png)

.
## Ambient Detail

**NO VISUAL CHANGE OR PERFORMANCE GAIN/PENALTY AT ALL.**

.
## Vegetation Density

Control the density of foliages. Visually you can see the ground have a little less grass, but the game still render pretty much that it still look really good.

And seem like trees still have that many leaves (_I don't count, so don't ask me_).

A little performance boost btw.

| High | Low |
| --- | --- |
| ![](./assets/high-setting-7.png) | ![](./assets/low-setting-7.png) |

.
## Chromatic Aberration.

If you have it ON, firstly why? Secondly, do you even tell the differences?

In short, the setting gave you the effect look like it was shot through a camera lens, that the lens doesn't focus all color to the same point, results in *blue*, *red* or *green* line around objects.

The picture below show what it looks like. Left = ON, Right = OFF. But note that the game apply this effect very low so you mostly can't even spot it.

![](./assets/ca_sample.png)

.
## Screen Space Reflection.

Another setting that can straight-up lower your FPS 2 digits. But unlike the **Volumetric Fog** which you can hardly tell, this setting actually give you clear visual. **Very High** give you clear surface reflection, and the lower it go, the more blurry. OFF is... OFF :V

![](./assets/reflection.png)

.
## Upscale & Frame Gen (Yapping alerted).

This section covers 4 options.

**Image Enhancement:** You have TAAU, AMD FSR3 and NVIDIA DLSS.
- **TAAU** is Temporal Anti-Aliasing + Upscaling. It works fine, run on any GPU nowaday (if your machine can't even run TAA, it won't be able to open the game in the first place). The highest FPS between these 3, but have blurry side-effect that really annoying for some people (like me).

- **AMD FSR3, a.k.a AMD FidelityFX™ Super Resolution 3** is the open-source upscale method developed by AMD. A misunderstanding people often have is that you can't use FSR if your GPU is not AMD. **NO, AMD FSR3 CAN RUN ON ALMOST ANY GPU NOWADAY, EVEN INTEL INTEGRATED GPU** _(we don't talk about FSR4, not 4.5, which can only run on RX9000 series)_. Real limitation here is your GPU raw power. Middle ground in both FPS and visual quality.

- **NVIDIA DLSS** is the one that I think people heard about very often. Unlike FSR, DLSS can only run on NVIDIA GPU, mostly on RTX 2000 series and newer. The game use DLSS4, which, in term of quality, it's better than both FSR3 and TAAU (the latter is quite obvious). But as I said, it only works on NVIDIA GPU, and have higher FPS impact than 2 others. VRAM is also a problem 'cause even if you have NVIDIA GPU, but only have 4GB VRAM, you can't use DLSS. There's a trick to turn it back on when the game still around 1.0 or 1.1, but the game will shutter asf after just 10 minutes, and now you can't use this trick anymore.

When you select **AMD FSR3** or **NVIDIA DLSS**, you unlock 2 other options:

**Super Resolution Mode** control how the upscale work. Unlike other setting where you go higher (in position), better the quality, this setting, the lower, the better visual.

In detail, both FSR and DLSS follow a concept: render 3D in lower resolution, and use AI or any algorithm to upscale it realtime. So the **Super Resolution Mode** exactly control what resolution the game render BEFORE upscale. My laptop is using 3050 with only 4GB VRAM so I can't enable DLSS to check the label, but the setting is quite the same.

| Setting | Scaling Factor | Resolution Setting | Render Resolution before upscale |
| --- | --- | --- | --- |
| Super Performance | 3x per dimension, 9x area.| 1920x1080 | 640x360 |
| Performance | 2x per dimension, 4x area.| 1920x1080 | 960x540 |
| Balanced | 1.7x per dimension, 2.89x area. | 1920x1080 | 1129x635 |
| Quality | 1.5x per dimension, 2.25x area. | 1920x1080 | 1280x720 |
| DLAA for DLSS / Native AA for FSR3 | 1x. This setting still upscale you game, but doesn't render the game at lowres (input frame and output frame have same resolution). | 1920x1080 | 1920x1080 |

If you can, use **DLAA** or **Native AA** for best visual quality, or **Quality** on DLSS. On FSR3, don't, stick with Native AA, 'cause the artifacts are very clear (visual glitches like ghosting, shimmering, or flickering edges), even with Quality option, unless your GPU is choking.

**Sharpening** only appear when using FSR3 or DLSS, and that why you should use atleast FSR3 if possible. Set it around `0.3`~`0.5` can further increase the visual without hurting your FPS, as it remove the blurry side effect of upscaling (yes, even with Native AA or DLAA, it's still blurry a little bit).

As for **Frame Generation**, it's mostly up to you. If you want even more FPS without hurting visual(?), turn it on, but accept the fact there will be artifacts, and very noticable input latency (the latter is depended on your actual hardware, but the latency will still present.)

.
## NVIDIA Reflex Low Latency.

If you have this setting, set it to ON, 'cause it will help reduce input latency overall. **DON'T SELECTED ON + ENHANCED** because the Enhanced option will force your GPU go full load all the time, increase temp + fan noise, tanking your FPS without any noticable latency improve.

.
## Contact Shadows

Add shadows to foliage and some terrain object.

![](./assets/cshadows.png)