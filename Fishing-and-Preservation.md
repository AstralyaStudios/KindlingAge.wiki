![Fishing](https://github.com/user-attachments/assets/be159fe6-0552-4550-b7a7-d338e2fcf947)

---

Fishing and preservation allow players to obtain food and process resources while maintaining their camp.

Fish Traps provide a passive source of fish, while Drying Racks allow players to preserve food and produce Leather without requiring fuel.

---

## Fish Trap

The Fish Trap is a primitive fishing device that catches fish over time using Wild Seeds as bait.

### Usage

1. Place a Fish Trap in water.
2. Insert Wild Seeds as bait.
3. Allow the Fish Trap to catch fish over time.
4. Retrieve the caught fish.

The Fish Trap must be waterlogged, contain bait, and have sufficient space for additional catches.

Bait and caught fish are accessed through separate interaction areas.

### Catch Distribution

The type of fish caught depends on the biome in which the Fish Trap is placed.

| Biome | Catch |
| :--- | :--- |
| Rivers | Salmon |
| Oceans | Cod |
| Other Biomes | Cod or Salmon (50% each) |

### Properties

| Property | Value |
| :--- | :--- |
| Maximum Bait Capacity | 8 Wild Seeds |
| Maximum Catch Capacity | 16 Fish |
| Default Catch Interval | 1 minute |
| Bait Consumed per Catch | 1 Wild Seed |

Fish Traps can store mixed catches.

Active Fish Traps occasionally produce bubbles, with additional splash and sound effects whenever a fish is caught.

The catch interval can be adjusted through the configuration.

---

## Drying Rack

The Drying Rack is used to preserve food and process materials through natural drying.

It features **six independent drying positions**, allowing multiple items to be processed simultaneously.

### Usage

Right-click an available drying position with an eligible item to begin drying.

Once processing is complete, retrieve the resulting item by interacting with its position.

Drying Racks do not require fuel, sunlight, heat, or specific weather conditions.

### Drying Recipes

| Input | Output | Duration |
| :--- | :--- | :---: |
| **Raw Meat** | Jerky | 4 minutes |
| **Raw Fish** | Dried Fish | 4 minutes |
| **Kelp** | Dried Kelp | 2 minutes |
| **Soaked Hide** | Leather | 4 minutes |

Soaked Hide must first be obtained by washing Rotten Flesh in a Clay Pot.

### Version Differences

* **1.21.1:** Raw meat and fish eligibility is determined through shared item tags, allowing additional ingredients to be introduced through datapacks.
* **1.20.1:** Drying recipes explicitly specify eligible vanilla meats and fish.

---

### Related Mechanics

* **[Crafting Materials](Crafting-Materials)** — Obtaining Wild Seeds and Soaked Hide.
* **[Food](Food)** — Nutritional properties of preserved food.
* **[Pottery](Pottery)** — Processing Rotten Flesh into Soaked Hide.
* **[Configuration](Configuration)** — Customizing Fish Trap catch intervals.