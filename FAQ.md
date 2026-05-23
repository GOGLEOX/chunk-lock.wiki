# FAQ

Use the dropdowns below to find quick answers about Chunk Lock.

<details>
<summary>Does Chunk Lock chunkload?</summary>

No.

Chunk Lock is intentionally focused on lightweight land protection only and does not include chunk loading systems.

</details>

<details>
<summary>Does Chunk Lock support factions, nations, or teams?</summary>

No.

Chunk Lock is intentionally designed to avoid:

- factions
- economies
- ranks
- nation systems
- teleport systems
- large administration suites

The goal is to remain lightweight, predictable, and easy to maintain.

</details>

<details>
<summary>Why can't I build or interact?</summary>

You may:

- be inside another player's claim
- lack trust permissions
- be affected by another protection mod or server plugin
- be inside a protected spawn region

If you believe protection is behaving incorrectly, contact the server administrator first.

</details>

<details>
<summary>How do I claim land?</summary>

Use the configured claim tool while inside the chunk you want to claim.

Default claim tool:

```text
minecraft:map
```

Server owners may change the required tool through configuration.

</details>

<details>
<summary>How do I unclaim land?</summary>

Use the appropriate unclaim command or configured claim tool behavior depending on server settings.

See:

[[Commands]]

</details>

<details>
<summary>What is Wilderness?</summary>

Wilderness refers to unclaimed chunks.

Chunk Lock briefly displays:

```text
Wilderness
```

when entering unclaimed land.

</details>

<details>
<summary>What does the Claim HUD mean?</summary>

The Claim HUD briefly appears above the hotbar when entering:

- wilderness
- your own claim
- another player's claim

Example:

```text
Claimed by Steve
```

The HUD automatically fades after a short duration.

</details>

<details>
<summary>Why does the claim notification disappear?</summary>

This is intentional.

The Claim HUD only appears when entering a different claim state to avoid permanent screen clutter and HUD spam.

</details>

<details>
<summary>How does /chunklock show work?</summary>

`/chunklock show` visualizes claim boundaries.

Behavior:

- wilderness shows current chunk only
- claims show the full connected claim perimeter
- internal chunk borders are hidden

Large claims may be limited by configuration scan limits.

</details>

<details>
<summary>What are connected claims?</summary>

Connected claims are adjacent claimed chunks owned by the same player in the same dimension.

Chunk Lock treats these as a single connected protected area for visualization purposes.

</details>

<details>
<summary>Why did my claim tool stop working?</summary>

Your server may have limited-use claim tools enabled.

When enabled:

- claim actions consume uses
- exhausted tools stop functioning
- tools may require repair

</details>

<details>
<summary>How do I repair my claim tool?</summary>

Default repair behavior:

- hold paper in offhand
- hold the claim tool in main hand
- sneak-right-click

Repair behavior may vary depending on server configuration.

</details>

<details>
<summary>Can I change the claim tool?</summary>

Yes.

Server administrators may configure:

- allowed claim item
- use limits
- repair item
- repair amount

</details>

<details>
<summary>Can claim tools break?</summary>

Yes, optionally.

If limited uses are enabled, claim tools may:

- wear out
- stop functioning
- break completely depending on configuration

</details>

<details>
<summary>How do I see remaining claim tool uses?</summary>

Chunk Lock displays remaining uses:

- in the item tooltip
- through low-use warnings when configured

Example:

```text
Chunk Lock Uses: 12 / 64
```

</details>

<details>
<summary>Does Chunk Lock support dedicated servers?</summary>

Yes.

Chunk Lock is designed to be dedicated-server safe and lightweight.

</details>

<details>
<summary>Does Chunk Lock work client-side only?</summary>

No.

The server should always run Chunk Lock.

Clients are recommended to install the mod for:

- Claim HUD
- claim visualization
- client-side feedback features

</details>

<details>
<summary>Does Chunk Lock support modpacks?</summary>

Yes.

Chunk Lock is designed to remain:

- lightweight
- modpack-friendly
- minimally invasive

Some interaction-heavy mods may still require compatibility support.

</details>

<details>
<summary>Does Chunk Lock support JourneyMap or minimaps?</summary>

Compatibility support may vary by release.

See:

[[Compatibility]]

</details>

<details>
<summary>Does Chunk Lock support NeoForge?</summary>

Support depends on the current release version and maintenance status.

See:

[[Compatibility]]

</details>

<details>
<summary>Does Chunk Lock protect against explosions?</summary>

Optionally, yes.

Protection may be configured separately for:

- TNT
- Creepers
- Withers
- other explosion sources

See:

[[Explosion Protection]]

</details>

<details>
<summary>Why isn't another mod respecting claims?</summary>

Some mods use:

- fake players
- custom interaction systems
- automation logic
- non-standard block interaction handling

Additional compatibility support may be required.

</details>

<details>
<summary>How do I report bugs or request compatibility support?</summary>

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

</details>

<details>
<summary>I still cannot find the answer to my question.</summary>

If your issue is not covered here, please reach out through the GitHub Issues tab using the appropriate issue form so the problem can be reviewed properly.

</details>
