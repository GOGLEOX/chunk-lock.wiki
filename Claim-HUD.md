# Claim HUD

Chunk Lock includes a lightweight HUD notification system.

The HUD appears briefly when:
- entering wilderness
- entering a claim
- entering another player's claim

## Default Messages

| State | Message |
|---|---|
| Wilderness | `Wilderness` |
| Claimed | `Claimed by {owner}` |

## Configuration

HUD text and timing are configurable.

See:
[[Configuration]]

## Design Goal

The HUD is intentionally lightweight:
- no GUI menus
- no permanent overlays
- no chat spam