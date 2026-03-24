# ECS Architecture for 2D RPG Server (C#)

Server-side ECS using [Arch](https://github.com/genaray/Arch) with a template-based type system and data-driven design.

**Why Arch:** Pure managed C#, archetype-based (fast iteration), source-generated queries (zero-allocation), no native dependencies. Entity templates and prototype inheritance are handled at the application level via a `TemplateRegistry` rather than baked into the ECS.

---

## Four Data Layers

```
Reference Data (JSON, declarative — says "what")
       ↓ read by
Scripts (Lua, imperative — says "how")
       ↓ hook into
    Systems (C# engine logic)
       ↓ read/write
    Components (ECS entity state)
```

| Layer | What it stores | Format | Examples |
|-------|---------------|--------|----------|
| **Reference data** | Game rules, type definitions, class tables, affix pools, item bases | JSON | "Fire is strong against ice", "Short Sword base damage is 2-7" |
| **Scripts** | Gameplay logic, event-driven behavior | Lua (MoonSharp) | "When fire hits ice, double the damage", "Crystals bounce lasers" |
| **Entity templates** | Shared defaults for instances of a type | JSON (resolved by TemplateRegistry) | "All goblins have this sprite and base stats" |
| **ECS components** | Per-entity runtime state | C# structs | "This entity is a level 5 rogue with 34 HP", "This sword rolled 267% ED" |

Reference data says *what*. Scripts say *how*. Templates say *what an entity starts as*. Components say *what an entity is right now*.

Components never interpret game rules. C# systems and Lua scripts are the only code that reads reference data and decides what it means. Scripts are sandboxed — they hook into engine events and can read/modify event parameters, query ECS state, and look up reference data, but cannot access the filesystem or network.

---

## Entity Templates and Prototype Inheritance

Templates are data definitions that form inheritance chains. A `TemplateRegistry` resolves the chain at entity creation time and stamps concrete component values onto new entities.

### Defining a type hierarchy

```csharp
// Templates are data, not entities. Defined in JSON or code.
var creature = new EntityTemplate("Creature")
    .Set(new Health { Max = 100, Current = 100 })
    .Set(new Defense { Value = 10 });

var goblin = new EntityTemplate("Goblin")
    .Inherits(creature)
    .Set(new Attack { Value = 15 })
    .Set(new Defense { Value = 5 });        // overrides creature's Defense

var goblinChief = new EntityTemplate("GoblinChief")
    .Inherits(goblin)
    .Set(new Health { Max = 200, Current = 200 });  // overrides creature's Health

registry.Register(creature, goblin, goblinChief);
```

### Template resolution

When spawning an entity, the registry walks the inheritance chain and merges components (child wins):

```
Resolving "GoblinChief":
  Start with Creature:  { Health: 100/100, Defense: 10 }
  Merge Goblin:         { Attack: 15, Defense: 5 }         → Defense overridden
  Merge GoblinChief:    { Health: 200/200 }                 → Health overridden
  Result:               { Health: 200/200, Attack: 15, Defense: 5 }
```

### Component categories

Instead of ECS-level inheritance modes, templates categorize components by how they're used:

```csharp
// PER-INSTANCE: stamped onto the entity at creation. Each entity owns its own copy.
// Mutable during gameplay.
// Examples: Position, Health, AIState

// SHARED REFERENCE: not stamped onto entities. Entities look up shared data
// via their TemplateRef when needed. Saves memory for read-only data.
// Examples: Sprite sheet path, LootTable, Dialog, BaseStats

// EDITOR-ONLY: exists in the template definition only, never on runtime entities.
// Examples: EditorNotes, EditorMetadata
```

```csharp
// Every spawned entity gets a TemplateRef so systems can look up shared data
public struct TemplateRef { public string TemplateId; }

var entity = templateRegistry.Spawn(world, "GoblinChief");
// entity has: TemplateRef, Health, Attack, Defense, Position

// Shared data lookup (no component on entity — read from registry):
var sprite = templateRegistry.GetShared<Sprite>("GoblinChief");
```

### Spawning an entity

```csharp
public Entity Spawn(World world, string templateId)
{
    var resolved = Resolve(templateId); // walks inheritance chain, caches result

    // Create entity with all per-instance components
    var entity = world.Create(
        new TemplateRef { TemplateId = templateId },
        resolved.Get<Health>(),
        resolved.Get<Attack>(),
        resolved.Get<Defense>(),
        new Position { X = 0, Y = 0 }
    );

    return entity;
}
```

### Per-instance overrides for special entities

```csharp
// Most goblins use template defaults. A quest boss gets specific overrides:
var boss = templateRegistry.Spawn(world, "GoblinChief");
world.Set(boss, new Health { Max = 500, Current = 500 });  // override just HP
// Sprite, dialog, etc. still come from shared template data via TemplateRef
```

### When a template changes at runtime

Shared reference data is looked up by template ID, so all entities see changes immediately — no patching needed.

For per-instance components, diff against the old template to patch entities that haven't been individually modified:

```csharp
public void OnTemplateChanged(string templateId)
{
    var newDefaults = registry.Resolve(templateId);
    var oldDefaults = registry.GetPrevious(templateId);

    var query = new QueryDescription().WithAll<TemplateRef, Health>();
    world.Query(in query, (Entity entity, ref TemplateRef tmpl, ref Health health) =>
    {
        if (tmpl.TemplateId != templateId) return;
        var oldDefault = oldDefaults.Get<Health>();
        var newDefault = newDefaults.Get<Health>();

        // Only update fields still matching the OLD default
        if (health.Max == oldDefault.Max)
            health.Max = newDefault.Max;
    });
}
```

---

## Persistence: Sparse Overrides

Only store what differs from the resolved template:

```csharp
Dictionary<string, object> GetOverrides(World world, Entity entity)
{
    var overrides = new Dictionary<string, object>();
    var templateId = world.Get<TemplateRef>(entity).TemplateId;
    var defaults = registry.Resolve(templateId);

    // Only save components that differ from template defaults
    var health = world.Get<Health>(entity);
    if (!health.Equals(defaults.Get<Health>()))
        overrides["Health"] = health;

    var defense = world.Get<Defense>(entity);
    if (!defense.Equals(defaults.Get<Defense>()))
        overrides["Defense"] = defense;

    // Position is always per-instance, always saved
    overrides["Position"] = world.Get<Position>(entity);

    return overrides;
}
```

A goblin that nobody has touched stores as:
```json
{ "templateId": "goblin", "overrides": { "Position": { "x": 10, "y": 34 } } }
```

---

## Character Classes and Leveling Up

Class/level definitions are **reference data**, not templates. A character's classes are stored in a `ClassLevels` component; systems query reference data to determine what those classes/levels grant.

### Reference data (JSON)

```json
{
  "classes": {
    "rogue": {
      "hitDie": 8,
      "levels": {
        "1": {
          "skillsGained": ["sneak_attack", "expertise"],
          "proficienciesGained": ["light_armor", "simple_weapons", "thieves_tools"],
          "savingThrows": ["dex", "int"]
        },
        "2": {
          "skillsGained": ["cunning_action"]
        },
        "5": {
          "skillsGained": ["uncanny_dodge"],
          "replacements": [
            { "old": "sneak_attack", "new": "improved_sneak_attack" }
          ]
        }
      },
      "multiclassEntry": {
        "requires": { "dex": 13 },
        "proficienciesGained": ["light_armor", "thieves_tools"]
      }
    },
    "barbarian": {
      "hitDie": 12,
      "levels": {
        "1": {
          "skillsGained": ["rage", "unarmored_defense"],
          "proficienciesGained": ["light_armor", "medium_armor", "shields", "martial_weapons"],
          "savingThrows": ["str", "con"]
        }
      },
      "multiclassEntry": {
        "requires": { "str": 13 },
        "proficienciesGained": ["shields", "martial_weapons"]
      }
    }
  }
}
```

Note the distinction: `levels.1.proficienciesGained` is what you get starting as the class. `multiclassEntry.proficienciesGained` is the reduced set for multi-classing in (a game rule encoded in reference data).

### ClassTable: accumulating capabilities

```csharp
public class ClassTable
{
    private Dictionary<(string ClassId, int Level), LevelDefinition> _levels;

    // "What does a level-5 rogue have?" = accumulate levels 1 through 5
    public CharacterCapabilities GetCapabilities(string classId, int level)
    {
        var skills = new List<string>();
        var feats = new List<string>();
        var statBonuses = new StatBlock();

        for (int l = 1; l <= level; l++)
        {
            if (_levels.TryGetValue((classId, l), out var def))
            {
                skills.AddRange(def.SkillsGained);
                feats.AddRange(def.FeatsGained);
                statBonuses += def.StatBonuses;

                foreach (var r in def.Replacements)
                    skills.Remove(r.Old);
            }
        }

        return new CharacterCapabilities(skills, feats, statBonuses);
    }
}
```

### ECS components for a character

```csharp
// Class levels — supports multi-classing via dictionary
public struct ClassLevels
{
    public Dictionary<string, int> Levels;  // "rogue" -> 5, "barbarian" -> 1
}

// Derived state (recomputed by systems when class/level changes)
public struct HitPoints { public int Max; public int Current; }
public struct Skills { public List<string> Available; }
public struct Proficiencies { public HashSet<string> All; }
public struct ConstitutionMod { public int Value; }
```

### Single-class character state

```
Entity: player
├── ClassLevels           → { Levels: { "rogue": 1 } }
├── HitPoints             → { Max: 11, Current: 11 }   // hitDie 8 + 3 CON
├── Skills                → ["sneak_attack", "expertise"]
├── Proficiencies         → ["light_armor", "simple_weapons", "thieves_tools"]
├── ConstitutionMod       → { Value: 3 }
└── ...stats, position, etc
```

### Level-up system

```csharp
public struct GainClassLevel
{
    public Entity Target;
    public string ClassId;
}

public class LevelUpSystem
{
    private readonly ClassTable _classTable;

    public void OnGainClassLevel(World world, GainClassLevel evt)
    {
        var entity = evt.Target;
        var classId = evt.ClassId;
        var classDef = _classTable.Get(classId);

        ref var classLevels = ref world.Get<ClassLevels>(entity);
        bool isMulticlass = !classLevels.Levels.ContainsKey(classId);
        int newLevel;

        if (isMulticlass)
        {
            if (!MeetsRequirements(world, entity, classDef.MulticlassEntry.Requires))
                return;

            newLevel = 1;
            classLevels.Levels[classId] = 1;
        }
        else
        {
            classLevels.Levels[classId]++;
            newLevel = classLevels.Levels[classId];
        }

        // HP: always uses the NEW class's hit die
        ref var hp = ref world.Get<HitPoints>(entity);
        var conMod = world.Get<ConstitutionMod>(entity).Value;
        int hpGain = classDef.HitDie / 2 + 1 + conMod;  // average roll + CON
        hp.Max += hpGain;
        hp.Current += hpGain;

        // Skills from the level definition
        var levelDef = classDef.Levels[newLevel];
        ref var skills = ref world.Get<Skills>(entity);
        skills.Available.AddRange(levelDef.SkillsGained);

        // Proficiencies: different set if multi-classing in
        ref var profs = ref world.Get<Proficiencies>(entity);
        if (isMulticlass)
            profs.All.UnionWith(classDef.MulticlassEntry.ProficienciesGained);
        else
            profs.All.UnionWith(levelDef.ProficienciesGained);
    }
}
```

### Multi-class example: Rogue 1 → add Barbarian 1

Before:
```
├── ClassLevels              → { Levels: { "rogue": 1 } }
├── HitPoints                → { Max: 11, Current: 11 }
├── Skills                   → ["sneak_attack", "expertise"]
├── Proficiencies            → ["light_armor", "simple_weapons", "thieves_tools"]
```

After `GainClassLevel { Target = player, ClassId = "barbarian" }`:
```
├── ClassLevels              → { Levels: { "rogue": 1, "barbarian": 1 } }
├── HitPoints                → { Max: 21, Current: 21 } // +10 (d12/2+1+3 CON)
├── Skills                   → ["sneak_attack", "expertise",
│                                "rage", "unarmored_defense"]  // ← accumulated
├── Proficiencies            → ["light_armor", "simple_weapons", "thieves_tools",
│                                "shields", "martial_weapons"]  // ← multiclass subset
```

HP uses the barbarian hit die (d12, not d8) because you're gaining a barbarian level. The proficiencies are the multiclass entry set (shields + martial weapons), not the full barbarian starting set. Both of these are game rules encoded in reference data, interpreted by the system.

### Querying multi-class capabilities

```csharp
var classLevels = world.Get<ClassLevels>(player);
var capabilities = new CharacterCapabilities();

foreach (var (classId, level) in classLevels.Levels)
    capabilities = capabilities.Merge(classTable.GetCapabilities(classId, level));
```

---

## Diablo 2-Style Items

Items use templates minimally (just base type). The complexity is in **random rolling at creation** and **modifier composition across all equipped items**.

### Reference data for items

```json
{
  "baseTypes": {
    "short_sword": {
      "type": "weapon",
      "weaponClass": "1h_sword",
      "minDamage": 2, "maxDamage": 7,
      "speed": 0,
      "reqStr": 0, "reqDex": 0,
      "durability": 24,
      "maxSockets": 2,
      "invWidth": 1, "invHeight": 3,
      "qualityLevel": 1,
      "gemApplyType": "weapon"
    }
  },

  "uniqueItems": {
    "harlequin_crest": {
      "baseType": "shako",
      "levelReq": 62,
      "props": [
        { "stat": "all_skills", "min": 2, "max": 2 },
        { "stat": "damage_reduction_pct", "min": 10, "max": 10 },
        { "stat": "magic_find", "min": 50, "max": 50 }
      ]
    }
  },

  "affixes": {
    "prefix": {
      "cruel": {
        "group": 1,
        "stats": [{ "stat": "enhanced_damage_pct", "min": 201, "max": 300 }],
        "levelReq": 56,
        "itemTypes": ["weapon"],
        "magicOnly": true
      }
    },
    "suffix": {
      "of_quickness": {
        "group": 12,
        "stats": [{ "stat": "increased_attack_speed", "min": 40, "max": 40 }],
        "levelReq": 55,
        "itemTypes": ["weapon"]
      }
    }
  },

  "setDefinitions": {
    "tal_rashas": {
      "pieces": ["tal_mask", "tal_armor", "tal_belt", "tal_amulet", "tal_orb"],
      "partialBonuses": {
        "2": [{ "stat": "faster_cast", "value": 10 }],
        "3": [{ "stat": "fire_resist", "value": 25 }]
      },
      "fullBonus": [
        { "stat": "all_resist", "value": 50 },
        { "stat": "all_skills", "value": 3 }
      ]
    }
  },

  "runewords": {
    "spirit": {
      "runes": ["tal", "thul", "ort", "amn"],
      "itemTypes": ["sword", "shield"],
      "props": [
        { "stat": "all_skills", "min": 2, "max": 2 },
        { "stat": "faster_cast", "min": 25, "max": 35 }
      ]
    }
  },

  "gems": {
    "ruby": {
      "perfect": {
        "weapon": [{ "stat": "fire_damage_min", "value": 15 }, { "stat": "fire_damage_max", "value": 20 }],
        "armor":  [{ "stat": "life", "value": 38 }],
        "shield": [{ "stat": "fire_resist", "value": 40 }]
      }
    }
  }
}
```

### Item quality tiers

| Tier | Affixes | Notes |
|------|---------|-------|
| Normal (white/gray) | 0 | Can have sockets. Required for runewords. |
| Magic (blue) | 1-2 (1 prefix and/or 1 suffix) | Can roll the strongest individual affixes (some are magic-only). |
| Rare (yellow) | 3-6 (up to 3 prefix, 3 suffix) | No two from the same affix group. Cannot roll magic-only affixes. |
| Unique (gold) | Fixed set per definition | Each prop rolls within its min-max range at drop time. |
| Set (green) | Fixed per piece | Additional bonuses unlock as more set pieces are worn. |
| Crafted (orange) | Fixed recipe stats + 1-4 random | Created via Horadric Cube recipes. |
| Runeword (gold) | Fixed per runeword | Specific runes in exact order in a normal socketed item. |

### ECS components for items

```csharp
// Identity
public struct ItemBase { public string BaseTypeId; }
public struct ItemQuality { public Quality Tier; }
public struct UniqueId { public string DefinitionId; }       // only on uniques
public struct SetPiece { public string SetId; public string PieceId; }  // only on set items

// Rolled stats — computed at drop time, stored permanently
public struct WeaponDamage { public int Min; public int Max; }
public struct ArmorDefense { public int Value; }

// Affixes — the specific rolls this item got
public struct ItemAffixes { public List<AffixRoll> Rolls; }
public struct AffixRoll
{
    public string AffixId;
    public int RolledValue;     // specific value within the affix's min-max range
}

// Sockets — each filled socket references another entity (gem/rune/jewel)
public struct Sockets
{
    public int Total;
    public Entity[] Contents;
}

// Flags (tag components: present or absent)
public struct Ethereal { }
public struct Indestructible { }

// Mutable state
public struct Durability { public int Current; public int Max; }

// Location (mutually exclusive — an item is in exactly one place)
public struct InInventory { public Entity Owner; public int X; public int Y; }
public struct Equipped { public Entity Owner; public EquipSlot Slot; }
public struct OnGround { public float X; public float Y; }
```

### Item drop system (rolling at creation)

```csharp
public class ItemDropSystem
{
    private readonly ItemTables _tables;

    public Entity DropItem(World world, string baseTypeId, int monsterLevel, int magicFind,
                           float dropX, float dropY)
    {
        var baseDef = _tables.BaseTypes[baseTypeId];

        // 1. Roll quality: Unique > Set > Rare > Magic > Normal
        var quality = RollQuality(monsterLevel, magicFind, baseDef);

        // 2. Roll affixes based on quality
        var affixes = quality switch
        {
            Quality.Unique => RollUniqueAffixes(baseDef, monsterLevel),
            Quality.Magic  => new ItemAffixes { Rolls = RollMagicAffixes(baseDef, monsterLevel) },
            Quality.Rare   => new ItemAffixes { Rolls = RollRareAffixes(baseDef, monsterLevel) },
            _              => new ItemAffixes { Rolls = new() }
        };

        // 3. Create entity with core components
        var entity = world.Create(
            new ItemBase { BaseTypeId = baseTypeId },
            new ItemQuality { Tier = quality },
            affixes,
            new Durability { Max = baseDef.Durability, Current = baseDef.Durability },
            new OnGround { X = dropX, Y = dropY }
        );

        // 4. Base stats
        if (baseDef.Type == "weapon")
            world.Add(entity, new WeaponDamage {
                Min = baseDef.MinDamage, Max = baseDef.MaxDamage
            });
        else if (baseDef.Type == "armor")
            world.Add(entity, new ArmorDefense {
                Value = Random(baseDef.MinDefense, baseDef.MaxDefense)
            });

        // 5. Unique ID
        if (quality == Quality.Unique)
        {
            var uniq = _tables.FindUnique(baseTypeId, monsterLevel);
            world.Add(entity, new UniqueId { DefinitionId = uniq.Id });
        }

        // 6. Ethereal (5% chance)
        if (Random(100) < 5)
        {
            world.Add<Ethereal>(entity);
            if (world.Has<WeaponDamage>(entity))
            {
                ref var dmg = ref world.Get<WeaponDamage>(entity);
                dmg.Min = (int)(dmg.Min * 1.5f);
                dmg.Max = (int)(dmg.Max * 1.5f);
            }
            ref var dur = ref world.Get<Durability>(entity);
            dur.Max = dur.Max / 2 + 1;
            dur.Current = dur.Max;
        }

        // 7. Sockets
        if (baseDef.MaxSockets > 0)
            world.Add(entity, new Sockets {
                Total = RollSocketCount(baseDef, monsterLevel),
                Contents = new Entity[baseDef.MaxSockets]
            });

        return entity;
    }
}
```

After creation, the entity has concrete rolled values. Reference data's job is done until the item is equipped.

### Modifier composition (the core system)

When a character equips or unequips anything, a system recomputes their total stats from all sources:

```csharp
public class StatCompositionSystem
{
    private readonly ItemTables _tables;

    public void RecomputeStats(World world, Entity character)
    {
        var totals = new StatAccumulator();

        // Gather modifiers from every equipped item
        var equippedQuery = new QueryDescription().WithAll<Equipped, ItemAffixes, ItemBase>();
        world.Query(in equippedQuery,
            (Entity item, ref Equipped eq, ref ItemAffixes affixes, ref ItemBase itemBase) =>
        {
            if (eq.Owner != character) return;

            var baseDef = _tables.BaseTypes[itemBase.BaseTypeId];

            // Base weapon/armor contribution
            if (world.Has<WeaponDamage>(item))
            {
                var dmg = world.Get<WeaponDamage>(item);
                totals.Add("base_min_damage", dmg.Min);
                totals.Add("base_max_damage", dmg.Max);
            }
            if (world.Has<ArmorDefense>(item))
                totals.Add("base_defense", world.Get<ArmorDefense>(item).Value);

            // All affixes (magic, rare, unique — all stored as AffixRolls)
            foreach (var affix in affixes.Rolls)
                totals.Add(affix.AffixId, affix.RolledValue);

            // Socketed gems/runes — effects depend on item slot type
            if (world.Has<Sockets>(item))
            {
                var sockets = world.Get<Sockets>(item);
                foreach (var gem in sockets.Contents)
                {
                    if (gem == Entity.Null) continue;
                    var gemEffects = _tables.GetGemEffects(
                        world.Get<GemType>(gem).Id,
                        baseDef.GemApplyType  // "weapon" vs "armor" vs "shield"
                    );
                    foreach (var effect in gemEffects)
                        totals.Add(effect.Stat, effect.Value);
                }
            }
        });

        // Set bonuses — count equipped pieces per set
        var setCounts = new Dictionary<string, int>();
        var setQuery = new QueryDescription().WithAll<Equipped, SetPiece>();
        world.Query(in setQuery, (Entity item, ref Equipped eq, ref SetPiece sp) =>
        {
            if (eq.Owner != character) return;
            setCounts.TryGetValue(sp.SetId, out int count);
            setCounts[sp.SetId] = count + 1;
        });

        foreach (var (setId, count) in setCounts)
        {
            var setDef = _tables.Sets[setId];
            // Partial bonuses accumulate: 3 pieces = 2-piece + 3-piece bonuses
            for (int i = 2; i <= count; i++)
                if (setDef.PartialBonuses.TryGetValue(i, out var bonuses))
                    foreach (var b in bonuses)
                        totals.Add(b.Stat, b.Value);

            // Full set bonus
            if (count == setDef.Pieces.Count)
                foreach (var b in setDef.FullBonus)
                    totals.Add(b.Stat, b.Value);
        }

        // Apply totals to character's derived stats
        ApplyToCharacter(world, character, totals);
    }
}
```

### How modifiers compose (D2 rules)

- `enhanced_damage_pct` from all sources sums, then applies as one multiplier to base damage
- Flat `+damage` is added after percentage ED
- Resistances sum (capped at 75%, raisable to 95% by specific modifiers)
- Life/mana steal sums but reduced in higher difficulties (50% nightmare, 33% hell)
- FCR, IAS, FHR use **breakpoint tables** — the total is looked up to determine actual frame speed
- Skill bonuses stack: +2 All Skills from weapon + +3 Fire Skills from helm = +5 to fire skills
- Auras from equipment don't stack with the same aura from another source — highest level wins

### Data flow when equipping a sword

```
1. Player clicks "equip"
   → EquipSystem: Remove<InInventory>, Add Equipped { Owner, Slot }

2. EquipSystem triggers stat recomputation
   → StatCompositionSystem iterates ALL equipped items on this character
   → Reads each item's AffixRolls (entity state)
   → Looks up gem effects, set bonuses (reference data)
   → Sums everything into StatAccumulator
   → Writes final stats to character's DerivedStats component

3. Combat system reads DerivedStats
   → Never touches items or reference data directly
```

### Where each piece of data lives

| Data | Where | Mutates at runtime? |
|------|-------|---------------------|
| "Short Sword base damage is 2-7" | Reference data | Only when designers edit it |
| "This sword rolled 2-7 damage" | `WeaponDamage` component | Only at creation (ethereal bonus) |
| "Cruel prefix gives 201-300% ED" | Reference data | Only when designers edit it |
| "This sword's Cruel rolled 267%" | `AffixRoll` in `ItemAffixes` | Never (rolled once at drop) |
| "Tal rune in weapon gives +75 poison dmg" | Reference data | Only when designers edit it |
| "This socket has a Tal rune in it" | `Sockets.Contents[0]` | When player inserts/removes |
| "2 Tal Rasha pieces give +10% FCR" | Reference data | Only when designers edit it |
| "Player has 2 Tal Rasha pieces equipped" | Counted from `Equipped` + `SetPiece` queries | When equipment changes |
| "Player's total enhanced damage is 341%" | `DerivedStats` component on character | Every time equipment changes |
| "This item has 18/24 durability" | `Durability` component | During combat |

### Items vs creatures: different use of the template system

| | Creatures (goblins) | Items (swords) |
|-|---------------------|----------------|
| Template depth | Deep (goblinChief → goblin → creature) | Shallow (just base type) |
| Shared data use | Heavy — most instances share sprite, stats, dialog via template lookups | Minimal — most values rolled at creation |
| Per-instance overrides | Rare (special quest goblin, wounded goblin) | Everything (every item is unique after rolling) |
| Reference data role | Defines template hierarchy | Defines rolling rules, affix pools, composition rules |

Creatures are "mostly shared, occasionally special." Items are "mostly unique, sharing only the base template."
