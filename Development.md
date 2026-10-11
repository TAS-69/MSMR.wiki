# Build MSMR

**JDK 21 · Included Gradle wrapper · Minecraft 1.21.1**

```sh
./gradlew :common:test :fabric:build :neoforge:build
```

Windows: use **`gradlew.bat`**. The first build downloads dependencies.

Installable outputs:

```text
fabric/build/libs/msmr-fabric-1.21.1-0.9.0.jar
neoforge/build/libs/msmr-neoforge-1.21.1-0.9.0.jar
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

**49 unit tests** cover rules, profiles, chest addresses, independent storage profiles, settings validation, transfer planning, count-conserving sorting, shortcut appearance, protocol bounds, and layout. Sorting tests include component-sensitive stacks and randomized arrangements.

| Environment | Checks passed |
| --- | ---: |
| Fabric singleplayer, existing-feature regression suite | 87 |
| NeoForge singleplayer, existing-feature regression suite | 87 |
| Fabric singleplayer, sorting and quick transfers | 25 |
| NeoForge singleplayer, sorting and quick transfers | 25 |
| Fabric on a vanilla server without Fabric API, sorting and quick transfers | 25 |
| NeoForge on a vanilla server, sorting and quick transfers | 25 |

Checks cover actual pickups, modes, partial stacks, profiles, slot rules, transfers, preserved components, reconnects, compact layouts, and chest persistence. Chest scenarios include two identically named chests, disk reload, double-chest ordering and splitting, observed removal, barrels, trapped chests, Creative placement, dimension isolation, and player-profile isolation.

Sorting checks exercise Mining/Combat tool swaps, missing reserved items, full inventories, impossible arrangements, shortcut customization and persistence, the five-shortcut limit, individual visibility, both transfer directions, rejected items, caps, remainders, and Advanced toggles. Saved player data is compared with the client inventory after disconnecting, then rechecked after reconnecting. Chest remainders are also verified after reopening. Unit tests are included in the repository. In-game checks use separate disposable development instances.

Changes to pickups/transfers should verify counts and components in Survival, singleplayer, and multiplayer. Arbitrary mod combinations, public servers, cross-loader networking, and physical screen-reader use are not exhaustively tested.
