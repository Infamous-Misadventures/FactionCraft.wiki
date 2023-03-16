Here you will find a descript on how to configure 1 entity type for use within a [Faction Format](Faction-Format.md). Be aware that many fields are optional. Leaving them out will select a sensible default.
## Fields
- **entity_type**: The resource location of an entity in the format of `namespace:location`.
- **weight**: A number which determines how likely this entity is to appear.
- **strength**: A number which determines the strength of one individual unit. See [Strength](Strength)
- **rank**: One of `soldier`, `captain`, `general`, `support`, `digger`, `leader`. See [Faction Ranks](Faction-Ranks).
- **maximum_rank**: One of `soldier`, `captain`, `general`, `digger`, `support`, `leader`. Support mobs can not promote and therefore should have `support` here. 
- **boosts**: Configuration for how this mob can receive boosts. These 3 lists are always combined with the lists from the faction's config.
  - **mandatory**: Optional, list of boosts applied to all instances of this entity.
  - **whitelist**: Optional, list of boosts from which instances of this entity. can choose. If empty, allows all with a [rarity](Boosts#Rarity).
  - **blacklist**: Optional, list of boosts that instances of this entity. can not receive.
  - **rarity_overrides**: Optional, list of boosts that should have a different rarity for instances of this entity.
- **minimum_wave**: The first wave this entity type can appear in.
- **maximum_wave**: Optional, the last wave this entity type can appear in.
- **minimum_spawned**: Optional, the minimum number of times this entity type will appear in a wave.
- **maximum_spawned**: Optional, the maximum number of times this entity type can appear in a wave.
- **minimum_omen**: Optional, the minimum level of omen effect required for this entity type to appear in a raid.
- **maximum_omen**: Optional, the entity type cannot appear if the raid is initiated with a omen level.

## Notes
Different Faction Entity Types can be created for the same Minecraft Entity Type. For example, you could create a standard Zombie as a soldier, or a zombie with a mandatory diamond armor boost as a more rare later wave entity. It could also be used to create both different skeleton types, one with a sword and one with a bow.

## Example
See [Faction Format](Faction-Format#Vanilla Example)