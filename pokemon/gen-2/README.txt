Red Redux and Blue Redux | Gen 2 | Standard | 19 December 2026

Choose one patch for the edition you want and the Crystal ROM you own.
Both source versions produce identical results for the same edition.

1. Check your clean, unmodified English Pokemon Crystal .gbc file.
   Both supported ROMs are 2,097,152 bytes. Use CRC32 to identify yours.
   Crystal 1.0           EE6F5188
   Crystal 1.1 (Rev 1)   3358E30A

2. Extract the ZIP and open a BPS patcher such as Floating IPS.
   Choose Apply Patch and select the matching .bps file below.

   Red_Redux_Gen2_Crystal_v1.0_EE6F5188.bps
   Red_Redux_Gen2_Crystal_v1.1_3358E30A.bps
   Blue_Redux_Gen2_Crystal_v1.0_EE6F5188.bps
   Blue_Redux_Gen2_Crystal_v1.1_3358E30A.bps

3. Select the original Crystal ROM as the input. Save to a new .gbc
   filename, such as Red_Redux.gbc or Blue_Redux.gbc.
   For both games, start each time with the same clean Crystal ROM.
   Keep your existing games and saves separate.

If the patcher reports a mismatch, check the input CRC32. Leave its
checksum checks enabled. These patches target the two English Crystal
revisions above. They do not upgrade earlier Redux releases.

Build and verification
These are the December 18 standard builds with the evolution Pokedex
registration fix. The fix prevents future errors. It does not repair
missed entries in an existing save.

Each patch reproduced the tested build byte for byte in Floating IPS
v198 and an independent decoder. Both rejected the other revision.
Verify the finished .gbc against the CRC32 or SHA-256 below.

Red Redux
CRC32    C9AD42E9
SHA-256  f4dd10ae5279f529699154c791c3156e5293af724fdb40134b899e42a1cdd1b7

Blue Redux
CRC32    534E841F
SHA-256  6d228fd993a1450cb51897e20b704f09ae2eccb5d02128bcf6a87ed58c8a0704
