# Rose Glasses

A Minecraft farsight mod for 1.8.9. Allows the client to store chunk data in memory in order to render non-simulated chunks while they are beyond render distance. Compatible with Optifine, works in multiplayer.

[Setup & Advanced](https://github.com/andrewf6785/roseglass/tree/main/advanced)
<br>[Download on CurseForge](https://www.curseforge.com/minecraft/mc-mods/rose-glasses/files/all?page=1&pageSize=20&showAlphaFiles=hide) (100+ downloads)
<br>[Releases](https://github.com/andrewf6785/roseglass/releases/tag/0.9.2)

<img src="gallery/multiplayer2.png" alt="Rose Glasses gallery multiplayer 2">

<img src="gallery/picture2.png" alt="Rose Glasses gallery picture 2">

<img src="gallery/picture3.png" alt="Rose Glasses gallery picture 3">


Cached chunks will be loaded up to `/roseglass distance` starting from the client render distance (the render distance slider in video-settings)

## Commands (how to set render distance super far)

| Command | What it does | Default |
|---|---|---|
| `/roseglass distance <chunks>` | Sets cached visual radius independently of vanilla distance | **32** |
| `/roseglass debug [on\|off]` | Shows/hides debug overlay; omit argument to toggle | **Off** |
| `/roseglass disk [on\|off]` | Enables/disables disk saving and loading; omit argument to toggle | **On** |
| `/roseglass status` | Displays statistics and active disk-cache location | — |
| `/roseglass cleanup <days>` |	Sets the automatic cleanup interval; use -1 to disable automatic cleanup | — |
| `/roseglass cleanup` | Triggers cleanup immediately | — |
| `/roseglass clear` | Clears cached memory and pauses disk reads; leaves disk files intact. (Run if too many chunks are loaded and game becomes too laggy. Also, set /roseglass distance to a lower number) | — |



I would only install this mod if you have a dedicated gpu to do rendering with. All testing was done with an RTX 3070. Do what ya want though. [<https://www.reddit.com/r/Minecraft/comments/rp8vfn/how_do_i_set_minecraft_to_use_my_dedicated_gpu/>]
