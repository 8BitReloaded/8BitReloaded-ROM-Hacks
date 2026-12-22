# 8BitReloaded — ROM Hacks

Welcome to the official 8BitReloaded patch download hub. We make free fan-made retro gaming projects. Download the BPS patch for your game and apply it to your own matching, clean original ROM. 

Gen 2 Redux is in Beta stage and has known graphical issues. Updates coming by Xmas Eve, maybe sooner. Heist in Time update is HERE! 8 playable characters and you can now choose between Sega and SNES sprites! 

## Downloads

Download directly from the tables below, or browse [all GitHub releases](https://github.com/8BitReloaded/8BitReloaded-ROM-Hacks/releases). Each listed download is a release asset with its own download counter.

### Pokémon — Gen 1 Redux (GB/GBC)

<img src="pokemon/gen-1/cover.webp" width="450" alt="Pokémon Redux original Gen 1 fan box art">

*Unofficial fan box art; the retro rating graphic is decorative. These projects have not been rated by the ESRB.*

The original Red and Blue engine, with Game Boy Color enhancements. Final clean-inventory release, October 12, 2026.

| Edition | Required base | Download |
| --- | --- | --- |
| Pokémon Red GBC Redux | Red (USA/Europe), Rev 0 | [Red BPS](https://github.com/8BitReloaded/8BitReloaded-ROM-Hacks/releases/download/pokemon-gen1-redux-final/Pokemon_Red_GBC_Redux.bps) |
| Pokémon Blue GBC Redux | Blue (USA/Europe), Rev 0 | [Blue BPS](https://github.com/8BitReloaded/8BitReloaded-ROM-Hacks/releases/download/pokemon-gen1-redux-final/Pokemon_Blue_GBC_Redux.bps) |

[Gen 1 release page](https://github.com/8BitReloaded/8BitReloaded-ROM-Hacks/releases/tag/pokemon-gen1-redux-final) · [Patching guide](pokemon/gen-1/PATCHING_GUIDE.txt) · [Release notes](pokemon/gen-1/RELEASE_NOTES.md) · [SHA-256](pokemon/gen-1/SHA256SUMS.txt)

### Pokémon — Gen 1 Redux on Gen 2 (GBC, beta)

Known Bugs. Patches coming soon!

<img src="pokemon/gen-2/cover.webp" width="450" alt="Pokémon Redux Generation 2 fan box art">

*Unofficial fan box art; the retro rating graphic is decorative. These projects have not been rated by the ESRB.*

Red and Blue Redux built on the Crystal engine. December 18, 2026 standard builds, with the evolution Pokédex registration fix. Choose the edition you want and your exact Crystal revision; both revisions produce the same patched game.

| Edition | Crystal v1.0 (EE6F5188) | Crystal v1.1 (3358E30A) |
| --- | --- | --- |
| Red Redux | [Red v1.0 BPS](https://github.com/8BitReloaded/8BitReloaded-ROM-Hacks/releases/download/pokemon-gen2-redux-beta/Red_Redux_Gen2_Crystal_v1.0_EE6F5188.bps) | [Red v1.1 BPS](https://github.com/8BitReloaded/8BitReloaded-ROM-Hacks/releases/download/pokemon-gen2-redux-beta/Red_Redux_Gen2_Crystal_v1.1_3358E30A.bps) |
| Blue Redux | [Blue v1.0 BPS](https://github.com/8BitReloaded/8BitReloaded-ROM-Hacks/releases/download/pokemon-gen2-redux-beta/Blue_Redux_Gen2_Crystal_v1.0_EE6F5188.bps) | [Blue v1.1 BPS](https://github.com/8BitReloaded/8BitReloaded-ROM-Hacks/releases/download/pokemon-gen2-redux-beta/Blue_Redux_Gen2_Crystal_v1.1_3358E30A.bps) |

[Gen 2 beta release page](https://github.com/8BitReloaded/8BitReloaded-ROM-Hacks/releases/tag/pokemon-gen2-redux-beta) · [Patching instructions](pokemon/gen-2/README.txt) · [SHA-256](pokemon/gen-2/SHA256SUMS.txt) · [Build verification](pokemon/gen-2/Verification.json)

### Teenage Mutant Ninja Turtles — Game Boy Color Redux

Color-enhanced editions of the three Game Boy adventures.

| Fall of the Foot Clan | Back from the Sewers | Radical Rescue |
| --- | --- | --- |
| ![Fall of the Foot Clan](tmnt/game-boy-color/fall-of-the-foot-clan.png) | ![Back from the Sewers](tmnt/game-boy-color/back-from-the-sewers.png) | ![Radical Rescue](tmnt/game-boy-color/radical-rescue.png) |

| Game | Required base CRC32 | Download |
| --- | --- | --- |
| Fall of the Foot Clan Redux v2 | 5A6984C3 | [BPS](https://github.com/8BitReloaded/8BitReloaded-ROM-Hacks/releases/download/tmnt-gbc-redux-v2/FootClan-Redux-v2.bps) |
| Back from the Sewers Redux v2 | 44F51C73 | [BPS](https://github.com/8BitReloaded/8BitReloaded-ROM-Hacks/releases/download/tmnt-gbc-redux-v2/Sewers-Redux-v2.bps) |
| Radical Rescue Redux v2 | 58832BBC | [BPS](https://github.com/8BitReloaded/8BitReloaded-ROM-Hacks/releases/download/tmnt-gbc-redux-v2/RadicalRescue-Redux-v2.bps) |

[Trilogy release page](https://github.com/8BitReloaded/8BitReloaded-ROM-Hacks/releases/tag/tmnt-gbc-redux-v2) · [Game details, screenshots and checksum guide](tmnt/game-boy-color/README.md)

### Teenage Mutant Ninja Turtles — Heist in Time (SNES)

<img src="tmnt/heist-in-time/artwork.webp" width="640" alt="Heist in Time fan artwork — the Turtles travel through time and New York City.">

An expanded 13-scene beat 'em up campaign with revised encounters, boss dialogue, controller options and the Technodrome Gauntlet. Standard lives edition.

| Edition | Required base CRC32 | Download |
| --- | --- | --- |
| Heist in Time — Standard | 5940BD99 (headerless US Turtles in Time) | [BPS](https://github.com/8BitReloaded/8BitReloaded-ROM-Hacks/releases/download/heist-in-time-beta1-pc/Heist-PC-Gauntlet-Standard.bps) |
| Heist in Time — Enhanced PC (MSU-1, standard lives) | 5940BD99 (same base) | [ZIP — patch + music (129 MiB)](https://github.com/8BitReloaded/8BitReloaded-ROM-Hacks/releases/download/heist-in-time-beta1-pc/Heist-in-Time-PC-Standard-Patch-and-Music.zip) |

[Installation and checksum guide](tmnt/heist-in-time/README.md) · [Heist in Time release page](https://github.com/8BitReloaded/8BitReloaded-ROM-Hacks/releases/tag/heist-in-time-beta1-pc)

## How to apply a patch

1. Obtain a matching original game dump from your own cartridge. Back up the dump and any save files.
2. Download the appropriate BPS patch above.
3. Open a BPS-compatible patcher such as Floating IPS.
4. Select **Apply Patch**, choose the downloaded BPS, and select the clean base ROM.
5. Save the patched game under a new name. Use the appropriate emulator or compatible hardware.
6. Verify checksums using the linked guides. If the patcher reports a mismatch, stop and check the base revision; do not bypass checksum validation.

For Game Boy Color games, use a GBC-capable emulator or supported hardware. For Heist in Time, use an SNES-compatible emulator. Hardware and emulator compatibility may vary.

## Feedback

Report bugs in the repository's [Issues](https://github.com/8BitReloaded/8BitReloaded-ROM-Hacks/issues) with the patch filename, game version, emulator or hardware, and steps to reproduce. Do not attach copyrighted ROMs.

## About

This is an unofficial, non-commercial fan-project collection, not affiliated with the companies that own the original games. Their respective owners retain all rights to the original games and trademarks.

This repository distributes patch files, documentation, fan cover artwork and preview screenshots, plus the optional enhanced PC music package as a release asset. No complete game ROMs or save files are distributed.

Thank you for playing — **8BitReloaded**.
