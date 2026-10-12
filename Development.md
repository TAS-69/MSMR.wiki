# Build MSMR

**JDK 21 · Included Gradle wrapper · Minecraft 1.21.1**

```sh
./gradlew :common:test :fabric:build :neoforge:build
```

Windows: use **`gradlew.bat`**. The first build downloads dependencies.

Installable outputs:

```text
fabric/build/libs/msmr-fabric-1.21.1-0.11.0.jar
neoforge/build/libs/msmr-neoforge-1.21.1-0.11.0.jar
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

**69 unit tests and 561 in-game assertions pass for 0.11.0.** Both loader builds pass from the clean release checkout. Counts repeat scenarios across environments.

| Environment | Assertions passed |
| --- | ---: |
| [fabric-multiplayer](https://github.com/TAS-69/MSMR/blob/main/docs/verification/0.11.0/fabric-multiplayer.txt) | 50 |
| [fabric-native-opac-and-features](https://github.com/TAS-69/MSMR/blob/main/docs/verification/0.11.0/fabric-native-opac-and-features.txt) | 79 |
| [fabric-no-api-automation](https://github.com/TAS-69/MSMR/blob/main/docs/verification/0.11.0/fabric-no-api-automation.txt) | 71 |
| [fabric-regression-singleplayer](https://github.com/TAS-69/MSMR/blob/main/docs/verification/0.11.0/fabric-regression-singleplayer.txt) | 87 |
| [fabric-vanilla-server](https://github.com/TAS-69/MSMR/blob/main/docs/verification/0.11.0/fabric-vanilla-server.txt) | 27 |
| [neoforge-multiplayer](https://github.com/TAS-69/MSMR/blob/main/docs/verification/0.11.0/neoforge-multiplayer.txt) | 50 |
| [neoforge-native-claims-and-features](https://github.com/TAS-69/MSMR/blob/main/docs/verification/0.11.0/neoforge-native-claims-and-features.txt) | 83 |
| [neoforge-regression-singleplayer](https://github.com/TAS-69/MSMR/blob/main/docs/verification/0.11.0/neoforge-regression-singleplayer.txt) | 87 |
| [neoforge-vanilla-server](https://github.com/TAS-69/MSMR/blob/main/docs/verification/0.11.0/neoforge-vanilla-server.txt) | 27 |

Coverage includes actual Survival pickups, modes and caps; profiles and shortcut customization; item lookup; manual movement; Creative placement; chest persistence; hopper and inventory-API insertion; full-inventory arrangement; both transfer directions; reconnects; deliberately lost replies; revoked claim permissions; oversized edits; and pickup blocking after death/respawn on dedicated servers. Authoritative saved inventory data is compared after disconnecting to verify counts and components.

FTB Chunks is live tested on NeoForge; Open Parties and Claims is live tested on both loaders. Bukkit adapters require a compatible hybrid server and have not been live tested. Additional systems can register a protection provider. [Protection & claims →](Protection-and-Claims)

See the [full audit report](https://github.com/TAS-69/MSMR/blob/main/docs/AUDIT-0.11.0.md) for fixes, evidence and compatibility limits. Public unit tests are included; in-game checks run in isolated disposable development instances. Versions beyond Minecraft 1.21.1, cross-loader networking and arbitrary mod/plugin combinations are not exhaustively tested.
