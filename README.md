# moonbase-modpack-files

Distribution host for the Moonbase Minecraft modpack's files that have no other
public download source. Referenced by the `.mrpack` indexes (`DIRECT_URLS` /
`PATCHED_OVERRIDES` in the pack builder).

Contents:

| File | What it is | Upstream | License |
|---|---|---|---|
| `alloyed-3.0.13+26.3-fabric-patched.jar` | Alloyed **3.0.12+26.3** with one recipe converted to string-form ingredients (upstream bug #53) | [create-alloyed](https://modrinth.com/mod/create-alloyed) (MIT) | MIT |
| `bettercombat-fabric-3.2.2+26.3-nomace.jar` | Better Combat 3.2.2 with `weapon_attributes/mace.json` removed (vanilla mace) | [better-combat](https://modrinth.com/mod/better-combat) | All Rights Reserved — redistributed here for the private Moonbase pack at the pack owner's discretion |
| `mcw-lights-1.1.5-mc26.3fabric-mcmetafix.jar` | Macaw's Lights with `pack.mcmeta` min_format fix | [macaws-lights-and-lamps](https://modrinth.com/mod/macaws-lights-and-lamps) | All Rights Reserved — same note |
| `mcw-roofs-2.3.3-mc26.3fabric-mcmetafix.jar` | Macaw's Roofs with the same fix | [macaws-roofs](https://modrinth.com/mod/macaws-roofs) | same |
| `mcw-windows-2.4.3-mc26.3fabric-mcmetafix.jar` | Macaw's Windows with the same fix | [macaws-windows](https://modrinth.com/mod/macaws-windows) | same |
| `discord_voice_bridge-1.0.0.jar` | Custom in-house mod (com.discordvoicebridge) — no upstream | — | private |

Patched jars are reproducibly built by `scripts/apply_patches.py` in the
moonbase-modpack repo; `--check` verifies each rebuild is byte-identical to the
asset published here.
