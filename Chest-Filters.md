# A different job for every chest

**Building blocks here. Farming supplies there. Each chest remembers.**

![Chest-specific filters](https://raw.githubusercontent.com/TAS-69/MSMR/main/docs/images/chest-filters.png)

## Set it once

**â‘ ** Open a chest and click its **MSMR tab**.<br>
**â‘¡** Click **+ Add items** and choose what belongs.<br>
**â‘¢** A fresh selection starts in **Only** mode. Changes save automatically.

| Mode | This chest accepts |
| --- | --- |
| **Only** | Selected items, tags, or categories |
| **Block** | Everything except selected entries |
| **All** | Everything; keep the selection for later |
| **None** | No inserted items |

**ON / Paused** controls the whole-chest filter. Individual slot rules stay separate. Taking items out is always possible.

## Your chest. Its own setup.

Whole-chest rules and individual chest-slot rules are saved automatically. Closing the chest, changing player profiles, reconnecting, or restarting keeps them intact.

**Advanced â†’ Filters & slots â†’ Chest rules, tags & groups** adds categories and smart lookup. **Edit individual slots** reserves specific slots and sets stack caps. **Reset chest filters** clears the open chest's whole filter and slot rules.

The **â†‘ / â†“ arrows above the chest** transfer all allowed items in either direction while respecting destination filters and caps. [Sorting & transfers â†’](Sorting-and-Transfers)

Player-inventory rules still apply to player slots. Chest rules apply to chest slots. Saving or switching a named player profile never replaces chest rules.

## Double chests & barrels

**Normal chests, trapped chests, and barrels** have persistent setups. Double-chest slots stay attached to their physical half when opened from either side or split apart.

Whole-chest edits on a double chest apply to both halves. If two joined halves have different whole-chest rules, the screen reports this; their existing rules stay active until you edit them.

## Where they're saved

**Singleplayer and supported servers:** rules save in the storage block's own world data. They apply to everyone using that chest, including hoppers and supported inventory APIs. The first editor owns the rules; only that player or a server operator can change them. Shared rules automatically reload when you open the chest. Existing local profiles are imported only on first shared contact with an unconfigured chest. Once shared, stale local cache cannot reapply rules to a replacement.

**Unsupported servers:** settings remain local in **`config/msmr-client.json`**, separated by world/server, player, dimension, block type, and position. No server mod or Fabric API is needed for local chest persistence. Other players and automation cannot be restricted by client-only rules.

Observed removal clears a local setup. Replacements while offline or unloaded cannot be identified by a client-only installation. Shared rules belong to the server's actual block entity, so a removed chest's rules do not attach to an unrelated replacement.

Taking items out remains allowed. Ender chests, chest minecarts, and unrecognized menus do not receive persistent block profiles; other supported containers retain session-only slot rules. [Server requirements, automation & safe transfers â†’](Multiplayer-and-Automation)
