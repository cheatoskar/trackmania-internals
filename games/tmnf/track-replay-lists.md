# Track and replay lists: filters, order, the search dialog, list layout (TMNF, TMUF)

How the game builds the replay list (Replays, and Editors > Edit a replay) and the track list (Play > load a track, Editors > Edit a track), where it filters and sorts them, the track search the game already has behind '/', and where the list frames sit on screen. For a mod that wants a search or another order without changing what the game does elsewhere. Used by the Horizon Client's list search (0.4.4).

Builds: TMNF `TmForever.exe` 2.11.26, PE timestamp `4d431494` (TMLoader's TmForever 2.12.0 has the same `.text`; it loads at a random base, so add the load delta to every address and to every absolute dword in the code). TMUF 2.11.26 standalone, PE timestamp `4b9e8add`. All addresses are link-time VAs (base 0x00400000). TMNF names come from the public TMNF map symbols; the TMUF column was ported by masked byte compare (relocated dwords and call/jump targets masked, match unique) and every site was compared byte for byte against both exes on disk.

Status: static analysis (disassembly), my layout log of the replay and track lists (2026-12-17, TMLoader 2.12.0, read-only: control boxes, places and the game's picker values next to window pixels) and my in-game test of the search and the order on TMLoader (2026-12-18). Marked per row.

## Building the lists

| What | TMNF | TMUF | Status |
|---|---|---|---|
| `CGameFid::FilterGameFidsForDisplay`, cdecl (out, all infos, path, flatten, remove empty folders, object, member filter, mode): keeps the entries of the current folder (all of them with Flat), calls the member filter for every file entry (never for folders), drops folders with nothing kept and sorts the result by name. Selection, pages, Ok, Shoot video and Select all work on that result | `0x00707900` | | verified (static) |
| The sort at its end: `push sCompareNames; call QSort`; the operand of the push (the comparator) is at the second address | `0x00707C4E` (operand `0x00707C53`) | `0x00707AEE` (operand `0x00707AF3`) | verified (static); replacing the operand with a comparator that calls the game's one first: verified (in game) |
| `CGameFid::sCompareNames(CGameFid* const*, CGameFid* const*)`, cdecl: folders first (fid `+0x18` non-zero), then by name | `0x00707100` | `0x00706FA0` | verified (static) |
| Replays: `CGameCtnMenus::MenuReplay_FilterAndRedraw()`, thiscall: filters `CGameCtnReplayRecordInfo::s_ReplayRecordInfos` into the folder list (menus `+0x534`) and the list shown (`+0x528`, count `+0x510`) | `0x0064A390` | `0x0064A420` | verified (static) |
| `CGameCtnReplayRecordInfo::s_ReplayRecordInfos` `{count, items}` | `0x00D699B0` | `0x00D6B010` | verified (static) |
| Its member filter `CGameCtnMenus::ReplayRecordInfosFilter(CGameFid*)`, thiscall, `ret 4`, 15 bytes: `return fid+0x54 == 0` | `0x00649F60` | `0x00649FE0` | verified (static) |
| Tracks: `MenuChooseChallenge_UpdateChallengeInfos` filters `CGameCtnChallengeInfo::s_ChallengeInfos` through the virtual `MenuChooseChallenge_GameFidFilter` | `0x0063FD20` | | verified (static) |
| `CGameCtnChallengeInfo::s_ChallengeInfos` `{count, items}` | `0x00D69120` | `0x00D6A780` | verified (static) |
| In `CTrackManiaMenus` the virtual's slot points at a 5-byte `jmp` to the `CGameCtnMenus` one: hook the jump, not the slot | `0x004D92E0` -> `0x006403E0` | `0x004D8F30` -> `0x006404D0` | verified (static) |
| `CGameCtnMenus::MenuChooseChallenge_InitChallengeInfos()`, thiscall: builds the track list again (filter, order, count); the game calls it after its own search dialog | `0x00640090` | `0x00640180` | verified (static); calling it from the main menu: verified (in game) |

## Fields the lists show

| What | Offset | Status |
|---|---|---|
| Both info classes: fid `+0x14` (`CSystemFidFile*`, its file name `{u32 length, wchar_t*}` at `+0x74`), folder entry when `+0x18` is non-zero, name `+0x1C` (`{u32 length, wchar_t*}`; for a replay the file name without `.Replay.Gbx`) | | verified (static, reflection) |
| Replay info: map uid `+0x34`, map collection `+0x38`, map author `+0x3C` (CMwId each, `SGameCtnIdentifier`), best time `+0x40` (ms), player nickname `+0x44` (wide), login `+0x4C` (UTF-8), hidden unless `+0x54` is 0 | `CGameCtnReplayRecordInfo` | verified (static) |
| Track info: uid `+0x38` (`MwGetId`: `lea eax, [ecx+0x38]`), environment `+0x3C`, author login `+0x40` | `CGameCtnChallengeInfo` | verified (static) |
| CMwId name lookup; the dword at `+0x28` of the function is `&CMwId::s_NameTable` | TMNF `0x00935400` (table `0x00D739E0`), TMUF `0x00935290` (table `0x00D75040`) | verified (static) |

## The game's own track search ('/')

| What | TMNF | TMUF | Status |
|---|---|---|---|
| '/' in the track list: `CGameCtnApp::ProcessMenuInput` checks for key `0x2F` (or `0x110000`) only while exactly one menu is on screen and calls `MenuChooseChallenge_AskStringFilter` | `0x005E7C10` | `0x005E7D40` | verified (static) |
| `CGameCtnMenus::MenuChooseChallenge_AskStringFilter()`, thiscall: checks the frame at menus `+0x124` and opens the game's "Search filter:" dialog bound to the menus parameter `MenuChooseChallenge_FilterString` | `0x00640300` | `0x006403F0` | verified (static) |
| The text lands in menus `+0x194` (length) / `+0x198` (UTF-8) and stays for the whole start. The game's test: the whole text as one piece, ASCII case ignored, in the name without format codes or in the author's login (test at the second address) | `0x006403E0`, test `0x006404A6` | `0x006404D0`, test `0x00640596` | verified (static) |
| The replay list has no such key and no filter text: only folders and Flat | | | verified (static) |
| `CGameDialogs::AskString(...)`, thiscall, 12 arguments, `ret 0x30`. With no target it binds the field to the dialogs' own `String` (`+0x18`); result `+0x14`: 0 open, 1 Ok (`AskYesNo_Yes`), 2 closed otherwise (`HideDialogs`) | `0x0060A0C0` (`AskYesNo_Yes` `0x006092D0`, `HideDialogs` `0x00609220`) | `0x0060A220` (`0x00609430`, `0x00609380`) | verified (static); calling it for the replay list: verified (in game) |
| `CGameApp::GetBasicDialogs`: app `+0x110`; the dialogs' menu `+0x70`, on screen while menu `+0xB0` is set | `0x0059BCA0` | `0x0059BEF0` | verified (static) |

## Menus on screen

| What | Offset / address | Status |
|---|---|---|
| `CTrackMania` `+0x194` = `CTrackManiaMenus*` (MenuManager); its main menu (`CGameMenu*`) at `+0x788`; the track browser's frame at `+0x124` | | verified (static) |
| Menus on screen: app `+0xC8` `{count, items}`; 1 = no dialog in front | | verified (static) |
| `CGameMenu::GetCurrentFrame`: the frame stack at menu `+0x98` `{count, items}`, the last one is shown | TMNF `0x004FAC20`, TMUF `0x004FA8A0` | verified (static) |
| A control's or frame's name: its CMwId at `+0x18` (`MwGetId`: `lea eax, [ecx+0x18]`) | | verified (static) |
| Frame names: replay list `FrameViewReplay2`, track list `FramePlayChallenge2`. Controls in both: `FrameHeader` (orange title), `QuadBgNavBar` (the dark path row), `ButtonSelectAll` (only visible in the multi-track choice; its slot in the path row is free otherwise) | | verified (layout log) |

## Where a control sits on screen

| What | Value | Status |
|---|---|---|
| A control's place: `CSceneMobil::GetLocation(sector)`, thiscall, `ret 4` (translation of its location) | TMNF `0x007B38A0`, TMUF `0x007B34B0` | verified (static, layout log) |
| Its box: centre `+0x94`, half size `+0xA0` (vec3 each, relative to the place) | `CControlBase` | verified (layout log) |
| Visible when bit 0 of `+0xFC` is clear (`CControlBase::GetIsVisible`) | `CControlBase` | verified (static) |
| A label's text: `CControlLabel` `+0x130` `{u32 length, wchar_t*}` | | verified (layout log) |
| The menu scene is stretched over the whole window: x from +1 at the left edge to -1 at the right edge (mirrored), y from +0.75 at the top to -0.75 at the bottom, whatever the window's aspect | | verified (layout log; the search bar placed from it sits right in my game) |
| `CControlBase::s_PickerManager` (the dword at `+0x23` of `CControlBase::GetMousePosInZone`): window pointer as -1..1 at `+0x450`, the picked point in the scene at `+0x49C` (x the same, y times 0.75) | TMNF `0x00762190`, TMUF `0x00761B70` | verified (layout log) |
| The title row of both list frames: 0.0625 high under the top edge of `FrameHeader`, as wide as `QuadBgNavBar` | | verified (layout log, in game) |

## The list font

| What | Value | Status |
|---|---|---|
| The list text (titles, path row, entries) is the bitmap font `Menu\Media\Font\United.Font.Gbx` (see [menu-ui.md](menu-ui.md)). Its Latin page is also a loose file in the install: `<game dir>\GameData\Menu\Media\Font\United_Textures\United_00.dds`, 1024 x 256, DXT5, the letters in the alpha channel, 349 712 bytes, the same file in TMNF and TMUF | | verified (file) |
| The page holds the Latin-1 letters in rows on a shared baseline; at the font's own size a line is 38 pixels, the baseline 30 pixels below its top, a space 8 pixels wide | | verified (measured from the file) |

## Gotchas

- The track filter is virtual: in `CTrackManiaMenus` its slot leads to the 5-byte `jmp` above, so retargeting that jump changes the filter without touching the function.
- '/' in the track list depends on the game's key map knowing '/' (inferred, not seen on a keyboard where it fails). `MenuChooseChallenge_AskStringFilter` can be called from the main menu instead; it does the same frame check as the key.
- The member filter is called for file entries only, never for folders.
- The game's track search text stays set for the whole start. A mod that filters on its own text and leaves the game's text set gets both filters.
