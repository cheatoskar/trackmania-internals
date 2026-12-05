# Lightmaps in TMNF/TMUF: cache files, atlas layout, channels

How the Forever games store and map their baked lightmaps. Status per row: verified (how) or inferred. Exe addresses are TMNF 2.11.26. Related: [tmnf-d3d9.md](tmnf-d3d9.md) (cache keyed without the light, night bake), [frame-loop.md](frame-loop.md) (precalc at map load).

## Where a map's lightmap is

| Fact | Detail | Status |
|---|---|---|
| Not in the map file | Forever `.Challenge.Gbx` files carry no lightmap chunk (0x0304303D); bodies are 1-60 KB. An embedded default lightmap is a ManiaPlanet thing, not Forever | verified (campaign map from a replay and 26 own maps) |
| Cache ZIPs | `LightMapCache.Gbx` (class `CHmsPackLightMapCache` 0x06022000) plus `LightMap0.dds` in a ZIP. Shipped ones: `<game>\GameData\LightmapsCache\{Common,Nations,United}\` (TMUF 133 files incl. the Nations ones, TMNF 70; the Nations files are byte-identical in both games). Computed or downloaded ones: `C:\ProgramData\TrackMania\Cache\*.LightMap.zip` | verified (files) |
| Lookup | by map UID + mood + size, not by the hash in the file name (`CGameCtnApp::LightMapPackdescFindOrCreate` 0x005ed6f0, `SHmsPackLightMapCacheId` = UID, decoration, 2048). File name `<32 hex>_<author>.<name>[.<quality>].<mood>.LightMap.zip`. A reader should open each `LightMapCache.Gbx` and compare UID and mood (mood from the map's header chunk 0x03043003) | verified (static, files) |
| Chunk 0x06022007 | Id UID, Id mood, list `SMap` (columns, rows, used cells, outside columns, outside rows), bool `AmbDirOccAsRedGreen`, 3x u32 and 2x f32 quality parameters, SortMode (= 1), AllocMode (>= 2), size. Example: a campaign map 49 x 49 cells, 2318 used, outside 6 x 10, 2048 | verified (files) |
| `LightMap0.dds` | DXT1, 2048 x 2048, 2 mip levels (2 MB + 512 KB) at the standard quality; other sizes only with a quality name in the file name | verified (files) |
| No cache | the game has never computed the map's lightmap (it bakes at first load) | verified (files: none for maps never loaded) |

## Geometry to atlas

The cell layout is stored nowhere; the game recomputes it at every load.

| Step | Detail | Status |
|---|---|---|
| Which objects get cells | `CHmsZoneVPacker::AddNewSolid` reports each static corpus (`CHmsPackLightMap::BlockAdd`). A corpus gets cells when a shader of its tree has the lightmap flag (`CPlugShader` +0x28 & 0x1000) and its solid is a model solid (chunk 0x09005011) with `PreLightGenTileCountU` > 0 (u8 in `CPlugSolid` chunk 0x09005012). Stored: the root tree's world AABB (`GmBoxAligned::SetMult(tree.bbox, corpus.iso)`) | verified (static); the u8 not yet checked against data |
| Outside block | tree id "Warp" (the stadium shell) with 1 cell gets a fixed rectangle of `outside_cols x outside_rows` cells top left (Stadium 6 x 10) | verified (static, atlas) |
| Order | `CHmsPackLightMap::UpdateMapping` radix-sorts (float radix with temporal coherence) by halfExt.x, .y, .z, center.x, .y, .z in turn: result ordered by center.z, then center.y, center.x, then halfExt.z/.y/.x | verified (static; empty stadium mosaic reassembles seamlessly in this order) |
| Grid | `CHmsPackLightMapAlloc::Reset`: `cols = round(sqrt(N) + 0.5)`, rows = smallest with `rows * cols >= N` (N = all cells incl. outside). Cell edges `round(i / cols * 2048 / 4) * 4` (2 mips). Border 1 px | verified (static; cache grids 49 x 49 for 2318 + 60, 33 x 33 for the empty stadium 1024 + 60) |
| Allocation | `AllocBlock` fills row by row from row 0; rows below `outside_rows` start at column `outside_cols`; a block that does not fit leaves the rest as a gap, later filled by the smallest fitting block | verified (static) |
| UV | `ComputeUv01ToLM`: `atlas_uv = uv_lm * scale + offset`, `scale = ((width - 2 px) / 2048 / n, (height - 2 px) / 2048)`, `offset = ((x0 + 1 px) / 2048, (y0 + 1 px) / 2048)`; `uv_lm` runs 0..n in U (n = cell count), 0..1 in V. The result is written into the vertex stream (`CHmsVPackerCell::LightMapUpdateMapping`) | verified (static, atlas islands) |
| Flip | row 0 of the grid is at the bottom of `LightMap0.dds`: flip the DDS vertically before using the formula | verified (shell islands match only flipped) |
| UV set | the texcoord index comes from the `PreLightGen` sampler's bitmap address in the shader; for Stadium blocks almost always uv1 (1198 of 1291 meshes with uv1 in 0..1; 41 more with U up to 2..9 = multi-cell blocks) | verified (data) |

## Channels

| Mood | Encoding | Status |
|---|---|---|
| Day, Sunrise | flag `AmbDirOccAsRedGreen` on (parameters 256/64/1): R and G separate, B = 0 (blue below 8 in all texels). R = ambient occlusion, G = sun occlusion | layout verified (files, all 133); R/G meaning inferred (flag name, constant `LightGenP_ScaleAD_TransDA`) |
| Sunset, Night | flag off (parameters 1/25/25): RGB colour (grey with orange lamps; night maps nearly black with lamp cones) | verified (files) |
| Constants | `CHmsPackLightMapMood::UpdateFileGpuGlobalConstants` 0x0055b070 (mood file chunk 0x06023000, 5 floats): RG case `LightGenP_ScaleAD_TransDA = (AmbMax - AmbMin, DirScale, 0, AmbMin)`, otherwise `(0, 0, 1, 1)`. So `amb = AmbMin + R * (AmbMax - AmbMin)`, `dir = G * DirScale` | constants verified (static); formula inferred |

A mod that relights the scene therefore has to treat day/sunrise lightmaps (occlusion terms) and sunset/night lightmaps (finished colour) differently.

## Open points

- The real material shaders are in the encrypted packs; the final shading formula is inferred.
- `PreLightGenTileCountU` from the model solid is read from the decompile, not checked against data.
- The stadium floor tiles get one cell each in the empty stadium, but their lightmap texcoord set is not uv1 in an external decoder's output; which set they use is open.
