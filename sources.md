# Sources and credits

The notes were compiled in November 2026 from the author's own reverse-engineering work and mod projects, and checked against the game exes (exe hashes, 26 TMNF addresses against `TmForever.map`, 7 TMUF ports byte-compared, 6 ESWC prologues against the 983bd127 exe). Where a table's source column names a file such as `autosave.cpp:49` or `RandomizerGame.cs:3160`, it points into one of the projects below; names without a link are the author's unpublished notes or code, kept so that the provenance stays visible.

## The author's own projects (public)

| Project | Used for |
|---|---|
| [TM Vibrant Shaders](https://github.com/cheatoskar/TM-Vibrant-Shaders) (TMVS) | D3D9/D3D11 proxy, engine hook tables, rendering, ManiaPlanet port |
| [eswc-autosave](https://github.com/cheatoskar/eswc-autosave) | ESWC addresses, inline/IAT hooks, dinput8 loader, TLS 1.0 compatibility fix |
| [100-TMX-Bingo-Plugin](https://github.com/cheatoskar/100-TMX-Bingo-Plugin) | TMNF state offsets, pointer chains, D3D9 overlay hook, TMLoader mod contract |
| [100-TMX-Server](https://github.com/cheatoskar/100-TMX-Server) (fork of randomizer-anywhere) | TMF/2006 dedicated server, XML-RPC, ManiaLinks, server operations (code, commit messages, IDEAS.md), TMX API usage |
| [nostalgic-completionist](https://github.com/cheatoskar/nostalgic-completionist) (own fork, for the 100% TMX project) | old-game (TMN/TMS/TMO) LAN driving, GBX tool notes |
| [DeltaZero](https://github.com/cheatoskar/DeltaZero) | ghost/replay parsing, TMInterface integration, TMNF-C Windows port (`tmnfc_port/`: patch, shims, lenient builder, start pose, routes) and its measurements ([physics/tmnf-c.md](physics/tmnf-c.md)) |
| [TMX-Downloader](https://github.com/cheatoskar/TMX-Downloader) | bulk TMX download (see docs/tools.md) |
| [trackmania-map-mcp](https://github.com/cheatoskar/trackmania-map-mcp) | experimental MCP interface for TMF maps (see docs/tools.md) |
| [TrackManiaForeverOpenXR-TMVS](https://github.com/cheatoskar/TrackManiaForeverOpenXR-TMVS) (fork of TMFOXR) | VR mod notes, device hand-over (upstream PR #27) and later VR fixes ([rendering/vr-openxr.md](rendering/vr-openxr.md)) |
| Own measurements (map generation, map writing, block flags) | dataset quirks, representation, route order, ports, flags, map writing (`own` in [docs/map-generation.md](docs/map-generation.md)) |

Unpublished (cited by name only): OpenTMF project notes (a Rust client for the Forever games: lightmap UV set vote, menu engine, track editor), physics RE notes (`tm-physics-re`, `physics-model6.md`, `bugslide.md`), DeltaZero's working notes (`dz-notes`), VR patches not yet offered upstream (`xr-own`), an own launcher project, the 100% TMX website code, Ghidra workspace notes, ESWC replay RE notes.

## Community projects and documentation

| Source | Licence | Used for |
|---|---|---|
| [TMNF-C](https://github.com/adonis-singh/TMNF-C) by adonis-singh | MIT | TMNF physics addresses and annotations, Ghidra pipeline, tracer/golden-trace method, snapshot formats, x87 precision model (commit `eb6be04`) |
| [ForeverValidator](https://github.com/Skycrafter-dev/ForeverValidator) | MIT | physics cross-checks (substeps, caps, car file values) |
| [TM-AlgoCrack](https://github.com/TomashuTTTT7/TM-AlgoCrack) by Tomashu | GPL-3.0 | speedslide write-up and scripts (sliding drive, speed steps, side-friction curve, material multipliers), cross-checked in [physics/bugs](physics/bugs/README.md) |
| [TrackManiaForeverOpenXR](https://github.com/jiink/TrackManiaForeverOpenXR) (TMFOXR) by jiink; device hand-over by [wial663](https://github.com/wial663) | MIT | VR mod, TMUF layouts, LAA patch, D3D9-to-OpenXR stereo method, projection handling |
| [Linesight](https://github.com/Linesight-RL/linesight) | see repo | its `Python_Link.as` TMInterface plugin is the socket bridge TMNF-C's capture tools use (not included here) |
| [TwinkieForever](https://github.com/TwinkieTweaks/TwinkieForever) (Twinkie) | MIT | published TMNF offsets reused by the Bingo plugin |
| [tmnf-plugins](https://github.com/Delorean12DMC/tmnf-plugins) | GPL-3.0 | public copy of `TmForever.map` (TMNF 4d431494); only names/addresses derived from it are used here, the file itself is not included |
| [randomizer-anywhere](https://github.com/BigBang1112/randomizer-anywhere), [nostalgic-completionist](https://github.com/BigBang1112/nostalgic-completionist) | AGPL-3.0 / MIT | server controller base, old-game LAN driving |
| [ManiaAPI.XmlRpc](https://github.com/BigBang1112/maniaapi-net), [GBX.NET](https://github.com/BigBang1112/gbx-net) | see repos | XML-RPC client behaviour, GBX format cross-checks |
| [TMInterface](https://donadigo.com/tminterface), [TMInterfaceClientPython](https://github.com/donadigo/TMInterfaceClientPython) | see sites | offline TAS tooling, script format |
| [Competition Patch](https://donadigo.com/tmcp) | see site | public description only |
| [TMLoader / ModLoader](https://tomashu.dev/software/tmloader) | closed source | mod loading, product/profile layout |
| [TMUnlimiter](https://unlimiter.net/) | closed source | coexistence of hooks |
| [TrackMania Exchange API](https://api2.mania.exchange) | | TMX endpoints and fields |
| [TMTrackNN](https://github.com/donadigo/TMTrackNN), [pygbx](https://github.com/donadigo/pygbx) | GPL-3.0 | map generation approach, block tables, GBX reading (`dona` in docs/map-generation.md) |
| [trackmania-community-tracks-and-telemetry](https://huggingface.co/datasets/jeanmidev/trackmania-community-tracks-and-telemetry) | CC BY 4.0 | dataset facts in docs/map-generation.md |

## Tools

[Ghidra](https://github.com/NationalSecurityAgency/ghidra) 12.1.2, [GhidraMCP](https://github.com/LaurieWired/GhidraMCP) and its fork by bethington, [Capstone](https://www.capstone-engine.org/), [pefile](https://github.com/erocarrera/pefile), Python, x64dbg-style debugging. Parts of the extraction and cross-checking were done with the help of an AI coding assistant (Claude); all facts were curated and spot-checked as described above.
