# Chexlow Cross-Store Price Spread Benchmark

Open aggregated pricing benchmark measuring how much identical fashion, beauty, handbags, footwear, and sports apparel items vary across verified online retailers on [Chexlow](https://chexlow.com).

- **Live interactive report**: https://chexlow.com/research/price-spread
- **Hugging Face dataset**: https://huggingface.co/datasets/mkan/chexlow-price-spread-benchmark
- **Live read-only API endpoint** (`GET`, no auth): `https://api.chexlow.com/api/v1/catalog/discovery/price-spread-report?siteDomain=chexlow&minStoreCount=3`
- **Developer docs, OpenAPI & Remote MCP**: https://chexlow.com/developers (`https://chexlow.com/openapi.json`, `https://chexlow.com/mcp`)

<!-- SNAPSHOT_START -->
## Snapshot Summary (`2026-12-28T15:10:00.248Z`)

| Metric | Value |
|---|---|
| Products analyzed (`store_count >= 3`) | **1,195** |
| Outliers excluded (`highest / lowest > 4x`) | **4** |
| Products with cross-store spread | **1,104 (92.4%)** |
| Distinct verified merchants | **26** |
| Distinct brands | **212** |
| Median price spread | **20.4% ($71.99 USD)** |
| Average price spread | **22.2% ($134.73 USD)** |

## Category Breakdown (Top 10 by Product Count)

| Category | Products | Average Spread | Median Spread | Median Savings (USD) |
|---|---:|---:|---:|---:|
| Women's Clothing | 231 | 25.0% | **24.8%** | $103.42 |
| Handbags | 136 | 22.5% | **22.5%** | $163.83 |
| Men's Clothing | 132 | 25.0% | **23.8%** | $98.73 |
| Fashion | 131 | 23.6% | **21.8%** | $83.45 |
| Women's Shoes | 102 | 26.4% | **27.0%** | $111.24 |
| Men's Shoes | 51 | 29.5% | **26.4%** | $99.12 |
| Fragrances | 45 | 35.3% | **38.6%** | $72.64 |
| Moisturizers | 43 | 7.7% | **2.6%** | $6.25 |
| Skincare | 42 | 7.3% | **1.5%** | $1.44 |
| Foundations | 25 | 14.5% | **7.7%** | $3.88 |

## Brand Highlights

| Brand | Products | Average Spread | Median Spread | Average Savings (USD) |
|---|---:|---:|---:|---:|
| Pinko | 65 | 21.3% | 22.3% | $89.02 |
| Nike | 55 | 17.7% | 15.7% | $19.42 |
| Adidas | 38 | 37.0% | 34.8% | $25.14 |
| Dolce & Gabbana | 31 | 30.2% | 29.4% | $416.19 |
| Golden Goose | 31 | 29.5% | 25.6% | $239.34 |
| Diesel | 30 | 26.9% | 23.9% | $144.80 |
| Dermalogica | 26 | 13.7% | 14.1% | $9.71 |
| Isabel Marant | 25 | 15.4% | 16.3% | $117.46 |
| Oribe | 25 | 9.4% | 1.5% | $9.92 |
| Brunello Cucinelli | 23 | 32.6% | 32.5% | $937.88 |
| Sisley Paris | 23 | 2.5% | 2.3% | $4.02 |
| Marc Jacobs | 22 | 24.1% | 26.0% | $105.50 |
<!-- SNAPSHOT_END -->

## Methodology

1. **Public gate eligibility**: Scans active Chexlow catalog products (`status = active`, `offer_count > 0`, `store_count >= 3`, categorized).
2. **Per-merchant normalization**: Computes each verified merchant's lowest active USD-normalized offer (`MIN(effective_price_usd)`) so multi-size or multi-variant listings from the same store do not inflate store counts or spreads.
3. **Outlier guard**: Excludes items where `highest_store_price_usd / lowest_store_price_usd > 4` (`11` items excluded in this snapshot) to filter extreme variant or feed mismatches.
4. **Spread formula**: `spread_pct = (highest - lowest) / highest * 100`, `savings_usd = highest - lowest`.

## Repository Contents

- `data/snapshot-2026-11-26.json` — Raw public API response captured on `2026-11-26T02:54:21.100Z`.
- `data/summary.csv` — Top-level aggregate metrics (`1` row).
- `data/categories.csv` — Category breakdown (`10` rows).
- `data/brands.csv` — Brand breakdown (`12` rows).
- `data/featured_examples.csv` — Verified multi-store product examples (`8` rows) with live comparison URLs.
- `scripts/fetch_live_report.py` & `scripts/fetch_live_report.sh` — Reproducible scripts to pull the latest live snapshot from the public API.
- `scripts/update_snapshot.py` & `.github/workflows/weekly-snapshot.yml` — Automated weekly snapshot refresher updating CSVs, dated JSON, and summary tables every Monday at `06:00 UTC`.

## Reproduce Live Snapshot

```bash
python3 scripts/fetch_live_report.py > data/latest.json
# or
bash scripts/fetch_live_report.sh
```

## License & Citation

Released under [CC-BY-4.0](LICENSE). Please cite [Chexlow's live report](https://chexlow.com/research/price-spread):

```bibtex
@misc{chexlow2026pricespread,
  title  = {Chexlow Cross-Store Fashion & Beauty Price Spread Benchmark},
  author = {{Chexlow}},
  year   = {2026},
  month  = {11},
  url    = {https://chexlow.com/research/price-spread}
}
```
