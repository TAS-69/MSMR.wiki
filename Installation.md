# Install & play

**Minecraft 1.21.1 · Java 21 · MSMR 0.11.0**

## ① Choose your loader

| Loader | Download | Minimum loader version |
| --- | --- | --- |
| **Fabric** | [Fabric JAR](https://github.com/TAS-69/MSMR/releases/download/v0.11.0/msmr-fabric-1.21.1-0.11.0.jar) | 0.16.9 |
| **NeoForge** | [NeoForge JAR](https://github.com/TAS-69/MSMR/releases/download/v0.11.0/msmr-neoforge-1.21.1-0.11.0.jar) | 21.1.80 |

## ② Put it in `mods`

Close Minecraft. Place **one matching JAR** in your instance's `mods` folder. In Modrinth, open your profile's folder to find it.

## ③ Open your inventory

Click the **MSMR tab on the left**, then **+ Add items**. [Choose your drops →](Pickup-Filters)

## Playing on a server?

| Setup | Inventory tools | Blocks ground pickups | Shared chest automation |
| --- | :---: | :---: | :---: |
| Singleplayer, MSMR on client | ✓ | ✓ | ✓ |
| Remote server without support | ✓ | — | — |
| Supported server with MSMR and networking | ✓ | ✓ | ✓ |

**For remote pickups, shared rules, and server-handled moves:** install MSMR on the server and client. Every **Fabric** endpoint also needs Fabric API for 1.21.1 with its networking module. **NeoForge** includes networking. Use matching MSMR versions.

**Singleplayer does not need Fabric API.** Support is detected automatically; unsupported servers show **Unavailable**.

Other players do not need MSMR installed to be subject to a chest's existing shared insertion rules. Fabric transfer API support activates only when that optional module is present. [Multiplayer & automation →](Multiplayer-and-Automation)

The current build targets **1.21.1 only**. Release downloads include SHA-256 checksums.
