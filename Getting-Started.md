This page explains the basic Chunk Lock workflow for normal players.

## Basic Concept

Chunk Lock protects land by chunks.

A Minecraft chunk is a 16 x 16 block area extending vertically through the world. When a player claims a chunk, Chunk Lock can prevent unauthorized players from building, breaking, or interacting inside that chunk.

## Wilderness

Unclaimed land is called wilderness.

In wilderness:

- normal interaction is allowed unless restricted by another mod or server setting
- no Chunk Lock owner is assigned
- the Claim HUD may briefly display `Wilderness`

## Claiming Land

By default, Chunk Lock uses a configurable claim tool.

Default claim tool:

```text
minecraft:map
```

Use the configured claim tool or claim command to claim the chunk you are standing in.

Exact behavior may depend on server configuration.

## Understanding the Claim HUD

When entering a new claim state, Chunk Lock briefly displays text above the hotbar.

Examples:

```text
Wilderness
```

```text
Claimed by Steve
```

The HUD fades after a short duration so it does not permanently clutter the screen.

## Showing Claim Boundaries

Use:

```text
/chunklock show
```

In wilderness, this shows the current chunk boundary.

Inside a claimed area, this shows the full outside perimeter of the connected claim owned by the same player.

## Trusting Other Players

If trust is enabled, claim owners can allow other players to interact inside their claims.

Example:

```text
/chunklock trust Steve
```

Trusted players may interact with the claim, but they do not become owners.

See:
[[Trust System]]

## Claim Tool Uses

Servers may enable limited-use claim tools.

When enabled:

- claim-tool actions consume uses
- exhausted tools stop working
- tools may be repaired with paper
- remaining uses may appear in the tooltip

See:
[[Claim Tool System]]

## Recommended First Steps

For players:

1. Claim one chunk near your base.
2. Use `/chunklock show`.
3. Confirm the boundary is correct.
4. Trust only players you actually want interacting with your land.
5. Check your claim tool uses if limited-use tools are enabled.

For server owners:

1. Review [[Configuration]].
2. Decide claim limits and explosion protection behavior.
3. Decide whether claim tools should have limited uses.
4. Review [[Permissions]].
5. Link players to this wiki.
