Chunk Lock can use a configurable item as the claim tool. The default is a map.

Default:

```text
minecraft:map
```

The claim tool exists to keep claiming tactile and understandable without requiring a large GUI.

## What the Claim Tool Does

Depending on configuration and release behavior, the claim tool may be used to:

- claim chunks
- inspect claim status
- trigger claim interactions
- repair or display use data
- support claim-related actions without chat commands

## Limited Uses

Servers may enable limited uses for the claim tool.

When enabled:

- each successful claim-tool action consumes uses
- non-durable items such as maps track uses with Chunk Lock data
- durable items may use normal item durability where appropriate
- exhausted tools cannot perform Chunk Lock actions

## Tooltip Use Display

When limited uses are enabled, the claim tool can show remaining uses in the tooltip.

Example:

```text
Chunk Lock Uses: 12 / 64
```

This helps players understand when the tool needs repair.

## Low-Use Warning

When remaining uses are low, Chunk Lock may show an actionbar warning after claim-tool use.

Example:

```text
Claim tool uses remaining: 7 / 64
```

This warning is controlled by configuration.

## Repairing Claim Tools

Default repair behavior:

1. Hold the claim tool in the main hand.
2. Hold paper in the offhand.
3. Sneak-right-click.

Default repair item:

```text
minecraft:paper
```

Default repair amount:

```text
8 uses per paper
```

Repair behavior may be changed by server configuration.

## Fully Repaired Tools

If a player attempts to repair a fully repaired claim tool, paper should not be consumed.

Expected message:

```text
Claim tool is already fully repaired.
```

## Exhausted Tools

If the claim tool has no uses left, Chunk Lock prevents claim-tool actions.

Default message:

```text
This claim tool is worn out.
```

Depending on server configuration, the tool may break or be removed when depleted.

## Why Maps?

Maps are a good default because they fit the idea of land management and claim boundaries. Server owners may change the configured claim tool if they prefer a different item.

## Server Owner Notes

Limited-use claim tools are best for servers that want light progression or resource cost.

They may be unnecessary for casual family servers or small private SMPs.
