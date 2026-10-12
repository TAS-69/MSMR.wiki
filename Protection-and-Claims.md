# Your claim. Your chest rules.

**Claim permissions take priority over MSMR filter ownership.** A saved filter is no longer tied to its first editor when a supported protection system manages the chest.

## Who can change a filter?

| Chest location | Permission to edit shared filters |
| --- | --- |
| Supported claim or protected chest | The protection system must permit filter editing |
| Unclaimed chest | The first filter editor, or a level-2 server operator |
| Two joined chest halves | Permission is required for both halves |
| Protection API fails | The action is refused; inventories stay untouched |

Opening a chest and changing its filters are separate permissions. Being trusted to deposit or withdraw items does not necessarily grant permission to rewrite the setup. The editor stays read-only until the server confirms permission.

Permissions are checked again for every MSMR server action, including while a chest is already open. Transferring items checks the corresponding deposit or withdrawal permission. Claim replacement or revoked trust takes effect without reconnecting. Operator status alone never overrides a denial; bypasses granted by the protection system itself still apply.

MSMR preserves the original filter owner as a fallback if the claim is later removed. It does not transfer ownership silently, change claim membership, or unlock containers. Taking items out remains subject to the server's normal protection rules.

## Included integrations

| System | Editing policy | Verification |
| --- | --- | --- |
| FTB Chunks | Block-edit protection; container interactions for access and transfers | Live NeoForge 1.21.1 tests with FTB Chunks 2101.1.22 |
| Open Parties and Claims | Block-edit protection; container interactions for access and transfers | Live Fabric and NeoForge 1.21.1 tests with OPAC 0.32.7 |
| WorldGuard | Build permission for editing; chest-access permission for transfers | Optional hybrid-server adapter; not live tested |
| GriefPrevention | Build trust for editing; container trust for transfers | Optional hybrid-server adapter; not live tested |
| LWC | Protection administration for editing; access for transfers | Optional hybrid-server adapter; not live tested |
| Bolt | Edit, open, deposit and withdraw permissions | Optional hybrid-server adapter; not live tested |
| LockettePro | Owner for editing; authorized users for transfers | Optional hybrid-server adapter; not live tested |

**Install MSMR on a compatible Fabric or NeoForge server to use shared rules.** Fabric networking also requires Fabric API. Optional protection APIs are detected automatically; none is a required dependency.

Bukkit plugins are visible only on compatible hybrid servers exposing their APIs to the mod. **MSMR is not a Paper/Spigot plugin.** Hybrid implementations and plugin versions vary: test permissions on your server before relying on these experimental adapters. Missing or incompatible methods on a detected provider refuse MSMR chest actions and produce a rate-limited warning.

Other claim systems require an integration through the provider API below. MSMR cannot infer every plugin's permissions from a chest being open. For unsupported systems, ordinary game interactions retain that system's protections; the MSMR fallback owner policy is not a claim integration. Custom virtual menus use ordinary clicks instead of MSMR's server transfer shortcuts.

## For integration authors

Register a `dev.msmr.ServerProtection.Provider` during server initialization:

```java
ServerProtection.register("Example Claims", (player, chest, operation) -> {
    if (!claims.manages(chest)) return ServerProtection.Decision.PASS;
    return claims.permits(player, chest, operation)
        ? ServerProtection.Decision.ALLOW
        : ServerProtection.Decision.DENY;
});
```

`claims` represents your protection API. Operations are `ACCESS`, `INSERT`, `EXTRACT`, and `EDIT_FILTERS`. Return `PASS` outside your managed area, `ALLOW` for a managed permission grant, and `DENY` for a refusal. Any denial wins across providers. Exceptions also deny the action. Providers run on the server thread; keep checks short and avoid blocking I/O. Close the returned registration handle when unloading a dynamic integration.

Queries use public protection APIs. MSMR does not simulate block breaking or emit artificial interaction events to discover permissions. Hopper and mob insertion still follows saved filters and the protection system's own automation policy; there is no fabricated player identity for automation.

[Shared chests and networking →](Multiplayer-and-Automation)
