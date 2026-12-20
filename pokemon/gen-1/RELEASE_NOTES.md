# Pokemon Red & Blue GBC Redux

Final clean-inventory release — October 12, 2026.

This release preserves the final September Redux gameplay, content and repairs,
with the certified October New Game inventory cleanup in both public versions.

- New Game starts with an empty Bag. The development Master Ball x99 and
  Rare Candy x99 stacks have been removed.
- The legitimate starting PC Potion x1 is preserved.
- Normal item acquisition, item effects and Bag capacity remain unchanged.
- Existing Redux battery saves remain compatible and retain their inventory.
  The cleanup does not remove items from an existing save.
- A fresh New Game is recommended for the intended starting experience.

Red and Blue retain their intended version differences. No gameplay features or
balance changes were introduced during release packaging. Debug is development
only and is not distributed.

Use your own exact clean USA/Europe Rev-0 base of the matching color. See
PATCHING_GUIDE.txt for complete base hashes and instructions; do not patch an
older Redux ROM. Expected patched-ROM SHA-256 values:

| Edition | SHA-256 |
|---|---|
| Red | `768a2597cce6e44551235be58dd9b123733f69a84b5a89a066e552fdd234b305` |
| Blue | `4458ab9cdf8a3b52f8b01a4165403bcd9661127b5aeccef48a93fa17bee3eae2` |

Both patched ROMs are 1,048,576 bytes. No ROMs or saves are included.

Qualification includes the existing suite's 65 successful validator invocations
and actual mGBA cold-boot, New Game and Bag checks. Both patches were independently
decoded, compared byte-for-byte with the certified ROMs, and tested again after
ZIP extraction. This does not claim a new complete playthrough or universal
emulator or physical-cartridge compatibility.

Back up battery saves before changing builds. Old emulator save-states are not
qualified for loading into the new build. Gamebank batteryless-flash hardware is
a separate edition and is not included or qualified by this package.
