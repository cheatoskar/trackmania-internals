# Menus and in-game UI: resource ids, default style, fonts, draw order, button states (TMNF)

How the menu and HUD controls of TMNF are put together at the engine level, for a mod or a re-implementation that has to read the menu files (`*.Menu.Gbx`, `*.Frame.Gbx`, `*.ControlStyle.Gbx`) and draw them the way the game does. Also a few menu behaviours that are decided in the exe (defaults and conditions), not in the data.

Build: TMNF `TmForever.exe` 2.11.26, PE timestamp `4d431494`; all addresses are link-time VAs (base 0x00400000). The strings of the resource table, the float constants and the entry bytes of every function named here were checked against the bytes of this exe (each address is a plausible function entry); the behaviour comes from the Ghidra decompile (with the public TMNF map symbols). TMUF `4b9e8add` was not checked.

Status per row: **verified** (decompile and exe bytes, or measured in the pack data), **inferred** (derived, or only seen in a few cases). Names of game files are given as the exe or the packs spell them; no game content is reproduced.

## Resource ids (`resource:N`)

Menu, frame and style archives can reference a file by a small number instead of a path (the reference has bit 30 set: `0x40000000 | N`). The number indexes a fixed table inside the exe.

| Fact | Detail | Status |
|---|---|---|
| Table | `CSystemEngine::LoadResourceTable` (0x0041c760) builds a `CFastArray<CSystemFidFile*>` of length 0x2d (45) at `this + 0x44`. For each slot it creates a virtual file with `CSystemManagerFile::CreateFidResourceFile` (0x00436c10): `+0x18 = 5`, folder `this + 0x24`, path at `fid + 0x74`, index at `fid + 0x7c`. Slots 0, 1 and 44 have an empty path and are released and nulled at the end; slots 2..43 are registered | verified |
| Lookup | `CSystemEngine::GetFidFromResource` (0x0041c200): `array[id ^ 0x40000000]`. `GetResourceFromId` (0x0041c220): the same index, returns `->nod` (`+0x20`) if the file is already loaded | verified |
| Loading | `CSystemArchiveNod::LoadResource` (0x005e37e0) calls `DoLoadResource` (0x0041ab10): if not loaded yet, it takes the file from `GetFidFromResource` and loads it as an ordinary `.Gbx` through `CSystemArchiveNod::DoFidLoadFile` (0x0041a4f0) from the packs / GameData. A `resource:N` is therefore a path alias for a normal file, not a procedural or exe-embedded image | verified |

The 42 used slots (path as stored in the exe, address of the string):

| Slot | Path in the exe | String VA |
|---|---|---|
| 2 | `Media\Texture\HotGrid.Texture.gbx` | `0x00B2EC40` |
| 3 | `Media\Texture\MeshDefault.Texture.gbx` | `0x00B2EC18` |
| 4 | `Media\Texture\NoBitmap.Texture.gbx` | `0x00B2EBF4` |
| 5 | `Media\Font\Arial.Font.gbx` | `0x00B2EBD8` |
| 6 | `Media\Texture\Light.Texture.gbx` | `0x00B2EBB8` |
| 7 | `Media\Text\vsh\Sprites.vsh.txt` | `0x00B2EB98` |
| 8 | `Media\Text\vsh\SpritesOrtho.vsh.txt` | `0x00B2EB74` |
| 9 | `Media\Solid\Cube.Solid.Gbx` | `0x00B2EB58` |
| 10 | `Media\Solid\BrowsedShader.Solid.Gbx` | `0x00B2EB34` |
| 11 | `Media\Solid\Location.Solid.Gbx` | `0x00B2EB14` |
| 12 | `Media\Solid\Camera.Solid.Gbx` | `0x00B2EAF4` |
| 13 | `Media\Solid\LightPoint.Solid.Gbx` | `0x00B2EAD0` |
| 14 | `Media\Solid\LightDirectional.Solid.Gbx` | `0x00B2EAA8` |
| 15 | `Media\Solid\LightFrustum.Solid.Gbx` | `0x00B2EA84` |
| 16 | `Media\Solid\Sound.Solid.Gbx` | `0x00B2EA68` |
| 17 | `Media\Solid\Music.Solid.Gbx` | `0x00B2EA4C` |
| 18 | `Media\Solid\LinkPortal.Solid.Gbx` | `0x00B2EA28` |
| 19 | `Media\Solid\LinkPath.Solid.Gbx` | `0x00B2EA08` |
| 20 | `Media\Solid\LinkStreet.Solid.Gbx` | `0x00B2E9E4` |
| 21 | `Media\Text\vsh\Blend2.vsh.txt` | `0x00B2E9C4` |
| 22 | `Media\Solid\Field.Solid.Gbx` | `0x00B2E9A8` |
| 23 | `Media\Texture\CubeNormalsZPos.Texture.gbx` | `0x00B2E97C` |
| 24 | `Media\Texture\Arial.Texture.gbx` | `0x00B2E95C` |
| 25 | `Media\Texture\WhiteFlare1.Texture.gbx` | `0x00B2E934` |
| 26 | `Media\Texture\RenderEnv2D1.Texture.gbx` | `0x00B2E90C` |
| 27 | `Media\Texture\RenderEnv2D2.Texture.gbx` | `0x00B2E8E4` |
| 28 | `Media\Texture\RenderEnvCube1.Texture.gbx` | `0x00B2E8B8` |
| 29 | `Media\Shader\Default.ShaderSprite.gbx` | `0x00B2E890` |
| 30 | `Media\Text\Vsh\ShadowSmooth1.vsh.txt` | `0x00B2E868` |
| 31 | `Media\Text\Vsh\Projector1.vsh.txt` | `0x00B2E844` |
| 32 | `Media\ControlStyle\Default.ControlStyle.Gbx` | `0x00B2E818` |
| 33 | `Media\Text\VHlsl\Common.VHlsl.txt` | `0x00B2E7F4` |
| 34 | `Media\Text\PHlsl\Common.PHlsl.txt` | `0x00B2E7D0` |
| 35 | `Media\Text\PHlsl\ShadowBufferSoft.PHlsl.Cry` | `0x00B2E7A4` |
| 36 | `Media\Texture\Arrow.Texture.gbx` | `0x00B2E784` |
| 37 | `Required\Camera.SuperTree.Gbx` | `0x00B2E764` |
| 38 | `Required\LightSpot.SuperTree.Gbx` | `0x00B2E740` |
| 39 | `Required\LightOmni.SuperTree.Gbx` | `0x00B2E71C` |
| 40 | `Required\LightDirectional.SuperTree.Gbx` | `0x00B2E6F4` |
| 41 | `Required\Sprite1.Texture.gbx` | `0x00B2E6D4` |
| 42 | `Required\preferences.gbx` | `0x00B2E6B8` |
| 43 | `Required\Locator.Texture.gbx` | `0x00B2E698` |

## Default control style and default font

| Fact | Detail | Status |
|---|---|---|
| Default font | `CControlStyle::CreateDefaultData` (0x007702a0, the load at 0x007702d9) loads `0x40000005` (slot 5, the `Arial` bitmap font file) as the font (`this + 0x50`) of every newly created `CControlStyle`. That is why pure atlas styles are saved with `resource:5` as their `font` | verified |
| Default style file | Slot 32 (`Media\ControlStyle\Default.ControlStyle.Gbx`) holds `font = resource:5`, `text_size = 0.05`, `text_width = 1.0`, three `TextState` entries and an empty `CFuncEnum`. It is referenced as the `style` of controls in all 5 `.Menu.Gbx` archives (for example the throbber and the fame icon) and in 24 frame files (20 under `Interface\Mobil\Control\...`, 4 under `Menu\Mobil\Control\Frame\United\`) | verified (pack data) |
| Font page | Unlike the two other fonts, the `Arial` font file does not list page textures; its `pages` entry leads through a shader-apply node and a bitmap-apply node to slot 24 (`Media\Texture\Arial.Texture.gbx`) | verified (pack data) |
| Which slots menus use | A scan of every `CGameMenu`, `CControlFrame`, `CControlFrameStyled`, `CControlStyle` and `CPlugFontBitmap` archive in the packs finds exactly three slot numbers: 5 (13 atlas styles of the style sheet, the default style file and one inline style in the dialogs archive), 24 (the `Arial` font page) and 32 (default style, see above). No other `resource:N` occurs in menu data | verified (pack data) |
| Text settings at draw time | `CControlStyle::InternalGetTextSettings` (0x007705b0) may take the font from the style's `MasterStyle` instead (`InternalShouldFontBeTakenFromMaster`, 0x007703f0) | verified |
| Throbber | `FrameThrobber/Throbber` and `FramePlayerProfile/LabelFameIcon` use slot 32 as an inline style; `CTrackManiaMenus::DoThrobber` (0x0060a330) draws the throbber. What else the game swaps in at run time for these two (fame icon, rotation) was not read | verified for the slot, open for the run-time part |
| Disabled look | None of the 87 `.ControlStyle.Gbx` files has a "disabled" style name or a card alpha for disabled entries; only `TextCredits` (0.92) and `TextCreditsTitle` (0.492) have a text alpha below 1. A disabled button looks different only where its `CControlIconIndex` names its own disabled atlas cell (for example `BgButton`, `BgButtonSmall` and `BgCard1` in the `Bgs1` atlas have one); cards without such a cell have no data-driven disabled look | verified (pack data); the exe's own handling for cards without a cell was not read |

## Fonts in the packs

Only three bitmap font files (`CPlugFontBitmap`) exist in the game data.

| Font | Content | Status |
|---|---|---|
| `Menu\Media\Font\United.Font.Gbx` | The main font. 21,348 letter entries on 15 texture pages (`United_00` .. `United_14`), all German umlauts included. Chunk `0x0904e004` adds 1,189 aliases, 22,537 usable code points in total | verified (pack data) |
| `Interface\Media\Font\Led.Font.Gbx` | The digit font of score fields (style `TextPlayerCardScore`: campaign scores, ghost times, the clock in the system bar). 58 letter entries (`A`-`Z`, `0`-`9`, punctuation) on one page; chunk `0x0904e004` adds 376 aliases (434 total), among them lower case mapped to the upper-case glyphs and accented letters | verified (pack data) |
| `Media\Font\Arial.Font.Gbx` (slot 5) | 526 glyphs, one page through slot 24. No text of the 112 menu and HUD frames checked is drawn with it; it is the default font of new styles only | verified (pack data) |

Chunk `0x0904e004` holds a code point range table followed by a `u16` index vector into the letter list; index 0 is a replacement box (U+25A1) and is skipped. This layout was read by parsing the files (it reproduces the counts above and drew more than a thousand texts without a missing glyph); it was not compared with the exe's archive function.

## Menu background

| Fact | Detail | Status |
|---|---|---|
| 3D scene | The background behind the main menus is a 3D scene, not an image: `MenuForever\Media\Scene3d\BackgroundNationsForever.Scene3d.Gbx` (class `CScene`, 0x0a001003). It references the solid `MenuForever\Media\Solid\Planete` (3 meshes, materials `PlanetSoilOut`, `PlanetSoilEdge`, `PlanetSea`, one `FuncTree` rotation named `Planet`), a shadow `BackgroundUnderlay` and scene effects (`SceneFx`) | verified (pack data) |

## Draw order and depth

| Fact | Detail | Status |
|---|---|---|
| One sorted list per menu | `CHmsViewport::RenderVisibleZone2ds` (0x0052d440) switches the viewport to mode 3. `CVisionViewportDx9::RenderVisual` (0x009a4870) gives every blended part the negative view depth of its centre as sort key. `RenderOverlayZones` (0x009a2390) calls `RenderDelayeds` and `RenderDelayedsInOverlay` (0x009a1a90) per overlay zone; that sorts **one** list with `CompareDelayedSort64b` (0x0090a760, float compare). A menu (`CGameMenu`) is one zone; the order of menus is set by `ApplyMenuSortPriorities` (0x0059cfe0) | verified |
| Consequence | Frames are not drawn as blocks. Sorting by the frame's own box depth is wrong; the parts of all frames of a menu are interleaved by depth | verified |
| Quad depth | `CControlQuad::Draw` (0x0076ba60) puts the image tree at the alignment offset (`GetOffsetFromAlign`, 0x00762000, half sizes at `+0xa0` / `+0xa4`) and at z = 0.001 (float constant at 0x00b37b60). The third value of the quad's box (`+0x9c`) is not used there | verified |
| Slider depth | `CControlSlider::Draw` (0x00790090) puts bar and knob at z = -0.5 (0x00b36158), in front of the groove quads (`BgSlider...`) | verified |
| Child depth | `CControlFrame::AddChild` (0x00769b10) changes a child z of 0 to -0.01. The frame's box z is only used by `CControlFrame::InternalGetRelativeLocation` (0x00769bf0), for children with `+0x8c` set (position within the frame box) | verified |

## Button state index and pager

| Fact | Detail | Status |
|---|---|---|
| State index | `StateIndexGetFromFlags` (0x0076ad20), computed the same way in `CControlButton::Draw` (0x0076f9f0): selected (flag `0x2000`) + 2 x focused (flag `0x80` or `0x10000`) + 4 x disabled | verified |
| Missing images | If a state's image is missing, `CControlQuad::Draw` falls back: 5 to 1, 4 to 0, 3 to 1, 2 to 0, 1 to 0 | verified |
| Example | `PainterButtonSystem.FuncEnum.Gbx` has six entries `[Off, On, FocusedOff, FocusedOn, Off, Off]`. The painter's `CGameCtnPainter::InitButtonsFocus` (0x006d9370) sets flag `0x2000` on the back, save, save-as, reload, help, undo, redo and step-image buttons; `UpdateUndoRedoButtons` (0x006da210) disables undo and redo while their stacks are empty. So the system buttons are coloured (On), and disabled ones fall back to the grey Off image | verified |
| Pager | `CControlPager::SetCurrentPage` (0x00787380) shows the counter and the previous/next buttons from 2 pages on; the fast and first/last buttons only from `+0x174` pages. That value is 10 (constructor 0x00787060; no chunk sets it) | verified |

## Menu behaviour decided in the exe

| Fact | Detail | Status |
|---|---|---|
| "Press any key" after loading | `CGameLoadProgress::ProcessInputEvent` (0x006ef380) does not look at the `SInputEvent`; it forwards every event to the first child of the load screen (virtual call at offset 0x194). So any input the engine reports as an event continues, keys, mouse buttons and pad buttons alike. `SetStateWaitingKey` (0x006ef4f0, called from the track main loop at 0x0049315d) only sets the waiting state and shows `LabelPressKey`. Whether stick or mouse movement counts as an event was not checked | verified (decompile) |
| "Ask for opponents" default | The `CGamePlayerProfile` constructor (0x005c7be0) sets the field at object offset `0x1f0` to 1. The class's member table names that offset `AskOpponents` (entry at 0x00cea830, name string at 0x00b63ae0); the options menu reads the same field (0x00621c40, button `ButtonAskOpponents`). The default is on | verified |
| Opponent quick-choose dialog | `DialogQuickChooseGhostOpponents` (0x004cf9f0) is shown after loading when all three hold (track main loop, 0x004932b4 to 0x0049331d): the main loop is in race mode 1 or 3 and `HasOfficialOpponentGhosts` (0x00473290) is true (the track's ghost list holds ghosts for all four medals, types 2 to 5 = bronze, silver, gold, author); the profile's `AskOpponents` is on; `HasCustomGhostsSelected` (0x00473370) is false (no own ghosts chosen for this track in the profile, `SChallengeOpponents`, `GetChallengeOpponents` 0x0044bdb0) | verified (decompile) |
| Medal ghosts | `IsMedalGhost` (0x00472840) calls a ghost a medal ghost when its time (`+0x14`) equals the medal's target time (`CGameCtnChallengeParameters::GetTargetTime`, 0x005df0c0). They are not generated: they are the runs stored in the track's campaign replay (`SetDirectOpponentGhosts`, 0x00473be0, creates one instance per ghost of the list). 445 of the 495 campaign tracks in the Nations install have such a replay next to the track; for the others the dialog does not appear | verified (decompile; the 445/495 count is a file count) |
| Replay browser buttons | `MenuReplay_CryptedConnect` (0x0064a560) wires them. `ButtonSelectAll` is `MenuReplay_OnSelectAll` (0x00649ff0): it marks all replays (not folders) or clears all, decided by the state of the first replay; it does not go to the root folder. `ButtonFlat` sets flag `+0x51c`, which `MenuReplay_FilterAndRedraw` (0x0064a390) passes to the lister as "flat". `ButtonRefresh` is `MenuReplay_OnRefresh` (0x0064a740, clears and re-reads), `ButtonUp` is `OnPathUp` (0x0064a9a0) | verified (decompile) |
| Replay editor selection | `MenuReplayEditor` (0x0046db00) is the only caller of `MenuReplay(1, 0)` (0x0046db29); the first argument turns on multi-select (field `+0x520`). Then `MenuReplay_OnSelectReplay` (0x0064a860) enters a folder on click but toggles a replay's mark (row flag `+0x2c`) instead of opening it. `MenuReplay_OnOk` (0x0064a1f0): nothing marked gives the message "You must select at least one replay!" (general message function 0x00609910); otherwise the first marked replay opens the replay-functions dialog (`FrameDialogViewReplay2`) | verified (decompile) |
| No preview in the replay browser | `FrameViewReplay2` has only `FrameNavButtons`, `FrameReplays` and `CardOk`; `MenuReplay_OnReplayFocused` (0x00649f90) only copies a string on focus. The track browser differs: `FramePlayChallenge2` has a `FramePreview` frame (image, name, author, copper price, four medals, `ButtonOk`) left of the list, and `MenuChooseChallenge_OnSelect` (0x006414b0) shows it on a click in single-select mode | verified (pack data, decompile) |
