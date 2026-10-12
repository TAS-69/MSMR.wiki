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

**ON / Paused** controls the whole-chest filter. Individual slot rules stay separate. MSMR insertion filters allow taking items out; server claim and lock permissions still apply.

## Your chest. Its own setup.

Whole-chest rules and individual chest-slot rules are saved automatically. Closing the chest, changing player profiles, reconnecting, or restarting keeps them intact.

**Advanced → Filters & slots → Chest rules, tags & groups** adds categories and smart lookup. **Edit individual slots** reserves specific slots and sets stack caps. **Reset chest filters** clears the open chest's whole filter and slot rules.

The **↑ / ↓ arrows above the chest** transfer all allowed items in either direction while respecting destination filters and caps. [Sorting & transfers →](Sorting-and-Transfers)

Player-inventory rules still apply to player slots. Chest rules apply to chest slots. Saving or switching a named player profile never replaces chest rules.

## Double chests & barrels

**Normal chests, trapped chests, and barrels** have persistent setups. Double-chest slots stay attached to their physical half when opened from either side or split apart.

Whole-chest edits on a double chest apply to both halves. If two joined halves have different whole-chest rules, the screen reports this; their existing rules stay active until you edit them.

## Where they're saved

**Singleplayer and supported servers:** rules save in the storage block's own world data. They apply to everyone using that chest, including hoppers and supported inventory APIs. Supported claims decide who may edit filters. Unclaimed chests retain the first-editor/level-2 operator policy. Both double-chest halves require permission. [Protection & claims →](Protection-and-Claims) Shared rules automatically reload when you open the chest. Existing local profiles are imported only on first shared contact with an unconfigured chest. Once shared, stale local cache cannot reapply rules to a replacement.

**Unsupported servers:** settings remain local in **`config/msmr-client.json`**, separated by world/server, player, dimension, block type, and position. No server mod or Fabric API is needed for local chest persistence. Other players and automation cannot be restricted by client-only rules.

Observed removal clears a local setup. Replacements while offline or unloaded cannot be identified by a client-only installation. Shared rules belong to the server's actual block entity, so a removed chest's rules do not attach to an unrelated replacement.

Taking items out remains subject to normal server permissions. Ender chests, chest minecarts, and unrecognized menus do not receive persistent block profiles; other supported containers retain session-only slot rules. [Server requirements, automation & safe transfers →](Multiplayer-and-Automation)
