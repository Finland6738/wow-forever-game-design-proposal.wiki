[Wiki home](https://github.com/Finland6738/wow-forever-game-design-proposal/wiki/Home) / [Project Reference](https://github.com/Finland6738/wow-forever-game-design-proposal/wiki/Home#project-reference)

<details>
<summary>On this page</summary>

- [Use pilots and decision gates](#use-pilots-and-decision-gates)
- [What success looks like](#what-success-looks-like)
- [Decisions already selected](#decisions-already-selected)
- [Open design questions](#open-design-questions)
- [Revision policy](#revision-policy)

</details>

# Roadmap, evidence and open decisions

[← Main proposal](https://github.com/Finland6738/wow-forever-game-design-proposal/wiki/Proposal) · [Documentation index](https://github.com/Finland6738/wow-forever-game-design-proposal/wiki/Documentation-Index)

## Use pilots and decision gates

This is a proposed order of investigation, not Blizzard's roadmap, a schedule or a development estimate. Reusing dungeon environments can reduce some asset work, but encounter redesign, normalization, interfaces and maintenance still need dedicated effort.

| Stage | Scope | Evidence needed before expansion |
| --- | --- | --- |
| 0 — Define the contract | Permanent equipment range, effect catalog, baseline acquisition routes and measurement tools | Role/build coverage; no obvious uncapped source of permanent power; understandable rules |
| 1 — Heroic pilot | A small representative dungeon selection with tactical redesign and baseline alternatives | Enjoyable pacing, viable compositions, accessible preparation and credible maintenance cost |
| 2 — Raid pilot | One update-wide group, including two independently enterable raids where feasible, with separate Normal/Veteran tracks | Direct Veteran access works; no previous-update dependency; sibling farming pressure is acceptable |
| 3 — Challenge pilot | A few suitable dungeons, approved normalized profiles, free retries and versioned rankings | No hidden legacy-gear requirement, low restart friction and reliable run validation |
| 4 — Elite-region pilot | One cooperative region, one territorial boss and optional crafting artifacts | Sustainable participation, non-monopolized reward access and reasonable technical performance |
| 5 — Broader world activities | A limited regional PvP test, small-group adventures, professions and optional Legacy integration | Ruleset consent, leveling protection, viable faction participation and no cross-activity power obligation |
| 6 — Settlement pilot | One NPC faction, settlement-defense cycle, a few repair projects and replacement NPC roles | Rewarding defense, fair recovery credit, no service deadlock and consistent state/reward identity |
| 7 — Procedural pilot | One module theme, reviewed encounter pools, limited initial depth and representative 5–20-player profiles | Valid paths/objectives, fair scaling, acceptable content cost and bounded gold/material output before expanding to five floors |
| 8 — Prestige pilot | Adventurer/Explorer ledgers, simple base weights, role-aware credit and a small cosmetic milestone set | Support-role fairness, understandable repeat rules, no power reward and acceptable social gatekeeping risk |
| 9 — World and identity prototypes | A region concept and a small race/class prototype shortlist | Setting fit, distinct loops, animation/pathing feasibility, roster diversity and unchanged permanent power limits |
| 10 — Rune and repertoire pilot | Authored completion milestones and a small final-boss raid-talent library | No cast-count incentives/stat grants; one-slot integrity; matching-difficulty activation and external exclusion |
| 11 — Bivalent Warfare pilot | One area, a few guard/boss camps, ordinary faction capture and opt-in city rivalry | Clear relations, no immune support, coherent ownership and meaningful service/cosmetic commitment |

Stages can overlap where work is independent. Challenge competition depends on a trustworthy normalization framework; full raid isolation is the central progression experiment and should not wait for the entire dungeon catalog. Do not launch every system simultaneously.

The added stage numbers identify scope gates, not required calendar order. Prestige can be piloted against existing activities once contribution provenance is reliable. Settlement and procedural pilots reuse validated world/reward infrastructure where feasible. New regions, races and classes remain a separate long-term creative track, with no per-season delivery commitment.

## What success looks like

Set thresholds before each pilot using baseline data. Raid tuning now has author-selected direction targets: Normal approachable for roughly 70% and Veteran for roughly 30% of a defined raiding-guild cohort, with 1–2 months of progression for the Veteran reference guild. These are not measured success rates or access quotas. Cohort, success criteria, sessions/week and tolerance must be defined before measurement. Support retains a qualitative speed-for-safety goal, with no numerical speed or wipe-rate target adopted.

| Question | Suggested measurement | Warning signal |
| --- | --- | --- |
| Can returning players join a new raid directly? | Preparation time, required item sources and first successful participation, split by role and prior equipment | Old raid items or several compulsory activity tracks dominate preparation |
| Are equipment tracks independent? | Normal participation among Veteran groups, contextual item/currency dependencies and ability-collection motives | Required Normal equipment farming is confused with the intentional choice to collect its separate ability |
| Is shared raid scope healthy? | Order of sibling raids attempted, power acquisition efficiency and skipping behavior | The shortest raid becomes the expected weekly prerequisite |
| Are rewards satisfying? | Repeat participation, collection goals, local upgrade value and qualitative feedback | Players describe all drops as disposable or mandatory chores |
| Is the item budget holding? | Simulated and observed build output, survivability, proc interactions and outlier acquisition sources | Equal item levels hide dominant old effects or upward permanent power drift |
| Are dungeons composition-friendly? | Completion and abandonment by composition, role demand and mechanic failures | One class tool becomes a practical entry requirement |
| Are Challenges accessible and fair? | Retry latency, invalidation reasons, suspicious runs, template use and composition concentration | Keyless access still requires old-item farming or lengthy restart preparation |
| Is world participation open? | Reward eligibility by faction/group/role, repeat control and event availability | A guild, faction or damage-only participation rule excludes others |
| Are activities optional in practice? | Player-reported obligation and preparation-path analysis alongside participation counts | High engagement primarily reflects power coercion |
| Is successful defense attractive? | Comparable-window rewards, participation, failure frequency and recovery contributions | Groups engineer defeat to earn a higher reward rate |
| Do village consequences remain playable? | Quest continuity, service uptime, recovery time and low-population outcomes | Essential services remain unavailable or casual players inherit repeated repair taxes |
| Do procedural runs vary without breaking? | Seed validation failures, fallback rate, path length, encounter compatibility and navigation incidents | Dead ends, repetitive empty corridors or impossible pack combinations |
| Is 5–20-player scaling fair? | Completion, floor difficulty and mechanic feasibility across representative sizes and compositions | Leaving/downscaling exploits or group-size bands with disproportionate difficulty |
| Are expedition rewards economically sustainable? | Gold per player-hour, total gold created, material supply, seed abandonment and first-floor resets | Inflation or one easy route dominates every other source |
| Do prestige ranks recognize all roles? | Eligibility and time-to-tier by role/activity, repeat-rule appeals and player understanding | Healers/tanks lose credit, AFK passengers farm points or totals are treated as proof of skill |
| Do new identities expand choice? | Prototype role coverage, pick concentration, accessibility and old-roster viability | New classes/races become required or merely duplicate an existing kit/model |
| Does the bivalent flag remain understandable? | Targeting mistakes, neutral-ally participation, outside-area behavior and guild regrouping | One player's flag unexpectedly changes others' allegiance or creates immunity from ordinary PvP |
| Is city commitment proportionate? | Switch frequency, lost standing, regained variants and neutral-form satisfaction | Players feel trapped or interpret toggling combat off as losing earned service |

Assess short-term novelty and repeat behavior separately. A high participation rate does not alone prove that players enjoy an activity or that its rewards are appropriately independent.

## Decisions already selected

- Permanent equipment remains usable, with additional progression bonuses restricted by context.
- Approved raids in the same content update share a progression scope.
- Normal and Veteran maintain independent contextual power and acquisition tracks.
- Each final boss teaches only its own reward talent; Normal options activate only in Normal raids and Veteran only in Veteran raids. All non-raid contexts exclude these rewards.
- Veteran adds prestige and its own internal progression without exporting extra power.
- Heroics provide tactical level-60 adventures; Challenge Modes provide keyless, normalized timed mastery.
- World, PvP and profession systems remain parallel rather than compulsory gearing steps.
- NPC factions can attack settlements; loss opens cooperative reconstruction and NPC restoration with essential-service continuity.
- Procedural expeditions target level 60, groups of 5–20 and a finite committed depth of 1–5 floors.
- Adventurer, Explorer and Honor identities stay separate and grant no statistics; civic defense belongs to Explorer.
- Gladiator and Challenger identify separate competitive domains. Rune history has no rank or statistical allowance; its unlocks are completion-based.
- Historical raids may remain the exclusive source of desirable build abilities. The direct-entry promise concerns the equipment ladder, not an already complete optimized repertoire.
- New regions and playable options must fit the setting and budget. Prioritize ten established early-era race candidates, neutral introductions with faction choice and recognizable armor adaptations; class families need explicit roles and distinct specialization loops.

## Open design questions

The [critical readiness review](https://github.com/Finland6738/wow-forever-game-design-proposal/wiki/Design-Readiness-Review) prioritizes these gaps and records the selected 51/31 talent reference, ordinary support speed/safety trade-off and last-dummy emergency recovery. Full node grids, numerical tolerances and measured engine behavior remain open.

| Decision | Starting direction | What must be resolved |
| --- | --- | --- |
| Permanent baseline | Finite non-raid preparation with several routes | Role-specific profiles and the definition of adequate entry preparation |
| Contextual item representation | Keep item identity; consider a bonus archive | Ownership, inventory, trading and retrieval behavior |
| Shared raid loot cadence | One capped update/difficulty track with equivalent routes | Short-raid efficiency, loot allowance design and late-joiner progression |
| Local upgrade depth | Finite, meaningful improvements | Number of choices, magnitude, acquisition pace and how much reclear ease is healthy |
| Challenge normalization | Accessible approved templates/profile equivalents | Allowed effects, talents, consumables, equipment swaps and class variety |
| Competitive rules | Fixed roster, server timer, versioned objectives | Death penalties, ties, run evidence and archival policy |
| Elite-region access | Repeated cooperative events with personal eligibility | Participant envelope, support credit, event copies and faction access |
| Regional control | Temporary objectives and local rewards | Duration, comeback mechanics, consent transitions and economic side effects |
| Settlement events | Defend or rebuild with one bounded event-recognition allowance | Canonical world-state scope, event frequency, service fallbacks, resource types and assisted-recovery deadline |
| Procedural depth and scaling | Generated geometry/encounters, 1–5 floors and checkpoint-bound 5–20-player profiles | Module library, duration, safe roster changes, resistance limits and reproducible state |
| Expedition rewards | Pilot modest gold, common materials, collections and prestige | Payout rates, resource supply, seed fishing, replay eligibility and economic impact |
| Prestige weights | Prototype level ×1/×2/×5 kill values with role-aware eligibility | Rank thresholds, repeat windows, completion credit, account presentation and AFK false positives |
| Race catalog | Ten established early-era candidates and six secondary original alternatives; neutral introductions and faction choice | Wardrobe mockups, exact anatomy adaptations, animation coverage, arrival stories and shortlist |
| Class catalog | Eighteen individual dossiers, three trees each, and thirteen mapped studies | Full point-grid/depths, hybrid allocations, numerical tuning, engine prototypes and measured role performance |
| Pure support | A support can replace one DPS; traditional and support five-player groups both work | Boss utility, leveling, raid stacking, matched encounter completion and competitive profiles |
| Artificer tank | Stationary dummies with independent HP repaired only by the Artificer; extra temporary autonomous capstone | Threat, repair/rebuild economy, healer role, placement, capstone power and recovery |
| Summoner trees | Swarmcaller and Soulbinder DPS, Sporekeeper support; beings are non-selectable and have no HP | Reserve pace, output accounting, caster counterplay and boss-usable support tools |
| Rune progression | Completion-based targeted unlocks/history; no cumulative statistics or usage counters | Exact objectives, unlock catalogs, participation checks and duplicate handling |
| Raid repertoire | One raid-only entry; matching Normal/Veteran scope, each final boss teaches its own | Per-raid/class catalog, acquisition cadence, swap preparation/cost and cooldown integrity |
| Warfare structure | Bivalent prototype, city-styled objectives, permanent base objects; choose 50% standing loss or preserved standing plus quarantine | Mixed claims/support, population, quarantine duration, eligibility and anti-trading protections |

## Revision policy

Keep the invariants explicit. When a proposed change weakens one, describe the player benefit, new dependency and evidence that would justify the compromise. Record major decisions in the [change history](https://github.com/Finland6738/wow-forever-game-design-proposal/wiki/Change-History).

Publish the repository as the detailed discussion reference. The [forum summary draft](https://github.com/Finland6738/wow-forever-game-design-proposal/wiki/Forum-Summary) can introduce the central promise and link here after editorial review. No forum publication is included in this repository setup.

<details>
<summary>Source and editing</summary>

> Source: [docs/05-roadmap-and-evaluation.md](https://github.com/Finland6738/wow-forever-game-design-proposal/blob/21dd4e4d63ccb366a5a0078406ad5740ae9d8093/docs/05-roadmap-and-evaluation.md) · [Edit the concept](https://github.com/Finland6738/wow-forever-game-design-proposal/edit/main/docs/05-roadmap-and-evaluation.md)

</details>
