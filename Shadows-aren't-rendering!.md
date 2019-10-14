If you're using a version of Xenia built after 19th August 2019 (notable build number: [4731ae02](https://github.com/xenia-project/xenia/commit/4731ae026b37491c0b49ff9411f035e347028eb8)) and the game isn't rendering shadows correctly - there could be a number of reasons why:

**#1** - The emulator's texture memory cache is corrupted.

**#2** - Too many polygons are being rendered and the shadow-map is corrupted.

**#3** - Your `cache.arc` is patched to work with the Vulkan API.

### Cause #1 - Texture memory corruptions
This is generally an issue with Xenia's graphics pipeline and can differ on a per-game basis. Texture memory corruptions (as well as vertex explosions) are typically uncommon if your hardware is not under heavy load. This currently has no fix - please wait for further development on the DirectX 12 API for Xenia.

### Cause #2 - Too many polygons
This is unrelated to Xenia and is more of an issue with the game's graphics engine. Corrupted shadow-maps can occur even on real hardware depending on what's going on. If you're making a custom stage, lower the poly count of the model or load it in chunks. If you're using [SONIC THE HEDGEHOG (2006) Randomiser Suite](https://github.com/Knuxfan24/SONIC-THE-HEDGEHOG-2006-Randomiser-Suite) with bosses enabled... well, you're just asking for it.

### Cause #3 - Vulkan `cache.arc`
Ah, yes - the most common (and likely) cause of shadows not rendering at all in-game. The patched `cache.arc` was released years ago for older versions of Xenia so the game would render - it disables a multitude of graphical effects (such as; MSAA, HDR, shadows, certain framebuffer effects, etc).

So... to reverse this? It's simple, really - if you followed the old guides, you likely already have an extracted ISO copy of SONIC THE HEDGEHOG. If not, download [Sonic '06 Toolkit](https://github.com/HyperPolygon64/Sonic-06-Toolkit/releases) and use the Extract Xbox 360 ISO option. Download [the retail version of `cache.arc`](https://segacarnival.com/hyper/mods/06/cache.arc) and place it in the `xenon\archives\` directory, overwriting the original and you're basically done. If you want to switch back easily, download [Sonic '06 Mod Manager](https://github.com/Knuxfan24/Sonic-06-Mod-Manager/releases) and select the Destructive render from the Renderer Selection in the patches tab. (this requires Java among other prerequisites).