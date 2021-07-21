This syntax is used all over the codebase, but there are two locations that hold the majority of them: [ModParser](../tree/master/src/Modules/ModParser.lua) and [Skill Stats](../tree/master/src/Data/SkillStatMap.lua).

The standard format of a mod looks like this: `mod(ModName, ModType, Value, source, modFlags, keywordFlags, extraTags)`  See the function declaration [here](../tree/master/src/Modules/ModTools.lua#L20-L46)

### ModName
Used as a key, so you can reference this mod elsewhere in PoB.  Can really be anything, but look around the codebase to find ones you need (e.g. "Damage", "Life", "PhysicalDamageGainAsLightning", etc)
### ModType
- "BASE": used for flat values that add to other base values (e.g. Flat added damage, flat life, flat evasion)
- "INC": used for increased and reduced mods that stack additively.  Use a negative value to represent "reduced".
- "MORE": used for more and less mods that stack multiplicatively.  Use a negative value to represent "less".
- "OVERRIDE": used when you want to ignore any calculations done on this mod and just use the value (e.g. "your resistances are 78%" from Loreweave)
- "FLAG": used for conditions.  Value will be true/false when this type is used.
### Value
This represents the raw value of the mod.  When it's used in the skills to map from the skill data, this will be `nil`, as it pulls the number from the gem based on the level.
### Source
This is where the mod comes from.  Often it will be automatically filled in, coming from a tree node, gem, or item.  If you do need to specify it for some reason, it's a string, and you can use "Tree:[nodeId]" as a special value to show a tree inset on hover.
### Mod Flags
These are bitwise flags that say what the mod can apply to.  See a full list [here](../tree/master/src/Data/Global.lua) under `ModFlag`.  If you want to use several flags at once, make use of `bit.bor` and `bor` (ModParser.lua uses this alias) to combine them.
### Keyword Flags
These function similarly to the mod flags, and use the `KeywordFlag` group in `Global.lua`.  These are based off of the flags on the gem itself?
### Extra Tags
Often a mod will only apply if the enemy is bleeding, if you have frenzy charges, or other conditions.  The syntax for that depends heavily on the first parameter, "type".  Some parameters, like `actor` or `neg` can be used on all of the types.  Below are different types and the other parameters they need to function.

* Condition: Used for conditions on the player that need to be in place before the mod applies (e.g. CritRecently, Shocked, etc.)
    * var: Contains the name of the condition
    * neg: (defaults to false) Boolean that negates the condition
    * In order to set a condition, use "Condition:[name]" as a FLAG mod
* ActorCondition: Used for conditions on an enemy or a minion.
    * var: Contains the name of the condition
    * neg: (defaults to false) Boolean that negates the condition
    * actor: Can be "enemy" or "parent".  "parent" is used when giving a mod to a minion that is based on a condition on the player (its controller).  e.g. `mod("MinionModifier", "LIST", { mod = mod("Damage", "INC", num, { type = "ActorCondition", actor = "parent", var = "HavePhysicalGolem" }) }, { type = "SkillType", skillType = SkillType.Golem }),`
* Multiplier: Multiplies the mod by this variable
    * var: mod to multiply by
    * limit: The maximum number the mod can go up to
    * limitTotal: boolean that changes the behavior of limit to apply after multiplication.  Defaults to false.
* MultiplierThreshold: Similar to a condition that only applies when the variable is above a specified threshold
    * var: name of the mod
    * threshold: number to reach before the mod applies
* PerStat: Similar to Multiplier, but is used for character stats instead of arbitrary multiplier like number of sockets
    * stat: The stat to multiply by
    * div: Defaults to 1.  Divide by this number after calculation, rounding down.  Useful for mods that say "per 5 strength", for example
* StatThreshold: Similar to MultiplierThreshold
    * stat: The name of the stat
    * threshold: number to reach before the mod applies
* PercentStat: Used for mods based on percentages of other stats (e.g. Agnostic)
    * stat: The name of the stat
    * percent: value of the percent
* SkillType: This type is for mods that affect all skills of a certain type
    * skillType: An enum value in Global.lua
* SkillName: Similar to SkillType, but specifies the name of the skill, usually for enchantments
    * skillName: The English name of the skill (e.g. "Decoy Totem")
* DistanceRamp: A rare type that is used on skills and effects that do different things at different distances from the character
    * ramp: Numbers to multiply the mod by at different distances.  e.g. `ramp = {{35,0},{70,1}}` means the mod does nothing at 35 units, but has its full value at 70 units.
