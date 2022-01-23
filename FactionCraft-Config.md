This page lists all config options you can tweak to control the way FactionCraft functions.
For the most up to date list, always refer to the contents of the .toml file.

## Factions
- **disabledFactions**: A list of disabled factions., Defaults to the internal testing factions.

## Standard Raid Calculations
- **disableFactionRaids**: Disables faction raids. Default false
- **targetStrengthDifficultyMultiplierEasy**: The multiplier applied to target strength for Easy difficulty. 0 disables difficulty based multipliers. Default -0.1
- **targetStrengthDifficultyMultiplierNormal**: The multiplier applied to target strength for Normal difficulty. 0 disables difficulty based multipliers. Default 0.0
- **targetStrengthDifficultyMultiplierHard**: The multiplier applied to target strength for Hard difficulty. 0 disables difficulty based multipliers. Default 0.1
- **numberWavesEasy**: The number of waves for Easy difficulty. Default 2
- **numberWavesNormal**: The number of waves for Normal difficulty. Default 4
- **numberWavesHard**: The number of waves for Hard difficulty. Default 6
- **waveTargetStrengthSpread** The amount the the target strength can fluctuate per wave. Default 0.1
- **baseWaveMultiplier**: The multiplier for the target strength for the first wave. 1.0 disables Starting wave multiplier. Default 0.6
- **multiplierIncreasePerWave**: The amount the multiplier for the target strength increases per wave. 0.0 removes increase per wave. Default 0.15
- **multiplierIncreasePerBadOmen**: The multiplier per bad omen level for the target strength. 0.0 removes increase Bad Omen impact. Default 0.1

## Village Raid Target Calculations
- **villageRaidVillagerWeight**: The amount that 1 villager adds to the strength of a village. Default 1
- **villageRaidIronGolemWeight**: The amount that 1 Iron Golem adds to the strength of a village. Default 2
- **villageRaidTargetStrengthMultiplier**: Applied to the target strength of the village, multiplies the target strength and rounds down. Vanilla villages have a target strength between 6 and 16. Default 1.0F
- **villageRaidAdditionalWaveChance**: Additional waves is calulcated by applying this value to target strength of the village. Default 0.08F

## Player Raid Target Calculations
- **playerRaidTargetStrengthMultiplier**: Applied to the target strength of the player, multiplies the target strength and rounds down. Default 1.0F

## Patrols Config
- **disableFactionPatrols**: Disables faction patrols (and such, faction raids). Default false.
- **spawnChanceOnSpawnAttempt**: The chance a patrol spawns on a spawn attempt. Vanilla default is 0.2 Default 0.4
- **tickDelayBetweenSpawnAttempts**: This value plus the variable version together make up the time between two spawn attempts. Vanilla default 12000, Default 6000
- **variableTickDelayBetweenSpawnAttempts**: A random value between 0 and this value is added to the static delay to determine total delay. Vanilla default is 1200. Default 1200
- **daytimeBeforeSpawning**: Ingame daytime before patrols start spawning. Vanilla is 24000L equivalent of 5days. Default 24000L
- **disableVanillaPatrols**: Disables vanilla patrols (and such, vanilla raids). Default true.
