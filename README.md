# Frost Customs — Unified Resource Packs

This repository publishes **one combined ZIP per Minecraft client version profile**. Each ZIP includes all three collections:

- Dragon Mecha Overlord
- Dryadia Keeper of the Grove
- Optimus Awakens

The plugin selects exactly one profile using the connecting client's protocol/version and sends the matching ZIP. The packs are not separate collection ZIPs.

## v1.0.5 release matrix

Upload the 11 ZIPs listed in [RELEASE-v1.0.5.md](RELEASE-v1.0.5.md) as individual assets to the GitHub Release tagged `v1.0.5`. Preserve the filenames exactly. The plugin configuration in `guideservice-fun/FrostCustoms` points to those exact names and SHA-1 hashes.

| Pack asset | Intended client versions | Metadata |
|---|---|---|
| `FrostCustoms-Unified-MC-1.16.5.zip` | 1.16.5 | pack format 6 |
| `FrostCustoms-Unified-MC-1.17.x.zip` | 1.17.x | pack format 7 |
| `FrostCustoms-Unified-MC-1.18.x.zip` | 1.18.x | pack format 8 |
| `FrostCustoms-Unified-MC-1.19-1.19.2.zip` | 1.19–1.19.2 | pack format 9 |
| `FrostCustoms-Unified-MC-1.19.3.zip` | 1.19.3 | pack format 12 |
| `FrostCustoms-Unified-MC-1.19.4.zip` | 1.19.4 | pack format 13 |
| `FrostCustoms-Unified-MC-1.20.1-1.20.4.zip` | 1.20.1–1.20.4 | pack format 15–22 |
| `FrostCustoms-Unified-MC-1.20.5-1.20.6.zip` | 1.20.5–1.20.6 | pack format 32 |
| `FrostCustoms-Unified-MC-1.21.0-1.21.3.zip` | 1.21–1.21.3 | pack format 34–42 |
| `FrostCustoms-Unified-MC-1.21.4-plus.zip` | 1.21.4 through 26.2 | pack formats 46–88; modern item definitions and equipment assets |
| `FrostCustoms-26.3-Three-Collections.zip` | 26.3 only | resource pack format 97.1 |

26.3 is deliberately a separate profile. Do not route it to the 1.21.4+ ZIP: 26.3 has a different resource-pack format and its own item/equipment asset layout.

## Static validation

The v1.0.5 build set was checked for:
- ZIP-root `pack.mcmeta`;
- parseable JSON model and item-definition files;
- resolvable custom texture references;
- resolvable custom model-parent references;
- exactly 73 item definitions and 3 equipment definitions in the 1.21.4+ and 26.3 packs.

These are static checks, not a substitute for a live client rendering test. Do not claim in-game validation until tested on actual clients.

## Plugin coordination

The matching plugin is FrostCustoms **1.0.5**. Its config migration version 4 refreshes the 11 built-in profile URLs, SHA-1 values, and version lists from the JAR defaults while preserving unrelated server settings and custom profiles. It also removes the obsolete Fast Client alias 778 → 1.21.1.

