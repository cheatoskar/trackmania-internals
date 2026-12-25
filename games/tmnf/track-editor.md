# Track editor: modes, simple editor, placement drag, medal times, thumbnail, cost (TMNF)

How the track editors of TMNF decide what to place, how the simple editor differs from the advanced one, and the rules the exe applies when a track is validated and saved. For tools that write or check `.Challenge.Gbx` files (medal times, cost, thumbnail) and for re-implementations of the editor.

Build: TMNF `TmForever.exe` 2.11.26, PE timestamp `4d431494`; all addresses are link-time VAs (base 0x00400000). The entry bytes of every function named here were checked against this exe (each address is a plausible function entry); the behaviour comes from the Ghidra decompile (with the public TMNF map symbols). The medal-time function was also read as disassembly. TMUF `4b9e8add` was not checked.

Status per row: **verified** (decompile and exe bytes, or measured on stored tracks), **inferred** (derived or reconstructed and only checked by comparison), **open** (read, meaning unknown). Class ids of the ESWC editor classes are in [games/tmn-eswc/race-objects.md](../tmn-eswc/race-objects.md).

How a mod can place, remove and undo blocks itself: [modding/track-editor-blocks.md](../../modding/track-editor-blocks.md).

## Editor modes and the simple editor

| Fact | Detail | Status |
|---|---|---|
| Classes | `CTrackManiaEditorSimple` derives from `CTrackManiaEditorPuzzle`, which derives from `CTrackManiaEditorFree` (the advanced editor). The mode value is at editor `+0x38`: 3 puzzle, 6 simple, 4 or 5 advanced. `IsPuzzlePlaceType` (0x004aa660) is true for modes 3 and 6 | verified |
| Interface | The simple and puzzle interface is built by `CTrackManiaEditorInterface::Init2`, the advanced one by `Init`; the frame hierarchy by `CreateHierarchy` (0x004d7610) | verified |
| No lock on "simple" | `DialogChooseEditor` (0x004cf520) only sets the texts of the two buttons: no state, no check of game version or profile. `ButtonSimple` calls `MenuCreateChallenge_OnSimple` (0x0046c660), `ButtonAdvanced` calls `MenuCreateChallenge_OnAdvanced` (0x0046c690); both set the application's "simple editor" feature (`CTrackMania + 0x4b0`) and start the editor | verified |
| Loading a track | The card `CardLoadTrack` is wired to `MenuEditors_OnLoadChallenge_OnOk` (0x0046b7c0) by `CTrackManiaMenus::MenuEditors` (0x00471320): the track list opens in edit mode (`+0x7c = 6`) with no editor question and without setting the simple-editor feature. `MenuEditors_OnLoadChallenge` (0x0046da30), the one that calls `DialogChooseEditor`, has no caller | verified |
| Block supply of the simple editor | The nine buttons `ButtonBlockIcon1` to `9` are the nine entries of the track's `collector_list`. The base map of each environment (`GameData\Tracks\Campaigns\BaseEditorSimple\Bases\Base<Environment>.Challenge.Gbx`) carries exactly nine. Stadium: start line, checkpoint, finish, `StadiumRoadMain`, `RoadMainTurbo`, `RoadMainGTCurve2`, `RoadMainSlopeBase`, `HolePillar2Front`, `ControlRoadGlass`. A track made in the advanced editor has no such list; the simple editor then takes the one of the base map. Keys 1 to 9 pick the slot | verified (pack data) |
| Simple editor frame | `FrameEditorSimple`: `FrameInfos` on top (name `EntryChallenge`, author `EntryAuthor`, author time `EntryBestTime`), `FrameCamera` bottom right (four arrows), `FrameBlockIcons` bottom centre (nine buttons plus `ButtonBlockIconBulldoze`), `FrameButtons` bottom left (`ButtonSave`, `ButtonQuit`, `ButtonValidate`, `ButtonBulldoze`). No folders, categories or tool box | verified (pack data) |
| Test button | `CTrackManiaEditor::ButtonPlayOnClick` (0x004a7d10): in puzzle and simple mode (3 or 6) it starts the race at once with `PrepareRaceMode` (0x004a0f20). In the advanced editor it toggles test mode (`EnterTestMode` 0x004a5090, `LeaveTestMode` 0x004a32c0): the block cursor is hidden (`UpdateBlockMobil(0,0,0)`), a direction arrow appears at the cursor (`CGameCtnCursor::ShowDirectionalArrowToCursor`, 0x0065f570), and the race key (input action 0xd in `OnInputEvent`, 0x004a80a0) calls `PrepareRaceMode`, which starts at the cursor cell when test mode is on (`+0x484`) and at the start block (`+0x34`) otherwise | verified |
| Back to the editor | `FrameDialogQuitRace` has a `ButtonEditor` card on the same row as `ButtonSelectOpponents` (alternatives share a row), with `DialogQuitRace_OnEdit` (0x004c66d0, menu result 0x34); `FrameDialogChallengeResult` has a `ButtonEdit` card, with `DialogChallengeResult_OnEdit` (0x004c6980, result 0x20) | verified (pack data, decompile) |

## Block bar (advanced editor)

| Fact | Detail | Status |
|---|---|---|
| Pages | `CTrackManiaEditorInterface::CreatePageForArticle` (0x004d6140) creates the root page from the first part of the article's page name (`CGameCtnArticle::GetPageName(0)`, 0x0069a3d0); at most 10 root pages, anything beyond lands in page 9. `CTrackManiaEditorIconPage::AddIcon` (0x005036e0): a page holds at most 9 entries; sub pages come from the further parts of the page name, and a full page pushes its entries into a new sub page | verified |
| Folder icon, order | The folder icon is the icon of its first article, recursively (`GetRepresentativeArticleIcon`, 0x00503380); pages are sorted by a 16-bit field of the article (`+0x40`, `PageComparaison`, 0x004d43f0) | verified |
| Levels | The bar has two levels: 0 = choose a page, 1 = inside a page (`SelectPage` 0x004d6880, `BackStep` 0x004d67b0, `UpdateCurrentLevel` 0x004d54a0; 9 slots each). The puzzle and simple editors have no pages | verified |
| Which articles | `CreateHierarchy` (advanced modes 4 and 5) walks the articles of the environment's chapter in order and skips those with feature 2 (`+0x54`) and those not in the collector list. In Stadium the first word of chunk `0x0301A007` is set for exactly the clips, pylons and border blocks plus `StadiumTubePillar`, `StadiumInflatablePillar` and `StadiumFabricStraight1x1Air` (all 308 block infos checked) | the word set: verified (data); that it is feature 2: inferred |

## Placing blocks: click, drag, cursor height

`CTrackManiaEditorFree::TreatInput` (0x00477a50) and `CTrackManiaEditor::OnInputEvent` (0x004a80a0) decide.

| Fact | Detail | Status |
|---|---|---|
| Held button | `OnInputEvent` sets `+0x440` (button held) from the key state. On the press (`+0x440` on, `+0x444` off) `TreatInput` places **one** block (`CanPlaceBlock` via vtable `+0xe8`, `PlaceBlock` via `+0x108`, sound 0x14) for every kind of block except road and rectangle blocks. Terrain (Dirt, Grass, Water are `CGameCtnBlockInfoFlat`, type 0) therefore does not paint continuously with the mouse. Placing while the cursor moves exists only for the keyboard place key (`+0x48`, vtable `+0xfc`). The separate terraformer (`CTrackManiaEditorTerrain`, a rectangle with `CanPlaceBlocks` / `PlaceBlocks`) is its own editor and is not used by the advanced editor | verified |
| What drags | On the press `TreatInput` reads the block info's type (`+0x7c`): **3 (road)** drags a straight line, **7 (`CGameCtnBlockInfoRectAsym`, rectangle block)** drags a rectangle. Stadium roads: `StadiumRoadMain`, `StadiumRoadDirt`, `StadiumRoadDirtHigh`, `StadiumPlatformRoad`, the `StadiumTubeRoad*` and `StadiumControlRoad*` blocks, `StadiumCheckpointRingHRoad`. Stadium rectangle blocks: `StadiumInflatableTube`, `StadiumInflatableSupport`, `StadiumInflatableAdvert`, `StadiumInflatablePillar`. A field at `+0xe4` of the block info excludes types 3 and 7 from dragging; what it means and which blocks set it was not read | verified; the `+0xe4` field is open |
| Road: one axis | The end cell follows the mouse along the axis with the larger distance from the start cell (the other coordinate stays at the start's). Both forms stay at the height where the button was pressed (`+0x3e8`) | verified |
| Fit check | An end cell where the blocks do not fit (`CanPlaceRoadBlocks` via vtable `+0xf4`; `CanPlaceRectBlocks` 0x004aa510 tests every cell) leaves the previous end in place. The cursor shows the end, the cursor box shows the whole area (`UpdateRectBox`) | verified |
| Placing | Blocks are placed on **release** (`PlaceRoadBlocks` 0x004ac570, `PlaceRectBlocks` 0x004aaae0, sounds 0x14 / 0x15) as one undo step. `PlaceRectBlocks` places only rectangles that are at least two cells in **both** directions: a click without dragging, or a one-cell-wide strip, places nothing | verified |
| Rectangle pieces | Border pieces face outward: direction 0 on the low-z edge, 1 on the high-x edge, 2 on the high-z edge, 3 on the low-x edge; corners turn the same way. The block variant comes from `GetIndexUpperLeft` .. `GetIndexLowerLeft` (0x006fec40 .. 0x006fecb0), shifted by the cursor's direction: edges are variants 1 to 4 (`GetIndexTShaped`), corners 5 to 8 (`GetIndexCorner`), inner cells variant 0 in the cursor's direction | verified (decompile); cross-checked on stored tracks, see below |
| Check on stored tracks | In the 495 tracks of the Nations install, `StadiumInflatablePillar` edge pieces with direction 0 almost always miss their neighbour at -z, direction 1 at +x, direction 2 at +z. Corners with direction 0, 1, 2 miss +x/-z, +x/+z, -x/+z. Edges carry variants 1 to 4, corners 5 to 8, inner cells 0, in changing directions | verified (data) |

How a re-implementation can assign pieces (as built in OpenTMF; the direction of each edge is the verified part, the variant numbering is the project's reading of `GetIndex*` and was checked only by the stored-track test above, so inferred). With cursor direction `d` and the rectangle's corner cells `x0 <= x1`, `z0 <= z1`; all numbers modulo 4 as written:

| Cell | Piece direction | Variant |
|---|---|---|
| high-z edge (`z = z1`, x inside) | 2 | `(d) mod 4 + 1` |
| low-x edge | 3 | `(d + 1) mod 4 + 1` |
| low-z edge | 0 | `(d + 2) mod 4 + 1` |
| high-x edge | 1 | `(d + 3) mod 4 + 1` |
| corner x1, z1 | 1 | `d mod 4 + 5` |
| corner x0, z1 | 2 | `(d + 1) mod 4 + 5` |
| corner x0, z0 | 3 | `(d + 2) mod 4 + 5` |
| corner x1, z0 | 0 | `(d + 3) mod 4 + 5` |
| inner cell | cursor direction `d` | 0 |

Behaviour of a drag as implemented: a drag starts if the chosen block fits at the cursor (or the same block is already there); on release, cells that already hold the same block are skipped and the rest is placed as one undo step; a rectangle with equal start and end x or z places nothing. These are the project's rules around the verified core and were not compared with the exe cell by cell.

| Cursor height | Detail | Status |
|---|---|---|
| Plane | `OnInputEvent` gets the cell from `GetMouseCoordsOnTerrain` (0x004a4ae0) with the height in the cursor (`+0xdc`). With a block chosen it forwards to `GetMouseCoordsAtLevel` (0x004a4040): the mouse ray against the plane of the current height. The height changes only with the mouse wheel and Page up / Page down (paths with `+0xdc = -1` and the camera moving by one block height). The cursor therefore does not jump onto the block under the mouse | verified |
| Without a block | The eraser and the select mode take the block under the mouse (`GetCurrentPickableBlock`, 0x004a0c50). With nothing chosen the original follows the terrain height (`GetZoneHeight`); not examined further | verified for the first, open for the second |

## Validation, medal times, thumbnail

| Fact | Detail | Status |
|---|---|---|
| Medal times from the author time | `ResetGoldSilverBronze` (0x005df520), in the branch the editor's validation uses (read as disassembly): gold = author time x 106 / 100, silver = x 120 / 100, bronze = x 150 / 100 (integer divisions), each passed through `GetRoundedTime` (0x005df410) = `(t / 1000 + 1) * 1000`: the **next** full second, also for an exact full second (5000 gives 6000). The function has further branches with other multipliers, chosen by its two arguments; which callers use them was not traced | verified (code) |
| Measured on stored tracks | Of 7,938 tracks saved by the game (exever 2.11.26), 7,177 follow the rule above; the older "round up" reading (`ceil`) would match 7,106. The 71 extra hits are exactly the tracks with a whole-second author time. The remaining tracks were not analysed | verified (measured) |
| Validate button | `ButtonValidate` drives the track at full acceleration to the finish, sets the author time and the medals; any change of blocks removes the validation | inferred (behaviour of the original editor as reproduced by the project; not traced in the exe) |
| Thumbnail | `CTrackManiaEditor::GrabAndSaveThumbnail` (0x004a2c40) renders the scene **without the interface** into a 0x400 x 0x400 target with the given camera and attaches the image to the track. The game's tracks carry it in header chunk `0x03043007` (version 1, JPEG 256 x 256, followed by `<Comments>`); all Nations campaign tracks checked are 256 x 256. Whether the original uses a thumbnail camera of its own (header chunk `0x03043028` appears in some tracks) was not read | verified; the camera is open |

## Cost (copper price)

| Fact | Detail | Status |
|---|---|---|
| Mechanism | `CGameCtnApp::UpdateVertexCount` (0x005e65f0) adds the vertex count of the model of each block placed to a running sum (`+0x1ac`) and calls `CGameCtnChallenge::SetCopperPrice` (0x005a2630) with **sum / 100**. Callers: `AddBlockMobilToSceneInternal` (0x005e9050), `AddPylonMobilToScene` (0x005e90e0), `RemoveMobilFromScene` (0x005e93e0). The count runs over the mobil's `CPlugTree` (`CSceneMobil::GetTree`, 0x007b2df0, virtual `+0xc0` with (1, 1)); `UpdateVertexCount` switches two child trees off while counting | verified (decompile) |
| Linear in block counts | In 487 campaign tracks the stored `cost` is exactly linear in the number of blocks per block name (rank 191 of 487 equations, residual 1e-10) | verified (measured) |
| Reconstruction | Cost = cost of the environment's base track with no block (Stadium: 290) + sum of vertex counts / 100 (rounded down). Per block the mobil list of its variant is used (bits 0 to 5 of the variant field choose the variant, the bits above the alternative inside the list, e.g. variant 5 + 3 x 64 = `DirtDeadendC`); mobil, then item, then solid, then the model file. Per model the sum of `vertex_count` (chunk `0x0900600e`) of all visuals, but for a `CPlugTreeVisualMip` (chunk `0x09015002`) **only the farthest level**. Every open clip side (no matching neighbour) adds the vertex count of the clip block's mobil (`StadiumRoadMainClip`: 228 on the ground, 240 in the air), because the file does not store clips. Against 126 stored Stadium tracks: counted / (stored - 290) has the median 1.011, 80 % of the tracks lie between 1.001 and 1.045, all between 0.992 and 1.090; for example 1662 stored against 1663 counted, 2962 against 2963, 1546 against 1551, 657 against 656 | inferred |
| Open | The decompile of the `CPlugTreeVisualMip` count (0x0086af50) looks like "all levels", the data say "farthest level". Outliers upward are tracks with much terrain (pool, dirt, dirt hill), whose shape the game computes from the neighbours; the stored variant does not always match the mobil list. Only Stadium was checked | open |
