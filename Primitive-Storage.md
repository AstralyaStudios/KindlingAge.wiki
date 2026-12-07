![Enchanted Plants](https://github.com/user-attachments/assets/49c559de-9ecd-4f2c-8e15-be95a26e2acd)

---

Kindling Age introduces two primitive storage solutions designed around direct interactions rather than traditional inventory interfaces.

Wicker Baskets provide stationary storage within a camp, while Crude Bags allow players to carry additional resources during exploration.

---

## Wicker Basket

The Wicker Basket is a stationary storage container that physically displays its contents when opened.

It features eight independent storage positions, each capable of holding a full stack of items.

### Usage

| Interaction | Function |
| :--- | :--- |
| Sneak + Right-click | Open or close the basket. |
| Right-click with an Item | Insert items into the targeted position. |
| Right-click with an Empty Hand | Retrieve items from the targeted position. |

The basket must be open to insert or retrieve items.

Closing the basket conceals its contents without removing them.

### Properties

| Property | Value |
| :--- | :--- |
| Storage Positions | 8 |
| Capacity per Position | 1 Full Stack |
| Visible Contents | Yes, when open |
| Comparator Support | Yes |
| Inventory Interface | None |

Wicker Baskets are particularly useful for organizing materials, food, and equipment around a camp.

---

## Crude Bag

The Crude Bag is a portable storage item that functions similarly to a vanilla Bundle, but with a smaller capacity.

It allows different types of items to be stored together, making it useful for gathering resources and carrying supplies.

### Usage

The Crude Bag uses Bundle-style inventory interactions to insert and retrieve items.

Its tooltip displays a preview of the stored contents, while its capacity indicator shows how much space remains available.

### Properties

| Property | Value |
| :--- | :--- |
| Storage Capacity | 32 Units |
| Mixed Item Storage | Yes |
| Contents Preview | Yes |
| Nested Bags and Bundles | Not Supported |
| Inventory Interface | None |

Storage capacity is determined by the maximum stack size of each stored item, following Bundle-style item weighting.

For example, a Crude Bag can hold up to 32 items that normally stack to 64.

---

## Storage Comparison

| Property | Wicker Basket | Crude Bag |
| :--- | :--- | :--- |
| Storage Type | Stationary | Portable |
| Capacity | 8 Full Stacks | 32 Units |
| Contents Display | Physical | Tooltip |
| Interaction | Direct Block Interaction | Bundle-style |
| Primary Use | Camp Organization | Exploration and Gathering |

---

### Related Mechanics

* **[Crafting Materials](Crafting-Materials)** — Materials used to craft primitive storage.
* **[Tools and Gathering](Tools-and-Gathering)** — Collecting resources.
* **[Campcraft](Campcraft)** — Establishing and organizing a camp.