Chunk Lock can visualize claim boundaries with:

```text
/chunklock show
```

## Purpose

Claim visualization helps players understand exactly what land is protected.

This is especially useful for:

- base planning
- confirming claim shape
- checking wilderness boundaries
- understanding connected claims

## Wilderness Behavior

When used in wilderness, `/chunklock show` displays the current chunk boundary only.

This helps players see what chunk would be claimed if they claimed that area.

## Claimed Area Behavior

When used inside a claim, `/chunklock show` displays the outside perimeter of the connected claim area owned by the same player.

Connected means:

- north adjacent
- south adjacent
- east adjacent
- west adjacent
- same owner
- same dimension

Diagonal-only contact does not count as connected unless the release specifically says otherwise.

## Internal Borders

Internal borders between connected chunks should not be displayed.

This makes large claims easier to read and avoids noisy visuals.

## Large Claim Limits

To prevent performance issues, visualization scans may be limited by configuration.

Common setting:

```text
claim_show_max_chunks = 256
```

If a claim exceeds the scan limit, only part of the connected area may be visualized depending on implementation.

## Duration

Common setting:

```text
claim_show_duration_ticks = 300
```

At 20 ticks per second, 300 ticks is about 15 seconds.

## Troubleshooting

### Only one chunk is showing

Possible causes:

- surrounding chunks are not claimed
- surrounding chunks have a different owner
- chunks are diagonal but not directly adjacent
- connected claim exceeds scan limit
- visualization feature is disabled or limited by config

### Visualization does not appear

Check:

- client has Chunk Lock installed
- command is available
- server allows the command
- no other visual mod is interfering
