Chunk Lock may use operator level, permission nodes, or server-side checks depending on the installed release and loader environment.

## Player Permissions

Normal players may usually access:

- claim commands
- unclaim commands for their own claims
- trust commands for their own claims
- claim visualization

## Admin Permissions

Administrative actions may require elevated permission.

Admin-only features may include:

- inspect mode
- claim override actions
- moderation commands
- forced claim management

## Operator Level

If permission nodes are not available, Chunk Lock may use Minecraft operator levels.

Common admin level:

```text
permission level 2
```

Exact requirements may vary by release.

## Recommended Server Policy

For small private servers:

- allow normal claim commands for all players
- restrict admin inspection to operators

For public servers:

- use a permissions mod if available
- restrict administrative commands
- document claim rules clearly

## Compatibility With Permission Mods

Permission support may vary by loader and release.

If you need support for a specific permission mod, use the Compatibility Request issue form.

## Troubleshooting

### Player cannot use a command

Check:

- command syntax
- server permission level
- claim ownership
- trust status
- server config

### Non-admin can inspect claims

Check whether the command permission level is configured correctly.
