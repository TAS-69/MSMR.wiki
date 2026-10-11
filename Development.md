# Build MSMR

**JDK 21 · Included Gradle wrapper · Minecraft 1.21.1**

```sh
./gradlew :common:test :fabric:build :neoforge:build
```

Windows: use **`gradlew.bat`**. The first build downloads dependencies.

Installable outputs:

```text
fabric/build/libs/msmr-fabric-1.21.1-0.8.0.jar
neoforge/build/libs/msmr-neoforge-1.21.1-0.8.0.jar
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

**37 unit tests** cover rules, profiles, chest addresses, independent storage profiles, settings validation, transfers, protocol bounds, and layout.

| Environment | Checks passed |
| --- | ---: |
| Fabric singleplayer, without Fabric API | 82 |
| NeoForge singleplayer | 82 |
| Fabric on an unsupported server | 78 |
| NeoForge on an unsupported server | 78 |
| Fabric client/server with MSMR and Fabric API | 88 |
| NeoForge chest edge cases, Survival and Creative | 23 |
| Fabric chest edge cases on a vanilla server, without API | 23 |

Checks cover actual pickups, modes, partial stacks, profiles, slot rules, transfers, preserved components, reconnects, compact layouts, and chest persistence. Chest scenarios include two identically named chests, disk reload, double-chest ordering and splitting, observed removal, barrels, trapped chests, Creative placement, dimension isolation, and player-profile isolation. Unit tests are included in the repository. In-game checks use separate development instances.

Changes to pickups/transfers should verify counts and components in Survival, singleplayer, and multiplayer. Arbitrary mod combinations, public servers, cross-loader networking, and physical screen-reader use are not exhaustively tested.
