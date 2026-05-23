# FAQ

## Does Chunk Lock chunkload?

No.

Chunk Lock is intentionally focused on lightweight land protection only and does not include chunk loading systems.

---

## Does Chunk Lock support factions, nations, or teams?

No.

Chunk Lock is intentionally designed to avoid:
- factions
- economies
- ranks
- nation systems
- teleport systems
- large administration suites

The goal is to remain lightweight, predictable, and easy to maintain.

---

## Why can't I build or interact?

You may:
- be inside another player's claim
- lack trust permissions
- be affected by another protection mod or server plugin
- be inside a protected spawn region

If you believe protection is behaving incorrectly, contact the server administrator first.

---

## How do I claim land?

Use the configured claim tool while inside the chunk you want to claim.

Default claim tool:
- `minecraft:map`

Server owners may change the required tool through configuration.

---

## How do I unclaim land?

Use the appropriate unclaim command or configured claim tool behavior depending on server settings.

See:
[[Commands]]

---

## What is Wilderness?

Wilderness refers to unclaimed chunks.

Chunk Lock briefly displays:

```text
Wilderness
```

when entering unclaimed land.

---

## What does the Claim HUD mean?

The Claim HUD briefly appears above the hotbar when entering:
- wilderness
- your own claim
- another player's claim

Example:

```text
Claimed by Steve
```

The HUD automatically fades after a short duration.

---

## Why does the claim notification disappear?

This is intentional.

The Claim HUD only appears when entering a different claim state to avoid permanent screen clutter and HUD spam.

---

## How does `/chunklock show` work?

`/chunklock show` visualizes claim boundaries.

Behavior:
- wilderness shows current chunk only
- claims show the full connected claim perimeter
- internal chunk borders are hidden

Large claims may be limited by configuration scan limits.

---

## What are connected claims?

Connected claims are adjacent claimed chunks owned by the same player in the same dimension.

Chunk Lock treats these as a single connected protected area for visualization purposes.

---

## Why did my claim tool stop working?

Your server may have limited-use claim tools enabled.

When enabled:
- claim actions consume uses
- exhausted tools stop functioning
- tools may require repair

---

## How do I repair my claim tool?

Default repair behavior:
- hold paper in offhand
- hold the claim tool in main hand
- sneak-right-click

Repair behavior may vary depending on server configuration.

---

## Can I change the claim tool?

Yes.

Server administrators may configure:
- allowed claim item
- use limits
- repair item
- repair amount

---

## Can claim tools break?

Yes, optionally.

If limited uses are enabled, claim tools may:
- wear out
- stop functioning
- break completely depending on configuration

---

## How do I see remaining claim tool uses?

Chunk Lock displays remaining uses:
- in the item tooltip
- through low-use warnings when configured

Example:

```text
Chunk Lock Uses: 12 / 64
```

---

## Does Chunk Lock support dedicated servers?

Yes.

Chunk Lock is designed to be dedicated-server safe and lightweight.

---

## Does Chunk Lock work client-side only?

No.

The server should always run Chunk Lock.

Clients are recommended to install the mod for:
- Claim HUD
- claim visualization
- client-side feedback features

---

## Does Chunk Lock support modpacks?

Yes.

Chunk Lock is designed to remain:
- lightweight
- modpack-friendly
- minimally invasive

Some interaction-heavy mods may still require compatibility support.

---

## Does Chunk Lock support JourneyMap or minimaps?

Compatibility support may vary by release.

See:
[[Compatibility]]

---

## Does Chunk Lock support NeoForge?

Support depends on the current release version and maintenance status.

See:
[[Compatibility]]

---

## Does Chunk Lock protect against explosions?

Optionally, yes.

Protection may be configured separately for:
- TNT
- Creepers
- Withers
- other explosion sources

See:
[[Explosion Protection]]

---

## Why isn't another mod respecting claims?

Some mods use:
- fake players
- custom interaction systems
- automation logic
- non-standard block interaction handling

Additional compatibility support may be required.

---

## How do I report bugs or request compatibility support?

Use the GitHub Issues tab and select the appropriate issue form:
- Bug Report
- Feature Request
- Compatibility Request

Please include:
- Chunk Lock version
- Minecraft version
- loader version
- reproduction steps
- logs if applicable

---

## I still cannot find the answer to my question.

If your issue is not covered here, please reach out through the GitHub Issues tab using the appropriate issue form so the problem can be reviewed properly.
