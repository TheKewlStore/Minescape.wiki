# Intro
The digging skill is intended to supplement and augment the Minecraft digging experience by providing both
rewards and restrictions based on your level in the skill.

# Rewards
## Overview
- [Level-based scaling block breaking speed](#scaling-break-speed)
- [Extra Resource Rewards](#extra-resource-rewards) 
- [Skillcape with Digging Related Perks](#skillcape)
- [Utility](#utility)

## Scaling Break Speed
- Mastery allows breaking blocks at diamond harvest speed without a tool (diamond tools would break even faster).

## Extra Resource Rewards
- Harvesting with a shovel gives a percent chance for drops from a rare loot table
   (wood 0.5%) (stone 2.5%) (iron 5%) (gold 30%) (diamond 15%)
- Drop chances will be further modified by a total of 10% at level 99 (scaling by mastery completion percentage).
- Experience Lamps from breaking blocks
- Extra chances of getting flint out of gravel (100% chance at 99, togglable option to disable this and get gravel again)
- Loot Tables to be determined elsewhere, but with a focus on configurability by users or other modders that interface with the mod.

## Skillcape
The digging skill cape, implemented using the baubles api, will be a body slot bauble, awarded at mastery digging (level 99), and when worn will allow players to break blocks related to digging (dirt, sand, gravel) at extremely fast speeds.

## Utility
- Level 90(?) allows breaking a stack of falling blocks all at once (i.e gravel or sand). (TODO)

# Restrictions
## Overview
- Level 1-15 - Wooden Shovel only (all higher will not break blocks)
- Level 15 - 30 - Stone Shovel and below
- Level 30 - 60 - Iron Shovel and below
- Level 60 - 80 - Gold Shovel and below (gold shovel gets innate bonus to resources yield)
- Level 80 - 99 - All tool types
- Mod makers will be able to define their own level requirements for custom tools.
