# GK_EC Mod Effects Reference

Quick reference for all gameplay effects in the ryn_misc / GK_EC mod. Keep this up to date when modifiers change.

## Ethics

Ethic categories: `col` (Authoritarian/Egalitarian), `ind` (Individualist/Collectivist), `str` (vanilla Militarist/Pacifist).

### Authoritarian (`00_ethics.txt` — vanilla overwrite)

Changed vs vanilla: removed Worker Bonus Workforce and Leader Lifespan, added Enforcer Jobs Bonus Workforce.

| Ethic | Modifiers |
|---|---|
| **Absolute Authoritarian** | Influence +1.5, Enforcer Jobs Bonus Workforce +30%, Slave Bonus Workforce +15%, allows Crushing living standard |
| **Fanatic Authoritarian** | Influence +1, Enforcer Jobs Bonus Workforce +20%, Slave Bonus Workforce +10% |
| **Authoritarian** | Influence +0.5, Enforcer Jobs Bonus Workforce +10%, Slave Bonus Workforce +5% |

### Egalitarian (`00_ethics.txt` — vanilla overwrite)

Unchanged from vanilla.

| Ethic | Modifiers |
|---|---|
| **Fanatic Egalitarian** | Faction Output +30%, Specialist Bonus Workforce +10% |
| **Egalitarian** | Faction Output +15%, Specialist Bonus Workforce +5% |

### Individualist (`gk_ec_ethics.txt` — new axis)

| Ethic | Modifiers |
|---|---|
| **Absolute Individualist** | Ruler Bonus Workforce +30%, Trade Fee -15%, +1 Trade per 100 Civilians |
| **Fanatic Individualist** | Ruler Bonus Workforce +20%, Trade Fee -10% |
| **Individualist** | Ruler Bonus Workforce +10%, Trade Fee -5% |

The Absolute tier is defined but not playable, and nothing grants it yet.

- Allows Stratified Economy (living standard override)
- Opinion: Collectivist empires -10 (regular/regular), -20 (one side fanatic), -40 (both fanatic); fellow Individualist empires +10, or +25 when both are fanatic
- **Faction** (`gk_ec_individualist`): Wants free trade, mercantile stance, commercial pacts, private enterprise, civilian economy. Opposes welfare, cooperativism, shared burden.
- Promoted/Suppressed: attraction +100% / -75%

### Collectivist (`gk_ec_ethics.txt` — new axis)

| Ethic | Modifiers |
|---|---|
| **Absolute Collectivist** | Amenities Usage -15%, Housing Usage -15%, Worker Bonus Workforce +30%, Civilian Bonus Workforce +15% |
| **Fanatic Collectivist** | Amenities Usage -10%, Housing Usage -10%, Worker Bonus Workforce +20% |
| **Collectivist** | Amenities Usage -5%, Housing Usage -5%, Worker Bonus Workforce +10% |

The Absolute tier is defined but not playable, and nothing grants it yet.

- Allows Utopian Abundance (living standard override)
- Opinion: Individualist empires -10 (regular/regular), -20 (one side fanatic), -40 (both fanatic); fellow Collectivist empires +10, or +25 when both are fanatic
- **Faction** (`gk_ec_collectivist`): Wants social welfare, worker ownership, cooperative stance, nutritional plenitude. Opposes stratification, private monopolies, mercantilism, trade leagues.
- Promoted/Suppressed: attraction +100% / -75%

## Civics

### Centralized State / Centralized Synapse / Core Processing Hub / Corporate Monolith

Available to: All authority types (separate variants).

**Capital planet** (via inline script on all capital buildings):
- +20 Stability, +100% Governing Ethics Attraction
- Ruler jobs scaling with capital tier: `floor(2^(tier-1)) × BASE` — 100/200/400 at tier 1/2/3 (BASE=100)
  - Standard: Politicians (BASE=100), Worker Coop: Bureaucrats (BASE=150), Gestalt: Coordinators (BASE=150)
  - Standard/Worker Coop also add councilor-scaled jobs (see below)

**Non-capital planets**:
- -5 Stability, -25% Governing Ethics Attraction

**Councilor** (Capital Prefect / Head of Headquarters):
- +25 ruler jobs per level on capital (doubled to +50/level if councilor governs capital)

### Penal Colonies / Correctional Profit Centers

Available to: Standard empires & Megacorps.

**Effects**:
- Start with Penal Colonies technology
- Standard: +1 Enforcer Unity output
- Megacorp: +1 Enforcer Trade Value output

**Councilor** (High Warden / Rehabilitation Director):
- -5% Crime

### Leisure Society / Hospitality Conglomerate

Available to: Standard empires & Megacorps.

**Effects**:
- Start with Resort Colonies technology
- Standard: +1 Entertainer Unity output
- Megacorp: +1 Entertainer Trade Value output

**Councilor** (Minister of Leisure / Chief Experience Officer):
- Standard: +2.5% Amenities
- Megacorp: +2.5% Amenities

### Pathfinders / Prospecting Venture / Questing Tendrils / Exploration Matrix

Available to: All authority types.

**Effects**:
- +25% Survey Speed
- +20% Anomaly Chance
- +25% Anomaly Research Speed
- -15% Starbase Influence Cost

**Councilor** (Chief Surveyor / Prospecting Director):
- +2% Anomaly Chance per level

### Surveillance State / Data Brokerage / Omniscient Network

Available to: Standard empires, Megacorps & Hive Minds (no machine variant).

**Effects**:
- +1 Intel Decryption, +25% Spy Network Growth, -25 Trust Cap
- Standard/Hive: +5 Stability
- Megacorp: +1 Envoy

**Councilor** (Intelligence Director / Data Analytics Officer):
- +0.2 Ship Cloaking Strength per level

### Paternalism / Nurturing Overmind / Caretaker Protocol

Available to: Standard empires (Authoritarian required), Hive Minds, Machine Intelligences.

**Effects**:
- +10 Stability, -10% Leader XP Gain
- Standard: +5% Happiness, -25% Ethics Shift Speed. Forces Social Welfare living standard.
- Hive/Machine: -10% Deviancy

**Councilor** (Minister of Social Harmony):
- +2% Governing Ethics Attraction per level

### Industrial Democracy

Available to: Megacorps only.

**Effects**:
- +50% Worker Political Power, +5% Worker Happiness, +5 Stability, -15% Ethics Shift Speed
- Forces Social Welfare living standard

**Councilor** (Labor Relations Director):
- +0.10 Trade Value from Workers per level

### Social Democracy

Available to: Standard empires (Democratic authority required).

**Effects**:
- -10% Housing Usage, +5% Pop Growth, +5 Stability, -15% Ethics Shift Speed
- Forces Social Welfare living standard

**Councilor** (Minister of Public Welfare):
- -1% Housing Usage per level

### Architects of Destruction

Available to: All authority types. Requires Militarist (standard/megacorp).

**Effects**:
- +10% Explosive (missile/torpedo) Weapon Damage, +33% Orbital Bombardment Damage, +25% Army Collateral Damage
- Unlocks tech_missiles_2 as a research option from the start of the game

**Councilor** (Master of Ordnance / Munitions Director):
- Soldiers produce +0.10 Engineering per level
- Soldiers cost +0.05 Alloys upkeep per level

### Austere Society / Lean Enterprise / Hive Ascetic (OW) / Low-Power Mode

Available to: All authority types. Hive variant overwrites vanilla Hive Ascetic.

**Effects**:
- -15% Amenities Usage, -5% All Job Output
- Standard/Megacorp: -10% Consumer Goods Upkeep
- Hive: +5% Habitability (replaces vanilla Hive Ascetic)
- Machine: -10% Robotics Upkeep

**Councilor** (Minister of Austerity / Efficiency Auditor):
- -2% Building Upkeep per level

### Shadow Board

Available to: Megacorp empires (Corporate authority). Megacorp counterpart to vanilla Shadow Council, which stays Standard-only.

**Effects**:
- -75% Election Cost, +5 Election Term Variance
- +1 Councilor Skill, +1 Intel Decryption, +10% Spy Network Growth
- +60 Instrument of Desire Attunement

**Councilor** (Silent Partner):
- -4% Ruler Upkeep

### Constitutional Monarchy

Available to: Standard empires (Democratic authority required). Cannot be removed.

**Effects**:
- +1 Official Cap, +1 Envoy
- Spawns a **Constitutional Monarch** leader (official, cannot sit on council) on game start
- Monarch trait (diplomatic figurehead):
  - Galactic Community: +25% Diplomatic Weight
  - Federation: +0.50 Federation XP, -10% Join Malus, -25% Cohesion Ethics Penalty
- On monarch death, a new monarch is crowned (coronation event)

**Councilor** (Royal Chancellor):
- +0.2 Influence per level

### Parliamentary Monarchy

Available to: Standard empires (Imperial or Dictatorial authority required).

**Effects**:
- +25% Faction Output, +50% Specialist Political Power, +5% Unity

**Councilor** (Speaker of Parliament):
- +2% Faction Output per level

### Algocracy

Available to: Standard empires (Dictatorial authority required). Cannot be removed. Non-machine species only.

**Effects**:
- Replaces ruler with an immortal AI leader with the **Central AI** destiny trait
- +5% Politician output per leader level (trait)
- +10 Energy upkeep per leader level (trait)
- +100% Politician Automated Workforce

**Councilor** (System Administrator):
- -1.5% Automated Jobs Upkeep per level

### Stratocracy

Available to: Standard empires (Militarist or Fanatic Militarist required). Non-gestalt only.

**Effects**:
- +2 Commander capacity, -1 Official capacity
- Commanders count as preferred governors (no Specialist output penalty when governing)
- Politician jobs become **Stratocrats**, with combo swaps for Noble (Warlord), High Priest (Templar), Science Director (War Scientist), Merchant (Quartermaster), and Fire Oracle (Flame Marshal)
- Stratocrats upkeep 1.5 Alloys instead of 3 Consumer Goods, and produce 4 Unity instead of 5
- Stratocrats count as Soldiers: they inherit the full soldier modifier set (stability, defense armies, naval capacity from Ground Defense Planning, Bellicose councilor scaling, and the soldier specialization bonuses) and receive soldier produces/upkeep modifiers
- +2 Naval Capacity per Stratocrat on top of the inherited soldier naval capacity

The **Military Academy** also converts Politicians to Stratocrats, so any non-gestalt empire can access the job without the civic. The building is empire-limited to one, mirroring how the Research Institute grants Head Researchers outside Technocracy.

Everything the job does hangs off the **Stratocrat** concept, so the civic tooltip and the Military Academy tooltip both link the same text and neither has to restate it.

**Councilor** (Supreme Commandant, Commander only):
- -2% Soldier upkeep per level, which also covers Stratocrats through their soldier inheritance

### Augmentation Bazaars (`03_corporate_civics.txt` — vanilla overwrite)

Available to: Megacorps unconditionally, plus standard empires with Individualist or Fanatic Individualist. Non-gestalt, non-machine only. Cannot be combined with Merchant Guilds.

Vanilla restricts this civic to Corporate authority. It is now open to Individualist regular empires, who get the identical civic rather than a copy of it, so every effect that checks for Augmentation Bazaars keeps working: the eight Cyborg traits, the Augmentation Bazaar building, the free Cybernetic ascension, the cyberization situation bonuses, and the block on all other ascension paths.

**Effects** (unchanged from vanilla):
- +4 Trade from Augmentors
- Unlocks the Cyborg traits at empire creation
- Grants the Augmentation Bazaar building, one per planet
- Grants Cybernetic ascension for free, and blocks the Genetic, Psionic, and Synthetic paths
- Politician jobs become **Augmentation Merchants**, producing 6 Trade and 1.5 less Unity

A non-corporate empire has no branch offices, so the Offworld Implant Hub holding is the one part of the civic it cannot use. Its tooltip is swapped to say so.

### Vanilla Civic Overrides

#### Galvanic Symbiosis (`galvanic_symbiosis_OW.txt`)

Available to: any species (vanilla locks to Infernal species_class). Requires the Infernals Species Pack DLC.

**Changed vs vanilla**: removed `species_class = { value = INF }` from the `possible` block on the standard, hive, and corporate variants. All other gates (DLC, origin/civic exclusions, authority/ethic potential, random_weight) are preserved.

**Variants covered**:
- `civic_galvanic_symbiosis` (standard)
- `civic_hive_galvanic_symbiosis` (hive mind)
- `civic_corporate_galvanic_symbiosis` (corporate)

`civic_machine_galvanic_symbiosis` is unchanged because vanilla never gated it on species_class.

**Localisation** (`localisation/replace/`): `civic_galvanic_symbiosis_desc` is overridden to drop the "WARNING: Blocks access to Synthetic Ascension" line, since gk_ec removes `is_galvanic_empire = no` from `ap_synthetic_evolution`. The corporate and hive descriptions inherit the same key, so all three variants are covered.

#### Scorched Earth (`scorched_earth_OW.txt`)

Available to: any empire whose homeworld is Volcanic, or any Infernal species. Requires the Infernals Species Pack DLC.

**Changed vs vanilla**: `species_class = { value = INF }` becomes an `OR` of that plus `preferred_planet_class = { value = pc_volcanic }`. The civic itself carries `added_planet_types = { pc_volcanic }`, so selecting it puts Volcanic in the homeworld picker and a non-Infernal empire can then satisfy the requirement.

`civic_hive_scorched_earth` also gains the four climate/planet-type lines the standard variant already had. Without them the hive variant could never offer a Volcanic homeworld, leaving the new requirement unsatisfiable.

**Variants covered**: `civic_scorched_earth`, `civic_hive_scorched_earth`. There is no corporate or machine variant in vanilla.

#### Idyllic Bloom (`idyllic_bloom_OW.txt`)

Available to: any species (vanilla locks to Fungoid or Plantoid). Requires the Plantoids Species Pack DLC.

**Changed vs vanilla**: removed the `species_class` FUN/PLANT block from the `possible` block on both variants. Nothing downstream needed changing, because `is_idyllic_bloom_empire` already admits non-plantoids through `civic_life_seeded`, whose origin has no species-class gate. The Gaiaseeders buildings, the Composer of Strands attunement, the councilor, and the storm resolutions all key on that trigger.

**Variants covered**: `civic_idyllic_bloom`, `civic_hive_idyllic_bloom` (including its `civic_wilderness_idyllic_bloom` swap type).

These three files are full copies of vanilla civic definitions, since `common/` merges per top-level key and a `possible` block cannot be patched in isolation. Re-diff them against `common/governments/civics/` after a Stellaris patch.

### Raiding Civics

See `gk_raiding/docs/EFFECTS.md` — implemented in the GK Raiding mod.

## System Initializers

- `gk_ec_habitat_system_initializers.txt` — Custom habitat system starts
- `gk_ec_lunar_colony_initializers.txt` — Lunar colony origin systems
- `gk_ec_titanic_system_intializers.txt` — Titanic life system variants
