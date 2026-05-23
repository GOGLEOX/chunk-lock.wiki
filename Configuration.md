Chunk Lock is designed to be configurable without becoming bloated. Server owners should review these settings before public use.

Configuration names may change slightly between releases. Always check the generated config file for the exact names used by your installed version.

## Claim HUD Settings

| Setting | Default | Description |
|---|---:|---|
| `enable_claim_hud` | `true` | Enables the claim HUD above the hotbar |
| `show_wilderness_text` | `true` | Shows text when entering wilderness |
| `wilderness_text` | `"Wilderness"` | Text shown for unclaimed land |
| `claimed_text` | `"Claimed by {owner}"` | Text shown for claimed land |
| `claim_hud_display_ticks` | `60` | How long the HUD message remains visible |
| `hud_y_offset` | `0` | Vertical offset for HUD positioning |

## Claim Visualization Settings

| Setting | Default | Description |
|---|---:|---|
| `claim_show_duration_ticks` | `300` | How long `/chunklock show` remains visible |
| `claim_show_max_chunks` | `256` | Maximum chunks scanned for connected claim visualization |

## Claim Tool Settings

| Setting | Default | Description |
|---|---:|---|
| `claim_tool_item` | `"minecraft:map"` | Item used as the claim tool |
| `claim_tool_uses_enabled` | `false` | Enables limited-use claim tools |
| `claim_tool_max_uses` | `64` | Maximum uses for non-durable claim tools |
| `claim_tool_breaks_when_empty` | `true` | Whether depleted claim tools break or are removed |
| `claim_tool_fail_message` | `"This claim tool is worn out."` | Message shown when the tool has no uses |

## Claim Tool Warning Settings

| Setting | Default | Description |
|---|---:|---|
| `claim_tool_low_uses_warning_enabled` | `true` | Enables low-use warning messages |
| `claim_tool_low_uses_threshold` | `8` | Remaining uses threshold for warning |

## Claim Tool Repair Settings

| Setting | Default | Description |
|---|---:|---|
| `claim_tool_repair_enabled` | `true` | Allows claim tools to be repaired |
| `claim_tool_repair_item` | `"minecraft:paper"` | Item used to repair claim tools |
| `claim_tool_repair_uses_per_item` | `8` | Uses restored per repair item |

## Explosion Protection Settings

| Setting | Default | Description |
|---|---:|---|
| `protect_against_tnt` | `true` | Protects claims from TNT damage |
| `protect_against_creepers` | `true` | Protects claims from creeper explosions |
| `protect_against_wither` | `true` | Protects claims from Wither explosions |
| `protect_against_other_explosions` | `true` | Protects claims from other explosion sources |

## Recommended Server Defaults

For small SMP servers:

- Enable Claim HUD
- Enable `/chunklock show`
- Keep claim tool as map
- Enable explosion protection
- Consider disabling limited-use tools if the server is casual

For stricter survival servers:

- Enable limited-use claim tools
- Enable paper repair
- Use moderate max uses
- Keep low-use warnings enabled

For modpacks:

- Test fake players and automation mods
- Review explosion protections
- Review compatibility with map/minimap mods

## Configuration Warning

Do not change config values while the server is running unless the current release explicitly supports hot reload.

Recommended workflow:

1. Stop server.
2. Edit config.
3. Restart server.
4. Test behavior.
