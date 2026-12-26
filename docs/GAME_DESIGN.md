# Wasteland — Game Design Document

**Version:** 0.1 (living draft)  
**Design sessions:** 17 December 2026 and 26 December 2026 (session began at 19:48 SAST)  
**Engine:** Unreal Engine 5  
**Status:** Pre-production / concept development

This document captures the current creative direction. Items marked **Proposed** are implementation suggestions, not approved decisions. **Open** items require discussion. No gameplay system described here is assumed to have been implemented.

## 1. Vision

Wasteland is an original, gritty post-apocalyptic survival RPG with an explorable sandbox, a dark supernatural mythology, consequential player choices, and precision-driven melee combat. Its world combines desolate nuclear wasteland, varied regional landscapes, settlements and social inequality.

The world should offer reasons to explore beyond a single linear storyline. Its environments should feel distinct, scenic, threatening and inhabited by people with their own priorities.

### Core design pillars

- Survival: scavenging, obtaining food and water, and making meaningful resource decisions.
- Freedom: the player can pursue or ignore early leads and discover alternative routes.
- Combat mastery: direct control of weapon trajectories, localized damage and meaningful character attributes.
- Consequences: companion mortality, differences in NPC behavior and meaningful choices.
- Atmosphere: harsh landscapes, unsettling imagery and an original visual identity.

## 2. World geography

### Established direction

The broad map is roughly circular or oval, with a large rectangular corridor of nuclear wasteland separating the Northlands and Southlands. The precise boundary and orientation are not yet fixed. The majority of the playable world should remain wasteland, with distinct landmarks and scenic variation rather than a uniformly empty landscape.

| Region | Direction |
| --- | --- |
| Northlands | Northern polar caps and greener landscapes farther south within the region. |
| Central Wasteland | Vast explorable nuclear scar and harsh sandbox terrain, with contrasting scenic locations. |
| Southlands | Tropical and desert landscapes, sandy beaches and coastlands. |
| Paradise | Major trade city inside the wasteland corridor, positioned toward the right-hand side of the conceptual map rather than at its exact center. |

The terms Northlands and Southlands are working names for the two provinces. Final map scale, distances, climate transitions and province borders remain open.

### Paradise

Paradise is a major trade hub built around the last relatively safe crossing between the provinces. Its name is deliberately ironic: a city of wealth, vice, deprivation and everyday life.

- Upper or affluent society: wealthy capitalists and powerful people living lavishly.
- Middle ground: ordinary residents trying to maintain normal lives.
- Outer or lower districts: poverty, waste, gambling, drug culture and desperate survival.

The nuclear corridor explains its strategic importance. The exact physical arrangement of the districts (vertical, outward, or mixed) is not finalized.

**Open:** Political leadership, ownership of trade routes, district names, currency, law enforcement, and the relationship between Paradise and the religious factions.

## 3. Narrative and player origins

The protagonist is the child of a Dark High Priest and a Light Priestess, conceived through a forced ritual. The mother sacrifices her life in a supernatural miracle connected with the accelerated pregnancy. The child embodies both demonic and angelic heritage.

Following an attack by the Light faction, the child is taken away by cultists. A farming community intercepts the group and raises the child.

The farm forms the tutorial setting. At approximately 19–20 years of age, the protagonist survives a bandit attack that destroys the community. The opening establishes the harshness of the world: the character is left among the dead and must recover, scavenge and survive.

### Opening progression

1. Farm tutorial: introduce foundational mechanics and the community.
2. Destruction of the farm: the protagonist loses their home.
3. Immediate survival: obtain supplies, food and water; explore without an easy nearby settlement.
4. Optional caravan lead: discover an ambushed caravan and a damaged robot.
5. The robot can be restarted to provide information, potentially guide the protagonist toward a caravan route, and later be rebuilt into a companion through appropriate skills and resources.
6. The player may ignore this lead and pursue other opportunities.

### Factions and identity

The Light and Dark religions are important ideological forces. The protagonist can discover whether to align with the Light, embrace a demonic path, or explore alternatives. Dialogue, rivalries and encounters should create opportunities for emergent questing. Exact morality mechanics and faction endings are not finalized.

## 4. Player systems

### Survival

Food, water and scavenging are core early-game requirements. The player begins vulnerable and should have to make choices about resources instead of immediately gaining easy access to a safe hub.

**Open:** Hunger/thirst rate, recovery, weather exposure, radiation, inventory capacity, crafting, difficulty settings and accessibility.

### Progression

A character attribute and skill system is planned. Strength must influence melee effectiveness and damage outcomes, including interactions with armor. Player skill at directing attacks should remain important even with strong attributes.

**Open:** Final attribute list, experience progression, skill trees, supernatural abilities and equipment requirements.

### Companions

Companions are optional. Recruitment or rebuilding should require effort, resources or meaningful choices. Companion permadeath is a core intention; the player should not simply reload to undo a companion's loss.

**Open:** Save-system rules for enforcing this fairly, companion management, robot repair mechanics, and whether difficulty options alter permanence.

## 5. Combat

### Design requirements

Melee should prioritize actual control and precision rather than merely selecting a canned attack and watching it play.

- Player input controls the trajectory, angle and arc of a weapon during an attack.
- Contacts and damage correspond to the location and path of the weapon, rather than arbitrary attack-range damage.
- A single swing can register multiple contacts where it crosses different body regions.
- Strength, weapon characteristics, impact conditions and armor influence the resulting damage.
- Localized injuries and dismemberment can alter an NPC's ability and willingness to keep fighting.
- NPC responses differ by character: a frightened wastelander may flee or surrender after a disabling injury, while a hardened soldier may continue with their remaining usable limbs.
- Blocking and defensive control must support this precision-based combat, with the exact design still open.
- Weapon designs and balance are deliberately deferred.

The intended system is not full-body ragdoll control for its own sake. Player-controlled weapon paths are mandatory; the fidelity of simulated mesh damage and the technique for rendering consequences must be determined by prototyping, not assumed.

### Proposed technical validation

- Prototype a single sword, input mapping and a target character in an isolated test arena.
- Record weapon motion and test collision accuracy, consistency and frame-rate independence.
- Validate localized damage, armor interactions, multi-contact attacks and rules preventing repeated unintended damage.
- Compare mesh deformation/separation approaches for visual fidelity, animation compatibility and performance. Do not treat a predefined-only injury effect as equivalent to the desired exact-cut experience.
- Prototype NPC behavior changes in response to disability and morale.
- Prototype blocking, movement and recovery, then evaluate combat feel before expanding the weapon catalog.

**Open:** Control mapping, animation/IK strategy, freeform mesh cutting feasibility, character rig and LOD pipeline, combat camera, gamepad support, performance budget and NPC combat AI.

## 6. Art and environment

The visual direction is gritty, grounded, weathered and occasionally disturbing. The landscape must communicate the nuclear catastrophe without relying on repeating the same scenery throughout the map.

- Central wasteland: ruined infrastructure, sparse settlements and evocative environmental storytelling.
- North: cold and greener regional variation.
- South: coastal, tropical and desert contrast.
- Paradise: conspicuous luxury beside ordinary neighborhoods and neglected, exploited areas.
- Gore and damage presentation should reflect the consequences of the combat system.

**Proposed:** Develop a small environment reference scene before building the full map, and measure visual quality against performance targets. Use original or appropriately licensed assets.

## 7. Development approach

The project begins with a first-person Unreal Engine template; third person is a planned later possibility. Git and Git LFS are part of the intended version-control workflow. Source control should track project sources and appropriate assets without committing generated caches or build outputs.

### Proposed milestones (not yet approved)

| Milestone | Exit criteria |
| --- | --- |
| M0 — Repository and project baseline | Unreal project safely tracked, Git LFS configured for large binary assets, project opens successfully. |
| M1 — Combat feasibility | One weapon and test target demonstrate controllable paths, consistent localized collision and meaningful injury outcomes. |
| M2 — Survival vertical slice | A small farm-to-wasteland playable route validates resources, scavenging and basic progression. |
| M3 — Opening encounter | Optional caravan and robot interaction work, with a meaningful alternate path. |
| M4 — World slice | A small set of distinct terrain locations and settlement activity demonstrate the world direction. |
| M5 — Paradise prototype | A small district and trade route validate the city's social and economic design. |

Keep prototypes separate from production assumptions. Full-world streaming, simulation scale, asset budgets and implementation language should be decided from measured results. AI coding assistants may help with implementation and review, but changes need testing and team review.

## 8. Decisions to resolve next

1. How the player initiates, controls and stops a swing, and how blocking works.
2. Whether exact dynamic mesh cuts are feasible within the project's performance and asset budgets.
3. How attributes, armor and injuries interact without making mastery irrelevant.
4. The approximate map size, regional layout and traversal pace.
5. What makes exploration worthwhile between major locations.
6. How the two religions and Paradise's political economy intersect.
7. How companion permadeath and saving coexist.
8. Which survival mechanics are compelling rather than tedious.

## 9. Maintaining this document

Update this file as the team makes decisions. Mark speculative ideas as proposed, keep unresolved questions explicit, and do not confuse design intentions with implemented features. Larger systems can gain separate technical design documents once the core direction is approved.
