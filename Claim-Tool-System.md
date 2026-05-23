# Claim Tool System

Chunk Lock uses a configurable claim tool for claiming and management actions.

Default tool:
- `minecraft:map`

## Limited Uses

Servers may optionally enable limited-use claim tools.

When enabled:
- successful claim actions consume uses
- exhausted tools stop functioning
- non-durable items use Chunk Lock NBT tracking

## Repairing Tools

Claim tools may optionally be repaired using paper.

Default behavior:
- hold paper in offhand
- hold claim tool in main hand
- sneak-right-click

## Use Display

Chunk Lock displays:
- remaining uses in tooltips
- low-use warnings in actionbar messages

## Philosophy

The claim tool system exists to:
- create light progression
- discourage infinite free claiming
- remain lightweight and configurable