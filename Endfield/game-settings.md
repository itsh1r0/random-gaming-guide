_Content in this guide is based on this video. Plz watch it if you find this guide useful. Most images in this guide are from his video._

[ARKNIGHTS ENDFIELD Optimization by DanteKOG.](https://youtu.be/ifHLwkyzbbI)

_To fully optimize settings based on your needs, I recommend skipping the **Graphic Quality** preset and jumping straight to the individual settings. Even if you're the kind of player who doesn't care and just uses presets, don't go for **Very High** or **Max Settings**. Games nowadays aren't really optimized for them, both in terms of performance and visuals. Stay at **High** because the visual difference is very small, while the performance difference is huge._

.
## Resolution & FPS settings

I don't think I need to explain these much. Higher Resolution results in lower FPS, but native resolution means less input latency (on paper) because it skips scaling stuff. I personally recommend leaving it at default, meaning native resolution for the best quality, unless your GPU can't keep up.

If you play the game in Windowed mode, firstly why? Secondly, resolution now only applies to the size of the game window, so nothing changes in terms of input latency (again, on paper).

In case you still wanna play fullscreen at lower resolution, you can either lower it (obviously) or check out the **Upscale & Frame Gen** section.

The FPS setting controls the maximum FPS the game can render (duh). Tbh you don't actually need more than 120 FPS in a gacha game like Endfield, but it's up to your preference. If you need more or advanced settings for FPS, check out the [**Advanced Tweaks**](./advance-tweaks.md) guide.

.
## Effect Quality

**Global Effect Quality** controls the level of detail for environmental effects like the _Speed-boost Vortex_, or the flying stone effect around _Temporary Energy Alluvium_. It also applies to the skill effects of the OP you're currently controlling.

| High | Low |
| --- | --- |
| ![](./assets/high-setting-1.png) | ![](./assets/low-setting-1.png) |
| ![](./assets/high-setting-2.png) | ![](./assets/low-setting-2.png) |

**Teammate Skill Effect Quality** is basically the same, but applies only to non-controlled OP skill effects. **Teammate Skill Effect Opacity** controls how transparent the rendered skill effects are. I personally set it to `1.0`, but if you can't see anything in combat-intensive situations, lower it, it's up to your preference.

_Note:_ **Teammate Skill Effect Quality** can't be set higher than **Global Effect Quality**.

.
## VSync

Let's be real, **VSync** or not, it's mostly up to you. **VSync ON** means no screen tearing, with a small trade-off in input latency (though it's really small, almost negligible in Gacha games).

Also, normally **VSync ON** means the game will try to push FPS to match your monitor's refresh rate, ignoring the **FPS** setting. I have a 120Hz monitor, so I'm not sure how the game handles it on 144Hz or other non-multiples of 60, but in my case, when I set **FPS** to 60 with **VSync ON**, the game runs at exactly 60. Feel free to open a PR to update this section if you know how it works.

.
## Shadow Quality

This setting controls the shadow resolution. Higher options mean more detailed shadows. That also means lower options = more flickering when there are moving shadows (most noticeable with leaf shadows).

Also, the High option retains character shadows at long distances (which is mostly unnoticeable).

| High | Low |
| --- | --- |
| ![](./assets/high-setting-3.png) | ![](./assets/low-setting-3.png) |

| High | Medium |
| --- | --- |
| ![](./assets/high-setting-4.png) | ![](./assets/low-setting-4.png) |

.
## Texture Quality

This setting **ONLY APPLIES TO CHARACTER TEXTURES**, most noticeably clothing textures. It doesn't apply to environmental textures like walls, terrain, or object textures. So set it based on your VRAM.

.
## Volumetric Fog & Cloud

**JUST SET VOLUMETRIC FOG TO LOW OR VERY LOW.** There are very few places where you can spot the difference between High, Medium, or Low (and I really doubt you can even find a place like that). Realistically, you shouldn't go higher because this is one of the most performance-heavy settings.

| Low | OFF |
| --- | --- |
| ![](./assets/high-setting-5.png) | ![](./assets/low-setting-5.png) |

As for the Cloud, **straight up Very Low**. It applies to... the clouds. Yes, I don't think you even remember Endfield's sky has clouds =))), and maybe thought it was just a sky map or flat texture. Also, all options look basically the same to me, I can't tell the difference. And normally, you definitely won't stare at the sky long enough to notice anyway.

.
## Anisotropic Sampling

Check the image for the easiest way to understand, lower setting on the left, higher setting on the right. Look at the ground textures further away at a slanted angle: the left side looks noticeably blurrier/muddier, while the right side stays much sharper.

![](./assets/af_sample.png)

Normally this setting has almost zero performance penalty. But in case your GPU is already running at high usage or your setup is weird enough that it causes performance hit (like mine lol), maybe try lowering it a bit.

.
## Ambient Occlusion

This setting gives objects dark, soft shadows around corners to add depth to the scene. Kinda hard to find a clear sample to demonstrate ingame, so check out the image below.

I recommend setting it to **Med** or **Very Low** (visually, High = Med and Low = Very Low). **Very Low** saves a bit of performance if you're struggling with FPS, while **Med** is usually worth it for the extra depth without hitting your GPU as hard as High.

![](./assets/ao_comparison.jpg)

.
## Scene Detail

Kinda confusing name, but High setting gives you better models of objects and terrain (more polygons, hence more "detail" I guess).

| High | Low |
| --- | --- |
| ![](./assets/high-setting-6.png) | ![](./assets/low-setting-6.png)

.
## Ambient Detail

**NO VISUAL CHANGE OR PERFORMANCE GAIN/PENALTY AT ALL.**

In theory, this controls small extra details in the environment, like distant props or minor decorative objects. But as of right now, I couldn't spot any visual difference or FPS change at all. Just leave it at **Low** (or whatever default you like) until it actually does something.

.
## Vegetation Density

Controls foliage density. Visually, you can see the ground has a little less grass, but the game still renders enough that it still looks really good.

And it seems like trees still have just as many leaves (_I didn't count, so don't ask me_).

Gives a little performance boost, btw.

| High | Low |
| --- | --- |
| ![](./assets/high-setting-7.png) | ![](./assets/low-setting-7.png) |

.
## Chromatic Aberration

If you have it ON, firstly why? Secondly, can you even tell the difference?

In short, this setting gives you an effect that looks like it was shot through a camera lens that doesn't focus all colors onto the same point, resulting in *red*, *blue*, or *green* lines around objects.

The picture below shows what it looks like. Left = ON, Right = OFF. Note that the game applies this effect very subtly, so you mostly can't even spot it.

![](./assets/ca_sample.png)

.
## Screen Space Reflection

Another setting that can straight-up drop your FPS by double digits. But unlike **Volumetric Fog**, where you can hardly tell, this setting actually gives you a clear visual upgrade. **Very High** gives you crisp surface reflections, and the lower it goes, the blurrier it gets. OFF is... OFF :V

![](./assets/reflection.png)

.
## Upscale & Frame Gen (Yapping alert)

This section covers 4 options.

**Image Enhancement:** You have TAAU, AMD FSR3, and NVIDIA DLSS.
- **TAAU** is Temporal Anti-Aliasing + Upscaling. It works fine and runs on any GPU nowadays (if your machine can't even run TAA, it won't be able to open the game in the first place). It gives the highest FPS of the 3, but has a blurry side effect that's really annoying for some people (like me).

- **AMD FSR3, a.k.a. AMD FidelityFX™ Super Resolution 3**, is the open-source upscaling method developed by AMD. A common misunderstanding is that you can't use FSR if your GPU isn't AMD. **NO, AMD FSR3 CAN RUN ON ALMOST ANY GPU NOWADAYS, EVEN INTEL INTEGRATED GPUs** _(we don't talk about FSR4, which can only run on the RX 9000 series, except 4.1 can run on RX 6000 series and newer)_. The real limitation here is your GPU's raw power. It's the middle ground in both FPS and visual quality.

- **NVIDIA DLSS - Deep Learning Super Sampling** is the one that I think people hear about most often. Unlike FSR, DLSS can only run on NVIDIA GPUs, specifically RTX 2000 series and newer. The game uses DLSS 4.5, which, in terms of quality, is better than both FSR3 and TAAU (the latter is quite obvious). But as I said, it only works on NVIDIA GPUs, and has a higher FPS impact than the other two. VRAM is also a problem, 'cause even if you have an NVIDIA GPU, if you only have 4GB VRAM, you can't use DLSS. There was a trick to turn it back on when the game was still around 1.0 or 1.1, but the game would stutter asf after just 10 minutes, and now you can't use that trick anymore.

When you select **AMD FSR3** or **NVIDIA DLSS**, you unlock 2 other options:

**Super Resolution Mode** controls how the upscaling works. Unlike other settings where going higher means better quality, here the **further down the list you go, the sharper the image gets**, and the lower your FPS will be.

In detail, both FSR and DLSS follow the same concept: render 3D scenes at a lower resolution, and use AI or algorithms to upscale them in real time. So **Super Resolution Mode** controls the resolution the game renders at BEFORE upscaling. My laptop uses a 3050 with only 4GB VRAM, so I can't enable DLSS to check the exact label, but the settings are pretty much the same.

| Setting | Scaling Factor | Resolution Setting | Render Resolution before upscale |
| --- | --- | --- | --- |
| Super Performance | 3x per dimension, 9x area.| 1920x1080 | 640x360 |
| Performance | 2x per dimension, 4x area.| 1920x1080 | 960x540 |
| Balanced | 1.7x per dimension, 2.89x area. | 1920x1080 | 1129x635 |
| Quality | 1.5x per dimension, 2.25x area. | 1920x1080 | 1280x720 |
| DLAA for DLSS / Native AA for FSR3 | 1x. This setting still upscales your game, but doesn't render it at lowres (input frame and output frame have the same resolution). Basically just pure Anti-Aliasing. | 1920x1080 | 1920x1080 |

If you can, use **DLAA** or **Native AA** for the best visual quality, or **Quality** on DLSS. On FSR3, don't, stick with Native AA, 'cause the artifacts (visual glitches like shimmering edges, pixelation, or ghosting when things move) are very clear even on Quality, unless your GPU is choking.

**Sharpening** only appears when using FSR3 or DLSS, and that's why you should use at least FSR3 if possible. Setting it around `0.3`~`0.5` can further improve the visuals without hurting your FPS, as it removes the blurry side effect of upscaling (yes, even with Native AA or DLAA, it's still a little bit blurry).

As for **Frame Generation**, it's mostly up to you. If you want even more FPS without hurting visuals(?), turn it on, but accept the fact that there will be artifacts and very noticeable input latency (the latter depends on your actual hardware, though some latency will still be present).

.
## NVIDIA Reflex Low Latency

If you have this setting, set it to ON, 'cause it helps reduce overall input latency. **DON'T SELECT ON + ENHANCED** because the Enhanced option forces your GPU to run at full load all the time, increasing temps and fan noise while tanking your FPS without any noticeable latency improvement.

.
## Contact Shadows

It adds subtle depth where small objects meet the ground, so scenes look a bit less "flat." The performance hit is usually pretty small, leave it **ON** for better visuals, or turn it **OFF** if you're trying to squeeze out every last bit of FPS.

![](./assets/cshadows.png)
