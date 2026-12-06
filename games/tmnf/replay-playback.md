# Watching a replay: the clip player, the ghost's time and its input events (TMNF, TMUF)

Where a replay that is being watched lives in memory, how to read "which ghost, at which time", and how to turn the ghost's recorded input events into steer, gas and brake for that moment. For a tool that wants to show a replay's inputs (an input display, a TAS viewer) without running the physics.

Builds: TMNF `TmForever.exe` 2.11.26, PE timestamp `4d431494` (all addresses below are link-time VAs of this build, base 0x00400000); TMUF `4b9e8add` has the same code bytes at shifted addresses (checked by byte pattern, not re-read in a disassembler). Member offsets come from the engine's reflection tables where a member has a name; "no member" means the offset is only visible in code.

Status of the page: found by static analysis (Ghidra with the public TMNF map symbols for TMNF, byte patterns for TMUF) and by reading real replay files. A reader built from it passed tests against fake game memory; it has **not** yet been run against the live game, so every row marked "static" is a claim about code, not an observed value in a running process.

## What a watched replay is

A replay drives no car. The game moves a ghost (`CGameCtnGhost`) from its recorded position samples; the car's own input fields (`InputSteer`, `InputGas`, `InputBrake`) stay empty. The ghost still carries the recorded input events, the same events as replay chunk `0x03092019` (what TMInterface's replay inputs come from), and the clip that plays the replay writes the ghost's current time into the ghost every frame.

## Where the replay is

| What | Where | Status |
|---|---|---|
| Replay watched from the Replays menu, after a finish, or shot as a video | `CTrackMania` + 0x1c8: the `CGameCtnMediaClipViewer`. It has no reflection member; `CTrackMania::UpdateGame` and `SwitchToEndRaceReplay` store it there (store at 0x0049da2c). Its `ClipPlayer` member (reflection, +0x30) is a `CGameCtnMediaClipPlayer` | verified (static) |
| Replay editor | `CTrackMania.Editor` (+0x414) when it is a `CGameCtnMediaTracker`; its `MediaClipPlayer` member (+0xb4) | verified (static) |
| Ghosts of the clip | clip player +0x98 and +0xa4: two `{count, items}` lists of `CGameCtnMediaBlockGhost` (filled by `TracksUpdate`, 0x00693e20); each block's `Ghost` member (+0x30) | verified (static) |
| Ghost's time now | ghost +0x14, milliseconds. `CGameCtnMediaBlockGhost::Update` (0x00734fa0) writes clip time - (block start - `StartOffset`) there every frame and restores the ghost's state at it. 0 is the race start, like the ghost's samples. Because the clip sets it, it moves forward, paused, slower and **backwards** in the replay editor | verified (static) |
| Which ghost the camera follows | clip player +0x18 (its context, no member) -> +0x28 (camera set) -> +0x14: id of the followed mobil. A ghost's `CGameMobil` is at ghost +0x90 (no member) and its `GameMobilId` at mobil +0x18; compare the two | verified (static) |
| The ghost's input events | `CGameCtnGhost.EventsDuration` + 4 = ghost +0x110: a `CInputEventsStore` (archive code `CInputEventsStore::Archive`, 0x008f6b10) | verified (static) |

With several ghosts in one replay, the one the game camera follows is the natural pick; the replay's own driver and then "first ghost with events" are sensible fallbacks. Some old replays carry no input events at all: the store is then empty or missing, and a reader has to say so instead of showing zeros.

## The event store

| Part | Layout | Status |
|---|---|---|
| Events | a ring buffer: `{count, items, capacity, head}` at store +0x00, +0x04, +0x08, +0x0c. Newest event at `items[head]` (a push inserts before the head): logical element k (0 = newest) is `items[(head + k) % capacity]`, so oldest-first is k = count-1 down to 0 | verified (static) |
| One event | 8 bytes: `u32 time`, `u32 word`. The low 24 bits of the word are the value, the top byte is the **index of the action** | verified (static, and by the file format) |
| Action names | an array of `CMwId` at store +0x2c `{count, items}`; the id is turned into text with the engine's id table (the same table that holds a map's UID) | verified (static) |
| Time | stored as race time + 100000 ms. The first event is the `_FakeIsRaceRunning` press at 100000; `_FakeFinishLine` comes at 100000 + race time | verified (two replays: a 27.74 s run with analog steering, 791 events; a 16.53 s run on keys; both read from the file) |
| TAS-made files | a run scripted by TMInterface starts its `_FakeIsRaceRunning` 0xffff ms later than 100000. Do not hard-code 100000: take the time of the press as the start | inferred (the offset is from TMInterface's own files; the marker approach handles it) |

Action names the TMNF and TMUF exes know (string table at TMNF 0x00b3d540, verified static): `_FakeIsRaceRunning`, `_FakeFinishLine`, `Horn`, `Gas`, `Accelerate`, `Brake`, `Steer`, `SteerRight`, `SteerLeft`. Names such as `_FakeDontInverseAxis`, `AccelerateReal` or `BrakeReal`, which some tools write or expect, are not in either exe, so the game ignores them in a replay.

## From events to steer, gas and brake

The car's controls at a time follow the game's own rule in `CTrackManiaControlPlayerInput::UpdateVehicleStateFromInputs` (TMNF 0x004fe500, as rebuilt in the public TMNF-C project): of the keys and the analog axis, the **newer** event wins.

| Rule | Value | Status |
|---|---|---|
| Analog steering | `-value / 65536`, value signed 24-bit, range exactly +-65536 (`Steer` +65536 is full left) | verified (code, same sign as ForeverValidator and TMNF-C, which measured it against the game); not captured from a live replay yet |
| Analog gas | `Gas` >= 0.3 counts as full gas, <= -0.3 as full brake, in between nothing. So gas and brake are on/off in a replay even with an analog pedal | verified (code) |
| Keys | `Accelerate`, `Brake`, `SteerLeft`, `SteerRight` are digital | verified (code) |

## When the viewer goes away

`ViewerStatus` (+0x28) is 0 while the replay plays. `UpdateGame` stays in its "replay playing" state as long as the field is 0 (TMNF 0x0049a0cc, 0x0049a1ad); once it is not 0, it releases the viewer and writes 0 to the app's +0x1c8 (0x0049a0f2, 0x0049a248, 0x0049c185; the bench path at 0x004fec41). The viewer's setter (0x00673750) stops the clip before it writes a non-zero value. Verified (static and in a running game: an input display built on it shows a watched replay's inputs). A reader can treat a viewer at +0x1c8 with `ViewerStatus` 0 and a ghost time that moves as "a replay is playing". (An earlier version of this page had the meaning of the field the wrong way round.)

## What it does not give

No speed: the ghost has no speed field a reader can use, only positions. No gear or RPM either. A tool that shows speed in replays has to derive it from the sample positions.

## Open points

- All of the above is static. The first live check should compare the ghost time at +0x14 against the editor's playback head and the decoded steer against what the car on screen does.
- The `CTrackMania` + 0x1c8 slot is TMNF's. TMUF's offset is the same in the code compared, but the live object was not read.
