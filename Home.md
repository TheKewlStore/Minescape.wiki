# Intro
Welcome to the Minescape wiki!
This wiki covers everything related to the minescape mod project, written by TheKewlStore.

# Overview
The main premise of the Minescape mod is to introduce a set of skills into minecraft similar to Runescape (or MCMMO from Bukkit). The ultimate motivation of this mod is to enhance the experience of modded minecraft with an increased sense of progression and goals throughout a playthrough.

# Current Skills
- [Digging](https://github.com/TheKewlStore/Minescape/wiki/Digging-Skill)
- [Attack](https://github.com/TheKewlStore/Minescape/wiki/Attack-Skill)

# Proposed Skills
* [Digging](docs/skills/Digging.MD)
* Mining
* Farming
* Fishing
* Woodcutting
* Athletics
* Dungeonnering
* Herblore
* Crafting
* Smithing?
* Runecrafting
* Prayer

# Combat Stats
Constitution stat
* Melee
  * sword
  * axe
* Ranged
  * bow
  * thrown
* Magic
  * wand
  * staff
* Defense
  * armor
  * shield

# Extensible Skills System
Part of the Minescape mod system is an extensible skills system which allows other mod makers to hook into a Skills interface to create their own custom skills and define the interactions that skill has with players. This system comes with a mechanism to display these skills to users as part of the inventory gui and individual skills have the ability to define rewards and benefits from leveling up these skills.

## Using the system to create a new skill
The first thing to do when creating a new skill to register to the system, other than planning out the mechanics of the skill, is to decide how you will define the skill within the system. You have two options to do this:
1) Create a class extending from the BasicSkill class -- This approach is the simplest approach and gives you the most functionality for free, but takes away some freedom. The BasicSkill class comes with a fixed experience requirement per level approach, containing an array xpLevels which denotes the total xp required for each level. Having this implementation provided takes away a lot of the work of implementing a custom skill, but as mentioned you lose the ability to specify xp requirements by i.e a function approximation.

# Knowledge Base
As this mod development has been a learning process for me, I have been compiling a knowledge base covering any different snags I've run into during development and how I solved them. A lot of the forge library is lacking in documentation and it's generally hard to find answers to specific questions so I'm hoping this knowledge base will help someone else in the future.