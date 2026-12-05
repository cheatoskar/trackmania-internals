# Replay input events in the older engines (ESWC, Sunrise, Original)

How a replay of the older engines keeps its driver's inputs, and what is still missing to show them in sync with a replay that plays. The later engine (TMNF/TMUF) is in [../tmnf/replay-playback.md](../tmnf/replay-playback.md).

| Fact | Detail | Status |
|---|---|---|
| Where the events are | on the replay record itself, not on a ghost. Chunk 0x2403F00D reads `EventsDuration` (u32) and, when it is not 0, an input-events store right after it: record +0x6c / +0x70 in the ESWC build (handler 0x0068a04b), +0x64 / +0x68 in the Sunrise and Original builds (0x007a9cdb, 0x007a8a5b). The Original build's reflection names the class `CConstructionReplayRecord`, `EventsDuration` at +0x64 | verified (static) |
| Store layout | the same as in the later engine (`CInputEventsStore::Archive`): archive at ESWC 0x00461e40, Sunrise 0x0049d1d0, Original 0x0049d170. Ring buffer `{count, items, capacity, head}`, 8-byte events `{u32 time, u32 value24 | actionIndex << 24}`, action ids `{count, items}` at +0x2c / +0x30 | verified (static) |
| Time base | race time + 100000 (helper `now - start + 0x186a0` at ESWC 0x0071b990, Sunrise 0x00839420, Original 0x00837790) | verified (static and files) |
| File chunk | u32 EventsDuration, u32 0, u32 nNames, names as lookback strings, u32 nEntries, u32 0, entries `{u32 time, u8 nameIndex, u32 value}` | verified (static and files) |
| Action names | in replays from all three builds: `Steer`, `SteerLeft`, `SteerRight`, `Accelerate`, `Brake`, `Respawn`, `Horn`. `Steer` is signed +-65536, the others 0/1. There are no `_FakeIsRaceRunning` / `_FakeFinishLine` markers (the strings are not in these exes) | verified (files, static) |
| Several ghosts | merging a replay with more than one ghost sets `EventsDuration` to 0 (ESWC 0x0068bf82: `cmp [rec+0x48],1; jbe; mov [rec+0x6c],0`), so only one-ghost replays carry inputs | verified (static) |
| Clip objects (ESWC) | the record's clip at +0x20, built at 0x0068c6e0 with one ghost block per record ghost (record +0x48 / +0x4c). Ghost block class 0x24062000 (vtable 0x00af3790, ghost at +0x40, no name string in the exe). Clip viewer class 0x2408a000 (vtable 0x00af4e30), clip at viewer +0x30. Clip player class 0x2405e000 (vtable 0x00af4fb0), clip at +0x14 | verified (static) |
| Playback time | unlike the later engine, which writes the ghost's race time to ghost +0x14 every frame, the ghost block's start (ESWC 0x007367d0) hands a pointer to a clock (start argument +0x2c) and to an offset (block +0x44) to the ghost's replay start (0x006b9ab0), which passes them on to the game object's method +0x114 that creates the replay mobil. The time therefore lives behind that clock pointer; its owner and layout are not resolved | inferred (static) |

## Open points

- The clock behind the ghost block's start: a breakpoint on ESWC 0x006b9ab0 or a memory watch on the clock pointer in a running game would settle it.
- Where Sunrise and Original keep their clip viewer.
