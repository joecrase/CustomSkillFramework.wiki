# CustomSkillFramework (v1.1) — Built-In Event Keys Reference

Custom skills can subscribe to any of the built-in gameplay event keys below via `RegisterSkill` (`Triggers`) or `RegisterTrigger`, or react to custom mod events fired with `SendModMessage("CustomSkillFramework", "FireEvent", ...)`.

## XP Calculation Formula

$$\text{Uses Awarded} = \text{FlatAmount} + \text{Round}(\text{incomingAmount} \times \text{Multiplier})$$

---

## 1. Magic, Alchemy, Enchanting & Afflictions

| Event Key | When It Fires | `incomingAmount` | Ideal Custom Skills |
| :--- | :--- | :--- | :--- |
| **`OnSpellCast`** | Player releases a cast spell | `1` | Spellcraft, Ritualism, Arcana |
| **`OnSpellCrafted`** | Player creates a new spell in the Spell Maker | Spells crafted (`1`) | Spellcraft, Thaumaturgy, Arcana |
| **`OnSpellbookOpened`** | Player opens their Spellbook window | `1` | Scholarship, Arcana |
| **`OnItemEnchanted`** | Player enchants an item in the Item Maker | Items enchanted (`1`) | Enchanting, Artificer |
| **`OnPotionDrunk`** | Player drinks a potion | `1` | Alchemy, Tolerance, Poison Lore |
| **`OnPotionBrewed`** | Player mixes potions in the Potion Maker | Potions brewed | Alchemy, Apothecary |
| **`OnDiseaseContracted`** | Player contracts a disease | `1` | Pathology, Hardiness |
| **`OnDiseaseCured`** | Player is cured of one or more diseases | Diseases cured | Medicine, Restoration, Cleric |
| **`OnPoisoned`** | Player is afflicted with poison | `1` | Toxicology, Poison Lore |
| **`OnPoisonCured`** | Player is cured of one or more poisons | Poisons cured | Antidotes, Herbalism |
| **`OnVampirismContracted`** | Player becomes a vampire | `1` | Vampiric Lore, Dark Arts |
| **`OnVampirismCured`** | Player is cured of vampirism | `1` | Restoration, Cleric Lore |
| **`OnLycanthropyContracted`** | Player becomes a werewolf or wereboar | `1` | Lycanthropy Lore, Nature |
| **`OnLycanthropyCured`** | Player is cured of lycanthropy | `1` | Restoration, Druidism |
| **`OnMagickaDepleted`** | Player's magicka reaches `0` | `1` | Mana Mastery, Meditation |
| **`OnMagicRound`** | Every active magic tick/round | `1` | Concentration, Channeling |

---

## 2. Combat, Damage, Enemy Kills & Pacification

| Event Key | When It Fires | `incomingAmount` | Ideal Custom Skills |
| :--- | :--- | :--- | :--- |
| **`OnCombatStarted`** | Enemy alert state becomes active | `1` | Tactics, Situational Awareness |
| **`OnCombatEnded`** | Enemy alert state clears | `1` | Survival, Composure |
| **`OnWeaponAttack`** | Player swings a melee weapon or fires a bow | `1` | Weapon Mastery, Martial Arts |
| **`OnWeaponHit`** | Player lands a confirmed weapon or unarmed hit (`CriticalStrike` tally) | `1` | Combat Technique, Precision |
| **`OnMissileImpact`** | Any spell missile or arrow impacts a target/surface | `1` | Marksmanship, Ballistics |
| **`OnPlayerDamaged`** | Player loses health | Damage taken | Toughness, Pain Tolerance, Armor |
| **`OnPlayerHealed`** | Player regains health | Health healed | First Aid, Regeneration |
| **`OnPlayerDeath`** | Player health reaches `0` | `1` | Necromancy, Resurrection |
| **`OnEnemyKilled`** | Any enemy dies | `1` | Slayer, Soul Harvest |
| **`OnEnemyKilled:<Group>`** | Specific enemy group dies (`Undead`, `Daedra`, `Humanoid`, `Animals`) | `1` | Turn Undead, Demonology, Hunting |
| **`OnEnemyKilledType:<MobileTypes>`** | Specific `MobileTypes` enum dies (e.g., `Skeleton`, `VampireAncient`, `Daedroth`, `Dragonling`) | `1` | Monster Lore, Vampire Hunter |
| **`OnEnemyKilledName:<Name>`** | Specific localized or internal enemy name dies (e.g., `Orc Sergeant`, `Fire Atronach`) | `1` | Bounty Hunting, Boss Slayer |
| **`OnEnemyPacified`** | Any hostile enemy becomes pacified (`EnemyMotor.IsHostile` flips `true -> false`) | `1` | Pacifism, Beast Taming, Charm |
| **`OnEnemyPacified:<Group>`** | Specific enemy group is pacified (`Undead`, `Daedra`, `Humanoid`, `Animals`) | `1` | Animal Handling, Diplomacy |
| **`OnEnemyPacifiedType:<MobileTypes>`** | Specific `MobileTypes` enum is pacified (e.g., `Spriggan`, `Dragonling`, `Orc`) | `1` | Nature Lore, Xenolinguistics |
| **`OnEnemyPacifiedName:<Name>`** | Specific localized or internal enemy name is pacified (e.g., `Orc Shaman`) | `1` | Parley, Peacekeeper |

---

## 3. Equipment, Doors, Dungeon Triggers, Loot & Reading

| Event Key | When It Fires | `incomingAmount` | Ideal Custom Skills |
| :--- | :--- | :--- | :--- |
| **`OnItemEquipped`** | Any item is equipped into an equipment slot | `1` | Armorer, Quartermaster, Fashion |
| **`OnItemEquipped:<ItemGroup>`** | Specific item group equipped (`Weapons`, `Armor`, `Jewellery`, `Gems`, `MensClothing`, `WomensClothing`) | `1` | Armorer, Quartermaster, Fashion |
| **`OnEquipSlotFilled:<EquipSlots>`** | Specific slot filled (`RightHand`, `LeftHand`, `ChestArmor`, `Head`, `Ring0`, `Amulet0`, etc.) | `1` | Dual Wield, Gear Mastery |
| **`OnShieldEquipped`** | Any shield is equipped to `LeftHand` | `1` | Shield Mastery, Defense |
| **`OnItemUnequipped`** | Any equipped item is removed | `1` | Quartermaster |
| **`OnItemUsed`** | Player activates/uses an enchanted item | `1` | Artificer, Use Magic Device |
| **`OnLightSourceLit`** | Player lights a torch, candle, or lantern | `1` | Spelunking, Nightwatch |
| **`OnDoorOpened`** | An interior/dungeon action door opens | `1` | Exploration, Dungeon Delving |
| **`OnDoorUnlocked`** | A locked door is picked or bashed open | `1` | Security, Lockpicking, Breaking |
| **`OnActionTeleported`** | Player activates a dungeon teleporter pad/portal | `1` | Mysticism, Portal Lore |
| **`OnLootOpened`** | Player opens a corpse or treasure container | `1` | Looting, Scavenging, Grave Robbing |
| **`OnLootGenerated`** | Dungeon/interior loot table spawns items | `1` | Treasure Hunting, Appraisal |
| **`OnIngredientCollected`** | Ingredients are added to inventory outside a shop | Ingredients gained | Foraging, Herbalism, Skinning |
| **`OnWagonStored`** | Items are placed into the player's wagon | Items stored | Logistics, Caravan, Quartermaster |
| **`OnBookRead`** | Player opens a book, letter, or parchment | `1` | Scholarship, Literacy, Lore |

---

## 4. Shops, Repairs, Theft & Banking

| Event Key | When It Fires | `incomingAmount` | Ideal Custom Skills |
| :--- | :--- | :--- | :--- |
| **`OnItemBought`** | Player purchases items in a shop | `numItems` | Commerce, Appraisal |
| **`OnItemSold`** | Player sells normal or magic items | `numItems` | Appraisal, Fencing |
| **`OnItemRepaired`** | Player repairs items at a smith/temple | `numItems` | Smithing, Armorer, Tinkering |
| **`OnItemIdentified`** | Player identifies magic items | `numItems` | Arcana, Appraisal, Lore |
| **`OnShopStolen`** | Player successfully shoplifts items | `numItems` | Shoplifting, Larceny |
| **`OnBankTransaction`** | Any bank deposit, withdrawal, loan, or deed transaction | `1` | Finance, Accounting |
| **`OnHousePurchased`** | Player buys a house deed at a bank | `1` | Nobility, Stewardship, Wealth |
| **`OnHouseSold`** | Player sells an owned house | `1` | Commerce, Real Estate |
| **`OnShipPurchased`** | Player buys a ship at a port bank | `1` | Sailing, Seamanship, Wealth |
| **`OnShipSold`** | Player sells an owned ship | `1` | Commerce, Seamanship |
| **`OnLoanTaken`** | Player takes out a bank loan | `1` | Finance, Risk |
| **`OnLoanRepaid`** | Player repays a bank loan | `1` | Finance, Honor |
| **`OnGoldGained`** | Player's carried gold increases | Gold gained | Greed, Mercenary |

---

## 5. Guilds, Temples, Quests, Dialogue, Crime & Court

| Event Key | When It Fires | `incomingAmount` | Ideal Custom Skills |
| :--- | :--- | :--- | :--- |
| **`OnGuildJoined`** | Player joins a guild, temple, or knightly order | `1` | Guild Lore, Politics, Reputation |
| **`OnGuildRankUp`** | Player is promoted in rank within any guild | `1` | Leadership, Advancement |
| **`OnGuildTrained`** | Player opens the guild training service | `1` | Scholarship, Discipline |
| **`OnTempleDonated`** | Player donates gold at a temple | Gold donated | Piety, Charity, Devotion |
| **`OnDaedraSummoned`** | Player summons a Daedric Prince | `1` | Conjuration, Daedric Lore, Occult |
| **`OnWitchesCovenVisited`** | Player interacts with a witches' coven | `1` | Occult, Witchcraft, Alchemy |
| **`OnNpcTalked`** | Player opens dialogue with an NPC | `1` | Persuasion, Diplomacy, Bard |
| **`OnQuestStarted`** | Player accepts/starts a quest | `1` | Adventuring, Investigation |
| **`OnQuestCompleted`** | Player completes a quest successfully | `1` | Heroism, Renown |
| **`OnQuestFailed`** | Player fails a quest | `1` | Infamy, Survival |
| **`OnCrimeCommitted`** | Player commits any crime | `1` | Thievery, Banditry |
| **`OnCrime:<Crimes>`** | Specific crime (`Theft`, `Smuggling`, `Breaking_And_Entering`, `Trespassing`, `Murder`, `Assault`, `Pickpocketing`, `Piracy`, `Treason`, `High_Treason`, `Vagrancy`, `Tax_Evasion`) | `1` | Smuggling, Assassination, Burglary |
| **`OnCourtAppeared`** | Player is brought before a regional court | `1` | Law, Rhetoric, Underworld |
| **`OnImprisoned`** | Player is sentenced to prison | `1` | Toughness, Survival, Infamy |
| **`OnReleasedFromPrison`** | Player finishes serving a prison sentence | `1` | Endurance, Redemption |

---

## 6. Exploration, Movement, Weather, Time & Progression

| Event Key | When It Fires | `incomingAmount` | Ideal Custom Skills |
| :--- | :--- | :--- | :--- |
| **`OnWildernessTravelHour`** | Each in-game hour spent traveling outdoors outside towns/dungeons | Hours elapsed | Survival, Tracking, Scouting |
| **`OnRidingHour`** | Each in-game hour riding a Horse or Cart | Hours elapsed | Horsemanship, Caravan |
| **`OnSailingHour`** | Each in-game hour aboard a Ship | Hours elapsed | Sailing, Seamanship, Navigation |
| **`OnSwimmingHour`** | Each in-game hour swimming | Hours elapsed | Athletics, Diving, Seamanship |
| **`OnSubmergedHour`** | Each in-game hour submerged underwater | Hours elapsed | Diving, Aquatic Survival |
| **`OnClimbingHour`** | Each in-game hour climbing | Hours elapsed | Mountaineering, Acrobatics |
| **`OnLevitatingHour`** | Each in-game hour levitating | Hours elapsed | Flight Mastery, Thaumaturgy |
| **`OnCrouchingHour`** | Each in-game hour moving while crouched | Hours elapsed | Subterfuge, Stalking |
| **`OnFastTravel`** | Fast travel completes | `1` | Navigation, Cartography |
| **`OnTravelMapOpened`** | Player opens the world Travel Map | `1` | Navigation, Geography |
| **`OnAutomapOpened`** | Player opens the interior/dungeon Automap | `1` | Cartography, Dungeoneering |
| **`OnExteriorMapOpened`** | Player opens the town/exterior Automap | `1` | Cartography, Navigation |
| **`OnJournalOpened`** | Player opens the Quest Journal / Notebook | `1` | Scholarship, Investigation |
| **`OnBuildingDiscovered`** | Player discovers a named building in a town | `1` | Cartography, Scouting, Urban Lore |
| **`OnBuildingDiscovered:<BuildingTypes>`** | Specific `DFLocation.BuildingTypes` discovered (`Tavern`, `GuildHall`, `Temple`, `GeneralStore`, `Alchemist`, `Armorer`, `WeaponSmith`, `Bank`, `Library`, `Bookseller`, `ClothingStore`, `FurnitureStore`, `GemStore`, `PawnShop`, `Palace`, etc.) | `1` | Urban Exploration, Merchant Lore, Religion |
| **`OnRegionChanged`** | Player crosses into a different province/region | `1` | Geography, Lore, Diplomacy |
| **`OnClimateChanged`** | Player enters a different climate zone | `1` | Survival, Acclimatization |
| **`OnEnterLocation` / `OnExitLocation`** | Entering/exiting a town or dungeon exterior area | `1` | Exploration, Cartography |
| **`OnEnterInterior` / `OnExitInterior`** | Entering/exiting a building interior | `1` | Urban Stealth, Burglary |
| **`OnEnterDungeon` / `OnExitDungeon`** | Entering/exiting a dungeon | `1` | Dungeoneering, Spelunking |
| **`OnRestCompleted`** | Player finishes resting | Hours rested | Camping, Meditation, Field Craft |
| **`OnLoiterCompleted`** | Player finishes loitering | Hours loitered | Observation, Stakeout |
| **`OnRoomRented`** | Player rents or extends a tavern room | `1` | Hospitality, Travel Lore |
| **`OnTavernEatOrDrink`** | Player orders food or drink at a tavern | `1` | Gastronomy, Carousing |
| **`OnExhausted`** | Player collapses from fatigue exhaustion | `1` | Endurance, Hardiness |
| **`OnBeastFormTransformed`** | Player transforms into werewolf/wereboar form | `1` | Lycanthropy Mastery, Bestial Fury |
| **`OnWeatherChanged`** | Weather changes | `1` | Weather Lore, Druidism, Survival |
| **`OnWeather:<WeatherType>`** | Specific weather (`Sunny`, `Cloudy`, `Overcast`, `Fog`, `Rain`, `Thunder`, `Snow`) | `1` | Storm Calling, Frost Survival |
| **`OnSeasonChanged`** | Season changes (`Spring`, `Summer`, `Fall`, `Winter`) | `1` | Druidism, Agriculture, Survival |
| **`OnSeason:<Seasons>`** | Specific season (`OnSeason:Spring`, `OnSeason:Summer`, `OnSeason:Fall`, `OnSeason:Winter`) | `1` | Seasonal Lore, Foraging |
| **`OnDawn` / `OnDusk`** | Sunrise (`6:00`) / Sunset (`18:00`) | `1` | Astromancy, Vampirism, Lycanthropy |
| **`OnMidday` / `OnMidnight`** | Noon (`12:00`) / Midnight (`0:00`) | `1` | Ritualism, Druidism, Nightblade |
| **`OnNewHour` / `OnNewDay`** | Every in-game hour / every in-game day | `1` | Passive Study, Meditation |
| **`OnPlayerLevelUp`** | Player character gains a level | Levels gained | Prestige, Heroism, Veteran Lore |
| **`OnVanillaSkillLevelUp`** | Any vanilla skill gains a permanent point | Levels gained | Polymath, Jack-of-All-Trades |
| **`OnVanillaSkillLevelUp:<Skill>`** | Specific vanilla skill gains a permanent point | Levels gained | Weapon Mastery, Synergy |

---

## 7. Vanilla Skill Uses & Custom Mod Events

| Event Key | When It Fires | `incomingAmount` | Ideal Custom Skills |
| :--- | :--- | :--- | :--- |
| **`OnVanillaSkill:<Skill>`** | Specific vanilla skill gains uses (`ShortBlade`, `LongBlade`, `Destruction`, `Medical`, etc.) | Delta uses | Hybrid / Synergy skills |
| **`<AnyCustomEventKey>`** | Fired by third-party mods via `SendModMessage("CustomSkillFramework", "FireEvent", ...)` | Custom `short` | Mod-specific mechanics |
