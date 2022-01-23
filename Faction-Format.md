Here you will find a descript on how to configure 1 complete faction file. Be aware that many fields are optional. Leaving them out will select a sensible default, often equal to the vanilla raid.
## Fields
- **name**: The resource location of the current file. Should be something like `namespace:filename`, where namespace is the namespace folder in which the file with this filename exists.
- **replace**: If this file should replace all other definitions. Use this to to completely change a faction. if this is false, only boost config and entities will be joined  
- **banner**: Optional, a banner pattern NBT that is used as the banner carried by leader mobs. See below for an example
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
- **entities**: A list of [FactionEntityTypes](Faction-Entity-Type-Format.md).

## Vanilla Example
Example of `vanilla.json`. As boosts are not in vanilla, these are left out.
```json
{
  "name": "minecraft:vanilla",
  "replace": false,
  "banner": {"id":"minecraft:white_banner","Count":1,"tag":{"HideFlags":32,"BlockEntityTag":{"Patterns":[{"Pattern":"mr","Color":9},{"Pattern":"bs","Color":8},{"Pattern":"cs","Color":7},{"Pattern":"bo","Color":8},{"Pattern":"ms","Color":15},{"Pattern":"hh","Color":8},{"Pattern":"mc","Color":8},{"Pattern":"bo","Color":15}]},"display":{"Name":{"color":"gold","translate":"block.minecraft.ominous_banner"}}}},
  "entities": [
    {
      "entity_type": "minecraft:pillager",
      "weight": 100,
      "strength": 1,
      "rank": "soldier",
      "maximum_rank": "general",
      "minimum_wave": 1
    },
    {
      "entity_type": "minecraft:vindicator",
      "weight": 80,
      "strength": 2,
      "rank": "soldier",
      "maximum_rank": "leader",
      "minimum_wave": 2
    },
    {
      "entity_type": "minecraft:evoker",
      "weight": 40,
      "strength": 3,
      "rank": "captain",
      "maximum_rank": "leader",
      "minimum_wave": 5
    },
    {
      "entity_type": "minecraft:witch",
      "weight": 40,
      "strength": 3,
      "rank": "captain",
      "maximum_rank": "leader",
      "minimum_wave": 4
    },
    {
      "entity_type": "minecraft:ravager",
      "weight": 10,
      "strength": 4,
      "rank": "support",
      "maximum_rank": "support",
      "minimum_wave": 4
    }
  ]
}
```