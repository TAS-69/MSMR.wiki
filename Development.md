# Build MSMR

**JDK 21 · Included Gradle wrapper · Minecraft 1.21.1**

```sh
./gradlew :common:test :fabric:build :neoforge:build
```

Windows: use **`gradlew.bat`**. The first build downloads dependencies.

Installable outputs:

```text
fabric/build/libs/msmr-fabric-1.21.1-0.7.0.jar
neoforge/build/libs/msmr-neoforge-1.21.1-0.7.0.jar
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

## First-release verification

**33 unit tests · 254 in-game checks**

| Survival environment | Checks passed |
| --- | ---: |
| Fabric singleplayer, without Fabric API | 64 |
| NeoForge singleplayer | 64 |
| Fabric on an unsupported server | 60 |
| Fabric client/server with MSMR and Fabric API | 66 |

Checks covered actual pickups, modes, partial stacks, profiles, slot rules, transfers, preserved components, reconnects, and compact layouts. Unit tests are included in the repository. In-game checks used separate development instances.

Changes to pickups/transfers should verify counts and components in Survival, singleplayer, and multiplayer. Arbitrary mod combinations, public servers, cross-loader networking, and physical screen-reader use are not exhaustively tested.
