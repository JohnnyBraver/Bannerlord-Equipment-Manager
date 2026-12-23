# Development backlog

These are proposals and investigation notes. Reproduce reported behavior on a copied save before changing the implementation.

## Spare banner retention

The historical prototype proposed three sale policies. Decide which one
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

## Reproduce field reports

- Compare civilian, stealth and battle outfits when deciding whether an
  apparent upgrade should prevent a sale. Record the target slot, tier,
  current gear and rule that retained the item.
- Compare swing and thrust polearms. Record damage, speed, modifier, tier
  and each score. Test both directions of a one-handed/two-handed swap.
- For unexpected shield replacements, isolate manual optimization,
  settlement entry and post-battle handling. Compare equipped slots,
  candidate counts and inventory after each transfer.
- For smelting protection, decide whether tier, sell value or both should
  filter eligible weapons. Include boundary values and manual locks.

These observations come from the June 2026 feedback and the historical
banner experiment. See the [Equipment Manager field notes](feedback-triage-2026-06-17.md#equipment-manager)
for reproduction steps and examples of successful upgrades.
