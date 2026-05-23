# Trust System

The trust system allows claim owners to let other players interact inside their claims without transferring ownership.

## Purpose

Trust exists for small cooperative play.

Examples:

- friends sharing a base
- family SMPs
- small teams building together
- temporary permission for another player to help

It is not intended to become a rank, faction, or role system.

## Trust Commands

| Command | Description |
|---|---|
| `/chunklock trust <player>` | Adds a trusted player |
| `/chunklock untrust <player>` | Removes a trusted player |
| `/chunklock trusted` | Lists trusted players |

## What Trusted Players Can Do

Trusted players may usually:

- place blocks
- break blocks
- interact with containers
- interact with protected blocks
- help build inside the claim

Exact behavior may depend on server configuration.

## What Trusted Players Cannot Do

Trusted players usually cannot:

- unclaim land
- transfer ownership
- manage trust lists
- bypass admin protections
- claim ownership of the area

## Owner Responsibility

Only trust players you actually want interacting with your claim.

Chunk Lock cannot prevent social trust mistakes, such as trusting someone and then regretting it.

## Removing Trust

Use:

```text
/chunklock untrust <player>
```

After removal, the player should no longer have trusted access.

## Server Owner Notes

The trust system should remain minimal.

Avoid adding:

- ranks
- roles
- faction permissions
- group inheritance
- economy permissions

Those systems increase maintenance cost and move Chunk Lock away from its lightweight purpose.
