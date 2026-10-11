# More control, when you want it

**Inventory → sliders tab**, or **Pickup filters → Advanced...**. Choose **Filters & slots** for rule editing, **Profiles** for saved setups and shortcuts, or **Transfers & sorting** for movement tools.

![Advanced tools](https://raw.githubusercontent.com/TAS-69/MSMR/main/docs/images/advanced-tools.png)

## Tags & categories

Open **Filters & slots → Inventory rules, tags & groups → Find tags / groups**. An identified chest shows **Chest rules, tags & groups** instead.

Search friendly names or IDs. Tabs separate **Items**, **Blocks**, **Tags**, **Block tags**, **Groups**, and **Chosen**. **Held tags** finds tags containing your selected hotbar item.

![Tag search for logs](https://raw.githubusercontent.com/TAS-69/MSMR/main/docs/images/tag-lookup.png)

**Groups:** swords, seeds, pickaxes, axes, shovels, hoes, tools, armor, food, blocks, and logs. Tags and modded-item matches depend on the current world/server.

**Pickups** and **Inventory moves** have separate switches. Turn on the actions you want each rule to affect.

## Reserve a slot

**Advanced → Filters & slots → Edit individual slots → click a slot.**

![Pickaxes-only slot](https://raw.githubusercontent.com/TAS-69/MSMR/main/docs/images/slot-rules.png)

Choose **Allow selected**, then an item, tag, or group. **Use slot item** reserves it for the item already there. Changes apply automatically. **Done** returns; **Done** on the inventory exits slot-edit mode.

- **Stack limit:** `0` uses the normal stack size. A custom cap cannot raise that maximum.
- **Copy / Paste rule:** includes entries, mode, cap, and action switches.
- **Right-drag:** paint a copied rule over several slots in edit mode.
- **Fill reserved slots:** move matching items into reserved player slots.

**Transfers & sorting** contains the two chest-transfer toggles, **Arrange inventory now**, and **Fill reserved slots**. **Profiles** contains the quick-panel and automatic-arrangement toggles. [Sorting & transfers →](Sorting-and-Transfers)

Whole-inventory and destination-slot rules must both allow insertion. Taking items out remains possible. Supported shift-click transfers prefer reserved slots and respect caps.

**Player rules persist.** Chests, trapped chests, and barrels save their own [persistent setups](Chest-Filters). Hopper, shulker-box, and dispenser slot rules last for the open menu. Armor/offhand are outside the editable player slots. Arrangement applies to player inventory. [Shared automation rules require server support](Multiplayer-and-Automation).

<details>
<summary><strong>Power users: exact expressions & limits</strong></summary>

Use **Edit IDs** for comma-separated entries:

| Entry | Matches |
| --- | --- |
| `minecraft:stick` | Sticks |
| `#minecraft:logs` | The logs item tag |
| `#block:minecraft:mineable/pickaxe` | Block items in that block tag |
| `@pickaxes` | All matching pickaxes |
| `@seeds` | All matching seeds |

Up to **64 entries** per rule. Stack-limit input: **0–99**. Invalid partial edits keep the last valid rule. Arbitrary NBT/component predicates are outside 0.10.0.

Movement controls are client-side guards. Drag-distribution is blocked while movement filters are active; specialized menus may need manual placement.

</details>
