# Shared chests. Safer moves.

## What needs server support?

| Feature | Client-only on an ordinary server | MSMR on a compatible server |
| --- | :---: | :---: |
| Profiles, shortcut appearance, local movement filters | âœ“ | âœ“ |
| Sorting, quick transfer, reserved-slot filling | Normal game clicks | Server-handled operations |
| Blocking ground pickups | â€” | âœ“ |
| Shared chest rules for other players and automation | â€” | âœ“ |

**Singleplayer includes the server component automatically, without Fabric API.** For remote play, install the matching MSMR version on client and server. Fabric endpoints need Fabric API's networking module; NeoForge includes networking. Support is detected before custom requests are sent.

## The chest makes the rules

Rules save with normal chests, trapped chests, and barrels. Double-chest halves keep their own rules. Hoppers and droppers check insertion rules and stack limits even when nobody has the chest open. Other players obey the same rules, including players without MSMR on their client.

The first player to set a shared profile becomes its **filter owner**. That owner and server operators can edit it. Other players see the shared setup but cannot overwrite it. Removing a filter keeps ownership; an operator can edit the setup if its owner is unavailable. Editing a joined double chest requires permission for both halves. Existing local profiles are imported automatically only on first shared contact with an unconfigured chest. A previously shared profile is never reimported from stale local cache into a replacement chest.

**Taking items out is still allowed.** These are insertion filters, not chest locks. Hoppers, players, and entities can remove items normally; subsequent transfers use the server's current contents.

## Modded inventory tools and mobs

- **Fabric:** inventory transfers through Fabric's transfer API honor the rules and caps. Aborted transactions restore the original inventory.
- **NeoForge:** standard inventory wrappers honor filtered insertion, exact remainders, and simulation without changing contents.
- **Entities:** insertion through vanilla container-transfer helpers follows the same rules. Drops routed through hoppers are filtered at the chest.

Mods that write directly into inventory lists, bypass the standard APIs, or use custom storage systems need their own compatibility integration. Administrative commands and world editing can deliberately change container contents. MSMR does not delete existing items when a filter changes.

## Safe synchronization

Supported servers perform sorting, bulk transfer, reserved-slot filling, and filtered quick-move using live server inventories. Requests identify the player's open menu; they cannot supply arbitrary item stacks or remote block coordinates.

Rules must be acknowledged before an operation starts. Delayed replies retry the **same request ID**, so an operation is not performed twice. Changed menu sessions and stale inventory states are rejected. A stale state is refreshed and retried once; further conflicts leave items untouched. Rule edits use revisions so an older edit cannot overwrite a newer shared setup.

A normal close briefly waits for pending shared-rule edits to be acknowledged. If confirmation times out, reopen the chest to inspect its authoritative setup. Connection changes clear pending client state. Unconfirmed actions never silently switch to a second transfer method. If a reply times out, inspect the current inventory before retrying. Closing the chest can cancel a request that has not run; an already completed server action remains completed.

The chest editor reports shared/local status. **Advanced â†’ Transfers & sorting** shows whether moves are server handled. An unsupported server retains local tools and their normal-click safeguards, but client-only rules cannot control hoppers or other players.
