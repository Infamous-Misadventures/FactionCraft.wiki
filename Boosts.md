Boosts have been added to give small upgrades to mobs and make them more dangerous as the raid and the waves go on.

## Vanilla Boosts
Following Boosts have all been defined in the `minecraft` namespace. Their intent is to offer a base set of vanilla boosts.
- **Attributes**
  - 
- ****:

## Rarity
All boosts are assigned a default rarity. This rarity translates into a weight, used with a weighted randomizer to choose which random boost to apply. Following rarities are recognized:
- **common**: *Weight: 10*
- **uncommon**: *Weight: 5*
- **rare**: *Weight: 2*
- **very_rare**: *Weight: 1*
- **none**: *Weight: 0*, this special case can NEVER be randomly assigned. You either have to make it a mandatory boost or override its rarity. Useful for making more unique boosts that should only apply to a specific mob or faction. For example, a unique set of armor.
## Distribution Type