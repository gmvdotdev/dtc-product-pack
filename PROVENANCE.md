# Provenance & Checksums

- **Dataset:** `gmvdotdev/dtc-product-pack`
- **License:** [CC0 1.0 Universal (Public Domain Dedication)](LICENSE)
- **Attestation Date:** `2026-12-07`
- **Publisher:** GMV (`gmv.dev` / `@gmvdotdev`)
- **Asset Count:** 12 PNG files (`7,299,555` bytes total / ~`6.96 MiB`)
- **Format:** `1200×1200` px, 8-bit `RGBA` (transparent background)

## Owner Attestation

The project owner (`@0xDrummer` / `gmv.dev`) attested on **`2026-12-07`** that all 12 PNG assets in `png/`:

1. Are **100% synthetic fictional DTC product mockups** created for demo rendering, layout testing, and open-source e-commerce agent skill evaluation.
2. Contain **zero third-party commercial stock photos**, scraped marketplace photography, or real-world product trademarks/packaging.
3. Use invented fictional brand names (**`AURA`**, **`EMBER`**, **`KINETIC`**, **`KOVA`**, **`LUMEN`**, **`MORA`**, **`NORD`**, **`PAWLO`**, **`SOLA`**, **`STRIDE`**, **`TRAIL`**, **`VELA`**) solely for placeholder demonstration with no affiliation to, sponsorship by, or endorsement from any existing commercial brand.
4. Are dedicated to the public domain under **CC0 1.0 Universal (`CC0-1.0`)**.

## Technical Hygiene & Known Notes

- **Metadata chunks stripped:** Every PNG has been verified to contain **only** standard critical chunks (`IHDR`, `IDAT`, `IEND`) — zero EXIF, `tEXt`, `iTXt`, `zTXt`, `iCCP`, XMP, or location metadata chunks.
- **Minor synthetic detail note:** `png/pawlo-feeder.png` contains minor synthetic micro-text on a side button of the rendered device.
- **Fictional catalog metadata:** Prices, `compareAtUsd`, star ratings, review counts, taglines, and selling points in `manifest.json` are synthetic placeholder values for UI/ad-template testing — not real products or claims.

## Verified File Integrity Table (SHA-256)

| File | Brand | Dimensions | Color | PNG Chunks | Bytes | SHA-256 |
| --- | --- | --- | --- | --- | ---: | --- |
| `png/aura-headphones.png` | `AURA` | `1200×1200` | 8-bit RGBA | `IHDR,IDAT,IEND` | `857,368` | `cb44f75d8bf850ea3f34ede062521abbdbd4ffc86b3922605ca48f4305ea3ee5` |
| `png/ember-candle.png` | `EMBER` | `1200×1200` | 8-bit RGBA | `IHDR,IDAT,IEND` | `921,705` | `05608b2865a40d869a15186dbba25e7333b7a2d2f68869bf04b3ec7feb84bf91` |
| `png/kinetic-bottle.png` | `KINETIC` | `1200×1200` | 8-bit RGBA | `IHDR,IDAT,IEND` | `507,832` | `28dc3dca2a00f1756f5bc4453c5a23837e2046adb0c36e03f043607c662350bd` |
| `png/kova-espresso.png` | `KOVA` | `1200×1200` | 8-bit RGBA | `IHDR,IDAT,IEND` | `522,594` | `d316c0d2284fcf1cc421f3b24a0e5ffd88437625d40ed7a8f04ea19cd8bebb40` |
| `png/lumen-light.png` | `LUMEN` | `1200×1200` | 8-bit RGBA | `IHDR,IDAT,IEND` | `424,314` | `2d0cc80880615b22501a76976c9f3e836c01f9d4a49fc800343c076249847c90` |
| `png/mora-drink.png` | `MORA` | `1200×1200` | 8-bit RGBA | `IHDR,IDAT,IEND` | `609,440` | `8f509f48ec70ad572fe6b78361d2bdb84bb3440eda9a897a244dce6669c1d8b8` |
| `png/nord-collagen.png` | `NORD` | `1200×1200` | 8-bit RGBA | `IHDR,IDAT,IEND` | `631,470` | `5ac4dfe5b150b333f81e7a3d1166ac049aa1145d1be5a9938f71eabee2897b90` |
| `png/pawlo-feeder.png` | `PAWLO` | `1200×1200` | 8-bit RGBA | `IHDR,IDAT,IEND` | `722,582` | `7b1a78d8c49713255af6c80c3f7a90cdbd139d337dd07b9ebd2cec86c70b4f4b` |
| `png/sola-serum.png` | `SOLA` | `1200×1200` | 8-bit RGBA | `IHDR,IDAT,IEND` | `441,536` | `422516a2ba5f4b1a20f97a6fc5792ec0d91d22d8d35158dc041f845abe3e1c1b` |
| `png/stride-shoe.png` | `STRIDE` | `1200×1200` | 8-bit RGBA | `IHDR,IDAT,IEND` | `691,612` | `caff9a1a350e501930e779fe3d72649a5ddb57ed5b43f41117330cc808a7600c` |
| `png/trail-lantern.png` | `TRAIL` | `1200×1200` | 8-bit RGBA | `IHDR,IDAT,IEND` | `565,196` | `7b980cbe3f875f8fc9356a82d756f9b2570debfaedab01edbfa55c43d601b7a9` |
| `png/vela-sunscreen.png` | `VELA` | `1200×1200` | 8-bit RGBA | `IHDR,IDAT,IEND` | `403,906` | `94ff1dfc2906a1fb707d0dd635897825d86751e5e8ce0273a4328b235ad81311` |

### Verify Locally

```bash
# macOS / BSD
shasum -a 256 png/*.png

# Linux
sha256sum png/*.png
```
