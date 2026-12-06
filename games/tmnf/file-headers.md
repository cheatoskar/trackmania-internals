# File headers: who reads them, and why Reload opens every file (TMNF, TMUF)

How TMNF reads the headers of maps and replays under `<Documents>\TrackMania\Tracks\`, where the start and the in-game Reload of the replay and track lists spend their time, and what the game's own file cache keeps per file. For a tool that wants faster lists without changing what the game shows.

Builds: TMNF `TmForever.exe` 2.11.26, PE timestamp `4d431494`; TMLoader's TmForever 2.12.0 (same timestamp) has the same `.text` byte for byte but a relocation table and a random load base. All addresses are link-time VAs (base 0x00400000). TMUF 2.11.26 standalone (`4b9e8add`) was not checked.

Status: static analysis (disassembly with the public TMNF map symbols), timings from my own folder (18 897 `.Gbx` files) and the hang log of a stalled start (2026-12-05). The index described at the end is built but has not run in the game yet.

## The one header read

| What | Where | Status |
|---|---|---|
| Every header read goes through `CSystemFid::LoadHeaderUserData(CClassicBuffer*)`, thiscall, `ret 4` | `0x004260B0` | verified (static, all callers) |
| It frees the fid's header block, sets it to 0, opens the file and reads the GBX header in header-only mode (`DoFidLoadRefs(1, buffer)` `0x0041A3A0` -> `CSystemArchiveNod::LoadCurrentHeader` `0x004175B0`) | | verified (static) |
| Fid fields it sets: class id `+0x64` (-1 = not read), header user data block `+0x68`, and two flag bits in `+0x1C` (`0x200`, `0x400`, from the archive) | `CSystemFid` | verified (static) |
| `+0x68`: 0 = not read, 1 = read and the file has none, else one heap block `u32 count; count x {u32 chunk id, u32 size}; data` where a size with bit 31 set is a chunk left on disk (no data in the block). Block length = `4 + 8*count + sizes without bit 31` (`HeaderUserData_DumpToCache` `0x004261B0`) | | verified (static) |
| `CSystemFid::ResetHeaderUserDatas`: `+0x64 = -1`, frees `+0x68` | `0x00426180` | verified (static) |
| `CSystemFid::HeaderUserData_RestoreFromCache(const u8*, u32)`, thiscall, `ret 8`: only when `+0x68 == 0`; size 1 sets `+0x68 = 1`, else a copy of the bytes | `0x00426200` | verified (static) |
| Loader of plain files on disk (fid `+0x6C`); `CSystemFidFile::OSCheckIfExists` compares with it | `0x00CCBF90` | verified (static) |
| Full path of a file fid: parent `+0x14` (folder or drive), file name `{u32 length, wchar_t*}` at `+0x74`; folders and the drive keep their name at `+0x40`, a backslash is added when missing; the drive's name is the absolute root. Method tables `CSystemFidsFolder` `0x00B2FFB4`, `CSystemFidsDrive` `0x00B3067C` (`GetFullName` at `+0x98`) | | verified (static) |

## Reload of the lists

| What | Where | Status |
|---|---|---|
| Replays > Refresh: `CGameCtnMenus::MenuReplay_OnRefresh` -> `ScanDiskForReplays` -> `CGameCtnReplayRecordInfo::RefreshFromDisk(const CSystemDataFolders&)`, cdecl | `0x0064A740`, `0x005E4830`, `0x00659190` | verified (static) |
| `RefreshFromDisk`: deletes infos whose fid is gone or whose disk file no longer exists, lists every replay fid under the folders recursively (`GetAllChildFidByClassId`, class `0x03093000`, sorted by name), `Build` per fid, then `UpdateFoldersHierarchy` | | verified (static) |
| `Build` (`0x00659090`) finds the info with a linear search (`GetFromFid` `0x00658C90`: O(n^2) per Reload); for an existing info it calls `ResetHeaderUserDatas` and `SetFid`, and `SetFid` (`0x00658F10`) reads the header again. **Every Reload opens every replay.** | | verified (static) |
| Track list: `ScanDiskForChallenges` (`0x006060B0`) -> `CGameCtnChallengeInfo::RefreshFromDisk(folders, callback)` (`0x005CF100`) -> `Build` (`0x005CEEF0`), then `SortByName` (`0x005CDDE0`). Same pattern | | verified (static) |
| The list of replay infos is also what a solo race takes its PB and medal ghosts from (`CTrackManiaRace1P::SetCurrentChallengeReplays`), so leaving autosaves out of the list changes the race | | verified (static) |

## The start and the game's own cache

| What | Where | Status |
|---|---|---|
| `CGameCtnApp::LoadAndRefreshFidCache` -> `CPlugFileFidCache::InstallAndUpdate(CMwRefBuffer*, const CFastBuffer<CSystemFids*>&, int)`, cdecl | `0x005EB690`, `0x0089A360` | verified (static) |
| The cache keeps header blocks per **folder**. A folder whose write time changed (one new autosave) is dirty: none of its files is installed from the cache, and every file in it gets `LoadHeaderUserData` again | `0x00899EB0` | verified (static) |
| For a cached file the game sets only `+0x64` (`CPlugFileFidCache::AssociateFidWithThis` `0x00899500`), the size at `+0x80` and `+0x68` (`RestoreFromCache`). The `+0x1C` bits of a real read stay clear | | verified (static) |
| Cache entries are only made for blocks under 0x4000 bytes (a map with its thumbnail is often larger: read again every start) | `CreateCache_FromFolder` `0x00899A70` | verified (static) |
| One stalled start: 32 s in `InstallAndUpdate`, 8 318 read operations | | observed (hang log) |
| Opening each of 18 897 files and reading 64 bytes, cold: 260 s (13.7 ms a file). Header blocks: maps 10.6 KB median (32 KB max), replays and autosaves 0.3 KB | | observed |

## A per-file header index (Horizon host, `TrackIndex`)

One inline hook on `LoadHeaderUserData`: for a disk file under `Tracks\` whose size and last write time equal those of a block the game read before, free the old block with the game's `delete[]` (`0x00402F6B`), set `+0x64`, and call `RestoreFromCache` with the stored bytes (the state the game's own cache produces); otherwise call the game's function and store its result. The bytes are the game's own result for that file, so no GBX parser is involved and the lists are built by the game as before. Each hooked function starts with `push -1; push <handler>` (7 bytes, no relative operand). Off with the Competition Patch.
