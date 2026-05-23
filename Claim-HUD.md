# Claim HUD

The Claim HUD is a small text notification shown above the hotbar when a player enters a different claim state.

## Purpose

The HUD tells players where they are without requiring chat spam or a full GUI.

Examples:

```text
Wilderness
```

```text
Claimed by Steve
```

## When the HUD Appears

The HUD appears when the player enters a different claim state, such as:

- wilderness to claimed land
- claimed land to wilderness
- one owner's claim to another owner's claim
- initial world join or relog state

## When the HUD Disappears

The HUD fades after a configured display duration.

This is intentional. It prevents the text from staying permanently on screen and becoming distracting.

## Default Messages

| State | Message |
|---|---|
| Wilderness | `Wilderness` |
| Claimed land | `Claimed by {owner}` |

The `{owner}` placeholder is replaced with the claim owner's name.

## Configuration

Common HUD settings:

| Setting | Purpose |
|---|---|
| `enable_claim_hud` | Enables or disables HUD text |
| `show_wilderness_text` | Controls wilderness display |
| `wilderness_text` | Changes wilderness wording |
| `claimed_text` | Changes claimed land wording |
| `claim_hud_display_ticks` | Controls how long the HUD remains visible |
| `hud_y_offset` | Adjusts HUD vertical position |

See:
[[Configuration]]

## Design Notes

The Claim HUD is intentionally:

- temporary
- lightweight
- non-invasive
- separate from chat
- separate from a GUI screen

## Troubleshooting

### HUD does not appear

Check:

- client has Chunk Lock installed
- HUD config is enabled
- player changed claim state
- player is not in a menu or loading screen

### HUD stays too long

Adjust:

```text
claim_hud_display_ticks
```

### HUD overlaps another mod

Adjust:

```text
hud_y_offset
```
