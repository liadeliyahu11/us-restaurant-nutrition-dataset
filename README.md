# US Restaurant Chains Nutrition & Coach Score Dataset (50 Chains, 2,042 Items)

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC_BY_4.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)

Open, structured nutritional quality dataset covering **2,042 menu items across 50 major US restaurant chains**, with every dish scored from **0 to 100** using one transparent, reproducible **Coach Score** nutrient-density formula.

- **Canonical Dataset Page & Live Explorer:** [https://caloaiapp.com/coach-score-index](https://caloaiapp.com/coach-score-index)
- **Maintainer:** [Snackly](https://caloaiapp.com) (`support@caloaiapp.com`)
- **License:** Creative Commons Attribution 4.0 International (**CC BY 4.0**) — free for research, journalism, visualizations, and commercial/non-commercial projects with attribution and a link back to `https://caloaiapp.com/coach-score-index`.

---

## Files Included

| File | Rows | Description |
|---|---:|---|
| `coach-score-index.csv` | 50 | Per-chain summary rankings: category, item counts, official verified counts, average Coach Score, average calories, average protein, % high-protein items, and top-scoring item. |
| `coach-score-items.csv` | 2,042 | Item-level nutrition records across all 50 chains: calories, protein, carbs, fat, fiber, sodium, Coach Score (0–100), dietary tags, and per-row provenance (`source`, `verified`). |

---

## Data Provenance & Important Comparability Caveat

Transparency matters more than clean-looking leaderboards. Every row in `coach-score-items.csv` explicitly records its provenance in the `source` and `verified` columns so analysts can filter strictly to official chain nutrition guides when needed.

### Provenance Breakdown (`coach-score-items.csv`)

| `source` Value | `verified` | Rows | Share | Description |
|---|---|---:|---:|---|
| `official` | `yes` | **1,518** | 71.4% | Extracted directly from official published chain nutrition guides (PDF/web) |
| `curated` | `no` | **514** | 28.1% | Curated core-menu entries for chains without a machine-readable full guide (plus core combo/summary items) |
| `openfoodfacts` | `no` | **10** | 0.5% | Supplemented from Open Food Facts (`Cracker Barrel`: 5 items, `Red Lobster`: 5 items) |

### Complete Published Menus (7 Chains) vs. Curated Samples (43 Chains)

**Read `items_scored` and `verified_items` before comparing two chains' averages:**

- **7 Complete-Menu Chains (`>= 40` items scored, 1,518 official items):**
  - **The Cheesecake Factory** — 567 items (561 `official`, 6 `curated`)
  - **Panera Bread** — 324 items (315 `official`, 9 `curated`)
  - **Culver's** — 222 items (217 `official`, 5 `curated`)
  - **Popeyes Louisiana Kitchen** — 84 items (79 `official`, 5 `curated`)
  - **Chipotle Mexican Grill** — 79 items (67 `official`, 12 `curated`)
  - **Sweetgreen** — 51 items (46 `official`, 5 `curated`) *(includes 7 retail dressing bottles in the official guide)*
  - **Five Guys** — 46 items (35 `official`, 11 `curated`)
- **43 Curated-Sample Chains (`10`–`17` items scored):** Core flagship entrées, sides, and salads sampled per chain.

Because complete published menus include desserts, milkshakes, sauces, sides, and retail dressing bottles that curated core-menu samples omit, **the 8 complete-menu chains average a 42.9 Coach Score versus 48.0 for the 42 sampled chains**. Compare chain averages *within* each coverage group, or filter `coach-score-items.csv` to `verified == "yes"` for strictly official published data.

---

## Schema Dictionary

### 1. `coach-score-index.csv` (50 rows, 12 columns)

| Column | Type | Description |
|---|---|---|
| `rank` | integer | 1–50 rank ordered by `avg_coach_score` descending, then chain name ascending. |
| `chain` | string | Official display name of the US restaurant chain (e.g., `Chipotle Mexican Grill`). |
| `slug` | string | URL slug matching `https://caloaiapp.com/restaurants/<slug>`. |
| `category` | string | Chain category: `fast-food` (24), `fast-casual` (14), `casual-dining` (11), or `cafe` (1). |
| `items_scored` | integer | Total menu items scored for this chain (`10`–`567`). |
| `avg_coach_score` | integer | Mean Coach Score (`0`–`100`) across all scored items for this chain. |
| `best_item` | string | Name of the highest-scoring item on the chain's scored menu. |
| `best_item_score` | integer | Coach Score of `best_item`. |
| `avg_calories` | integer | Mean calories (kcal) across scored items for this chain. |
| `avg_protein_g` | integer | Mean protein (grams) across scored items for this chain. |
| `pct_items_high_protein` | integer | Percentage (`0`–`100`) of scored items tagged `high-protein` (`>= 25g` protein). |
| `verified_items` | integer | Count of items for this chain sourced directly from official published chain nutrition guides. |

### 2. `coach-score-items.csv` (2,042 rows, 12 columns)

| Column | Type | Description |
|---|---|---|
| `chain` | string | Restaurant chain name (joins cleanly with `coach-score-index.csv` on `chain`). |
| `item` | string | Menu item name as published in the chain nutrition guide or curated menu. |
| `calories` | number | Total energy in kilocalories (`0`–`2950`; mean `515.2`, median `390.0`). |
| `protein_g` | number | Protein in grams (`0`–`120`; mean `18.9`, median `12.0`). |
| `carbs_g` | number | Total carbohydrates in grams. |
| `fat_g` | number | Total fat in grams. |
| `fiber_g` | number | Dietary fiber in grams. |
| `sodium_mg` | number | Sodium in milligrams (`0`–`7080`; mean `919.1`, median `630.0`). |
| `coach_score` | integer | Nutrient-density Coach Score (`0`–`100`; mean `45.3`, median `49.0`). |
| `tags` | string | Space-delimited dietary tags (may be empty for 207 items). Values & counts: `low-calorie` (951; ≤400 kcal), `high-protein` (606; ≥25g protein), `low-carb` (504; ≤20g carbs), `high-fiber` (442; ≥5g fiber), `glp1-friendly` (137; 230–600 kcal, ≥20g protein, fiber-bearing). |
| `source` | string | Data provenance: `official` (1,518), `curated` (514), or `openfoodfacts` (10). |
| `verified` | string | `yes` if sourced directly from an official published chain nutrition guide (1,518 rows), otherwise `no` (530 rows). |

---

## Coach Score Formula

The Coach Score is an open, deterministic 0–100 measure of nutrient density per calorie. Every item starts at `50`:

1. **Protein density bonus:** `+ (protein_g / calories) * 100 * 2.5`
2. **Fiber density bonus:** `+ (fiber_g / calories) * 100 * 3.0`
3. **Excess fat penalty:** If calories from fat (`fat_g * 9 / calories`) exceed `0.35`, subtract `30 * (fat_share - 0.35)`
4. **Excess sodium penalty:** If sodium per calorie (`sodium_mg / calories`) exceeds `1.0`, subtract `10 * (sodium_per_cal - 1.0)`
5. **Clamp:** Clamp final score to `[0, 100]` and round.

*Full formula discussion:* [https://caloaiapp.com/guides/what-is-plate-score](https://caloaiapp.com/guides/what-is-plate-score)

---

## Quickstart (Python / pandas)

```python
import pandas as pd

chains = pd.read_csv("coach-score-index.csv")
items = pd.read_csv("coach-score-items.csv")

print(f"Chains: {len(chains)} | Items: {len(items)} | Official verified: {(items['verified'] == 'yes').sum()}")

# 1. Filter to official published guides only
official = items[items["verified"] == "yes"].copy()

# 2. Highest protein-per-calorie dishes under 400 calories (30g+ protein)
lean_protein = (
    items[(items["calories"] > 0) & (items["calories"] <= 400) & (items["protein_g"] >= 30)]
    .assign(protein_per_100_cal=lambda df: (df["protein_g"] / df["calories"] * 100).round(1))
    .sort_values(["protein_per_100_cal", "protein_g"], ascending=False)
)
print("\nTop 10 Lean High-Protein Dishes (<=400 cal, >=30g protein):")
print(lean_protein[["chain", "item", "calories", "protein_g", "protein_per_100_cal", "coach_score"]].head(10).to_string(index=False))

# 3. Single-dish sodium traps exceeding FDA's 2,300 mg daily limit (official guides only)
sodium_traps = official[official["sodium_mg"] >= 2300].sort_values("sodium_mg", ascending=False)
print(f"\nOfficial items >= 2,300 mg sodium: {len(sodium_traps)}")
print(sodium_traps[["chain", "item", "calories", "sodium_mg", "coach_score"]].head(5).to_string(index=False))

# 4. GLP-1-friendly balanced items
glp1 = items[items["tags"].fillna("").str.contains("glp1-friendly")].sort_values("coach_score", ascending=False)
print(f"\nGLP-1-friendly tagged items: {len(glp1)} ({len(glp1)/len(items)*100:.1f}%)")
print(glp1[["chain", "item", "calories", "protein_g", "fiber_g", "coach_score"]].head(5).to_string(index=False))
```

---

## Publishing to Kaggle & GitHub

### Upload to Kaggle (via Kaggle CLI)

1. Edit `dataset-metadata.json` and replace `YOUR_KAGGLE_USERNAME` in `"id"` with your Kaggle handle.
2. Run from this directory:

```bash
pip install kaggle
kaggle datasets create -p .
```

To push future data refreshes:

```bash
kaggle datasets version -p . -m "Refresh chain nutrition guides and Coach Scores"
```

### Publish on GitHub

1. Create a public repo (e.g., `snackly-coach-score-dataset`) containing this folder's files (`README.md`, `coach-score-index.csv`, `coach-score-items.csv`, `dataset-metadata.json`).
2. Add GitHub topics: `nutrition-dataset`, `restaurant-nutrition`, `fast-food-data`, `open-data`, `csv`, `cc-by-4-0`, `data-science`.
3. Set the repository Website URL to `https://caloaiapp.com/coach-score-index`.

---

## Citation

If you use this dataset in an article, notebook, app, or research paper, please credit Snackly and link to the canonical index:

**Plain text:**
> Snackly (2026). *The Coach Score Index: Nutritional Quality Scores for 2,042 Menu Items Across 50 US Restaurant Chains* [Dataset, CC BY 4.0]. Available at https://caloaiapp.com/coach-score-index

**BibTeX:**
```bibtex
@dataset{snackly_coach_score_index_2026,
  author       = {Eliyahu, Liad and {Snackly}},
  title        = {The Coach Score Index: Nutritional Quality Scores for 2,042 Menu Items Across 50 US Restaurant Chains},
  year         = {2026},
  publisher    = {Snackly},
  license      = {CC-BY-4.0},
  url          = {https://caloaiapp.com/coach-score-index}
}
```

---

## Disclaimer

This dataset provides general nutrition information compiled from published restaurant nutrition guides and curated references; it is not medical advice. Restaurant recipes, portions, and regional formulations change frequently. Anyone managing a medical condition or taking GLP-1 medications should consult a qualified healthcare provider.
