# Development backlog

These are proposals and investigation notes. Reproduce reported behavior on a copied save before changing the implementation.

## Spare banner retention

An earlier prototype proposed three sale policies. Decide which one
should be the default after checking existing saves and player expectations.

| Policy | Proposed treatment of spare banners |
| --- | --- |
| None | Apply only existing protections |
| Best of each effect | Keep the configured number of highest-level banners per effect |
| All | Protect every spare banner |

Implement any future rule in the sale protection plan. Keep automatic
equipping independent. Preserve manual locks and unique or non-merchandise
items in every mode. Inspect effectless and quest banners explicitly.
Avoid relying on a substring of an item ID to identify a quest.

Test duplicate stacks, tied levels, two effects, an equipped banner and
a protected lower-level banner. Decide whether locked copies count toward
the limit. Verify exact sale quantities and a second pass with no new loot.
Keep existing dropdown indices stable.

## Evaluate modifier-adjusted and multi-usage weapon comparisons

- **Modifier-adjusted weapon, shield, and ammo statistics:**
  - *Observed behavior:* Shields with positive durability modifiers are not auto-equipped over plain copies of the same shield, and weapons carrying negative modifiers can outrank higher-tier plain weapons with superior displayed damage and market value.
  - *Suspected cause:* Unlike `ToArmorStats` (which reads modifier-adjusted armor values from `EquipmentElement`), `EquipmentComparison.ToWeaponStats` reads raw base properties (`MaxDataValue`, `SwingDamage`, `SwingSpeed`, `ThrustDamage`, `ThrustSpeed`, `Handling`, `MissileDamage`, and `MissileSpeed`) directly from `ItemObject.PrimaryWeapon`, ignoring `ItemModifier` bonuses and penalties.
  - *Suggested fix:* Compute modifier-adjusted weapon, shield durability, and projectile stack statistics from `EquipmentElement` (shared via [Bannerlord Data Library](https://github.com/JohnnyBraver/Bannerlord-Data-Library)) before scoring and hard-compatibility checks.

- **Hybrid multi-usage melee weapons:**
  - *Observed behavior:* Hybrid one-handed/two-handed melee weapons can be passed over in favor of pure one-handed weapons (or replace slots in an unintended handedness direction) because only one grip mode is considered.
  - *Suspected cause:* `EquipmentComparison.ToWeaponStats` inspects only `ItemObject.PrimaryWeapon` (`Weapons[0]`), ignoring secondary `WeaponComponentData` usages such as the two-handed grip mode on hybrid weapons.
  - *Suggested fix:* Read all weapon usages via [Bannerlord Data Library](https://github.com/JohnnyBraver/Bannerlord-Data-Library) snapshots and add an explicit handedness policy dropdown—such as **Strict Handedness Match**, **Prefer One-Handed**, **Prefer Two-Handed**, and **Prefer Hybrid**—so players can control whether one-handed, two-handed, and hybrid weapons stay strictly within their own handedness or upgrade directionally (scoring one-handed, two-handed, or combined usages appropriately and protecting shield pairings).

- **Polearm subfamilies and multi-mode polearms:**
  - *Observed behavior:* Multi-mode polearms can swap unpredictably between thrust-focused, swing-focused, one-handed shield-compatible, and specialized mounted or foot polearm roles.
  - *Suspected cause:* `EquipmentComparison.ToWeaponRole` collapses all polearms into `SwingPolearm` versus `ThrustPolearm` from a single primary damage comparison (`SwingDamage >= ThrustDamage`), without inspecting secondary usages or passive capability flags.
  - *Suggested fix:* Audit the full set of polearm capability axes exposed across all usages in [Bannerlord Data Library](https://github.com/JohnnyBraver/Bannerlord-Data-Library)—one-handed shield usability (`IsOneHanded`), two-handed thrust, two-handed swing (`CanSwing`), mounted couch capability (`IsCouchable`), foot brace capability (`IsBraceable`), thrown-polearm usage (`HasThrownPolearmUsage`), and hook/knockdown flags—before finalizing the dropdown design. Evaluate pairing a polearm role preference (such as **Strict Subfamily Match**, **Prefer One-Handed**, **Prefer Swing**, **Prefer Couch**, or **Prefer Brace**) with loadout safety checks so mounted heroes do not accidentally lose couching and shield-bearing loadouts do not lose one-handed usability. Replace hardcoded `ItemUsage` string checks with usage-set restriction flags.

- **Cross-outfit protection and shield transfer checks:**
  - Compare battle, civilian, and stealth outfits when deciding whether an upgrade candidate should be retained from pre-sale, recording the target outfit, slot, current gear, and rule that retained the item.
  - Isolate manual optimization, settlement entry, and post-battle handling when verifying shield slot replacements, checking equipped slots, candidate pool counts, and inventory balances after each transfer.
  - For smelting retention, coordinate with [Smithing Optimizer](https://github.com/JohnnyBraver/Bannerlord-Smithing-Optimizer) via [Automation Core](https://github.com/JohnnyBraver/Bannerlord-Automation-Core) reservations so Smithing Optimizer owns smelt-XP, part-research, and metal-yield retention after Preparation auto-equip, keeping any standalone Equipment Manager rule minimal.

## Weapon modifier auto-sell policy dropdown

- *Observed behavior:* Players who want to retain a variety of spare weapons without accumulating inventory clutter currently have to choose between selling all unprotected surplus weapons or disabling weapon auto-sale entirely (or keeping every positive-modifier stack, including strictly inferior positive modifiers on the same base weapon).
- *Suspected cause:* `AutoSellCategory` applies an all-or-nothing category gate, while `PositiveModifierProtectionCategory` (`ShouldProtectWholeStack` in `EquipmentSaleProtector`) protects every stack with `ItemModifier.PriceMultiplier > 1.0f` independently rather than comparing modifier tiers across owned copies of the same `ItemObject`.
- *Suggested fix:* Add a dropdown controlling modifier-based weapon sale filtering (preserving existing saved dropdown indices if extending an existing setting, or introducing a dedicated weapon sale mode):
  - **Sell All Surplus** — current behavior; sell all unequipped, unprotected weapons.
  - **Sell Negative Modifiers Only** — sell only unequipped stacks carrying degraded modifiers (`PriceMultiplier < 1.0f`), retaining base and positive-modifier copies.
  - **Sell Negative & Worse-Than-Best Modifiers** — for each distinct weapon `ItemObject` (`StringId`), determine the best modifier quality / multiplier currently available across owned copies (considering equipped slots and inventory stacks) and sell unequipped stacks with strictly worse modifiers, plus any negative modifiers.
- *Interactions to verify:* Preserve manual locks, quest/non-merchandise protections, active `Keep Donation Items` thresholds (which intentionally retain cheap negative-modifier gear for troop-XP donation), and [Automation Core](https://github.com/JohnnyBraver/Bannerlord-Automation-Core) reservations so [Smithing Optimizer](https://github.com/JohnnyBraver/Bannerlord-Smithing-Optimizer) can still reserve worst-modifier smelt targets before remaining inferior copies are sold. Clarify whether multiple copies tied at the best owned modifier tier are all retained or capped separately.

## Coordinate party weapon upgrade scoring with Smithing Optimizer

Evaluate registering an optional read-only candidate-scoring callback in
[Automation Core](https://github.com/JohnnyBraver/Bannerlord-Automation-Core)
that evaluates a transient crafted `ItemObject` (or `EquipmentElement`) against
current party hero weapon slots using `EquipmentComparison`. That lets
[Smithing Optimizer](https://github.com/JohnnyBraver/Bannerlord-Smithing-Optimizer)
optimize custom crafts toward real hero upgrades without duplicating Equipment
Manager's role and preference math or coupling the two feature assemblies.

## Shield size scoring outlier

- The Reinforced Oval Shield (`southern_oval_shield`) has `weapon_length=435`
  in the installed `shields.xml`. Among 75 entries with explicit lengths,
  the next highest is 170. The Pavise has length 118 and 750 base HP versus
  the oval's 360 HP. Balanced scoring gives length a 3x weight, allowing the
  oval to win despite its lower durability.
- Verify runtime values and whether the game exposes reliable shield collision
  bounds. The XML length does not establish blocking area. Consider a validated
  area measurement, or a bounded size contribution with a documented fallback
  when bounds are unavailable. Avoid treating the outlier as a general scale.
- Add regression tests for extreme length values, equal-stat comparisons and
  all shield preferences. Check modified HP and preserve normal size tradeoffs.

## Improve equipment decision logging

- Add an opt-in diagnostic mode that records each considered upgrade with the
  trigger and target hero/loadout/slot, current and candidate item IDs and
  names, item modifiers, item tier, weapon role/class/handedness, relevant
  modifier-adjusted swing/thrust or shield stats alongside raw base values,
  calculated scores, and the accept/reject reason. Include the final selected
  item and transfer result so diagnostics distinguish comparison rules from
  unavailable inventory or failed transfers. Keep normal logs compact when
  diagnostics are disabled.
