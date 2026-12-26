# Anno 117 Fixes

A mod that fixes bugs in Anno 117 v3.0.2. Each fix has its own file in `data/base/config/export/`, and `assets.xml` includes them all.

| Fix | File |
| --- | --- |
| [Aulus Aurius Aureus: Aegyptus gold fertility](#aulus-aurius-aureus-aegyptus-gold-fertility) | `fix-aulus-aegyptus-gold.include.xml` |
| [Consentia Stolata: Latium Jeweller](#consentia-stolata-latium-jeweller) | `fix-consentia-jewellers.include.xml` |

## Install

Copy the `anno-117-fixes-mod` folder into your Anno 117 mods folder, then enable **Anno 117 Fixes** in the in-game mod manager. The mod works in existing saves, and you can remove it safely.

If you installed version 1.0.0 from the `aulus-aegyptus-gold-fix` folder, delete that folder first. Version 1.1.0 replaces it.

## Aulus Aurius Aureus: Aegyptus gold fertility

**Bug:** Aulus Aurius Aureus, Auric Auk does not give the Aegyptus gold fertility to Aegyptus gold mines and gold washers.

**Cause:** The item (GUID `144878`) targets the gold mines and washers of Latium (`50280`, `31753`) and Aegyptus (`152249`, `152204`), and has two buffs:

| Buff | Active | Effect |
| --- | --- | --- |
| `144879` | always | +25% productivity, adds fertility `32027` (Gold Ore, Latium) |
| `144897` | boosted (1,000,000 denarii or more) | +50% productivity, adds fertility `32027` (Gold Ore, Latium) |

The Aegyptus gold buildings need fertility `150506` (Gold Ore, Aegyptus). Neither buff adds that fertility, so they never get their deposit.

**Fix:**

1. Adds a new `BuildingBuff` (`1711700001`) that adds fertility `150506` at 100%.
2. Adds this buff to the item's base buffs and its boost buffs. The vanilla buffs add `32027` the same way. Latium gold buildings do not need `150506`, so the new buff does not change them.
3. Adds `152249` and `152204` to the item's targets if they are not already listed. In v3.0.2 they are, so this step does nothing there.

## Consentia Stolata: Latium Jeweller

**Bug:** Consentia Stolata, Coveter of Fine Apparel does not affect the Latium Jeweller.

**Cause:** The item (GUID `185162`) has a radius effect titled "Jeweller in range":

| Buff | Active | Effect |
| --- | --- | --- |
| `185163` | always | +50% productivity, +50% workforce needed |
| `185164` | boosted (Romanisation 50% or more) | +75% productivity, +50% workforce needed, additional 1t Brooches every 6 cycles |

The effect targets only the Aegyptus Jeweller (`152686`). The Latium Jeweller (`3192`), which also makes Brooches, is not listed, so it gets none of her buffs. Other Jeweller specialists, such as Palaephaesta, Dextrous Demiurgus and The Lapidarius Aureate, target both Jewellers.

**Fix:** Adds `3192` to the radius effect's targets, unless it is already listed. Her island-wide effect on Clothiers is unchanged.
