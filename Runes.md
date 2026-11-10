[Wiki home](https://github.com/Finland6738/wow-forever-game-design-proposal/wiki/Home) / [Character and Progression](https://github.com/Finland6738/wow-forever-game-design-proposal/wiki/Home#character-and-progression)

<details>
<summary>On this page</summary>

- [Selected direction](#selected-direction)
- [A finite journey, then a permanent record](#a-finite-journey-then-a-permanent-record)
- [Earning progress](#earning-progress)
- [Budget and raid preparation](#budget-and-raid-preparation)
- [History without another prestige ladder](#history-without-another-prestige-ladder)
- [Competitive activities](#competitive-activities)
- [Technical and abuse controls](#technical-and-abuse-controls)
- [Evaluation](#evaluation)

</details>

# Runes

[← Equipment and Progression](https://github.com/Finland6738/wow-forever-game-design-proposal/wiki/Equipment-and-Progression) · [Prestige](https://github.com/Finland6738/wow-forever-game-design-proposal/wiki/Prestige-Ranks) · [Adventurer Abilities](https://github.com/Finland6738/wow-forever-game-design-proposal/wiki/Adventurer-Abilities)

![Validated activity milestones grant progress to a fixed lifetime Rune ceiling, after which history persists without overflow statistics or a new rank.](https://raw.githubusercontent.com/Finland6738/wow-forever-game-design-proposal/5333e54d94385eff28846deace5f1610d92eca0d/assets/diagrams/rune-progression.svg)

## Selected direction

Runes provide a **finite permanent stat progression with a fixed lifetime ceiling**. Content updates do not add to that ceiling, raise it through a new currency, or reset earned progress. The character remains level 60.

This is bounded numerical growth, not a claim that stat increases are horizontal choices. The long-term power contract remains stable because the complete Rune allowance is part of the permanent power envelope from the beginning.

There is **no Rune rank, competitive ladder or second participation score**. A Rune record shows earned statistics, the remaining fixed allowance and the activities that contributed. Existing Adventurer, Explorer and Honor recognition can continue to record their own eligible activity; Rune history does not duplicate their tier systems.

## A finite journey, then a permanent record

| Element | Behavior |
| --- | --- |
| Access | Level 60, with an understandable introduction |
| Numerical ceiling | A fixed global design budget, expressed through reviewed stat limits |
| New updates | Add objective variety or equivalent sources; do not increase the numerical budget |
| Character ownership | Permanent character progression; no alt funnel into another character |
| After the ceiling | Keep history and appropriate existing-track recognition; no hidden further statistics |
| Interface | Show progress, actual applied effects, the ceiling and eligible objective sources |
| Unknown tuning | Exact stat amounts, acquisition time, distribution and secondary-stat eligibility remain open |

The first prototype should focus on a small reviewed stat set. Movement speed, hit, critical thresholds and other effects with large strategic consequences require separate testing before inclusion. The report's seasonal values are not adopted as lifetime tuning.

## Earning progress

Use reviewed milestones and meaningful activity completions. Suitable categories include cooperative dungeon objectives, boss participation, world-event objectives and exploration milestones. Different viable paths should lead toward the same finite allowance.

A player must not need PvP to finish a PvE-useful stat allowance, every profession to complete a class profile, or a long list of daily chores before joining friends. Group activities should be attractive sources, with credit for tanking, healing, control and objectives as well as damage.

The presence of a finite reward does not justify an excessive grind. Acquisition time is an important tuning decision: test whether new and returning players perceive a reasonable journey or an obligatory backlog. Do not make the optimal route an endless low-risk reset farm.

After reaching a stat's reviewed limit or the total allowance, further activity cannot spill into an uncapped alternative stat. New objective sets may provide additional ways to reach an existing ceiling, rather than another season's additive allowance.

## Budget and raid preparation

The permanent envelope includes equipment, Runes and all other reviewed permanent effects. Rune power is not an unlisted layer added beyond the budget.

Raid entry is still based on an accessible preparation target rather than mandatory Rune completion. Encounters must be tested for appropriately prepared characters with incomplete Rune progress as well as characters at the ceiling. A fully developed Rune record may offer a bounded advantage; it must not silently become a requirement to complete years of prior content.

Rune progress and the [raid ability repertoire](https://github.com/Finland6738/wow-forever-game-design-proposal/wiki/Adventurer-Abilities) have different purposes. Runes stop increasing numerically. Abilities expand the set of choices, while only one repertoire option can be equipped. Their combined effective power and interactions still require testing.

## History without another prestige ladder

The record can show which group adventures, discoveries or milestones contributed to each stat. It can also show a completed Rune allowance as a factual collection milestone. It does not need Wood-to-Legend tiers, a Rune rating, recurring prestige resets or another currency vendor.

Any optional cosmetic milestone should reuse existing collection/recognition structures. It must not require repeating the same history as a separate Rune ranking grind. Whether a completion cosmetic is worthwhile remains an editorial/reward choice, not a new progression layer.

## Competitive activities

Challenge Dungeons already use an approved normalization profile. Rune effects must be explicitly covered by that profile; a veteran's accumulated stats cannot bypass normalized competition. Arena-specific Rune treatment belongs to the [Arena design page](https://github.com/Finland6738/wow-forever-game-design-proposal/wiki/Arenas) and remains to be finalized with its competitive rules.

Ordinary gameplay can use earned Rune progress inside the fixed envelope. Ranked profiles may replace, equalize or exclude numerical effects according to a published policy. No competitive mode should accidentally inherit an unreviewed permanent bonus.

## Technical and abuse controls

Store an authoritative objective occurrence and a deduplicated character claim before granting progress. Use adequate numeric precision and an explicit rounding/derived-stat policy; a fractional display must correspond to a real applied result or an accurately described accumulated fraction.

Reject trivial target loops, duplicate completion messages, repeated low-cost crafting exploits and self-arranged reward transfers. If a role-aware objective is valid, its credit must not depend on the final blow. Reconnects and service recovery return the original entitlement rather than granting it again.

## Evaluation

Measure acquisition time, source diversity, role eligibility, stat breakpoints, the veteran/newcomer gap, perceived obligation and the value of history after the ceiling. A fixed cap solves unbounded accumulation; it does not by itself solve an unpleasant acquisition journey.

<details>
<summary>Source and editing</summary>

> Source: [docs/systems/runes.md](https://github.com/Finland6738/wow-forever-game-design-proposal/blob/5333e54d94385eff28846deace5f1610d92eca0d/docs/systems/runes.md) · [Edit the concept](https://github.com/Finland6738/wow-forever-game-design-proposal/edit/main/docs/systems/runes.md)

</details>
