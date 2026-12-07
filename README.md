# Anime & Gaming Figure JAN / EAN-13 Reference

Open reference dataset of **338** 13-digit JAN and EAN-13 barcodes for officially licensed anime and gaming figures across **77 franchises**, maintained by [GeekRelic](https://geekrelic.me/).

Every barcode in this repository passes the GS1 EAN-13 check-digit validation and links to its corresponding specification and buying guide on `geekrelic.me`.

> **Important note on authenticity:** A JAN or EAN-13 barcode does **not** prove or guarantee that a figure is genuine. Counterfeit boxes can print copied barcodes. Use these codes to match the exact release across store listings and manufacturer product pages, alongside official hologram seals, set contents lists, and seller checks.

## Dataset Summary (Updated 2026-12-07)

- **Total unique barcodes:** 338
- **314** Japanese JAN barcodes (GS1 prefixes `45` and `49`)
- **22** licensed studio EAN-13 barcodes (GS1 prefix `69`, such as Apex Innovation, Myethos, Good Smile Arts Shanghai, and Infinity Studio)
- **2** licensed studio EAN-13 barcodes (GS1 prefix `36`, ABYSTYLE Studio)
- **Categories:** 259 anime, 67 gaming, 11 series, 1 art
- **Formats:** [`data/jan-codes.json`](data/jan-codes.json) and [`data/jan-codes.csv`](data/jan-codes.csv)

## Schema

Both `data/jan-codes.json` (under `entries[]`) and `data/jan-codes.csv` share the same 12 fields:

| Field | Description |
| :--- | :--- |
| `barcode` | 13-digit JAN or EAN-13 code (valid GS1 check digit) |
| `barcode_type` | `JAN` (prefixes `45`/`49`) or `EAN-13` (other GS1 prefixes) |
| `series` | Root franchise name in uppercase (e.g., `NARUTO`, `DEMON SLAYER`) |
| `character` | Character name from published product specifications, when listed |
| `title` | Release title |
| `manufacturer` | Manufacturer or studio name |
| `line` | Product line or format (e.g., `S.H.Figuarts`, `Pop Up Parade`, `ARTFX J`) |
| `scale` | Published scale (e.g., `1/7`, `1/8`, `Non-scale`), when listed |
| `height_or_dimensions` | Published height or dimensions from manufacturer/retailer specifications |
| `release` | Published release month or date, when listed |
| `category` | `anime`, `gaming`, `series`, or `art` |
| `guide_url` | Canonical specification and buying guide URL on `geekrelic.me` |

## Quick Usage Examples

Look up a barcode with `jq` (for example, Jujutsu Kaisen Kento Nanami S.H.Figuarts):

```bash
jq '.entries[] | select(.barcode == "4580886840779")' data/jan-codes.json
```

Filter a franchise with Python:

```python
import csv

with open("data/jan-codes.csv", encoding="utf-8") as f:
    naruto = [row for row in csv.DictReader(f) if row["series"] == "NARUTO"]

print(f"{len(naruto)} Naruto barcodes listed")
```

## Top Franchises in This Dataset

| Franchise | Barcodes |
| :--- | ---: |
| NARUTO | 50 |
| FAIRY TAIL | 26 |
| THAT TIME I GOT REINCARNATED AS A SLIME | 19 |
| DEMON SLAYER | 16 |
| LEAGUE OF LEGENDS | 15 |
| HELL'S PARADISE | 11 |
| FATE | 10 |
| MY HERO ACADEMIA | 10 |
| BLUE ARCHIVE | 9 |
| HUNTER X HUNTER | 8 |
| MARVEL | 8 |
| YU-GI-OH! | 8 |
| ATTACK ON TITAN | 7 |
| FULLMETAL ALCHEMIST | 7 |
| MY LITTLE PONY | 6 |

## Bootleg Identification & Buying Guides

Related reference guides published on [GeekRelic](https://geekrelic.me/):

- [Best Place to Buy Anime Figures (2026 Guide)](https://geekrelic.me/blog/buyers-guides/where-to-buy-authentic-anime-figures-solaris-hlj-cdjapan-guide/)
- [How to Spot Fake Jujutsu Kaisen S.H.Figuarts](https://geekrelic.me/blog/buyers-guides/jujutsu-kaisen-shfiguarts-bootleg-spotter-authentic-jan-guide/)
- [Fake Dragon Ball SHF: How to Spot Bootlegs](https://geekrelic.me/blog/buyers-guides/dragon-ball-fake-sh-figuarts-spotter-guide/)
- [How to Spot a Fake Naruto S.H.Figuarts](https://geekrelic.me/blog/buyers-guides/naruto-fake-sh-figuarts-spotter-guide/)
- [Fake Demon Slayer S.H.Figuarts: How to Spot One](https://geekrelic.me/blog/buyers-guides/demon-slayer-fake-sh-figuarts-spotter-guide/)
- [Fake Hell's Paradise Figures: How to Spot Them](https://geekrelic.me/blog/buyers-guides/hells-paradise-figures-bootleg-spotter-guide/)
- [Fairy Tail FREEing Bunny Bootleg Guide](https://geekrelic.me/blog/buyers-guides/fairy-tail-freeing-bunny-bootleg-guide/)
- [Wakamo 1/7: Fair Price and How to Avoid Fakes](https://geekrelic.me/blog/buyers-guides/blue-archive-kosaka-wakamo-bootleg-vs-authentic-guide/)
- [How Wide Are Miku Figures? Shelf Sizes](https://geekrelic.me/blog/buyers-guides/displaying-hatsune-miku-figures-twin-tail-support-shelf-clearance-guide/)
- [Scale vs Prize Miku Figures: Worth It?](https://geekrelic.me/blog/comparisons/hatsune-miku-scale-vs-prize-figures-kotobukiya-furyu-taito-guide/)

## Methodology & Corrections

GeekRelic does not own or physically test the figures listed. Entries summarize published manufacturer specifications, official product photos, and authorized retailer listings. Read more on [GeekRelic About & Sources](https://geekrelic.me/about/).

Spotted a wrong barcode, a reissue with a separate JAN code, or a missing specification? Open a GitHub Issue in this repository or email `contact@geekrelic.me` with the manufacturer or retailer source URL.

## License

The factual dataset in `data/` is dedicated to the public domain under [CC0 1.0 Universal](LICENSE).
