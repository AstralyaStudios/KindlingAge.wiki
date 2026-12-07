Kindling Age provides several configuration options that allow players and modpack creators to customize primitive survival, resource gathering, and campcraft.

---

## Configuration Files

| Mod Loader | Configuration File |
| :--- | :--- |
| **Fabric** | `config/kindlingage-common.properties` |
| **Forge / NeoForge** | `config/kindlingage-common.toml` |

All durations are measured in game ticks, with 20 ticks equivalent to one second under normal game conditions.

---

## Tools

| Setting | Default | Range | Description |
| :--- | :---: | :---: | :--- |
| `huntingSpearSmallGameDamageMultiplier` | 1.5 | 1–10 | Damage multiplier applied when a thrown Hunting Spear hits small game. |
| `huntingSpearSmallGameDamageBonus` | 0.0 | 0–100 | Additional damage applied when a thrown Hunting Spear hits small game. |

---

## Blocks

| Setting | Default | Range | Description |
| :--- | :---: | :---: | :--- |
| `wetClayPotDuration` | 2400 | 200–72000 | Base curing duration of a Wet Clay Pot (2 minutes by default). |
| `fishTrapCatchInterval` | 1200 | 100–72000 | Time between Fish Trap catches (1 minute by default). |

---

## Progression

| Setting | Default | Description |
| :--- | :---: | :--- |
| `preventHandBreakingLogs` | false | Requires an appropriate woodcutting tool to harvest logs until the player reaches the New Age. |

---

## Hearth

| Setting | Default | Range | Description |
| :--- | :---: | :---: | :--- |
| `hearthFuelDuration` | 6000 | 1–1728000 | Burn duration provided by one Kindling (5 minutes by default). |
| `hearthCookingMultiplier` | 1.5 | 0.1–10 | Multiplier applied to standard Campfire recipe durations when cooking on a Hearth Pit. |

The maximum Hearth Pit fuel capacity is equivalent to eight Kindling.

A higher cooking multiplier increases cooking duration, while a lower multiplier reduces it.

---

## Camp

| Setting | Default | Range | Description |
| :--- | :---: | :---: | :--- |
| `activeCampRadius` | 16 | 1–64 | Radius of an Active Camp, measured in blocks. |
| `activeCampSpawnProtection` | true | — | Prevents natural monster spawning within Active Camps. |

Disabling spawn protection does not disable the sleeping functionality provided by Active Camps.

---

## Gathering

| Setting | Default | Range | Description |
| :--- | :---: | :---: | :--- |
| `wildSeedDropChance` | 0.5 | 0–1 | Chance of obtaining Wild Seeds when using a Flint Knife on eligible flowers. |
| `gravelWashingSuccessChance` | 0.5 | 0–1 | Chance of obtaining Flint when washing Gravel in a Clay Pot. |

Probability values range from 0.0 (0%) to 1.0 (100%).

---

## Version Differences

Some configuration options use different names between Minecraft versions.

| Minecraft 1.21.1 | Minecraft 1.20.1 |
| :--- | :--- |
| `tools.huntingSpearSmallGameDamageMultiplier` | `tools.smallGameDamageMultiplier` |
| `tools.huntingSpearSmallGameDamageBonus` | `tools.smallGameDamageBonus` |
| `blocks.fishTrapCatchInterval` | `blocks.catchInterval` |

These options serve the same purpose and share the same default values.

---

### Related Mechanics

* **[Tools and Gathering](Tools-and-Gathering)**
* **[Campcraft](Campcraft)**
* **[Pottery](Pottery)**
* **[Fishing and Preservation](Fishing-and-Preservation)**
* **[Advancements](Advancements)**