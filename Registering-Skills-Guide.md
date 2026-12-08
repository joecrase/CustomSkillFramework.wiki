# CustomSkillFramework (v1.2) — Registering & Integrating Custom Skills Guide

Third-party Daggerfall Unity mods register custom skills via `ModManager.Instance.SendModMessage(...)` with **zero `.dll` dependencies**. A single `"RegisterSkill"` message defines your skill's stats, starting values, loot eligibility, Skill Books configuration, event triggers, and guild training/rank bindings in one call—and additional `ModMessage` endpoints allow runtime modifiers, skill checks, custom enchanting, magic loot rolling, standalone Skill Book configuration, and declarative auto-pacification.

---

## 1. Timing & Lifecycle

* Call `"RegisterSkill"` inside your mod's `[Invoke(StateManager.StateTypes.Start, 0)]` initialization method (or any time before the player starts a New Game or loads a save).
* Make sure `CustomSkillFramework` is loaded **before** your mod in the Daggerfall Unity mod load order (or declare `"customskillframework"` as a dependency in your `.dfmod.json`).
* Registered skills automatically integrate into:
  * **Custom Class Creation** (Primary, Major, and Minor slots, with automatic Miscellaneous restoration for placeholder vanilla skills)
  * **Character Sheet (`F5`)** (with Viewable Skill Progress & The Penwick Papers compatibility)
  * **6-Hour & Rest Advancement** (including Reflexes scaling, 95% mastery cap, 100% Primary Master popup/fanfare, and character level-up contribution)
  * **Guild Training, Admission & Rank Advancement** (including Training Service Overhaul & RoleplayRealism Refined Training compatibility)
  * **Mages Guild Item Maker & Random Magic Loot** (unless `AllowLootEnchantments = false`)
  * **Skill Books** (when Ralzar's **Skill Books** mod is active, unless `AllowSkillBook = false`)
  * **Save/Load Persistence** (automatic per-save serialization)

---

## 2. Complete `RegisterSkill` Payload Schema

Send a `Dictionary<string, object>` to target mod **`"CustomSkillFramework"`** with message **`"RegisterSkill"`**:

| Key | Type | Required? | Default | Description |
| :--- | :--- | :--- | :--- | :--- |
| **`SkillId`** | `string` | **Yes** | — | Unique internal ID (e.g. `"MyMod.Foraging"`). Case-insensitive; must be unique across all loaded mods. |
| **`DisplayName`** | `string` | Recommended | `SkillId` | Player-facing name shown on the Character Sheet, class creation, HUD alerts, Guild Trainers, and Item Maker. Must be unique across loaded mods. |
| **`Description`** | `string` | Optional | `""` | Short summary shown when clicking the skill on the Character Sheet. |
| **`GoverningStat`** | `string` or `DFCareer.Stats` or `int` | Optional | `"Intelligence"` | Governing attribute (`Strength`, `Intelligence`, `Willpower`, `Agility`, `Endurance`, `Personality`, `Speed`, `Luck`). Used for Character Sheet display, `RollSkillCheck` bonuses, and Penwick Papers' Governing Attributes curve. |
| **`AdvancementMultiplier`** | `float` | Optional | `1.0f` | Difficulty multiplier (`1.0f` = standard, `1.5f`–`3.0f` = slower to level, `0.5f` = faster to level). |
| **`StartingValueMisc`** | `short` | Optional | `5` | Starting level (`1–100`) if the skill is not chosen during Custom Class Creation. |
| **`StartingValueMinor`** | `short` | Optional | `15` | Starting level (`1–100`) if chosen as a **Minor** skill. |
| **`StartingValueMajor`** | `short` | Optional | `20` | Starting level (`1–100`) if chosen as a **Major** skill. |
| **`StartingValuePrimary`** | `short` | Optional | `30` | Starting level (`1–100`) if chosen as a **Primary** skill. |
| **`AllowLootEnchantments`** | `bool` | Optional | `true` | Whether `"[Item] of [DisplayName]"` magic items can appear in random tabled loot and enemy corpses (`false` excludes the skill from random loot while keeping manual Item Maker enchanting enabled). |
| **`AllowSkillBook`** | `bool` | Optional | `true` | Whether Basic and Advanced skill books can be generated for this skill when the **Skill Books** mod is active. |
| **`BasicBookTitle`** | `string` | Optional | `"Fundamentals of [DisplayName]"` | Custom title for this skill's Basic Skill Book. |
| **`AdvancedBookTitle`** | `string` | Optional | `"Advanced Treatise on [DisplayName]"` | Custom title for this skill's Advanced Skill Book. |
| **`IsMagicSkill`** | `bool` | Optional | `false` | If `true`, skill books enforce magic study gates (`INT >= 50` Basic / `>= 70` Advanced, `Magicka > MaxMagicka / 4`, drains `MaxMagicka / 4` on read) and the skill can gain bonus XP when reading vanilla *Tomes/Tablets of Arcane Knowledge*. |
| **`Triggers`** | `List<Dictionary<string, object>>` | Optional | `null` | Inline list of event trigger bindings (`EventKey`, `FlatAmount`, `Multiplier`). See **`EventKeysReference.md`**. |
| **`Guilds`** | `List<string>` or `List<Dictionary<string, object>>` | Optional | `null` | Inline list of guild names (both training and rank enabled) or detailed guild binding dictionaries (see Section 5). |

---

## 3. Minimal Registration Example

If you only want to register a skill and drive its progression manually via `TallySkill` or `RollSkillCheck`:

```csharp
var minimalPayload = new Dictionary<string, object>
{
    { "SkillId", "MyMod.Lockcraft" },
    { "DisplayName", "Lockcraft" },
    { "GoverningStat", "Agility" }
};

ModManager.Instance.SendModMessage(
    "CustomSkillFramework",
    "RegisterSkill",
    minimalPayload,
    (message, data) =>
    {
        bool success = data is bool b && b;
        Debug.Log($"[MyMod] Lockcraft registered: {success}");
    }
);
```

---

## 4. Full-Featured Registration Example (Triggers, Guilds, Loot & Skill Books)

You can configure starting values, loot eligibility, custom Skill Book titles, multiple built-in/custom event triggers, and granular guild training/rank rules in a single dictionary:

```csharp
var fullPayload = new Dictionary<string, object>
{
    { "SkillId", "SurvivalMod.Bushcraft" },
    { "DisplayName", "Bushcraft" },
    { "Description", "Wilderness survival, shelter building, and foraging in harsh climates." },
    { "GoverningStat", "Endurance" },
    { "AdvancementMultiplier", 1.2f },
    { "StartingValueMisc", (short)5 },
    { "StartingValueMinor", (short)15 },
    { "StartingValueMajor", (short)22 },
    { "StartingValuePrimary", (short)32 },
    { "AllowLootEnchantments", true },

    // Optional Skill Books customization (defaults to AllowSkillBook = true with auto-generated titles)
    { "AllowSkillBook", true },
    { "BasicBookTitle", "The Woodsman's Field Primer" },
    { "AdvancedBookTitle", "Mastering the Untamed Wilds" },
    { "IsMagicSkill", false },

    // Inline Event Triggers (built-in keys + your mod's custom event keys)
    {
        "Triggers", new List<Dictionary<string, object>>
        {
            new Dictionary<string, object>
            {
                { "EventKey", "OnWildernessTravelHour" },
                { "FlatAmount", 1 },
                { "Multiplier", 1.0f } // Awards 1 + Round(hours * 1.0f) uses
            },
            new Dictionary<string, object>
            {
                { "EventKey", "OnIngredientCollected" },
                { "FlatAmount", 2 }
            },
            new Dictionary<string, object>
            {
                { "EventKey", "SurvivalMod.CampfireLit" },
                { "FlatAmount", 4 }
            }
        }
    },

    // Inline Guild Bindings (supports List<string> shorthand OR List<Dictionary<string, object>>)
    {
        "Guilds", new List<Dictionary<string, object>>
        {
            // Both trainable AND counts toward Fighters Guild admission & rank promotions
            new Dictionary<string, object>
            {
                { "GuildName", "Fighters Guild" },
                { "AvailableForTraining", true },
                { "CountsForRank", true },
                { "TrainingMax", 65 },      // Optional cap override (-1 = guild/global default)
                { "TrainingPrice", -1 },    // -1 = use vanilla/TSO/R&R guild pricing
                { "HoursPassed", 3.0f }
            },
            // Trainable at Mages Guild, but does NOT count toward Mages Guild rank or joining
            new Dictionary<string, object>
            {
                { "GuildName", "Mages Guild" },
                { "AvailableForTraining", true },
                { "CountsForRank", false }
            },
            // Counts toward Temple of Kynareth rank, even though temple NPCs do not train it
            new Dictionary<string, object>
            {
                { "GuildName", "Kynareth" },
                { "AvailableForTraining", false },
                { "CountsForRank", true }
            }
        }
    }
};

ModManager.Instance.SendModMessage("CustomSkillFramework", "RegisterSkill", fullPayload);
```

---

## 5. Guild Training vs. Rank Eligibility (`RegisterGuildSkill` & `SetTrainingConfig`)

### Training-Only vs. Rank-Only Bindings
* Passing a shorthand `List<string>` inside `RegisterSkill`'s `"Guilds"` field sets **both** `AvailableForTraining = true` and `CountsForRank = true`.
* When you want a skill to be **trainable at a guild without counting toward guild admission or rank promotions** (or vice versa), pass a `Dictionary<string, object>` either inside `RegisterSkill`'s `"Guilds"` list or directly to **`"RegisterGuildSkill"`**:

| Key | Type | Required? | Default | Description |
| :--- | :--- | :--- | :--- | :--- |
| **`SkillId`** | `string` | **Yes** *(for `RegisterGuildSkill`)* | — | Target custom skill's `SkillId`. |
| **`GuildName`** | `string` | **Yes** | — | Guild, knightly order, or temple name (e.g. `"Mages Guild"`, `"Fighters Guild"`, `"Thieves Guild"`, `"Dark Brotherhood"`, `"Kynareth"`, `"Julianus"`, `"Archaeologists"`). |
| **`AvailableForTraining`** | `bool` | Optional | `true` | If `true`, appears in that guild's NPC trainer list. Set to `false` for rank-only skills. |
| **`CountsForRank`** | `bool` | Optional | `true` | If `true`, counts toward joining that guild and qualifying for 28-day rank promotions. Set to `false` for training-only skills. |
| **`TrainingMax`** | `int` | Optional | `-1` | Max skill level trainable at this guild (`-1` = use global/guild default, typically `50`). |
| **`TrainingPrice`** | `int` | Optional | `-1` | Flat gold cost override (`-1` = use vanilla/TSO/R&R guild pricing). |
| **`HoursPassed`** | `float` | Optional | `-1f` | In-game hours elapsed per training session (`-1f` = use global default of `3.0f`). |
| **`FatigueCost`** | `int` | Optional | `-1` | Fatigue drained per training session (`-1` = use global default). |
| **`MinTally`** | `int` | Optional | `-1` | Minimum raw XP uses granted per session (`-1` = use global default of `10`). |
| **`MaxTally`** | `int` | Optional | `-1` | Maximum raw XP uses granted per session (`-1` = use global default of `20`). |

```csharp
// Example: Bind an existing custom skill as training-only at the Thieves Guild
ModManager.Instance.SendModMessage("CustomSkillFramework", "RegisterGuildSkill", new Dictionary<string, object>
{
    { "SkillId", "SurvivalMod.Bushcraft" },
    { "GuildName", "Thieves Guild" },
    { "AvailableForTraining", true },
    { "CountsForRank", false },
    { "TrainingMax", 60 }
});

// Optional: Set global training defaults across all custom guild skills
ModManager.Instance.SendModMessage("CustomSkillFramework", "SetTrainingConfig", new Dictionary<string, object>
{
    { "TrainingMax", null },     // null = defer to guild's GetTrainingMax (default 50)
    { "PriceMultiplier", 1.0f },
    { "HoursPassed", 3.0f },
    { "FatigueCost", 1980 },     // Default: PlayerEntity.DefaultFatigueLoss * 180
    { "MinTally", 10 },
    { "MaxTally", 20 }
});
```

---

## 6. Adding Triggers Separately (`RegisterTrigger` & `FireEvent`)

If your mod modularizes registration or needs to attach triggers conditionally after startup, call **`"RegisterTrigger"`** at any time:

```csharp
// Bind an additional built-in weather event trigger later
ModManager.Instance.SendModMessage("CustomSkillFramework", "RegisterTrigger", new Dictionary<string, object>
{
    { "SkillId", "SurvivalMod.Bushcraft" },
    { "EventKey", "OnWeather:Snow" },
    { "FlatAmount", 3 },
    { "Multiplier", 0.0f }
});

// Fire a custom mod event key at runtime
ModManager.Instance.SendModMessage(
    "CustomSkillFramework",
    "FireEvent",
    new object[] { "SurvivalMod.CampfireLit", (short)1 }
);
```

---

## 7. Skill Books Integration (`RegisterSkillBook` & `CreateCustomSkillBook`)

When Ralzar's **Skill Books** mod is installed and enabled:
* All registered custom skills default to `AllowSkillBook = true` with automatic titles (`"Fundamentals of [DisplayName]"` and `"Advanced Treatise on [DisplayName]"`).
* Custom skill books spawn proportionally (`N_custom / (13 + N_custom)`) on Bookseller shop shelves and humanoid corpses, and respect all vanilla Skill Books study gates (Intelligence thresholds, Stamina, Magicka for `IsMagicSkill`, and Primary `70` / Major `60` / Minor `50` / Misc `40` caps, `+20` and `min 40` for Advanced).
* Custom skills with `IsMagicSkill = true` also have a proportional chance to gain bonus XP when reading vanilla *Tomes of Arcane Knowledge* or *Tablets of Arcane Knowledge*.
* You can configure or override Skill Book metadata after `RegisterSkill`, or generate a concrete book item for quest rewards/loot via `SendModMessage`:

```csharp
// Configure or override Skill Book settings on an already-registered skill
ModManager.Instance.SendModMessage("CustomSkillFramework", "RegisterSkillBook", new Dictionary<string, object>
{
    { "SkillId", "NecromancyMod.Necromancy" },
    { "AllowSkillBook", true },
    { "BasicBookTitle", "Grimoire of the Restless Dead" },
    { "AdvancedBookTitle", "Forbidden Rites of Worm Cults" },
    { "IsMagicSkill", true }
});

// Spawn a concrete Advanced Skill Book item (returns null with a warning if Skill Books mod is inactive)
ModManager.Instance.SendModMessage(
    "CustomSkillFramework",
    "CreateCustomSkillBook",
    new Dictionary<string, object>
    {
        { "SkillId", "NecromancyMod.Necromancy" },
        { "IsAdvanced", true }
    },
    (message, data) =>
    {
        if (data is DaggerfallUnityItem bookItem)
        {
            GameManager.Instance.PlayerEntity.Items.AddItem(bookItem);
        }
    }
);
```

---

## 8. Runtime Gameplay APIs (Modifiers, Skill Checks, Loot & Auto-Pacify)

Once your skill is registered, you can interact with it anywhere in your mod via `SendModMessage`:

* **Direct XP & Level Queries:**
  * `"TallySkill"` (`object[] { string skillId, short amount }`) — Adds raw skill uses directly.
  * `"GetSkillLevel"` (`string skillId`, callback `short`) — Returns permanent base skill level (`1–100`).
  * `"GetLiveSkillLevel"` (`string skillId`, callback `short`) — Returns live skill level including active fortify/drain modifiers.
  * `"GetSkillTier"` (`string skillId`, callback `int`) — Returns career tier (`0=Misc`, `1=Minor`, `2=Major`, `3=Primary`).
* **Timed & Permanent Buffs/Debuffs:**
  * `"ModifySkill"` (`Dictionary<string, object>` with `SkillId`, `SourceId`, `Amount`, `DurationSeconds`) — Applies or updates a named modifier (`DurationSeconds = 0` for persistent).
  * `"RemoveSkillModifier"` (`object[] { string skillId, string sourceId }`) — Removes a named modifier.
* **Vanilla-Parity D100 Skill Checks:**
  * `"RollSkillCheck"` (`Dictionary<string, object>` with `SkillId`, `Difficulty`, `TallyOnSuccess`, `TallyOnFail`, `IncludeStats`, callback `Dictionary<string, object>`) — Rolls `1..100` against `Clamp(EffectiveSkill - Difficulty + StatBonus + LuckBonus - FatiguePenalty, 5, 95)` and automatically awards XP uses.
* **Custom Enchanting & Magic Loot:**
  * `"EnchantItem"` (`Dictionary<string, object>` with `Item`, `SkillId`, `Amount`) — Attaches `"Enhances skill [DisplayName]"` (`+Amount`) to a `DaggerfallUnityItem`.
  * `"CreateCustomSkillMagicItem"` (`string skillId` or `Dictionary<string, object>` with `SkillId`, `Amount`, callback `DaggerfallUnityItem`) — Generates a random magic item enchanted with `Fortify [DisplayName]`.
  * `"RollCustomSkillLoot"` (`ItemCollection` or `Dictionary<string, object>` with `Items`, `ConversionChance`, callback `int`) — Converts regular magic items in a loot container into custom-skill magic items at vanilla probability parity.
* **Declarative Passive Auto-Pacify:**
  * `"RegisterAutoPacify"` (`Dictionary<string, object>` with `RuleId`, `SkillId` or `VanillaSkill`, `EnemyGroups`, `MobileTypes`, `CareerIndices`, `EntityTypes`, `ExcludeMobileIds`, `TallyOnSuccess`, `TallyOnFail`, `ShowHudMessage`, `EnabledPredicate`, `CanPacifyPredicate`, `CustomRollFormula`, `OnPacifiedCallback`) — Evaluates passive pacification when enemies first encounter the player.
  * `"UnregisterAutoPacify"` (`string ruleId`) — Removes a registered auto-pacify rule.

---

## 9. Validation Rules & Troubleshooting

* **Duplicate `SkillId` or `DisplayName`:** `RegisterSkill` rejects duplicate `SkillId` or `DisplayName` values (case-insensitive) and logs a `[CustomSkillFramework]` warning so two skills never collide in the Character Sheet, Item Maker, or Guild Training pickers.
* **Duplicate Guild Skill Names:** `RegisterGuildSkill` rejects binding two different custom skills that share the same `DisplayName` to the same guild, while updating an existing binding if the same `SkillId` is registered to that guild again.
* **Verifying Registration In-Game:**
  1. Open the console (`~`) and run **`csf_status`** to verify your skill's `DisplayName`, `SkillId`, `Tier`, starting `Level%`, and `Uses`.
  2. Run **`csf_debug_ui`** to open the live Skill & Advancement Inspector overlay.
  3. Run **`csf_debug on`** to view detailed `[TRACE]` registration, trigger, guild, Skill Books, and compatibility logs in `Player.log` and the Unity Console.
