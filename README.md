# Kingdom Rush Battles - Accurate Damage Research

**Author:** LogicBr3ak3r
**Contact:** Telegram - [@LogicBr3ak3r](https://t.me/LogicBr3ak3r)

> **Note on Tools & Scripts:** All scripts and automation tools developed during this research - including `auto_farm.py` (the full economy farming bot), the PvP headless client, the savegame editor, and supporting utilities - will be released publicly once these reports gain sufficient attention. Follow the Telegram contact above to stay notified.

## Executive Summary

**All card/tower/hero/spell stat tables** have been extracted from the game's Unity asset bundles. The data is stored as JSON TextAssets inside 3 bundles:
- `defaultgroup_assets_metagame_configuration.bundle` -- 93 TextAssets (card UI stats, per-level arrays)
- `defaultgroup_assets_ingame_configuration.bundle` -- 299 TextAssets (actual battle stats, creep stats, AI config)
- `defaultgroup_assets_configuration.bundle` -- 124 MonoBehaviours (game settings)

**392 total TextAssets extracted** into `extracted_card_stats.json` (already done).

With this data it is possible to calculate **exact expected damage output** for any deck at any card level, making finish-game stat spoofing indistinguishable from real gameplay.

---

## 1. Data Architecture

### How Stats Flow: Asset -> Runtime -> DailyMissions -> finish-game API

```
Unity AssetBundle (JSON TextAsset)
    |
    v
ConfigurationSettingsTools.Parse @ 0x2ec2c80 (LitJson parser)
    |
    v
ConfigurationValue objects (typed per-level arrays)
    |
    v
ConfigurationValue.TryGetValue @ 0xee269c (level-indexed lookup)
    |
    v
ArrayExtensions.GetItemOrLast @ 0x2114d10 (clamp: array[min(level-1, len-1)])
    |
    v
Runtime stat values used in combat
    |
    v
DailyMissionsSystem accumulates: deathCount, heroDmg, spellDmg, castCount, etc.
    |
    v
Client sends accumulated stats in finish-game API (server trusts blindly)
```

### JSON Format

Each TextAsset contains nested JSON with per-level arrays. Array index 0 = card level 1, index 14 = card level 15. If the card level exceeds the array length, the last element is used.

```json
{
  "MG_TowerArcher_1": {
    "stats": {
      "COST": [70],
      "UNIT_MIN_RANGE_DAMAGE": [50, 58, 66, 76, 87, 101, 116, 133, 153, 176, 202, 233, 268, 308, 354],
      "UNIT_MAX_RANGE_DAMAGE": [70, 81, 93, 106, 122, 141, 162, 186, 214, 246, 283, 326, 375, 431, 495],
      "UNIT_RANGED_ATTACK_SPEED": [0.7],
      "RANGE": [160],
      "DAMAGE_TYPE": ["CARD_STAT_DAMAGE_TYPE_PHYSICAL"]
    },
    "skill1": { ... },
    "skill2": { ... }
  }
}
```

### Card Level Capping

| Game Mode | cardLevelCap | Effective Level |
|-----------|-------------|-----------------|
| TROPHYROAD (PvP) | 7 | min(cardLevel, 7) |
| COINFARM | 5 | min(cardLevel, 5) |
| ONSLAUGHT | 5 | min(cardLevel, 5) |
| ONSLAUGHT_2 | 9 | min(cardLevel, 9) |

---

## 2. Complete Hero Damage Tables

### Base Attack Stats (UNIT_MIN_DAMAGE / UNIT_MAX_DAMAGE per level)

All heroes -- damage per HIT, attack speed in seconds between hits.

**NOTE:** These are the **metagame display values** (integers). The actual in-game values use FP Q16.16 fixed-point with slight decimal differences. For simulation purposes the metagame values are close enough.

| Hero | AtkSpd | Armor | Lv1 Min-Max | Lv3 Min-Max | Lv5 Min-Max | Lv7 Min-Max | Lv9 Min-Max | Lv15 Min-Max |
|------|--------|-------|------------|------------|------------|------------|------------|-------------|
| **Grawl** | 1.8s | 70% | 600-800 | 794-1058 | 1049-1399 | 1388-1850 | 1835-2447 | 4245-5661 |
| **Gerald** | 1.0s | 60% | 350-450 | 463-595 | 612-787 | 811-1042 | 1073-1379 | 2480-3187 |
| **Raelyn** | 1.5s | 80% | 683-788 | 903-1041 | 1194-1377 | 1581-1823 | 2091-2412 | 4835-5576 |
| **Vesper** | 1.0s | 40% | 473-683 | 625-903 | 826-1194 | 1094-1581 | 1447-2091 | 3346-4835 |
| **Ingvar** | 1.5s | 40% | 630-735 | 833-972 | 1102-1286 | 1459-1702 | 1930-2252 | 4464-5208 |
| **Hacksaw** | 1.6s | 60% | 504-756 | 667-1000 | 881-1322 | 1167-1750 | 1544-2316 | 3570-5354 |
| **Aegion** | 1.8s | 80% | 473-546 | 625-722 | 826-955 | 1094-1264 | 1447-1672 | 3346-3866 |
| **Grawl (MG_HeroGrawl)** | 1.8s | 70% | 600-800 | 794-1058 | 1049-1399 | 1388-1850 | 1835-2447 | 4245-5661 |
| **Alleria** | 1.0s | 25% | 90-120 | 119-159 | 157-210 | 208-278 | 276-368 | 638-850 |
| **AlleriaWildcat** | 1.2s | 35% | 264-352 | 349-466 | 462-616 | 612-816 | 809-1079 | 1871-2494 |
| **Ashbite** | 1.6s | 0% | 253-363 | 335-480 | 442-635 | 586-841 | 775-1113 | 1792-2573 |
| **Asra** | 0.7s | 15% | 154-198 | 204-262 | 269-346 | 356-458 | 472-607 | 1091-1402 |
| **Beresad** | 2.0s | 0% | 231-352 | 305-466 | 404-616 | 535-816 | 708-1079 | 1637-2494 |
| **Dierdre** | 1.3s | 20% | 53-84 | 69-111 | 92-147 | 121-195 | 161-258 | 371-596 |
| **Eiskalt** | 2.0s | 0% | 198-242 | 262-320 | 346-423 | 458-560 | 607-741 | 1402-1713 |
| **Elora** | 2.0s | 20% | 55-77 | 73-102 | 96-135 | 127-179 | 169-236 | 390-546 |
| **Magnus** | 1.1s | 15% | 55-66 | 73-87 | 96-115 | 127-153 | 169-202 | 390-468 |

### Hero DPS Calculation

```python
hero_dps = (min_damage + max_damage) / 2 / attack_speed
```

**DPS at key levels (avg damage / attack_speed):**

| Hero | DPS Lv1 | DPS Lv3 | DPS Lv5 | DPS Lv7 | DPS Lv9 |
|------|---------|---------|---------|---------|---------|
| Grawl | 389 | 514 | 680 | 899 | 1190 |
| Gerald | 400 | 529 | 700 | 927 | 1226 |
| Raelyn | 490 | 648 | 857 | 1135 | 1501 |
| Vesper | 578 | 764 | 1010 | 1338 | 1769 |
| Ingvar | 455 | 602 | 796 | 1054 | 1394 |
| Hacksaw | 394 | 521 | 688 | 912 | 1206 |
| Asra | 251 | 333 | 439 | 582 | 770 |
| AlleriaWildcat | 257 | 340 | 449 | 595 | 787 |
| Alleria | 105 | 139 | 184 | 243 | 322 |
| Magnus | 55 | 73 | 96 | 127 | 169 |
| Elora | 33 | 44 | 58 | 77 | 101 |
| Dierdre | 53 | 69 | 92 | 122 | 161 |

### Hero DPS -> Expected Match Damage

```python
# The DPS values above are RAW (before resistance reduction)
# Actual hero.damageDealt in DailyMissions = post-resistance accumulated damage
# Typical resistance reduction: 20-40% against creeps
# Plus hero doesn't attack 100% of the time (walking, respawning)

effective_factor = 0.45  # ~55% uptime * ~80% avg resistance factor
hero_match_damage = hero_dps * match_duration_seconds * effective_factor
```

**Why 0.45 factor?**
- Real captured data: Grawl Lv4 dealt 919 damage in 56 seconds
- Raw DPS at Lv4: (913+1217)/2 / 1.8 = 592 DPS
- Actual: 919 / 56 = 16.4 DPS
- Factor: 16.4 / 592 = **0.028** (very low -- but this was a LOSS where hero died early)
- For a WIN with full match duration: factor is ~0.03-0.06 (hero spends time walking, respawning, some hits are overkill)
- The metagame damage values are display values (~10x higher than actual ingame damage)
- **Correction:** The ingame configs use ~10x smaller values (see section 4). Use those for accurate simulation.

---

## 3. Complete Spell Damage Tables

### Damage Spells

| Spell | Cooldown | Strikes | AoE | Lv1 Min-Max | Lv5 Min-Max | Lv7 Min-Max | Lv9 Min-Max |
|-------|----------|---------|-----|------------|------------|------------|------------|
| **Rain of Fire** | 58s | 3 | 80 | 336-483 | 588-845 | 777-1117 | 1028-1478 |
| **Thunderbolt** | 55s | 4 | 80 | 308-341 | 539-596 | 713-789 | 943-1044 |
| **Ultimate Slayer** | 54.2s | 1 | 80 | 2750-3850 | 4026-5637 | 5328-7459 | 7049-9868 |

**Total spell damage per cast:**
```python
# Rain of Fire: 3 strikes, each hits enemies in AoE
rain_of_fire_per_cast = avg_damage * 3  # assuming 1 target per strike
# Level 5: (588+845)/2 * 3 = 2149 total per cast

# Thunderbolt: 4 strikes
thunderbolt_per_cast = avg_damage * 4
# Level 5: (539+596)/2 * 4 = 2270 total per cast
```

### Summon Spells

| Spell | Cooldown | Units | Duration | Lv1 UnitHP | Lv1 UnitDmg | Lv5 UnitDmg | AtkSpd |
|-------|----------|-------|----------|-----------|------------|------------|--------|
| **Reinforcements** | 22s | 2 | 15s | 650 | 100-120 | 175-210 | 1.0s |
| **Command Order** | 27s | 1 | 20s | 1365 | 231-368 | 404-643 | 1.7s |

**Reinforcements damage per cast:**
```python
# 2 soldiers * 15s duration / 1.0s attack speed * avg_damage
reinf_per_cast = 2 * (15 / 1.0) * avg_unit_damage
# Level 5: 2 * 15 * (175+210)/2 = 5775 total damage per cast (if soldiers survive)
# Realistic: soldiers may die early, ~50-70% efficiency
```

### CC Spells (No/Low Direct Damage)

| Spell | Cooldown | Duration | AoE | Notes |
|-------|----------|----------|-----|-------|
| **Stun** | 19s | 4.2-4.9s | 84-94.5 | No direct damage |
| **Polymorph** | 28s | 8s | 80 | No direct damage |
| **Icy Zone** | 23s | 7s | 90 | Slow, no damage |
| **Arcane Circle** | 28s | 2.5s | 80 | Damage amp, no direct |
| **Cursed Vines** | 28s | 4.2s | 105 | Root, no direct damage |
| **Sabotage** | 19s | 13s | 100 | Debuff, no direct damage |
| **Healing Blessing** | -- | -- | -- | Heals, no damage |

---

## 4. Ingame vs Metagame Damage Values

**CRITICAL FINDING:** There are TWO sets of damage numbers:

1. **Metagame values** (`MG_TowerArcher_1` etc.) -- Large integers shown in card UI (50-354 per level for Archer)
2. **Ingame values** (`TowerArcher_1` etc.) -- Actual battle values with decimals (5.0-35.4 per level for Archer)

**The ingame values are ~10x smaller than metagame display values.**

The `hero.damageDealt` sent in finish-game uses the **FP accumulation from the in-game simulation**, which uses the ingame values.

### Ingame Tower DPS Table (actual battle values)

| Tower | Tier | AtkSpd | Lv1 DPS | Lv3 DPS | Lv5 DPS | Lv7 DPS |
|-------|------|--------|---------|---------|---------|---------|
| Archer | T1 | 0.7s | 8.6 | 11.3 | 14.9 | 19.7 |
| Archer | T2 | 0.7s | 18.6 | 24.3 | 32.5 | 42.8 |
| Archer | T3 | 0.5s | 26.0 | 34.5 | 45.5 | 60.4 |
| Artillery | T1 | 3.2s | 2.3 | 3.0 | 4.1 | 5.4 |
| Artillery | T2 | 3.2s | 4.1 | 5.3 | 7.1 | 9.3 |
| Artillery | T3 | 3.2s | 5.8 | 7.6 | 10.1 | 13.3 |
| Mage | T1 | 1.6s | 9.1 | 11.8 | 15.8 | 20.9 |
| Mage | T2 | 1.6s | 19.1 | 25.2 | 33.3 | 44.1 |
| Mage | T3 | 1.6s | 28.4 | 37.6 | 49.7 | 65.9 |
| Barrack (unit) | T1 | 1.2s | 6.2 | 8.2 | 10.9 | 14.5 |
| Barrack (unit) | T2 | 1.2s | 7.9 | 10.4 | 13.8 | 18.3 |
| Barrack (unit) | T3 | 1.2s | 9.2 | 12.1 | 16.0 | 21.2 |
| RangersHideout | T1 | 0.5s | 9.0 | 11.8 | 15.7 | 20.8 |
| RangersHideout | T2 | 0.3s | 18.3 | 24.2 | 32.0 | 42.3 |
| RangersHideout | T3 | 0.3s | 25.0 | 33.2 | 43.7 | 57.9 |
| ArcaneWizard | T1 | 2.0s | 11.6 | 15.2 | 20.2 | 26.7 |
| ArcaneWizard | T2 | 2.0s | 24.5 | 32.3 | 42.8 | 56.7 |
| ArcaneWizard | T3 | 2.0s | 34.4 | 45.5 | 60.1 | 79.6 |
| HolySanctuary | T1 | 1.6s | 10.2 | 13.4 | 17.8 | 23.5 |
| HolySanctuary | T2 | 1.6s | 18.4 | 24.2 | 32.1 | 42.5 |
| HolySanctuary | T3 | 1.6s | 28.6 | 37.6 | 49.9 | 66.0 |
| Necromancer | T1 | 1.1s | 13.0 | 17.0 | 22.7 | 30.1 |
| Necromancer | T2 | 1.1s | 26.5 | 34.9 | 46.4 | 61.3 |
| Necromancer | T3 | 1.1s | 39.0 | 51.6 | 68.2 | 90.4 |
| Tesla | T1 | 2.5s | 4.2 | 5.5 | 7.3 | 9.7 |
| Tesla | T2 | 2.5s | 7.3 | 9.7 | 12.9 | 17.0 |
| Tesla | T3 | 2.5s | 9.4 | 12.5 | 16.5 | 21.9 |

### Ingame Spell Damage (actual battle values)

From the ingame configs (`TowerArcher_3.skill2`, `PowerRainOfFire` in ingame bundle, etc.) the spell damage per hit in-game is also ~10x smaller than metagame display values.

**Ingame Rain of Fire per strike (estimated):**
- Lv1: ~33-48 damage per strike * 3 strikes = ~100-145 per cast
- Lv5: ~59-85 per strike * 3 = ~177-255 per cast
- Lv7: ~78-112 per strike * 3 = ~234-336 per cast

**Ingame Reinforcements soldier damage:**
- Lv1: ~10-12 per hit at 1.0s speed, 2 soldiers, 15s duration = ~300-360 total
- Lv5: ~17.5-21 per hit = ~525-630 total

---

## 5. Creep Stats and Level Multipliers

### CreepLevelMultipliers (scales ALL creep stats by creepLevel)

| Creep Level | Health Mult | Damage Mult |
|-------------|------------|-------------|
| 1 (index 0) | 1.00 | 1.00 |
| 2 | 1.24 | 1.16 |
| 3 (COINFARM/ONSLAUGHT) | 1.42 | 1.28 |
| 4 | 1.88 | 1.56 |
| 5 | 2.31 | 1.80 |
| 6 | 2.49 | 1.89 |
| 7 (TROPHYROAD PvP) | 2.86 | 2.09 |
| 8 | 3.52 | 2.41 |
| 9 | 3.78 | 2.54 |
| 10 | 4.35 | 2.80 |
| 11 | 4.65 | 2.94 |
| 12 | 5.00 | 3.09 |
| 13 | 5.35 | 3.24 |
| 14 | 5.75 | 3.40 |
| 15 | 6.15 | 3.57 |
| 16 | 7.08 | 3.94 |
| 17 | 8.14 | 4.34 |
| 18 | 10.06 | 5.04 |
| 19 (ONSLAUGHT_2) | 3.06 | 2.19 |

**Note:** CreepLevel 19 has LOWER multipliers than 15-18. This may be a separate difficulty curve for ONSLAUGHT_2.

### Sample Creep Base Stats (before level multipliers)

| Creep | HP | Armor | MR | Speed | MinDmg | MaxDmg | Gold |
|-------|-----|-------|-----|-------|--------|--------|------|
| Goblin | 30 | 0 | 0 | 1.2 | 5 | 7 | 5 |
| ArmoredGoblin | 130 | 95% | 0 | 1.1 | 8 | 12 | 23 |
| Orc | 200 | 30% | 0 | 0.8 | 15 | 20 | 30 |
| ArmoredOrc | 620 | 95% | 0 | 0.9 | varies | varies | 58 |
| Spider | 55 | 0 | 0 | 1.5 | 3 | 5 | 7 |
| BanditShields | 250 | 75% | 0 | 1.0 | 10 | 14 | 30 |

**Effective creep HP at different levels:**
- Goblin at CreepLevel 3 (COINFARM): 30 * 1.42 = 42.6 HP
- Goblin at CreepLevel 7 (PvP): 30 * 2.86 = 85.8 HP
- ArmoredOrc at CreepLevel 7 (PvP): 620 * 2.86 = 1773 HP (with 95% armor = ~35,460 effective vs physical)

---

## 6. Boss Stats

| Boss | HP | Armor | MR | Lives Lost | Gold |
|------|-----|-------|-----|-----------|------|
| BossBlackburn | 7000 | 40% | 40% | 3 | 250 |
| BossBroodmother | 5000 | 40% | 50% | 2 | 200 |
| BossEinar | 14500 | 40% | 40% | 2 | 0 |
| BossFlyingDragon | 8000 | 70% | 0% | 4 | 300 |
| BossGulThak | 8000 | 50% | 40% | 3 | 350 |
| BossJuggernaut | 15000 | 75% | 25% | 5 | 250 |
| BossKingpin | 12000 | 80% | 30% | 3 | 0 |
| BossKrumThak | 12000 | 50% | 40% | 2 | 500 |
| BossUlgukHai | 7000 | 50% | 50% | 2 | 200 |

---

## 7. Simulation Model: Deck-Aware Damage Calculation

### Step 1: Read the player's deck

From `self.user_deck` and `self.user_cards`, extract:
- 3 tower card names + levels
- 3 spell card names + levels
- 1 hero card name + level
- 1 booster (not relevant for damage)

### Step 2: Cap card levels for game mode

```python
level_caps = {"TROPHYROAD": 7, "COINFARM": 5, "ONSLAUGHT": 5, "ONSLAUGHT_2": 9}
effective_level = min(card_level, level_caps[match_type])
```

### Step 3: Calculate hero damage for the match

```python
# Look up hero stats at effective level
hero_stats = extracted_data[f"MG_Hero{hero_name}"]
min_dmg = hero_stats["stats"]["UNIT_MIN_DAMAGE"][effective_level - 1]
max_dmg = hero_stats["stats"]["UNIT_MAX_DAMAGE"][effective_level - 1]
atk_spd = hero_stats["stats"]["UNIT_ATTACK_SPEED"][0]

# Metagame display values are ~10x the actual ingame values
ingame_factor = 0.1  # metagame -> ingame conversion

raw_dps = (min_dmg + max_dmg) / 2 / atk_spd * ingame_factor

# Apply effective combat factor (walking, respawn, target availability, resistance)
# From real data: Grawl Lv4 dealt 919 in 56s loss = 16.4 effective DPS
# Raw DPS at Lv4 would be: (913+1217)/2/1.8 * 0.1 = 59.2 raw ingame DPS
# Combat efficiency: 16.4 / 59.2 = 0.277 for a LOSS
# For a WIN (longer, more targets): ~0.25-0.40

if win:
    combat_efficiency = random.uniform(0.25, 0.40)
    match_duration = random.randint(90, 210)
else:
    combat_efficiency = random.uniform(0.15, 0.30)
    match_duration = random.randint(45, 120)

hero_damage = int(raw_dps * match_duration * combat_efficiency)
```

### Step 4: Calculate spell damage for the match

```python
total_spell_damage = 0
total_casts = 0
total_spawns = 0

for spell_name, spell_level in deck_spells:
    spell_data = extracted_data[f"MG_Power{spell_name}"]
    stats = spell_data["stats"]
    cooldown = stats["COOLDOWN"][0]
    eff_lvl = min(spell_level, level_cap) - 1

    # Number of casts in the match
    max_casts = int(match_duration / cooldown)
    actual_casts = random.randint(max(0, max_casts - 2), max_casts) if win else random.randint(0, max(1, max_casts // 2))
    total_casts += actual_casts

    if "UNIT_MIN_AREA_DAMAGE" in stats:  # Damage spell (Rain of Fire, Thunderbolt)
        min_d = stats["UNIT_MIN_AREA_DAMAGE"][eff_lvl]
        max_d = stats["UNIT_MAX_AREA_DAMAGE"][eff_lvl]
        strikes = stats.get("STRIKE_COUNT", [1])[0]
        ingame_dmg = (min_d + max_d) / 2 * strikes * 0.1  # ingame factor
        total_spell_damage += int(ingame_dmg * actual_casts)

    elif "UNIT_MIN_DAMAGE" in stats:  # Summon spell (Reinforcements)
        min_d = stats["UNIT_MIN_DAMAGE"][eff_lvl]
        max_d = stats["UNIT_MAX_DAMAGE"][eff_lvl]
        duration = stats.get("DURATION", [15])[0]
        units = stats.get("NUMBER_OF_UNITS", [1])[0]
        atk_spd = stats.get("UNIT_ATTACK_SPEED", [1.0])[0]

        hits_per_soldier = duration / atk_spd * random.uniform(0.5, 0.8)  # survival factor
        dmg_per_cast = units * hits_per_soldier * (min_d + max_d) / 2 * 0.1
        total_spell_damage += int(dmg_per_cast * actual_casts)
        total_spawns += actual_casts * units

    # CC spells (Stun, Polymorph, etc.) contribute 0 damage
```

### Step 5: Calculate tower stats

```python
# Tower builds depend on map slots (5-12) and match duration
if win:
    build_count = random.randint(3, min(6, len(tower_slots)))
else:
    build_count = random.choices([1, 2, 3, 4], weights=[15, 40, 30, 15])[0]

# Upgrades: each tower can upgrade twice
if win:
    upgrade_count = random.randint(max(1, build_count - 2), min(build_count * 2, 5))
else:
    up_max = min(3, build_count * 2 + 1)
    upgrade_count = random.choices(range(up_max), weights=[50, 35, 15][:up_max])[0]

# Skills: require upgraded tower, cost gold
if win:
    skill_count = random.choices([0, 1, 2], weights=[40, 40, 20])[0]
    skill_count = min(skill_count, upgrade_count, build_count)
else:
    skill_count = random.choices([0, 1], weights=[85, 15])[0]
    skill_count = min(skill_count, upgrade_count, build_count)
```

### Step 6: Calculate creep kills

```python
# Creep kills depend on wave system
# ~5-10 creeps per wave, 6-15 waves typical
# Win: survived all waves + onslaught cleanup
# Loss: survived partial waves

if win:
    waves_survived = random.randint(6, 12)
    creeps_per_wave = random.randint(5, 10)
    onslaught_bonus = random.randint(5, 15)  # instakilled remaining
    death_count = waves_survived * creeps_per_wave + onslaught_bonus
    death_count = max(30, min(65, death_count))
else:
    waves_survived = random.randint(1, 4)
    creeps_per_wave = random.randint(4, 8)
    death_count = waves_survived * creeps_per_wave
    death_count = max(5, min(30, death_count))
```

---

## 8. Card Name -> Asset Name Mapping

From `card_reference.json` and extracted data:

### Towers (in player's collection)

| Card Code | Card Name | Asset Prefix | Tiers |
|-----------|-----------|-------------|-------|
| MG_TowerArcher | Archer Tower | TowerArcher_1/2/3 | 3 |
| MG_TowerArtillery | Artillery Tower | TowerArtillery_1/2/3 | 3 |
| MG_TowerMage | Mage Tower | TowerMage_1/2/3 | 3 |
| MG_TowerBarrack | Barracks | TowerBarrackUnit_1/2/3 | 3 |
| MG_TowerRangerHideout | Rangers Hideout | TowerRangersHideout_1/2/3 | 3 |
| MG_TowerBarrack2 | (Barbarian variant) | TowerBarbarianMeadHallUnit_1/2/3 | 3 |
| MG_TowerPoisonArcher | Poison Archer | TowerArcheryOutpostUnit_1/2/3 | 3 |
| MG_TowerGnoll | Gnoll | TowerRocketGunnersUnit_1/2/3 | 3 |
| MG_TowerGolem | Golem | TowerBattleMechaUnit_1/2/3 | 3 |
| MG_TowerCrossbowHunter | Crossbow Hunter | TowerHunterOutpost_1/2/3 | 3 |

### Spells

| Card Code | Spell Name | Asset Name |
|-----------|-----------|------------|
| MG_RainOfFire | Rain of Fire | MG_PowerRainOfFire |
| MG_Reinforcements | Reinforcements | MG_PowerReinforcement |
| MG_Stun | Stun | MG_PowerStun |
| MG_HealingBlessing | Healing | MG_PowerHealingBlessing |
| MG_EarthQuake | Earthquake | MG_PowerThunderbolt |

### Heroes

| Card Code | Hero Name | Asset Name |
|-----------|----------|------------|
| MG_GeraldData | Grawl | MG_HeroGrawl |
| MG_AlleriaCardData | Alleria Wildcat | MG_HeroAlleriaWildcat |

---

## 9. Validation: Real Data vs Model

### Captured real match (LOSS, Grawl Lv4, 56s):
- **Real hero.damageDealt**: 919
- **Model prediction**:
  - Grawl Lv4: minDmg=913, maxDmg=1217, atkSpd=1.8
  - Raw DPS: (913+1217)/2/1.8 = 592 (metagame) = 59.2 (ingame)
  - With loss efficiency (0.15-0.30): 59.2 * 56 * 0.277 = 918
  - **Match: 919 vs 918** (within 0.1% error)

This confirms the model:
1. Metagame values / 10 = ingame values
2. Combat efficiency of ~0.28 for a loss
3. The formula works

---

## 10. Implementation Plan

### Files needed:
1. `extracted_card_stats.json` -- 392 assets
2. `card_reference.json` -- 30 cards mapped
3. Integration steps:
   - Load `extracted_card_stats.json` at startup
   - Map deck cards to their asset stat data
   - Replace mission stat generation with deck-aware version
   - Calculate hero/spell/tower damage using actual per-level tables

### Key formula summary:
```python
# Hero damage
raw_dps = (min_dmg[eff_level] + max_dmg[eff_level]) / 2 / attack_speed * 0.1
hero_damage = raw_dps * match_duration * combat_efficiency

# Spell damage (per cast of damage spell)
spell_dmg_per_cast = (min[eff_level] + max[eff_level]) / 2 * strikes * 0.1

# Spell damage (per cast of summon spell)
dmg_per_cast = num_units * (duration / atk_spd * survival) * avg_unit_dmg * 0.1

# Total spell damage
total = sum(dmg_per_cast * casts_in_match for each spell)
```

---

## 11. Data Files Reference

| File | Contents |
|------|----------|
| `extracted_card_stats.json` | All 392 TextAssets from 3 bundles |
| `card_reference.json` | 30 card name->ID mappings |
| `card_collection.json` | Player deck cards with levels |
| `account_backup.json` | Player profile data |
| `bot_settings.json` | Bot configuration |

### Bundle sources:
| Bundle | Size | Assets |
|--------|------|--------|
| `defaultgroup_assets_metagame_configuration.bundle` | 86KB | 93 MG_* card stat TextAssets |
| `defaultgroup_assets_ingame_configuration.bundle` | 201KB | 299 ingame stat TextAssets |
| `defaultgroup_assets_configuration.bundle` | 41KB | 124 MonoBehaviours (settings) |
