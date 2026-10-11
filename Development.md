# Build MSMR

**JDK 21 · Included Gradle wrapper · Minecraft 1.21.1**

```sh
./gradlew :common:test :fabric:build :neoforge:build
```

Windows: use **`gradlew.bat`**. The first build downloads dependencies.

Installable outputs:

```text
fabric/build/libs/msmr-fabric-1.21.1-0.10.0.jar
neoforge/build/libs/msmr-neoforge-1.21.1-0.10.0.jar
```

## Local runs

```sh
./gradlew :fabric:runClient
./gradlew :neoforge:runClient
```

Fabric networking tests: add **`-PwithApi`**. Dedicated servers: `:fabric:runServer` or `:neoforge:runServer`. Use disposable worlds.

## Project layout

| Directory | Contents |
| --- | --- |
| `common` | Shared rules, UI, pickup handling, protocol, resources, tests |
| `fabric` | Fabric entrypoints, optional networking, metadata |
| `neoforge` | NeoForge entrypoints, networking, metadata |
| `buildSrc` | Shared build conventions |

## Release verification

**56 unit tests** cover rules, profiles, chest addresses, storage profiles, settings validation, transfer planning and simulation, count-conserving sorting, shortcut appearance, compressed protocol bounds, shared-state validation, migration markers, and layout. Sorting tests include component-sensitive stacks and randomized arrangements.

| Environment | Checks passed |
| --- | ---: |
| Fabric singleplayer, existing-feature regression suite | 87 |
| NeoForge singleplayer, existing-feature regression suite | 87 |
| Fabric singleplayer with API, automation and sorting | 53 |
| NeoForge singleplayer, automation and sorting | 52 |
| Fabric singleplayer without API, shared storage and automation | 25 |
| Fabric client/server with API, networking faults and sorting | 41 |
| NeoForge client/server, networking faults and sorting | 41 |
| Fabric on a vanilla server without Fabric API, sorting and quick transfers | 25 |
| NeoForge on a vanilla server, sorting and quick transfers | 25 |

Checks cover actual pickups, modes, partial stacks, profiles, slot rules, transfers, preserved components, reconnects, compact layouts, and chest persistence. Chest scenarios include two identically named chests, disk reload, double-chest ordering and splitting, observed removal, barrels, trapped chests, Creative placement, dimension isolation, and player-profile isolation.

Sorting checks exercise Mining/Combat tool swaps, missing reserved items, full inventories, impossible arrangements, shortcut customization and persistence, the five-shortcut limit, individual visibility, both transfer directions, rejected items, caps, remainders, and Advanced toggles. Saved player data is compared with the client inventory after disconnecting, then rechecked after reconnecting. Chest remainders are also verified after reopening. Unit tests are included in the repository. In-game checks use separate disposable development instances.

Automation checks use real ticking hoppers, vanilla container-transfer helpers, Fabric transfer transactions and rollback, and NeoForge inventory wrappers and simulation. A separate non-operator server player verifies shared-rule permissions and insertion blocking. Networking checks deliberately drop rule acknowledgements, shared-edit replies, and operation replies; retries preserve counts and request identity. Stale state/session requests, immediate closing, saved block NBT, ownership, reconnects, and replacement chests with stale client cache are exercised.

Changes to pickups/transfers should verify counts and components in Survival, singleplayer, and multiplayer. Arbitrary mod combinations, public servers, cross-loader networking, and physical screen-reader use are not exhaustively tested.
