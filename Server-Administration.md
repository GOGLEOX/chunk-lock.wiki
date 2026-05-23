This page is for server owners and moderators managing Chunk Lock on multiplayer servers.

## Administrative Goals

Chunk Lock administration should remain simple:

- identify claim ownership
- resolve disputes
- investigate protection issues
- avoid manual data editing whenever possible

## Inspect Mode

Use:

```text
/chunklock inspect
```

Inspect mode may show:

- current claim owner
- wilderness status
- chunk coordinates
- dimension
- claim date if stored
- trusted players if available

## Recommended Moderation Workflow

When a player reports a claim issue:

1. Go to the location.
2. Use inspect mode.
3. Confirm whether the chunk is claimed.
4. Confirm the owner.
5. Confirm whether the reporting player is trusted.
6. Check config and permissions.
7. Review logs if needed.

## Common Player Problems

### “I cannot build here.”

Likely causes:

- player is in another player's claim
- player is not trusted
- another protection mod is active
- spawn protection applies

### “My claim disappeared.”

Check:

- whether an admin removed it
- whether data was restored from backup
- whether the server changed worlds or dimensions
- whether claim expiration exists in the installed release

### “The claim tool stopped working.”

Check:

- limited-use tool settings
- remaining uses
- repair item
- whether the item matches the configured claim tool

## Performance Notes

Chunk Lock is designed to avoid unnecessary ticking and large systems.

Most protection checks should be event-driven or triggered by player interaction.

Potential heavier operations:

- connected claim visualization scans
- large claim boundary rendering
- compatibility checks with complex mods

Use scan limits to protect server performance.

## Backup Recommendations

Before major updates:

- back up the world
- back up configs
- back up claim data if stored separately
- test on a copy if possible

## Public Server Recommendations

For public servers:

- publish your claim rules
- explain trust responsibility
- keep issue reporting structured
- configure explosion protection
- test compatibility with major mods in the pack
