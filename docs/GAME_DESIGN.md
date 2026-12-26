# Wasteland — Game Design Document

**Version:** 0.2 (living draft)  
**Design history:** 3, 8, 9, 17 and 26 December 2026 (26 December brainstorming marked at 19:48 SAST)  
**Engine:** Unreal Engine 5  
**Status:** Pre-production / concept development

This document captures the current creative direction. Items marked **Proposed** are implementation suggestions, not approved decisions. **Open** items require discussion. No gameplay system described here is assumed to have been implemented. Earlier ideas that were discussed but not locked are retained as **Explored ideas**, rather than silently discarded. This is a consolidation of the accessible discussion record, not an exhaustive verbatim transcript.

## 1. Vision

Wasteland is an original, gritty post-apocalyptic survival RPG with an explorable sandbox, a dark supernatural mythology, consequential player choices, and precision-driven melee combat. Its world combines desolate nuclear wasteland, varied regional landscapes, settlements and social inequality.

The world should offer reasons to explore beyond a single linear storyline. Its environments should feel distinct, scenic, threatening and inhabited by people with their own priorities. The baseline experience is solo survival; companions, settlements and story leads should create further options, not mandatory rails.

The team used Mad Max as a reference for the broad harsh wasteland atmosphere, Fallout for discussion of early survival, repair and medical-style skills, and Chivalry 2 for the desired responsiveness of melee arcs. Half Sword was mentioned specifically to distinguish the desired design from an excessively physics-driven combat simulation. These are references to broad mechanics or atmosphere; Wasteland should retain its own original world, characters, assets, rules and content.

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

The initial map sketch was described as a square with a rectangle passing through its middle, inside an overall egg-like or nearly circular world footprint. Northlands and Southlands occupy the separated outer areas; the rectangle represents the nuclear scar. Paradise is off to one side *within* this rectangle. The sketch is conceptual, not a finalized terrain layout.

The terms Northlands and Southlands are working names for the two provinces. Final map scale, distances, climate transitions and province borders remain open.

### Paradise

Paradise is a major trade hub built around the last relatively safe crossing between the provinces. Its name is deliberately ironic: a city of wealth, vice, deprivation and everyday life.

- Upper or affluent society: wealthy capitalists and powerful people living lavishly.
- Middle ground: ordinary residents trying to maintain normal lives.
- Outer or lower districts: poverty, waste, gambling, drug culture, black-market activity and desperate survival.

The nuclear corridor explains its strategic importance. The exact physical arrangement of the districts (vertical, outward, or mixed) is not finalized.

**Open:** Political leadership, ownership of trade routes, district names, currency, law enforcement, and the relationship between Paradise and the religious factions.

## 3. Narrative and player origins

The protagonist is the child of a Dark High Priest and a Light Priestess, conceived through a forced ritual. The mother sacrifices her life in a supernatural miracle connected with the accelerated pregnancy. The child is referred to as a miracle child and is half demonic and half angelic.

Following an attack by the Light faction, the child is taken away by cultists. The cultists attempt to transport the child; a farm patrol or local villagers defeat/intercept the carriers and take the child in. The farming community raises the child.

The farm forms the tutorial setting. At approximately 19–20 years of age, the protagonist survives a bandit attack that destroys the community. The bandits burn the farm and kill its villagers. They presume the protagonist dead and throw them into the body pile. The protagonist crawls out and scavenges the ruined houses. This is a deliberate opening image: gritty, unsettling and an abrupt transition from the tutorial community into survival. There should initially be no readily available living people or populated settlement to rescue the player.

### Opening progression

1. Farm tutorial: introduce foundational mechanics and the community.
2. Destruction of the farm: the protagonist loses their home.
3. Immediate survival: obtain supplies, food and water; explore without an easy nearby settlement.
4. Optional caravan lead: discover an ambushed caravan and a damaged robot.
5. The robot can be restarted to provide information, potentially guide the protagonist toward a caravan route, and later be rebuilt into a companion through appropriate skills and resources.
6. The player may ignore this lead and pursue other opportunities, including traveling independently toward Paradise.

### Caravan branching and optional encounters

- The damaged robot is found at an ambushed caravan on the main road. The player can restart it for dialogue before committing to rebuilding it as a companion.
- The player may follow the caravan's route toward its destination or a settlement; a damaged-robot-led destination and rebuilding-settlement concept was discussed.
- Alternatively, the player may directly pursue the bandits and stolen cargo instead of going to the settlement first.
- Going to the settlement may lead to a quest and rewards such as experience or renown.
- The opening remains free-roam; the player is not required to undertake the caravan quest or visit Paradise immediately.

**Explored ideas:** An initial injured, wall-stuck NPC was also considered as an alternate first encounter. The robot could reveal the identity of attackers, cargo and destination, and might recognize the protagonist or farm from previous trading. These specific dialogue revelations were assistant suggestions, not locked story facts.

### Factions and identity

The Light and Dark religions are important ideological forces. The protagonist can discover whether to align with the Light, embrace a demonic path, or explore alternatives. Dialogue, rivalries and encounters should create opportunities for emergent questing. The player could discover their own routes, create their own side/faction, or develop a nemesis through meetings and interactions with NPCs, rather than being restricted to two predetermined paths.

**Explored narrative idea (17 December):** The Dark High Priest may build an army to find his "prodigal son," whose dual heritage could make the protagonist the key to opening the gates of hell. This possible overarching antagonist arc remains undecided; it should not be mistaken for a finalized ending.

Exact morality mechanics, the father's plans, faction endings, player-created faction mechanics and the nemesis system are not finalized.

## 4. Player systems

### Survival

Food, water and scavenging are core early-game requirements. The player begins vulnerable and should have to make choices about resources instead of immediately gaining easy access to a safe hub.

**Open:** Hunger/thirst rate, recovery, weather exposure, radiation, inventory capacity, crafting, difficulty settings and accessibility.

### Progression

A character attribute and skill system is planned, with repair and medical skills discussed as useful survival capabilities. Repair proficiency and suitable resources can enable the damaged robot's restoration. Strength must influence melee effectiveness and damage outcomes, including interactions with armor. Player skill at directing attacks should remain important even with strong attributes.

**Open:** Final attribute list, experience progression, skill trees, supernatural abilities and equipment requirements.

### Character controller

Earlier development discussions established a switchable first-/third-person camera as the desired direction, with a first-person template to start. Use a temporary placeholder character while prototyping mechanics, with character customization deferred until the foundations are stable.

**Earlier proposed implementation sequence (8 December):** Movement, jumping/falling, crouching, camera switching; basic punching/kicking and pickup/equip interactions; then skeletal damage, ragdoll reactions, limb dismemberment and customization. This is a previous planning proposal, not a claim that these features already exist. Later precision-melee requirements supersede any suggestion that basic canned melee is sufficient for the final combat system.

### Companions

Companions are optional. Recruitment or rebuilding should require effort, resources or meaningful choices. Companion permadeath is a core intention; the player should not simply reload to undo a companion's loss.

**Open:** Save-system rules for enforcing this fairly, companion management, robot repair mechanics, and whether difficulty options alter permanence.

## 5. Combat

### Design requirements

Melee should prioritize actual control and precision rather than merely selecting a canned attack and watching it play.

- Mouse input actively controls the trajectory, angle and arc of a weapon during an attack, such as a sword or great axe. Precision must be genuinely determined by input, not only visualized through scripted outcomes.
- Contacts and damage correspond to the location and path of the weapon, rather than arbitrary attack-range damage.
- A single swing can register multiple contacts where its path intersects different body regions; a sufficiently skilled player should be able to produce such an outcome deliberately.
- Strength, weapon characteristics, impact conditions and armor influence the resulting damage.
- Localized injuries and dismemberment can alter an NPC's ability and willingness to keep fighting.
- NPC responses differ by character: a frightened wastelander may flee or surrender after a disabling injury, while a hardened soldier may continue with their remaining usable limbs.
- Blocking and defensive control must support this precision-based combat, with the exact design still open.
- Weapon designs and balance are deliberately deferred.

The intended system is not full-body ragdoll control for its own sake. The desired injury and gore system should reflect the actual point and angle of contact; the team explicitly rejected substituting predefined injury animations alone for precise cutting. Player-controlled weapon paths are mandatory; the fidelity of simulated mesh damage and the technique for rendering consequences must be determined by prototyping, not assumed.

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

The project begins with a first-person Unreal Engine template, using a Blueprint-first approach; switchable third person is planned. Selected project configuration: Desktop, Maximum quality, Variant None, with custom gameplay systems to be built rather than relying on example variants. Claude and other coding assistants may assist with programming; this does not replace review and testing.

Git and Git LFS were set up during early development. The local Unreal project was created in a `Wasteland/` subdirectory of the repository. The baseline source-control plan excludes generated folders such as `Binaries`, `Intermediate`, `Saved` and `DerivedDataCache`, and uses LFS for large binary assets (textures, audio, models and Unreal assets as appropriate). These project configuration files have not been verified on GitHub. Earlier launch attempts encountered shader compiler/cache corruption; confirming a clean launch remains a prerequisite for development.

### Existing task workflow (3 December discussion)

The team's Trello board uses To Do, Doing, Ready For Testing, Testing In Progress and Done. Prior planning included a game brief, Unreal project and folder setup, movement/camera, interaction prototype and a playable slice, with a basic scene as an initial development task. Current Trello status has not been checked in this document update.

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
9. Whether player-created factions, a nemesis system, and the prodigal-son narrative arc are in scope for the initial release.
10. How the caravan's distinct quest routes, experience/renown rewards and settlement rebuilding differ.
11. How switchable cameras and character customization interact with combat and performance.

## 9. Maintaining this document

Update this file as the team makes decisions. Mark speculative ideas as proposed, keep unresolved questions explicit, and do not confuse design intentions with implemented features. Larger systems can gain separate technical design documents once the core direction is approved.

## 10. Discussion archive and change history

| Date | Consolidated topics |
| --- | --- |
| 3 December 2026 | Unreal and Git/LFS setup, Trello stages, basic scene, movement/camera, interaction and playable slice. |
| 8–9 December 2026 | Switchable camera, placeholder character, planned controller mechanics, customization and later advanced combat; AI-assisted development workflow discussed. |
| 17 December 2026 | Miracle child origin, farm tutorial and destruction, solitary survival opening, optional caravan and robot, branching quests, repair/medical skills, companion permadeath, religions, player-created routes and possible nemesis/father arc. |
| 26 December 2026 | Oval/circular map and nuclear corridor, climate variation, Paradise's location and inequality, gritty scenery, exact mouse-controlled melee arcs, multi-contact damage, armor and strength scaling, NPC injury responses and gore. |

- **0.1 — 26 December:** Initial design document and provisional production milestones.
- **0.2 — 26 December:** Reconciled accessible earlier conversations; recovered missing story, branching quest and controller details; added a chronological archive, setup status and explicitly undecided concepts.

This archive should be extended session by session. If an older or shared conversation becomes available, review it for missing ideas, append date-attributed notes and reconcile changes in the relevant design section. Do not interpret unavailable conversation history as evidence that no further ideas exist.
