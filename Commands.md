This page lists the common Chunk Lock commands.

Command availability may vary by release and server configuration.

## Player Commands

| Command | Description |
|---|---|
| `/chunklock claim` | Claims the current chunk |
| `/chunklock unclaim` | Unclaims the current chunk if you are allowed |
| `/chunklock show` | Shows the current chunk or connected claim boundary |
| `/chunklock trust <player>` | Trusts a player in the current claim |
| `/chunklock untrust <player>` | Removes a trusted player from the current claim |
| `/chunklock trusted` | Lists trusted players for the current claim |

## Admin Commands

| Command | Description |
|---|---|
| `/chunklock inspect` | Toggles claim inspection mode |
| `/chunklock admin` | Administrative command group if implemented by the current release |

## Command Details

### `/chunklock claim`

Claims the chunk the player is currently standing in.

Possible failure reasons:

- chunk is already claimed
- player has reached claim limit
- claim tool is required
- claim tool is out of uses
- claiming is disabled in the dimension
- server configuration blocks the action

### `/chunklock unclaim`

Removes the claim from the current chunk.

Possible failure reasons:

- player does not own the claim
- player lacks permission
- claim cannot be removed due to server configuration

### `/chunklock show`

Displays claim boundaries.

Behavior:

- wilderness shows current chunk boundary
- claimed land shows the connected claim perimeter
- internal borders between connected chunks are hidden
- large connected claims may be limited by config

### `/chunklock trust <player>`

Allows another player to interact inside the claim.

Trusted players usually can:

- build
- break blocks
- interact with containers
- use protected blocks

Trusted players usually cannot:

- unclaim
- transfer ownership
- manage trust
- bypass admin-only protections

### `/chunklock untrust <player>`

Removes a player from the trust list.

### `/chunklock trusted`

Displays trusted players for the current claim.

### `/chunklock inspect`

Admin-focused tool for reviewing claim ownership and status.

See:
[[Server Administration]]

## Notes for Server Owners

If permission integration is used, some commands may require configured permissions or operator status.

See:
[[Permissions]]
