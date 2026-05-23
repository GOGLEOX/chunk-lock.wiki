# Explosion Protection

Chunk Lock can protect claimed land from explosion damage.

## Purpose

Explosion protection prevents claimed areas from being damaged by common griefing or environmental explosion sources.

## Supported Explosion Sources

Depending on configuration, Chunk Lock may protect against:

- TNT
- creepers
- Withers
- other explosion sources

## Common Settings

| Setting | Purpose |
|---|---|
| `protect_against_tnt` | Protects claims from TNT |
| `protect_against_creepers` | Protects claims from creepers |
| `protect_against_wither` | Protects claims from Wither explosions |
| `protect_against_other_explosions` | Protects claims from other explosion sources |

See:
[[Configuration]]

## Wilderness

Explosion protection is intended to apply to claimed land.

Wilderness should generally preserve normal Minecraft behavior unless server configuration or another mod changes that behavior.

## Modded Explosions

Some modded explosions may use custom logic.

If a modded explosion damages claims when it should not, file a compatibility request or bug report using the GitHub Issues tab.

## Server Owner Recommendations

For public servers:

- keep TNT protection enabled
- keep creeper protection enabled
- test Wither behavior before allowing Wither fights near claimed bases
- test major tech/combat mods that create explosions

## Known Edge Cases

Explosion behavior can vary when another mod:

- bypasses normal explosion events
- uses fake players
- directly modifies blocks
- performs delayed block destruction
