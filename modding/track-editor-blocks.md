# Placing blocks from a mod in the track editor (TMNF, TMUF, Nations ESWC, Sunrise, Original)

The game's own functions for placing, removing and undoing blocks in the track editor, with addresses for the five
older games, and the traps that crash the game when a mod calls them. How the editor itself decides what to place is
in [games/tmnf/track-editor.md](../games/tmnf/track-editor.md).

Builds (PE timestamp; hashes in the [README](../README.md#coverage)): TMNF `4d431494`, TMUF `4b9e8add`, ESWC `5ce7272f`,
Sunrise `5cc8f0cf`, Original `5d337477`. Addresses are link-time VAs (image base 0x00400000). TMLoader's Forever exe has
the TMNF timestamp and code but is moved at run time: add the real image base.

Method: TMNF from the decompile with the public map names; TMUF by masked byte match; ESWC, Sunrise and Original by
comparing editor vtables and instruction streams. `verified (game)` = also called or read by a mod in the running game
(December 2026), `verified` = seen in the exe, `inferred` = concluded.

## Functions

All are `thiscall`. `GmNat3` is three `uint32` by value (x, y, z), a direction is 0 to 3.

| Function | TMNF | TMUF | ESWC | Sunrise | Original | Status |
|---|---|---|---|---|---|---|
| `CTrackMania::AutoSave()` (one undo step) | 0x004BC7A0 | 0x004BC420 | 0x00732E60 | 0x00827890 | 0x00825D60 | verified (game) |
| `CGameCtnChallenge::IsValidCoord(GmNat3)` | 0x005AAE30 | 0x005AAF80 | 0x00733B80 | 0x0082CB30 | 0x0082AEB0 | verified (game) |
| `CGameCtnChallenge::GetBlockFromPlayField(GmNat3)` | 0x005AB210 | 0x005AB3A0 | 0x00733DA0 | 0x0082CD50 | 0x0082B0D0 | verified (game) |
| `CGameCtnChallenge::GetBlockFromLocation(const GmIso4&)` | 0x005AB4A0 | 0x005AB630 | 0x00733FD0 | 0x0082CF60 | 0x0082B2E0 | verified (game) |
| `CGameCtnChallenge::CreateBlock(info, GmNat3, dir, variant, ground, flag, skin)` | 0x005A9E50 | 0x005A9FA0 | 0x006F9DF0 | 0x00810FD0 | 0x0080F4D0 | verified |
| `CGameCtnChallenge::IsBlockOnGround(info, GmNat3, dir)` | 0x005AD0A0 | 0x005AD230 | 0x00735A70 | 0x0082E970 | 0x0082CCF0 | verified (game) |
| `CGameCtnBlockInfo::GetNbBlockUnitInfos(ground)` | 0x006618E0 | 0x00661810 | 0x006E4F50 | 0x007FACD0 | 0x007F9220 | verified (game) |
| `CGameCtnBlockInfo::GetRotatedOffset(unit, dir, ground)`, returns a `GmNat3` | 0x00661B30 | 0x00661A60 | 0x006E50A0 | 0x007FAE20 | 0x007F9370 | verified (game) |
| `CGameOutlineBox::UpdateBox(CFastBuffer<ulong>&, GmNat3&)` | 0x0065B160 | 0x0065B080 | 0x007A6230 | 0x00894660 | 0x00892A60 | verified (game) |
| Undo | `ButtonUndoOnClick` 0x004A3E10 (editor) | 0x004A3BA0 | 0x00733130 (app, argument 1) | 0x00827B60 | 0x00826030 | verified (game) |
| Redo | `ButtonRedoOnClick` 0x004A3E60 (editor) | 0x004A3BF0 | same function, argument 0 | same | same | verified (game) |

In the three older games undo and redo first store the same 1 or 0 at editor `+0x94`.

### Through the vtable

Two editor classes build ordinary tracks: `CTrackManiaEditorFree` and `CTrackManiaEditorCatalog`, which derives from it.
TMLoader's TMNF opens the Catalog editor, so a check for the Free vtable alone finds nothing there. Remove and the fit
check are overridden in Catalog: call them through the vtable.

| | TMNF | TMUF | ESWC | Sunrise | Original |
|---|---|---|---|---|---|
| Free vtable | 0x00B3CD94 | 0x00B3CD8C | 0x00AF1560 | 0x00A4C5C8 | 0x00A482C8 |
| Catalog vtable | 0x00B38734 | 0x00B3872C | 0x00AEFB20 | 0x00A4AAF8 | 0x00A467F8 |

| Slot | Forever | ESWC, Sunrise, Original | Status |
|---|---|---|---|
| editor `PlayfieldModified()` | +0xB4 | +0xC0 | verified (game) |
| editor `CanPlaceBlock(info, GmNat3, dir, CFastStringInt& why)` | +0xE8 | +0xF0 | verified (game) |
| editor `PlaceBlock(info, skin, GmNat3, dir, variant, flag)` | +0x10C | +0x114 | verified (game) |
| editor `RemoveBlock(block, 1)` | +0x114 | +0x11C | verified (game) |
| app `UpdateBlockMobils()` | +0x98 | +0x12C (ESWC), +0x118 (Sunrise, Original) | verified (game) |

`+0x108` in Forever, the slot `TreatInput` uses, is a different function (TMNF 0x004AAA70).

## Members

| Member | Forever | ESWC | Sunrise, Original | Status |
|---|---|---|---|---|
| app: editor | +0x414 | +0x2E4 | +0x29C | verified (game) |
| editor: challenge / cursor | +0x20 / +0xBC | +0x18 / +0xB4 | +0x18 / +0xB4 | verified (game) |
| cursor: cell / direction | +0x14 / +0x3C | same | same | verified (game) |
| editor: green area frame (`CGameOutlineBox`, colour at +0x30) / its mobil | +0x3FC / +0x400 | +0x3F4 / +0x3F8 | +0x3F4 / +0x3F8 | verified (game) |
| challenge: block list {count, pointers} | +0x54 | +0x74 | +0x74 | verified (game) |
| challenge: collection / block info chosen in the editor / size | +0x90 / +0x94 / +0xA8 | +0xB0 / +0xB4 / +0xC8 | +0xB4 / +0xB8 / +0xCC | verified (game) |
| block: cell / direction / flags | +0x48 / +0x54 / +0x60 | +0x38 / +0x44 / +0x4C | same as ESWC | verified (game) |
| block: skin / block info | +0x20 / +0x24 | same | same | verified (game) |
| block info: type | +0x7C | +0x78 | +0x74 | verified (game) |
| what the mouse points at: follow these pointers from the editor every frame | +0x18, +0x74, +0x30, +0x1A0 | +0x14, +0x138, +0x40, +0x1B8 | +0x14, +0x124, +0x40, +0x1B8 | verified (game) |
| there: "something is under the mouse" / the point in the world | +0xD4 / +0x68 | +0xBC / +0x54 | same as ESWC | verified (game) |

Block flags: bits 0 to 5 variant, bit 12 on the ground, bit 13 the `flag` argument, bit 14 pillar.

## One action, one undo step

| Fact | Status |
|---|---|
| Undo is a list of whole-track snapshots. `PlaceBlock` and `RemoveBlock` do not call `AutoSave`, the editor's input handlers do. Many blocks followed by one `AutoSave` are one undo step | verified (game) |
| After the change: `AutoSave`, `PlayfieldModified`, `UpdateBlockMobils`. Without the last one the blocks are in the track but stay invisible | verified (game) |
| `CanPlaceBlock` fills `why` with the game's own reason text. Give it an empty string whose pointer is the game's empty string, and free it with the game's destructor | verified (game) |
| `CreateBlock` checks nothing and keeps the block that is already there, so two blocks can share a cell. The field stores one block per cell: to find the other one, walk the block list | verified |
| `RemoveBlock` on a pillar takes the block on top of it instead. Skip blocks with flag bit 14 | verified |
| A block may exist only in its ground or only in its air version: `GetNbBlockUnitInfos` is 0 for the missing one | verified (game) |
| The game hides its green area frame at every cursor move, so a frame of your own has to be shown again | verified (game) |

## Crash when blocks are changed during Present

A mod that draws its interface in `Present` and places blocks from there can crash the game, at once or one frame later.

The renderer has an "in frame" switch that is still 1 during `Present`. When a model changes while it is 1,
`CVisionViewport::VisualOnPlugDirty` uploads the model immediately instead of waiting for the next frame. Placing a
block passes through a state where the model has no vertices, so the upload asks for a vertex buffer of 0 bytes, which
fails, and the game uses a null pointer.

| | TMNF | TMUF | ESWC | Sunrise | Original | Status |
|---|---|---|---|---|---|---|
| global: pointer to the "a visual changed" callback | 0x00D6EB04 | 0x00D70164 | 0x00CA9248 | 0x00B8E0CC | 0x00B89324 | verified |
| `CVisionViewport::VisualOnPlugDirty(CPlugVisual*)` | 0x00956BA0 | 0x00956AE0 | 0x007EB200 | 0x006D5C10 | 0x006D4F80 | verified |
| renderer: "in frame" switch | +0x348 | +0x348 | +0x2F8 | +0x318 | +0x318 | verified |

The callback object is {vtable, renderer at `+4`, function at `+8`}.

| Fact | Status |
|---|---|
| Seen in Sunrise: a paste from `Present` crashed at 0x006F67B1 after a request for a 0-byte vertex buffer | verified (game) |
| Fix: check that `+8` holds `VisualOnPlugDirty`, set the switch to 0 while changing blocks, then back to 1. The changes then wait for the next frame, as when the editor itself places a block. No fault since in TMNF, ESWC, Sunrise and Original; TMUF uses the same code path but was not tested as long | verified (game) |
| Alternative: do the work outside the frame, for example from the window procedure or the game's logic step | inferred |
| Catching the first exception is not enough: it leaves half an entry in the scene's model list. A crash in Original at 0x0073E6C3, one frame after a caught exception, fits this | inferred |

## Is the player driving or building?

A solo race with a car stays alive under the editor all the time, so "there is a race" does not mean a test drive.

| Fact | Forever | ESWC, Sunrise, Original | Status |
|---|---|---|---|
| race: status written by `CGameRace::SetStatus` | +0x50 | +0x14 | verified |
| values | 0 = the car drives; anything else = finished (1), quit (2, 11, 15), reset (3) or not started | same | 0 verified (game), the others verified in the code |

A tool that shows inputs or times should show them in the editor only while this is 0.

## A track that crashes the game while loading

| Fact | Status |
|---|---|
| Forever 2.11.26 crashes at 0x009353C6 (read of address 0x14, called from 0x005A7D1C in the block set-up 0x005A7B00) when a track has a ground block (flag bit 12) at height y = 0 that is not a terrain block. The game looks for the terrain below, finds none and copies an id from a null pointer | verified |
| Of 436 Stadium tracks checked, every ground block at y = 0 was `StadiumPool`, `StadiumWater`, `StadiumDirt` or `StadiumDirtBorder`, except in the one track that crashed (a `StadiumCircuitTurbo` at 8, 0, 30) | verified |
| The same address in an unmodified game's crash log means a broken track, not a mod. A tool that loads random tracks can check the block list first | inferred |
