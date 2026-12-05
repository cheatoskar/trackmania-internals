# View distance, block mesh detail and two FX switches, in every classic engine

Three engine-side knobs a renderer mod can turn without touching physics, found in the Forever exes (TMNF, TMUF), in the three 2006-engine exes (Nations ESWC, Sunrise, Original) and in ManiaPlanet's last build:

1. the far plane the zones are culled against (`CHmsCamera::ZClipCompute`),
2. the distance scale that picks a block's mesh level (`CPlugTreeVisualMip::s_ScaleZ`),
3. the colour-filter effect's on/off question (`CSceneFxColors::CanActive`) and the free camera's switch (`CGameControlCameraFree::SetIsActive`).

None of them is read by the physics: replays and validation are unaffected. Forever's rows already exist in [../games/tmnf/engine-hooks.md](../games/tmnf/engine-hooks.md); this page adds the missing numbers and how the older engines compare.

Exes (all VAs are link-time, image base 0x00400000; ManiaPlanet values are RVAs): TMNF `4d431494`, TMUF `4b9e8add`, ESWC unofficial 1.80 `983bd127`, Sunrise Win10 repack `e59dfc7e`, Original Online Patch v2 `75e129d7`, ManiaPlanet.exe `5dd42b7c` (2019-11-19, see [../games/maniaplanet/engine.md](../games/maniaplanet/engine.md)).

Status marks: **verified (static)** = read in code and the code bytes at that address checked before anything is patched; **verified (runtime)** = seen in a running process; **inferred** = ported by comparison or reasoned. Everything for the 2006 engines and ManiaPlanet below is static plus a byte check; I did not record an in-game before/after measurement for them yet.

## 1. The far plane: `CHmsCamera::ZClipCompute`

Computes the camera's far plane each frame. With the camera's "cuts view" member set, it takes `min(cut distance, far x 0.99)` as the far plane of the render frustum (`GmFrustum::SetFarZ`); zones and their blocks are culled against it. Writing a fixed cut distance gives a "view distance" setting. Reflections and shadow maps use their own cameras and keep theirs.

| | TMNF / TMUF | ESWC | Sunrise | Original | ManiaPlanet |
|---|---|---|---|---|---|
| function | 0x0053fc80 / 0x0053fab0 | 0x00434b90 | 0x004a4a20 | 0x004a4a60 | frustum code, see below |
| callers | | 0x0042e745, 0x00826f3a | 0x004344c5, 0x0071186a | 0x00434605, 0x00710bda | |
| calling form | thiscall(speed, frustum, rect), `ret 0xc` | same | same | same | |
| "cuts view" flag | +0x174 | +0x18c | +0x18c | +0x18c | ZClipEnable +0x254 |
| cut distance | +0x178 | +0x190 | +0x190 | +0x190 | ZClipValue +0x258 |
| adaptive ZClip on | +0x194 | +0x1ac | +0x1ac | +0x1ac | - |
| camera's far (base) | +0x130 (+0x124 added when +0x118 set) | +0x144 (+0x138 added when +0x12c set) | same as ESWC | same as ESWC | - |

Status: Forever verified (static; the existing engine-hooks rows); ESWC, Sunrise and Original: **verified (static)** for the members (the same code with the camera's members 0x14..0x18 further on; ESWC applies the cut at 0x00434d8d); the first eight bytes of the function are compared before it is detoured. The function reads the engine tick at its start (`mov eax,[core]; mov eax,[eax+tick]`), which makes a good signature.

ManiaPlanet: the camera class `CHmsCamera` (`0x06001000`) has the members `ZClipEnable` (+0x254, 4-byte bool) and `ZClipValue` (+0x258, metres) in its reflection table. The frustum code reads them at RVA 0x1CF292 (`83 BB 54 02 00 00 00`, `cmp dword [rbx+254h], 0`) and takes `min(ZClipValue, far x 0.99)` at RVA 0x1CF2BF (starts `F3 0F 10 8B 58 02 00 00`, `movss xmm1,[rbx+258h]`), writing the result **back into ZClipValue**. Setting the two members on the main camera (`CGameCamera` +0xF0 -> `CSceneCamera` +0x48 -> `CHmsCamera`) every frame therefore gives a fixed view distance; to restore the game's value, keep what it had. If the camera's own far plane is shorter than the value, nothing changes. Status: **verified (static)**; whether ManiaPlanet's online checks mind such a write is **unknown**.

## 2. Block mesh level: `CPlugTreeVisualMip::s_ScaleZ`

A block's visual is a `CPlugTreeVisualMip`: mesh levels from smooth to coarse, each valid up to a far distance (`SetLevelFarZ`). Which level is drawn: the mip's level choice multiplies the block's distance by a global float, `s_ScaleZ` (1.0 by default; smaller is finer: 0.25 keeps the smooth levels to 4x the distance, 0 always the smooth one). Drawing only.

| | TMNF | TMUF | ESWC | Sunrise | Original | ManiaPlanet (RVA) |
|---|---|---|---|---|---|---|
| `s_ScaleZ` (float global) | 0x00d12c14 | 0x00d14c84 | 0x00bdfab8 | 0x00acdc98 | 0x00ac9970 | 0x1B41A58 (product, see below) |
| the `fld/fmul [s_ScaleZ]` in the level choice | 0x00551de1 (`SetQualityFromMinZ`, 0x00551dd0) | 0x00551c71 (0x00551c60) | 0x00500a72 | 0x004a5eb2 | 0x004a5ef2 | `mulss xmm6,[scale]` e.g. at RVA 0x5BC4B4 |

How it was found in the 2006 exes: the viewport's `MipScaleZ` parameter getter hands out `s_ScaleZ`'s address (`mov [eax], s_ScaleZ`), its setter puts 1.0 back, the viewport's TargetFps adaptation scales it, and the mip's `RenderBefore` (`ret 0x18`) takes the block's distance times `s_ScaleZ` into a member (+0xc8) and picks the level from it, the same steps as Forever's `SetQualityFromMinZ`. Status: **verified (static)**, the `fmul` bytes at each address are checked before a write.

More on Forever (verified, static):

- Both callers go through `SetQualityFromMinZ`: the tree's own `RenderBefore` (0x0086b110) and the packed static blocks, `CHmsZoneVPacker::CellAreAllMipLow` (0x00551eb0): a whole far cell is drawn coarse when every tree in it is at its last level, also computed from distance x `s_ScaleZ`. Packed cells are therefore affected by the global, not only individual blocks.
- `CHmsViewport::ApplySystemConfig` (0x0052ddc0) sets `s_ScaleZ` from the display config's `GeomLodScaleZ` (`CSystemConfigDisplay` +0x84; 1.0 by default, 4.0 on one old GeForce chipset's tweak) and logs `[Hms] CPlugTreeVisualMip::s_ScaleZ = `. The viewport's TargetFps adaptation (off by default) would move it between 0.001 and 1.
- ESWC's `ApplySystemConfig` copies the display config's `GeomLodScaleZ` (+0x78) into it (0x00431c23). Sunrise and Original have no such setting.

ManiaPlanet: the display config (`CSystemConfigDisplay`, class `0x0B013000`) has a `GeomLodScaleZ` member at +0xD4. A setter at RVA 0x2F86F0 (bytes `F3 0F 10 0D .. F3 0F 59 C8 F3 0F 11 05 .. F3 0F 11 0D .. C3`) stores the value into the global at RVA 0x1B41A50, multiplies it by a second factor at 0x1B41A54 (1.0) and stores the product at 0x1B41A58; the level choice reads the product. Writing 0x1B41A50 and the product (value x factor) changes the mesh distance for **all** blocks at once; ManiaPlanet has no per-class route like the one Forever's road hooks use. Status: **verified (static)**.

## 3. Colour filter switch: `CSceneFxColors::CanActive`

`CSceneFxNod::StartStop` asks each effect's `CanActive(CHmsCamera*)` only when an effect node starts (map load), not each frame. A detour that returns 0 turns the effect off from the next map on. Forever: vtable slot 32 for both `CSceneFxBloom` and `CSceneFxColors` (see engine-hooks). The 2006 engine has **no `CSceneFxBloom`**; its glow is `CSceneFxVisionK`, which Forever's switch leaves alone as well. Class `CSceneFxColors` = `0x0a034000`.

| | ESWC | Sunrise | Original |
|---|---|---|---|
| `CSceneFxColors` vtable | 0x00ae8db0 | 0x00a2c3c8 | 0x00a28388 |
| `CanActive` slot -> function | 36 -> 0x005f2280 | 38 -> 0x005791c0 | 38 -> 0x00578ca0 |

Status: **verified (static)**; the slot content is compared with the expected function before it is replaced. It first asks the base `CSceneFx` check, then the viewport's FX switch.

ManiaPlanet: no `CanActive` route was looked at. The engine's bloom and light streaks are one additive draw into the HDR image, made with the pixel shader `Effects/FxBloom_Final`, before the tone map (**verified**, seen in a draw-call capture by shader name). Skipping that draw removes the bloom without touching the engine's auto exposure; this was done and checked with a pipeline-statistics query on the draw, but the mod that did it later put the bloom back for look reasons, so the technique is verified and its use is not a recommendation.

## 4. Free camera switch: `CGameControlCameraFree::SetIsActive(int)`

The free camera (class `0x0306d000`) has a setter that returns at once if the value is unchanged. Detouring it tells a mod when the free camera goes on or off (useful for a "photo mode" trigger). `CGameControlCamera`'s `IsActive` member comes from reflection.

| | TMNF / TMUF | ESWC | Sunrise | Original |
|---|---|---|---|---|
| `SetIsActive` | 0x00690d10 / 0x00690ee0 | 0x009e6f30 | 0x0051c450 | 0x0051bef0 |
| vtable / slot | | 0x00b5d098 / 37 | 0x00a27b30 / 36 | 0x00a23af0 / 36 |
| `IsActive` member | +0x5c | +0x58 | +0x6c | +0x6c |

Status: **verified (static)** for the 2006 engine rows (found by the class id; the first eight bytes `8b 44 24 04 3b 41 <IsActive> 74` are compared). The replay editor of those games has no `CGameCtnMediaClipViewer`: a replay watched or shot as a video is the replay editor.

## Where each setting stops being possible

| Idea | Forever | 2006 engine | ManiaPlanet |
|---|---|---|---|
| Fixed view distance | yes | yes (own member offsets) | yes (two members per camera) |
| Block mesh distance scale | yes, plus per-class hooks for roads | yes, one global, no road hooks | yes, one global |
| Turn off the game's colour filter | yes (slot 32) | yes (slots 36/38) | not examined (tone map is the film curve, see engine.md) |
| Turn off the game's bloom | yes | no such effect | skip the `Effects/FxBloom_Final` draw |
