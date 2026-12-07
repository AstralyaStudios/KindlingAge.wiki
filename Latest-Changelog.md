# Kindling Age changelog

### Added

- **Flint knapping and the Flint Pick.** Right-click suitable stone with Flint to make two Flint Flakes, replacing the old crafting recipe. The new Flint Pick can mine iron ore without a wooden or stone pickaxe detour.
- **Active Camps.** A lit Hearth Pit lets nearby Reed Mats follow normal sleep rules and prevents natural monster spawning within 16 blocks by default. Existing monsters can still enter camp.
- **Clay Pot washing and cooking.** Wash Gravel for a chance at Flint or wash Rotten Flesh into Soaked Hide. Mount a pot over a lit Hearth to make Mushroom Stew, Rabbit Stew, or Beetroot Soup, with two bowl servings per batch.
- **A new advancement tree.** Eight advancements guide players from knapping to campcraft and iron, with optional fishing, preservation, and pottery branches. Obtaining an Iron Ingot permanently lifts the optional woodcutting restriction for that player.
- **Roasted Mushrooms** and Spanish translations for Spain and Mexico.

### Changed

- **Gathering is now a direct tool interaction.** Use the Flint Knife on vegetation for Plant Fiber or on small flowers for a chance at Wild Seeds. Use the Flint Hatchet on leaves for sticks. Wild Seeds are now used for bait or roasting, and Roasted Seeds are quick to eat.
- **Hearths burn on a timer.** Each Kindling adds five minutes by default, even while the Hearth is idle. Both cooking slots use Campfire recipes at 1.5× their usual duration by default. A taller smoke column marks camp, and the flame visually dwindles near burnout without reducing light.
- **Reed Mats are reusable.** Away from an Active Camp, a mat sets respawn without skipping the night. Successful sleep at camp leaves the mat intact.
- **Storage is hands-on.** Wicker Baskets have eight visible stack positions and support comparators. Crude Bags use Bundle-style controls and hold half a standard Bundle’s capacity.
- **Fish Traps can hold mixed catches.** Baited, waterlogged traps catch salmon in rivers, cod in oceans, and either fish elsewhere. Active traps occasionally bubble and splash when a fish is caught.
- **Preservation has a new leather route.** Dry Soaked Hide for four minutes to make Leather. The rack also has an updated crafting recipe and clearer insertion, retrieval, and completion feedback.
- **More gameplay settings.** Adjust Hearth burn time and cooking speed, Active Camp radius and spawn protection, Wild Seed drop chance, and Gravel washing odds.

### Fixed

- Reed Scoops can fill from eligible waterlogged blocks and transfer water to and from cured Clay Pots. Failed placements or transfers leave the scoop intact.
- Thrown spears no longer damage multiple targets in one throw. Loyalty return and pickup handling were improved, and spears now have clearer throw and impact sounds and corrected rendering. Riptide and Channeling are excluded from spear enchanting.
- On **1.20.1**, lit Hearth Pits now emit light level 13, including beneath a mounted Clay Pot. The light goes out when the fire is extinguished or fuel runs out. Use a Water Bucket to put out the fire. On **1.21.1**, adding water waterlogs the Hearth, and a mounted Clay Pot blocks campfire contact damage.
- Fixed dedicated-server startup issues on Forge and NeoForge, and corrected the held models for the Flint Knife and Hatchet.

### Compatibility

- **Optional JEI, REI, and EMI support** covers drying, pottery curing, washing and cooking, knapping, and primitive gathering. Hearth information is available alongside Campfire recipes.
- **Farmer’s Delight knife compatibility** comes through the Flint Knife’s shared and Farmer’s Delight knife tags. Drying recipes accept common raw meat and fish tags on **1.21.1** and explicit vanilla ingredients on **1.20.1**.
- **Upgrading an existing world.** Back up your world and configuration before updating. Older baskets retain excess stacks and refill their visible slots as you empty them. Use an older Crude Bag in hand to recover contents that exceed the new capacity. Review your camp settings after updating. The old Reed Mat sleep toggle has been replaced by Active Camp rules, and Clay Pot capacity is now fixed at 2,000 mB.