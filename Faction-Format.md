Here you will find a description on how to configure 1 complete faction file. Be aware that many fields are optional. Leaving them out will select a sensible default, often equal to the vanilla raid.

Relations, boosts and entities are mergeable. This means that if your datapack contains a file with the same name and path, the lists will be combined into an expanded faction. Mod makers and modpack makers can use this to add mobs from other mods to the vanilla illager faction, for example.

## Fields
- **name**: The resource location of the current file. Should be something like `namespace:filename`, where namespace is the namespace folder in which the file with this filename exists.
- **replace**: If this file should replace all other definitions. Use this to completely change a faction. if this is false, only relations, boost config and entities will be merged.  
- **banner**: Optional, a banner pattern NBT that is used as the banner carried by leader mobs. See below for an example
- **relations**: Relations this faction has with other factions. No relations are added by default. Factions without a relationship interact as they would in vanilla.
  - **enemies**: Will attack these on sight, with the same priority as attacking the player.
  - **allies**: Can not accidentally damage these.
- **raid_config**: Optional, Configuration specific for a raid. Defaults to a vanilla raid configuration.
  - **name_alt**: Optional, translation for the raidbar, defaults to _event.minecraft.raid_ . Also see [Language](https://minecraft.fandom.com/wiki/Resource_Pack#Language) on Fandom site
  - **victory_alt**: Optional, translation for the victory raidbar, defaults to _event.minecraft.raid.victory_ . Also see [Language](https://minecraft.fandom.com/wiki/Resource_Pack#Language) on Fandom site
  - **defeat_alt**: Optional, translation for the defeat raidbar, defaults to _event.minecraft.raid.defeat_ . Also see [Language](https://minecraft.fandom.com/wiki/Resource_Pack#Language) on Fandom site
  - **mobs_fraction**: Optional, the percentage of a raid target's strength used for mobs, the leftover being used for boosts. Defaults to 0.7
  - **wave_sound**: Optional, Sound to be played when a wave starts. Defaults to the Raid horn sound. Also see [Sounds](https://minecraft.fandom.com/wiki/Resource_Pack#Sounds) on Fandom site
  - **victory_sound**: Optional, Sound to be played when a raid is won. Defaults to the Raid horn sound. Also see [Sounds](https://minecraft.fandom.com/wiki/Resource_Pack#Sounds) on Fandom site
  - **defeat_sound**: Optional, Sound to be played when a raid is lost. Defaults to the Raid horn sound. Also see [Sounds](https://minecraft.fandom.com/wiki/Resource_Pack#Sounds) on Fandom site
- **boosts**: Optional, the configuration of boosts for this faction. Will be combined with entity specific config to determine actual boosts.
  - **distribution**: Optional, one of `random`, `uniform_all`, `uniform_type`. See [Boost Distribution Type](Boosts#Distribution Type). Defaults to `random`.
  - **mandatory**: Optional, list of boosts applied to all entities of this faction. 
  - **whitelist**: Optional, list of boosts from which entities from this faction can choose. If empty, allows all with a [rarity](Boosts#Rarity).
  - **blacklist**: Optional, list of boosts that entities from this faction can not receive.
  - **rarity_overrides**: Optional, list of boosts that should have a different rarity for entities of this faction.
    - **boost**: the boost for which the rarity changes.
    - **rarity**: the new rarity, irrelevant if rarity_weight is given.
    - **rarity_weight**: a direct value instead of a rarity for the boost. 
- **entities**: A list of [FactionEntityTypes](Faction-Entity-Type-Format.md).
- **activation_advancement**: An advancement that any player on the server must have achieved before this faction becomes active.

## Examples
Examples of the latest version can always be found in the 2 following locations:
### Illager Faction
ResourceLocation is `minecraft:illager` 

[https://github.com/Patrigan/FactionCraft/blob/master/src/main/resources/data/minecraft/faction/illager.json](https://github.com/Patrigan/FactionCraft/blob/master/src/main/resources/data/minecraft/faction/illager.json)
### Undead Faction
ResourceLocation is `faction_craft:undead`

[https://github.com/Patrigan/FactionCraft/blob/master/src/main/resources/data/faction_craft/faction/undead.json](https://github.com/Patrigan/FactionCraft/blob/master/src/main/resources/data/faction_craft/faction/undead.json)