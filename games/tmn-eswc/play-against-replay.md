# Racing against a replay on the 2006 engine (Nations ESWC, Sunrise, Original): the Replays menu path and ChallengeType 7

What the Replays menu does when a replay is chosen and Play is pressed, how a mod can run the same path from the main menu, and why a race started the "obvious" way has no ghost: the game decides between "race the replay's map with the replay's ghosts" and "race the map alone" by `CTrackMania.ChallengeType`.

Exes (addresses are link-time VAs, image base 0x00400000), in the order **ESWC / Original / Sunrise**: ESWC unofficial 1.80 build `983bd127`, Original Online Patch v2 community exe `75e129d7`, Sunrise Win10 repack `e59dfc7e`. There is no ManiaCode, no command-line file open and no "Play against" dialog in these games (the string is absent); the only route is Replays > replay > Ok > Play.

Status: static analysis. ESWC read in a disassembler (**verified, static**); Original and Sunrise compared against ESWC by instruction pattern and checked at the key instructions (**inferred, ported**). The chain below was written as code and unit-tested against the exe bytes, but the full chain was **not confirmed in a live game** after the ChallengeType 7 fix; the symptom it fixes was seen live (below).

## The handlers (found through the reflection member tables)

| Item | ESWC | Original | Sunrise | Status |
|---|---|---|---|---|
| `DialogViewReplay_OnPlay` (writes dialog result) | 0x007541c0 (`[+0x2e0]` = 0x18) | 0x00847270 (`[+0x254]` = 0x12) | 0x00848ee0 (same) | verified (ESWC) / ported |
| `DialogViewReplay_OnView` | 0x00754190 (0x19) | 0x00847240 (0x13) | 0x00848eb0 (0x13) | same |
| `MenuReplay_OnOk` (menu result 4) | 0x00785fc0 | 0x00877000 | 0x00878b30 | same |
| `s_ReplayRecordInfos {count, items}` | 0x00caf544 / 0x00caf548 | 0x00bc866c / 0x00bc8670 | 0x00bcd438 / 0x00bcd43c | same |
| menus: selected-infos buffer `{count, items, cap}` | +0x2ec / +0x2f0 / +0x2f4 | +0x260 / +0x264 / +0x268 | same as Original | same |
| menus: first info / menu result | +0x2e8 / +0x2e4 (= 4) | +0x25c / +0x258 (= 4) | same as Original | same |
| App-loop branch on the dialog result (Play: "Please wait", sound 0x12, state change) | 0x006ea214 -> 0x006eaaae | 0x008006db -> 0x0080111d | 0x008021ab -> 0x00802bed | ESWC verified; others `inferred` (addresses not re-read) |
| App method "rescan replays" (no arguments; `mov eax,[ecx+F]; test; je; mov ecx,[ecx+F+4]; push ecx; push eax; call refresh; add esp,8; ret`) | 0x007173b0 | 0x00820410 | 0x00821f30 | verified (ESWC) / ported |
| F: the app's folders object (the same one the map list rescan uses) | +0x1f0 | +0x1b8 | +0x1b8 | verified / ported |
| `CGameCtnReplayRecordInfo::RefreshFromDisk(folders, filter)` (cdecl): drops infos whose file is gone, lists files of class `0x2403f000` under the folders, builds one info per file, sorts | 0x007adb80 | 0x0089a490 | 0x0089c090 | verified / ported (mnemonic stream differs only in register allocation) |
| The Replays page's entry function (clears +0x160, sets `+0x2c` = 0 on every info, rescans, rebuilds the list) | 0x007862e0 | 0x00877320 | 0x00878e50 | verified / ported |
| Dialog page of the viewer | `FrameDialogViewReplay2` (string 0x00c39864) | 0x00b51cb4 | 0x00b56664 | verified (string) |
| Dialog layer in menus / "active dialog page" | +0x37c / +0x3b4 | +0x2f0 / +0x328 | +0x2f0 / +0x328 | verified |

Replay info object (0x50 bytes): +0x14 the file (`CSystemFidFile`, wide `FileName` at fid+0x58 as `{len, ptr}`), +0x18 must be 0 (non-zero = a folder; `OnOk` skips it), +0x2c the "selected" dword (constructor sets it to 0). `MenuReplay_OnOk` copies every info with `+0x2c != 0` and `+0x18 == 0` into the buffer, then sets menu result 4.

## The path, step by step

1. Put the replay into a folder the game scans (`<exe dir>\GameData\Tracks\Replays\...`); run the rescan so an info exists for the file.
2. Set `+0x2c` = 1 on that info and 0 on every other one; call `MenuReplay_OnOk` (thiscall on the menus); the menu result is now 4 and the buffer holds one info.
3. The app loop builds the merged replay (`BuildMergedReplay`, ESWC 0x0068bb50 via 0x006e9add), stores it at app+0x144 (ESWC) and opens the viewer dialog `DialogViewReplay` (call at 0x006e9df2, then waits on the dialog result at menus+0x2e0). A failing merge opens a message dialog instead.
4. Once the dialog is up (the layer is shown, the dialog result is still 0 and the active page is the viewer's, a few frames in a row), call `DialogViewReplay_OnPlay`: dialog result 0x18 (ESWC) / 0x12 (the others). That value takes the app loop to the play branch (ESWC state 0x617 at 0x006e709e): `SetChallenge(app, replay + 0x60)`, then the play fiber (ESWC 0x006eb540).

The menu result 4 is **not** cleared when it is handed on; it is reset when the menu fiber runs again (ESWC 0x007889d8). A second start right after the first is therefore best guarded by "menu result is non-zero".

## ChallengeType 7

The play fiber branches on `CTrackMania.ChallengeType` (ESWC app+0x2e8, Sunrise app+0x2a0, Original app+0x2a0; set by `SetChallengeType(int)`, ESWC 0x00730400 `mov [ecx+0x2e8], arg; ret 4`, Original 0x00823370 and Sunrise 0x00824f00 with `[ecx+0x2a0]`).

| Type | Where | What the race gets | Status |
|---|---|---|---|
| **7** | ESWC 0x006ee4aa `cmp [app+0x2e8], 7`; Original 0x008045a1; Sunrise 0x008060b1 (same bytes: `83 be a0 02 00 00 07 0f 85 .. 8b 86 0c 01 00 00` in the two older exes) | the app's challenge (the replay's map, set by the viewer's Play); later (ESWC 0x006ee662) `race->SetGhosts(replay->Ghosts)` (ESWC 0x006c5840: race+0x6cc = 1, copies the replay's ghosts into race+0x6f0, reflection `CTrackManiaRace1P.RaceGhosts`; Original / Sunrise `SetGhosts` 0x007dca40 / 0x007ddf90, `RaceGhosts` +0x420 / +0x474) | verified (ESWC) / ported |
| any other | same fork | `menus.SelectedChallengeInfo` is loaded again as a map file (class `0x24003000`) and raced **alone**; with no info selected a new empty challenge | verified (ESWC) / ported |

The main menu's Replays button (`CTrackManiaMenus::MenuReplayEditor`, ESWC 0x006a2810, Original 0x007bb8c0, Sunrise 0x007bcdb0, found as reflection entries) calls `SetChallengeType(7)` and sets the menu mode (5 on ESWC, 4 on the others). A start that skips the button and leaves the type at 3 (what "play a map" uses) gets the right map but **no ghost**.

Observed live on ESWC (2026-12-01): the chain above with type 3 started a race on the right map without the ghost; the same chain by hand had the ghost. Writing type 7 before `MenuReplay_OnOk` (and putting the old value back if the viewer never comes up) fixes it by this reading; not re-run live yet.

## Replay file classes in these games

| Fact | Status |
|---|---|
| A replay's GBX class in the three 2006-engine games is `0x2403F000` (race replays) or `0x2407E000` (other replays, and the old id under which TMX serves older records); both are accepted by the game's replay lister and by the path above | inferred (accepted by the code that lists them; not run for a TMX replay of the `0x2407E000` kind) |
| The newer class id `0x03093000` is the same class under its new name (TMNF/TMUF); records of Nadeo maps on TMX can still carry the old id with chunks using the new ids | verified (reading files; see [../../formats/gbx.md](../../formats/gbx.md)) |
| TMX replays must come from the exchange that matches the game | inferred |
