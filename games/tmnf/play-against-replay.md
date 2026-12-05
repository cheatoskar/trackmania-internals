# Racing against a replay (TMNF, TMUF): the game's own paths, how the race holds its ghosts, the opponent list

How the game itself starts "play against a replay" (the Replays menu, a double-clicked `.Replay.Gbx`, a ManiaCode link), where a solo race keeps the opponent ghosts, how a ghost is loaded from a file, and how the list of opponents at the left of the screen is built. For mods that want to start such a race or add a ghost to a running one.

Builds: TMNF `TmForever.exe` 2.11.26, PE timestamp `4d431494`; TMUF `4b9e8add`. Addresses are link-time VAs (base 0x00400000), `TMNF / TMUF`. TMNF read in Ghidra with the public map symbols (**verified, static**); TMUF ported by masked byte comparison with every call target and global compared (**inferred, ported**, "same code, shifted addresses"). Nothing here was run in a live game; the checks are on code. The 2006 engine games work differently: [../tmn-eswc/play-against-replay.md](../tmn-eswc/play-against-replay.md). Rules for what such a mod may do online: [../../modding/tmx-rules-for-mods.md](../../modding/tmx-rules-for-mods.md) (racing a replay's ghost is a vanilla offline mode, `ChallengeType` 0xc; the Competition Patch path was not examined).

## Three entries, one race start

All run inside `CTrackMania::UpdateGame` (0x00497830 / 0x004975d0), after the menu fiber hands it a menu result (`menus+0x704`, `EMenusResult`).

| Menu result | Set by | What UpdateGame does |
|---|---|---|
| 4 | `CGameCtnMenus::MenuReplay_OnOk` (0x0064a1f0): Replays menu, Ok | builds the merged replay, shows the "View replay" dialog (View / Edit / Validate / **Play** ...). Play writes dialog result 0x35 into `menus+0x700` |
| 5 | `LaunchManiaCodeAction` (0x004fb950 / 0x004fb5d0), ManiaCode action 7 "view replay"; also a double-clicked `.Replay.Gbx` | merged replay, `CheckReplay`, then `DialogReplayLoaded` with the buttons **Play against** (0x35) / Watch (0x36) / Cancel (0x22) |
| 6 | same function, action 6 "play replay" | same load and checks, **no dialog**, straight to the race start |

Race start (result 5 or 6; 4 differs only in where the merged replay is kept): the merged replay is built from the replay info (`BuildMergedReplay`, 0x005dbbc0), `CheckReplay` (0x005fdcb0) refuses mixed ghost versions ("Cannot merge replays versions"), then the load screen, `SetChallenge` with the replay's **embedded map** (replay + 0x24), and `SetChallengeType(0xc)`. So the map does not need to be in the user's map folder; the ghosts are those of the merged replay. On a Nations account (not paying) the game only allows pure Stadium maps there and shows its own message otherwise.

| Fact | Value | Status |
|---|---|---|
| Menu / dialog result fields | `menus+0x704` menu result, `menus+0x700` dialog result, `menus+0x710` info buffer `{count, items, cap}`, `menus+0x784` app | verified (static) / inferred (TMUF) |
| App fields | `+0x148` data folders, `+0x194` menus, `+0x3ec` ManiaCode action queue, `+0x404` queue enabled (set in the `CGameCtnApp` constructor), `+0x45c` merged replay, `+0x460` replay info, `+0x47c` record time, `+0x46c` nickname, `+0x418` challenge type | verified (static) / inferred (TMUF) |
| ManiaCode actions come from | `CGameCtnApp::OnReplayReceivedForManiaCodePlayReplay` (vtable slot +0x1b4, 0x005f1a30 / 0x005f1bf0) and `...ViewReplay` (slot +0x1b8, 0x005f1a90 / 0x005f1c50): a new 0x54-byte action (type 6 / 7, +0x38 the file's full name) appended to the queue at app+0x3ec. `DoMenus` runs the queue only from its idle state, when the network is idle and `app+0x404` is set | verified (static) |
| Starting from the command line / a second launch | `CmdLineFile_Open` (0x005e7530 / 0x005f1dd0): a file outside the user location is **copied** into a folder the game keeps at app+0x2ac and looked up there (what that folder is was not identified); a replay opened while the main menu is reachable calls ViewReplay (slot +0x1b8). The window message `WM_COPYDATA` with `dwData` 'ELIF' reaches it (`WndProc` 0x00528cd0) only while the command-line slot (app+0x124) is empty | verified (static) |

### Files, not paths

The game never takes a path directly. It needs a `CSystemFidFile` and builds a `CGameCtnReplayRecordInfo` from it (`Build`, cdecl 0x00659090 in both builds); the record is loaded later. `CSystemEngine::FindFid(fids, path, create)` (0x0041d5b0 / 0x0041d5d0) resolves an absolute path through the engine's drives; with `create` set it adds a fid for a file that exists on disk but is not indexed yet. The file has to lie under a location the engine knows (the user folder or the game folder). That a fresh sub-folder works was not tested.

## How a solo race holds its ghosts

`CTrackManiaRace` (TMNF offsets, TMUF identical in the instructions compared):

| Member | Meaning | Status |
|---|---|---|
| +0x520 | `CFastBuffer<CMwNodRef<CGameCtnGhost>>` `{count, items, capacity}`: the opponent ghosts | verified (static) |
| +0x538 | one more ghost: the "current race" ghost (reference / medal, the blinking shader in `Ghosts_UpdateAsync`) | verified (static) |
| +0x52c / +0x560 / +0x56c | previous race's ghosts / `CGameCtnGhostInfo` list (choose-opponents dialog) / replays of the map | verified (static) |
| ghost +0x8c app, +0x90 `CGameMobil`, +0xa0 flag, +0xe8 race time | | verified (static) |
| player info +0x2ac `RaceStartTime`, +0x314 `RaceState` (0 countdown, 1 running, 2 finished) | | verified (static) |

- A restart runs `CTrackManiaRace::ResetPlayer` (0x004831f0 / 0x00482fe0), which for the local player calls `Ghosts_Restart(startTime)` (0x004fc900 / 0x004fc580), which calls `Ghosts_ResetGhost` (0x004fc4e0 / 0x004fc160) for +0x538 (main) and every entry of +0x520. `Ghosts_ResetGhost` creates the ghost's mobil on first use (`StartReplay_Prepare` + `StartReplay_Run`, which adds the mobil to the scene), else just restarts it.
- The list is rebuilt only by `Ghosts_Clear` (constructor, `Init`, `OnPlayFieldModified`, destructor), `Ghosts_SetFromSelection` and `CTrackManiaRace1P::AddSelectedGhosts` (0x00473e60; at race start for challenge types 1 and 3, after the choose-opponents dialogs). **An entry appended to +0x520 therefore survives every restart until the map ends or the player picks opponents.**
- `Ghosts_Stop` (0x004fc970) runs at the finish; ghosts stop there and start again at the next restart. With `RaceState` 2 an added ghost waits for the next restart.
- `Ghosts_GetBestCurrentOpponent` (0x004fc870) is the **last** entry of +0x520 whose race time (+0xe8) is not -1. Its only caller is the checkpoint info (`DisplayCheckPointInfo`): the game's own checkpoint difference compares against the last opponent ghost.
- Challenge type 0xc: `CTrackManiaRace1P::SetGhosts` (0x00473910) calls vtable +0x12c = `SetDirectOpponentGhosts` (0x00473be0), which takes the infos from the merged replay at app+0x45c after checking that the race's map and the replay's map have the same identifier (`challenge +0xdc/+0xe0`: UID and collection).
- Calling `Ghosts_ResetGhost` for an appended ghost is exactly what a restart does for each ghost; the start time is `+0x2ac` of the local player's info. That doing it live (from a render callback instead of inside `ResetPlayer`) is safe is **unverified**.

### Loading a ghost from a file (the game's own recipe)

`CTrackManiaRace1P::LoadGhostFromIndex` (0x00472a20 / 0x004727b0): clear the "crypted medal times" flag (`CGameCtnChallenge::s_CryptedCheckMedalTimes`, 0x00ce8e98 / 0x00ceae98), `CSystemArchiveNod::LoadFromFid` (cdecl 0x0041ac00 / 0x0041ac10) with archive mode 7, set the flag back, require the node to be a `CGameCtnReplayRecord` (class `0x03093000`), take `ghosts[i]` from the record's list (+0x18) and `CSystemArchiveNod::Duplicate` (0x0041b830 / 0x0041b840) it (save to memory and load again, so it is a new object). `DoLoadFromFid` first looks for an already loaded node of the fid, so loading the same file twice gives the same record: that is why the copy is needed. Mode 7 also loads the map embedded in the replay (`BuildMergedReplay` requires `rec+0x24` to be set). `MwAddRef` / `MwRelease`: 0x00923e60 / 0x00924910 (TMUF 0x00923e70 / 0x00924920); `CFastBuffer<CMwNodRef<CGameCtnGhost>>::Add` 0x004fcc10 / 0x004fc890. All verified (static) for TMNF, ported for TMUF.

## The opponent list at the left of a solo race

`CTrackManiaRaceInterface::UpdatePositions` (0x004c42d0 / 0x004c3f20) fills it.

| Fact | Value | Status |
|---|---|---|
| Guards | the race is a `CTrackManiaRace1P` kind (class `0x24018000`), challenge type in {1, 3, 7, 0xc, 0xd}, the grid card (`this+0x118`) exists | verified (static) |
| Source | challenge type 0xd: one made-up ghost (`CreateFakeRaceGhost`, 0x004c28a0, name from app+0x46c). Else the buffer at race+0x520; if it is **empty** and the map has no official opponent ghosts, made-up medal ghosts from the target medal up to author (this is the "Author medal 0:24.54" line) | verified (static) |
| Rows | at most the card's row count (`card+0x1c0`): the buffer from its **last** entry backwards, and the record ghost at race+0x538 sorted in with `IsBetterGhost`. Per row a `CControlListItem` (0xd4 bytes): name = the ghost's nickname (+0xd0/+0xd4), time = `GetMmSsCcTimeStringFromMwTime(ghost+0xe8)`, icon = avatar or medal | verified (static) |
| Callers | `CTrackMania::ChallengeMainLoop` right after `AddSelectedGhosts` (call at 0x004933da; same offset +0x235a from the function start in TMUF), `OnSelectOpponents` (0x004c6290), `SwitchToRace` (0x004c603f). **Not on restarts**: a ghost appended to +0x520 afterwards is not listed until one of these runs | verified (static) |
| To refresh by hand | `race->vtable[0xe8]()` returns the `CTrackManiaRaceInterface` (`GetRaceInterface`, 0x0047b450, which jumps through vtable +0x94), then `UpdatePositions(iface)`. The made-up medal entries disappear when the real list is non-empty, as when the player picks opponents | inferred (reading of the code; not run) |
