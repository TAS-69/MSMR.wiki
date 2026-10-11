# Something not working?

| Problem | Check |
| --- | --- |
| **No MSMR tab** | Minecraft 1.21.1, matching loader/JAR, correct instance's `mods` folder. Open the normal inventory. |
| **Still picking up blocked items** | Use **Block**, select the item, and check the switch says **ON**. **All** ignores selections. |
| **Pickup switch says Unavailable** | The remote server needs MSMR and compatible networking. Fabric endpoints need Fabric API. [Server setup →](Installation) |
| **Items won't move** | Check the rule's **Inventory moves** switch and destination-slot rules in Advanced. |
| **Profile edits disappeared after switching** | Save the changed setup to its named profile before switching. |
| **Profile switched but items stayed put** | Enable **Arrange on profile switch** in Advanced → Profiles, empty the cursor, and make enough allowed space for every item. Movement-enabled slot rules guide arrangement. |
| **Missing profile shortcut** | Five maximum. Check **Quick profile panel** and the profile's **On quick panel** switch in Advanced → Profiles. Extra profiles stay in the saved-profile menu. |
| **No chest transfer arrows** | Enable the relevant direction in Advanced → Transfers & sorting. Open a supported chest menu. |
| **Only some items transferred** | Destination filters, stack caps, and space decide what fits. Blocked items and remainders stay at their source. |
| **Hoppers or other players ignore local rules** | Shared enforcement needs MSMR on the server and compatible networking. Check the chest status line. [Multiplayer & automation →](Multiplayer-and-Automation) |
| **Cannot edit shared chest rules** | Only the first filter editor and server operators can edit them. Other players can still take items out. |
| **Server sync timed out** | Check the current inventory, reopen the menu, and confirm matching MSMR versions and the required Fabric networking API. Requests never silently run a second transfer method. |
| **Chest rules disappeared** | Check the same world/server, dimension, position, and player. [Chest guide →](Chest-Filters) |
| **Other container rules disappeared** | Hopper, shulker-box, dispenser, and unrecognized storage rules last for the open session. |
| **Different rules after reconnecting** | Settings are separate per server address, world folder, and player. |

**Settings file:** `config/msmr-client.json` in your Minecraft instance. Unreadable settings are preserved; check the game log for the reported error.

Still stuck? [Report a bug](https://github.com/TAS-69/MSMR/issues/new) with your Minecraft, loader, and mod versions, the affected mode, and steps to reproduce it. Include a screenshot if it helps.
