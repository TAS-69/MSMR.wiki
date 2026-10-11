# Switch gear. Move the right stuff.

## Transfer all, without transferring the wrong stuff

Open a chest. The two small arrows above it do the rest:

| Button | Action |
| --- | --- |
| **↑** | Inventory → chest, including hotbar items |
| **↓** | Chest → inventory |

![Actual chest transfer controls](https://raw.githubusercontent.com/TAS-69/MSMR/main/docs/images/quick-transfers.png)

**Only allowed items move.** Destination whole-container filters, individual slot rules, stack caps, normal stack sizes, and available space all apply. Reserved matching slots are preferred. Blocked items and unmovable remainders stay at the source. Taking an item out does not apply the source's insertion filter.

Chest filters apply when moving into the chest. Player filters apply when moving into your inventory. Double-chest halves keep their independent saved rules. Other supported generic chest menus can use the arrows too; persistent block profiles still require an identified chest or barrel.

Toggle each direction separately in **Advanced → Transfers & sorting**. These features work with a client-only installation on ordinary servers; Fabric API is not required.

## One click to change gear

Save your player setup in **Advanced → Profiles → Saved player profiles**. Up to five profile shortcuts appear beside the inventory automatically. Click one to activate its whole-inventory and saved slot rules.

![Actual quick-profile panel](https://raw.githubusercontent.com/TAS-69/MSMR/main/docs/images/quick-profiles.png)

**Mining:** pickaxe in hotbar slot 1.<br>
**Combat:** sword in hotbar slot 1.<br>
**Switch:** MSMR moves the matching item there and arranges the remaining inventory.

If a reserved item is absent, the slot is left empty and its former contents move to another allowed slot. Full inventories can swap tools without an empty buffer slot. If no complete allowed arrangement can hold every item, MSMR leaves the items in place and reports that more space is needed. Profile rules still switch.

Sorting uses movement-enabled rules. Enable **Inventory moves** on a slot rule if you want it to guide arrangement. Components, names, enchantments, durability, and item counts are retained. Different component stacks are kept separate.

**Advanced → Profiles → Arrange on profile switch** toggles automatic arrangement. **Advanced → Transfers & sorting → Arrange inventory now** runs it manually. Chest contents and chest profiles are unaffected by player-profile arrangement.

## Your shortcuts, your style

**Advanced → Profiles → Shortcut letters, icons & colours**

![Actual shortcut appearance editor](https://raw.githubusercontent.com/TAS-69/MSMR/main/docs/images/profile-customization.png)

Choose a saved profile, then pick:

- **One letter or number**, or **Choose icon** for one item picture.
- A **background colour** from the palette, or an exact `#RRGGBB` colour.
- **On quick panel: ON/OFF** to show or hide that shortcut.

Changes save automatically. New profiles start with their first letter or number and a random palette colour. Five shortcuts maximum; additional profiles remain available in the saved-profile menu. Deleting a displayed profile makes room for another saved profile. Shortcut appearances remain independent of saved inventory rules.

Toggle the entire panel in **Advanced → Profiles → Quick profile panel**. Hiding it keeps profiles, appearances, and rules intact.

Empty the cursor before a transfer or automatic arrangement. Inventory clicks are temporarily locked during a move. If the server changes an expected stack, MSMR stops; inspect any remaining cursor item before continuing. Closing the menu interrupts the operation using normal game behavior.

With compatible server support, these tools use a single server-handled operation against live inventories, with acknowledgements and duplicate-request protection. Shared chest rules also apply to hoppers and other players. [Multiplayer & automation →](Multiplayer-and-Automation)
