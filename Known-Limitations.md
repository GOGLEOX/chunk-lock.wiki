Chunk Lock is intentionally focused and does not try to solve every server management problem.

## Current Limitations

Current or possible limitations include:

- loader support may be limited by release
- large connected claims may hit visualization scan limits
- some modded interactions may require compatibility patches
- some minimap integrations may not be available yet
- client-side HUD/visual features require client installation

## Scope Limitations

Chunk Lock intentionally does not include:

- factions
- nations
- economy systems
- claim taxes
- rent
- teleport systems
- homes
- chunk loading
- large GUIs
- ranks or political systems

These are not missing features. They are outside the intended scope.

## Compatibility Limitations

Some mods may bypass normal events or modify the world directly.

Potential issue categories:

- fake players
- block placers
- block breakers
- custom explosions
- automation pipes
- custom container systems
- entity-based griefing mechanics

## Visualization Limits

Connected claim visualization may be limited for performance.

Common reason:

```text
claim_show_max_chunks
```

If a connected claim exceeds the limit, visualization may be partial or capped.

## Client Feature Limitations

Some features are client-facing:

- Claim HUD
- visual boundary rendering
- some tooltips
- actionbar feedback

For best results, players should install Chunk Lock on both client and server.

## Design Position

Chunk Lock should remain a small, trusted, practical utility mod.

Feature requests that would turn it into a full server suite may be declined.
