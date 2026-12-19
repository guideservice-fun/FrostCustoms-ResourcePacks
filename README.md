# Frost Customs — Resource Packs

This repository is the public distribution index for Frost Customs Minecraft resource packs.

## Available baselines

| Pack | Minecraft client baseline | `pack_format` | SHA-256 |
|---|---:|---:|---|
| Legacy | 1.20.4 | 22 | `7878aa23fbec25691bfb2417ef084dba0132d0b69c6cdfb80ec71ac06fd40ab1` |
| Transition | 1.20.5 | 32 | `24ef4e1bf9f92deb90d5c185e4cc03b9c61fd8da99904f5da26b5d9b1874f203` |
| Modern | 1.21.4 | 46 | `15a776cb2bc2a566c386ee28a3f3e593b8756db765430c178890d5362facd28b` |

**Important:** These are baseline profiles, not a promise of compatibility with every patch release. Test against the exact Minecraft client version.

## Current content status

- The source registry contains 73 item entries.
- 61 non-armour items are marked model-backed.
- 12 armour/equipment entries remain unresolved in the source profile; their model and material mappings must not be assumed complete.
- No 26.3-compatible pack has been verified yet. The plugin's current Paper API target is newer than these pack baselines.
- The current plugin build does not automatically deliver resource packs. Server-side distribution and client acceptance still need to be implemented and tested.

## Integrity

The SHA-256 values above identify the original pack ZIP files. Always verify a downloaded ZIP against its corresponding hash before deployment.

## Installation

1. Download the ZIP for the Minecraft **client** version you are testing.
2. Keep the ZIP intact; do not extract it.
3. Install it as a normal Minecraft resource pack, or configure a server resource-pack URL once the server distribution integration is ready.

## Repository layout

The versioned ZIP assets and `manifest.json` will be maintained here. Do not use a GitHub source-code archive as the in-game resource pack; use the individual pack ZIP asset.
