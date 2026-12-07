![Campcraft](https://github.com/user-attachments/assets/96395352-43db-4577-91ad-23a0b7d66de1)

***

Campcraft revolves around establishing and maintaining a functional camp. The Hearth Pit serves as its centerpiece, providing warmth, light, food preparation, and protection from natural monster spawning.

Together with the Reed Mat, it allows players to establish a resting place during their earliest days of survival.

---

## Hearth Pit

The Hearth Pit is a primitive alternative to the Campfire, used for cooking food, maintaining an Active Camp, and heating Clay Pots.

### Igniting and Refueling

Right-click a Hearth Pit with Kindling to ignite or refuel it.

| Property | Default Value |
| :--- | :--- |
| Fuel Duration per Kindling | 5 minutes |
| Maximum Fuel Capacity | 8 Kindling |
| Maximum Burn Duration | 40 minutes |
| Light Level (Lit) | 13 |
| Light Level (Unlit) | 0 |

Fuel is consumed continuously, even when the Hearth Pit is not being used for cooking.

As its remaining fuel decreases, the flame visually dwindles before eventually extinguishing.

### Cooking

The Hearth Pit features two cooking slots and supports standard Campfire recipes.

Right-click the Hearth Pit with an eligible food item to begin cooking.

By default, cooking takes **1.5× the duration** of a regular Campfire recipe.

### Pottery

A Clay Pot can be mounted above a Hearth Pit to prepare meals using water and various ingredients.

For more information, visit **[Pottery](Pottery)**.

### Extinguishing

A Hearth Pit can be extinguished using water or by allowing its fuel to run out.

---

## Active Camps

A lit Hearth Pit establishes an Active Camp around itself, providing a resting area for players.

| Property | Default Value |
| :--- | :--- |
| Camp Radius | 16 blocks |
| Natural Monster Spawn Protection | Enabled |
| Reed Mat Sleeping | Enabled within camp |

Active Camps prevent natural monster spawning within their radius. However, existing monsters can still enter the area.

The camp remains active for as long as its Hearth Pit remains lit.

Both the camp radius and spawn protection can be customized through the configuration.

---

## Reed Mat

The Reed Mat is a primitive resting place that allows players to establish a respawn point before obtaining a regular Bed.

Its functionality depends on whether it is located within an Active Camp.

| Location | Functionality |
| :--- | :--- |
| **Inside an Active Camp** | Allows sleeping under normal Minecraft sleep conditions. |
| **Outside an Active Camp** | Sets the player's respawn point without skipping the night. |

Reed Mats are reusable and remain intact after sleeping.

---

### Related Mechanics

* **[Crafting Materials](Crafting-Materials)** — Obtaining Kindling and other camp materials.
* **[Food](Food)** — Primitive food preparation.
* **[Pottery](Pottery)** — Cooking meals over a Hearth Pit.
* **[Configuration](Configuration)** — Customizing fuel duration, cooking speed, and Active Camps.