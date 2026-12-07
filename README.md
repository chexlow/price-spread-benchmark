# Chexlow Cross-Store Price Spread Benchmark

Open aggregated pricing benchmark measuring how much identical fashion, beauty, handbags, footwear, and sports apparel items vary across verified online retailers on [Chexlow](https://chexlow.com).

- **Live interactive report**: https://chexlow.com/research/price-spread
- **Hugging Face dataset**: https://huggingface.co/datasets/mkan/chexlow-price-spread-benchmark
- **Live read-only API endpoint** (`GET`, no auth): `https://api.chexlow.com/api/v1/catalog/discovery/price-spread-report?siteDomain=chexlow&minStoreCount=3`
- **Developer docs, OpenAPI & Remote MCP**: https://chexlow.com/developers (`https://chexlow.com/openapi.json`, `https://chexlow.com/mcp`)

<!-- SNAPSHOT_START -->
## Snapshot Summary (`2026-12-07T17:50:00.276Z`)

| Metric | Value |
|---|---|
| Products analyzed (`store_count >= 3`) | **1,374** |
| Outliers excluded (`highest / lowest > 4x`) | **6** |
| Products with cross-store spread | **1,328 (96.7%)** |
| Distinct verified merchants | **26** |
| Distinct brands | **245** |
| Median price spread | **24.6% ($79.41 USD)** |
| Average price spread | **26.6% ($169.55 USD)** |

## Category Breakdown (Top 10 by Product Count)

| Category | Products | Average Spread | Median Spread | Median Savings (USD) |
|---|---:|---:|---:|---:|
| Women's Clothing | 268 | 28.4% | **25.5%** | $143.06 |
| Handbags | 156 | 25.1% | **21.3%** | $189.85 |
| Men's Clothing | 144 | 30.3% | **30.7%** | $141.38 |
| Fashion | 128 | 29.6% | **28.5%** | $118.64 |
| Women's Shoes | 128 | 26.9% | **24.8%** | $108.57 |
| Fragrances | 84 | 37.5% | **38.5%** | $53.64 |
| Men's Shoes | 67 | 28.2% | **26.0%** | $85.41 |
| Men's Fragrances | 37 | 43.8% | **47.4%** | $56.01 |
| Moisturizers | 36 | 12.8% | **8.0%** | $8.98 |
| Skincare | 34 | 15.0% | **2.6%** | $4.13 |

## Brand Highlights

| Brand | Products | Average Spread | Median Spread | Average Savings (USD) |
|---|---:|---:|---:|---:|
| Pinko | 98 | 22.4% | 16.6% | $99.75 |
| Adidas | 47 | 32.1% | 29.2% | $22.63 |
| Nike | 39 | 19.5% | 20.2% | $25.04 |
| Golden Goose | 38 | 32.2% | 28.8% | $281.41 |
| Dolce & Gabbana | 36 | 36.1% | 41.1% | $523.16 |
| Diesel | 34 | 31.7% | 29.3% | $180.48 |
| Brunello Cucinelli | 28 | 35.1% | 32.7% | $1,086.68 |
| Marc Jacobs | 25 | 26.1% | 17.5% | $127.66 |
| Oribe | 24 | 13.1% | 9.5% | $12.47 |
| Versace | 23 | 38.7% | 39.2% | $233.77 |
| New Balance | 23 | 37.3% | 32.9% | $78.21 |
| Isabel Marant | 22 | 17.2% | 16.6% | $134.58 |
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
