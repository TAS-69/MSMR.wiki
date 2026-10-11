# A different job for every chest

**Building blocks here. Farming supplies there. Each chest remembers.**

![Chest-specific filters](https://raw.githubusercontent.com/TAS-69/MSMR/main/docs/images/chest-filters.png)

## Set it once

**①** Open a chest and click its **MSMR tab**.<br>
**②** Click **+ Add items** and choose what belongs.<br>
**③** A fresh selection starts in **Only** mode. Changes save automatically.

| Mode | This chest accepts |
| --- | --- |
| **Only** | Selected items, tags, or categories |
| **Block** | Everything except selected entries |
| **All** | Everything; keep the selection for later |
| **None** | No inserted items |

**ON / Paused** controls the whole-chest filter. Individual slot rules stay separate. Taking items out is always possible.

## Your chest. Its own setup.

Whole-chest rules and individual chest-slot rules are saved automatically. Closing the chest, changing player profiles, reconnecting, or restarting keeps them intact.

**Advanced → Filters & slots → Chest rules, tags & groups** adds categories and smart lookup. **Edit individual slots** reserves specific slots and sets stack caps. **Reset chest filters** clears the open chest's whole filter and slot rules.

The **↑ / ↓ arrows above the chest** transfer all allowed items in either direction while respecting destination filters and caps. [Sorting & transfers →](Sorting-and-Transfers)

Player-inventory rules still apply to player slots. Chest rules apply to chest slots. Saving or switching a named player profile never replaces chest rules.

## Double chests & barrels

**Normal chests, trapped chests, and barrels** have persistent setups. Double-chest slots stay attached to their physical half when opened from either side or split apart.

Whole-chest edits on a double chest apply to both halves. If two joined halves have different whole-chest rules, the screen reports this; their existing rules stay active until you edit them.

## Where they're saved

Settings are local to your client in **`config/msmr-client.json`**, separated by world/server, player, dimension, block type, and position. No server mod or Fabric API is needed for chest persistence.

Observed chest removal clears its saved setup. A chest moved to a different position gets a different setup. If replacement happens while you are offline or the area is unloaded, the client cannot identify a new chest of the same type at the same position; use **Reset chest filters** to start fresh.

These rules govern your manual and supported shift-click transfers. Other players, hoppers, and server-driven changes remain server-controlled. Ender chests, chest minecarts, and unrecognized menus do not receive persistent block profiles; other supported containers retain session-only slot rules.
