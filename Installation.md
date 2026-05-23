## Requirements

| Component | Required |
|---|---|
| Minecraft | 1.20.1 |
| Loader | Forge 47.x.x |
| Java | Use the Java version required by your Minecraft/Forge installation |

## Client Installation

1. Install the correct version of Forge for Minecraft 1.20.1.
2. Download the latest Chunk Lock `.jar`.
3. Place the `.jar` file in your `.minecraft/mods` folder.
4. Launch Minecraft.
5. Confirm Chunk Lock appears in the mod list.

## Dedicated Server Installation

1. Install a Forge 1.20.1 dedicated server.
2. Stop the server before adding mods.
3. Place the Chunk Lock `.jar` in the server `mods` folder.
4. Start the server once to generate configuration files.
5. Stop the server again if you need to edit config values.
6. Restart the server after configuration changes.

## Client and Server Requirements

For multiplayer servers:

| Location | Required? | Notes |
|---|---|---|
| Server | Yes | Required for claim protection logic |
| Client | Recommended | Required for client-side HUD and visualization features |

Server-side protection should always be handled by the server. Clients are recommended for the best user experience.

## Updating Chunk Lock

Before updating:

1. Back up your server.
2. Back up config files.
3. Back up world data.
4. Replace the old Chunk Lock `.jar`.
5. Review the changelog.
6. Start the server and verify claims still behave as expected.

## Removing Chunk Lock

Before removing the mod from a server:

1. Back up the world.
2. Document any claimed areas if needed.
3. Remove the Chunk Lock `.jar`.
4. Restart the server.

Removing the mod disables Chunk Lock protection behavior. Existing stored claim data may remain in world/server files unless manually removed.

## Common Installation Issues

### The server crashes on startup

Check:

- Minecraft version
- Forge version
- whether the correct Chunk Lock jar was installed
- whether another mod is causing a dependency or compatibility issue
- latest.log and crash report

### The HUD does not show

Check:

- the client has Chunk Lock installed
- Claim HUD config is enabled
- the player has moved into a different claim state
- the HUD is not hidden due to menu/debug screen state

### Commands do not work

Check:

- the mod is installed on the server
- the player has permission for admin commands
- command syntax is correct

See:
[[Commands]]
