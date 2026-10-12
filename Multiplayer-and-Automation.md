# Shared chests. Safer moves.

## What needs server support?

| Feature | Client-only on an ordinary server | MSMR on a compatible server |
| --- | :---: | :---: |
| Profiles, shortcut appearance, local movement filters | ✓ | ✓ |
| Sorting, quick transfer, reserved-slot filling | Normal game clicks | Server-handled operations |
| Blocking ground pickups | × | ✓ |
| Shared chest rules for other players and automation | × | ✓ |

**Singleplayer includes the server component automatically, without Fabric API.** For remote play, install the matching MSMR version on client and server. Fabric endpoints need Fabric API's networking module; NeoForge includes networking. Support is detected before custom requests are sent.

## The chest makes the rules

Rules save with normal chests, trapped chests, and barrels. Double-chest halves keep their own rules. Hoppers and droppers check insertion rules and stack limits even when nobody has the chest open. Other players obey the same rules, including players without MSMR on their client.

**Supported claim permissions govern shared filter editing.** Without a managed claim, the first editor owns the setup and level-2 operators can also edit it. Claim access, filter editing, deposit and withdrawal are checked separately for each server action. Both double-chest halves must permit the action. Revoked access is checked even when the menu stays open; a protection API failure refuses the action safely.

MSMR retains the original owner for unclaimed fallback. Existing local profiles are imported only on first shared contact with an unconfigured chest; stale local cache cannot restore shared rules onto a replacement. Taking items out remains subject to normal claim and chest-lock permissions. Saved MSMR filters govern insertion.

[Protection systems, verification and integration API →](Protection-and-Claims)

## Modded inventory tools and mobs

- **Fabric:** inventory transfers through Fabric's transfer API honor the rules and caps. Aborted transactions restore the original inventory.
- **NeoForge:** standard inventory wrappers honor filtered insertion, exact remainders, and simulation without changing contents.
- **Entities:** insertion through vanilla container-transfer helpers follows the same rules. Drops routed through hoppers are filtered at the chest.

Mods that write directly into inventory lists, bypass the standard APIs, or use custom storage systems need their own compatibility integration. Administrative commands and world editing can deliberately change container contents. MSMR does not delete existing items when a filter changes.

## Safe synchronization

Supported servers perform sorting, bulk transfer, reserved-slot filling, and filtered quick-move using live server inventories. Requests identify the player's open menu; they cannot supply arbitrary item stacks or remote block coordinates.

Rules must be acknowledged before an operation starts. Delayed replies retry the **same request ID**, so an operation is not performed twice. Changed menu sessions and stale inventory states are rejected. A stale state is refreshed and retried once; further conflicts leave items untouched. Rule edits use revisions so an older edit cannot overwrite a newer shared setup.

A normal close briefly waits for pending shared-rule edits to be acknowledged. If confirmation times out, reopen the chest to inspect its authoritative setup. Connection changes clear pending client state. Acknowledged player rules survive death and respawn. Lost rule acknowledgements keep retrying at a slower interval after the initial recovery attempts. Unconfirmed actions never silently switch to a second transfer method. If a reply times out, inspect the current inventory before retrying. Closing the chest can cancel a request that has not run; an already completed server action remains completed.

The chest editor reports shared/local status. **Advanced → Transfers & sorting** shows whether moves are server handled. An unsupported server retains local tools and their normal-click safeguards, but client-only rules cannot control hoppers or other players.
