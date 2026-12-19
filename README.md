# Frost Customs — RV-RCP Resource Packs

**RV-RCP** means **Respective Version Range Compatible Packs**.

Each RV-RCP package targets one Minecraft Java client-version range and contains **three separate resource-pack ZIPs**, one for each Frost Customs collection:

1. Dragon Mecha Overlord
2. Dryadia Keeper of the Grove
3. Optimus Awakens

The plugin must select a package using the connecting **client's protocol/version**, never merely the server version. It must deliver only the selected collection pack(s) configured by the server; the three collection ZIPs must not overwrite vanilla item textures globally.

## Planned package matrix

The boundaries below are build targets. A range is publishable only after its pack metadata, model schema, item overrides and in-game rendering have been validated on representative clients.

| RV-RCP package | Intended Minecraft Java clients | Status |
|---|---|---|
| `RV-RCP-1.16.5` | 1.16.5 | Planned |
| `RV-RCP-1.17.x` | 1.17.x | Planned |
| `RV-RCP-1.18.x` | 1.18.x | Planned |
| `RV-RCP-1.19.x` | 1.19.x | Planned; split internally if pack-format changes require it |
| `RV-RCP-1.20.1-1.20.4` | 1.20.1–1.20.4 | Existing 1.20.4 baseline; needs range validation |
| `RV-RCP-1.20.5-1.20.6` | 1.20.5–1.20.6 | Existing 1.20.5 baseline; needs range validation |
| `RV-RCP-1.21.0-1.21.3` | 1.21.0–1.21.3 | Needs a dedicated client-compatible build and validation |
| `RV-RCP-1.21.4+` | 1.21.4 and later releases | Existing 1.21.4 baseline is not assumed compatible with later releases; split by format/schema changes and validate each target |

If a Minecraft update changes resource-pack metadata, item-model definitions, predicates or other relevant formats, it must receive a separate RV-RCP package even if its version appears to fit a broader label. Do not claim compatibility by changing only `pack_format`.

## Required files in every package

Each package will contain three independent ZIP files, named consistently:

- `FrostCustoms-DragonMechaOverlord-<version-range>.zip`
- `FrostCustoms-DryadiaKeeperOfTheGrove-<version-range>.zip`
- `FrostCustoms-OptimusAwakens-<version-range>.zip`

The ZIPs must remain separate so server owners can install or distribute only the collections they use. Each ZIP must contain only that collection's namespace assets and must not replace the vanilla appearance of ordinary items.

## Item rendering requirements

- Custom items use unique identifiers and custom model data/item-model definitions.
- The custom model is applied only to Frost Customs items carrying the matching identity/data.
- Ordinary vanilla items must retain their normal textures and models.
- Tools and weapons use the intended netherite base-item family where appropriate.
- Armour uses the intended netherite equipment base and must have its equipment textures/model definitions converted and validated; a registry entry alone is not proof of working armour rendering.

## Existing baselines (not yet RV-RCP complete)

The repository's original release contains three baseline archives:

| Existing archive | Baseline | SHA-256 |
|---|---:|---|
| `FrostCustoms-Legacy-1.20.4.zip` | 1.20.4 | `7878aa23fbec25691bfb2417ef084dba0132d0b69c6cdfb80ec71ac06fd40ab1` |
| `FrostCustoms-Transition-1.20.5.zip` | 1.20.5 | `24ef4e1bf9f92deb90d5c185e4cc03b9c61fd8da99904f5da26b5d9b1874f203` |
| `FrostCustoms-Modern-1.21.4.zip` | 1.21.4 | `15a776cb2bc2a566c386ee28a3f3e593b8756db765430c178890d5362facd28b` |

These are **not** the final three-collection-per-version RV-RCP deliverables. They contain 73 registry entries, of which 61 non-armour entries are marked model-backed and 12 armour/equipment entries remain unresolved. They have not been live-client validated.

## Release policy

Publish each RV-RCP package as three individual ZIP assets on a GitHub Release. Include a manifest containing the exact supported client versions, pack format, SHA-1 (for Minecraft delivery), SHA-256 (integrity), and validation status for every ZIP. Never publish an untested package as compatible.

