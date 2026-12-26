### Introduction
This file describes all changes made from the original source code.

---
### Changes
#### 26/12/2026
- Added more biome-specific hordes and hordes up to infernal in `hordes.xml`.
- Introduced a `maxSpecials` attribute to `hordes.xml`, allowing the maximum number of special zombies spawned in a given horde to be limited (that is, any zombie with the "special" tag).
I added this to the new desert and snow-specific hordes as there are already far too many ranchers and chucks in a vanilla game.
- Added logic to the `HordeDefinitionEntityGenerator` to track and decrement the count of spawned specials, ensuring the `maxSpecials` limit is respected.
- Resolved potential `NullReferenceException`s in `WorldPOIScanner` by updating how the `DynamicPrefabDecorator` is accessed.
- Switched to non-deprecated methods in `ImprovedHordesLogger`.
- Switched to `PathInfoSingleTarget` and `null` instead of `PathInfo.Empty` to ensure compatibility with 7DTD v3.5.

