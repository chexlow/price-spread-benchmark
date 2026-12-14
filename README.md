# Chexlow Cross-Store Price Spread Benchmark

Open aggregated pricing benchmark measuring how much identical fashion, beauty, handbags, footwear, and sports apparel items vary across verified online retailers on [Chexlow](https://chexlow.com).

- **Live interactive report**: https://chexlow.com/research/price-spread
- **Hugging Face dataset**: https://huggingface.co/datasets/mkan/chexlow-price-spread-benchmark
- **Live read-only API endpoint** (`GET`, no auth): `https://api.chexlow.com/api/v1/catalog/discovery/price-spread-report?siteDomain=chexlow&minStoreCount=3`
- **Developer docs, OpenAPI & Remote MCP**: https://chexlow.com/developers (`https://chexlow.com/openapi.json`, `https://chexlow.com/mcp`)

<!-- SNAPSHOT_START -->
## Snapshot Summary (`2026-12-14T23:50:00.233Z`)

| Metric | Value |
|---|---|
| Products analyzed (`store_count >= 3`) | **1,361** |
| Outliers excluded (`highest / lowest > 4x`) | **3** |
| Products with cross-store spread | **1,284 (94.3%)** |
| Distinct verified merchants | **26** |
| Distinct brands | **242** |
| Median price spread | **23.7% ($74.62 USD)** |
| Average price spread | **26.0% ($156.79 USD)** |

## Category Breakdown (Top 10 by Product Count)

| Category | Products | Average Spread | Median Spread | Median Savings (USD) |
|---|---:|---:|---:|---:|
| Women's Clothing | 246 | 28.6% | **27.4%** | $143.45 |
| Handbags | 144 | 25.2% | **21.9%** | $190.62 |
| Men's Clothing | 134 | 29.8% | **31.5%** | $142.30 |
| Fashion | 129 | 29.0% | **28.4%** | $106.69 |
| Women's Shoes | 119 | 26.7% | **24.7%** | $106.60 |
| Fragrances | 94 | 36.6% | **38.2%** | $52.81 |
| Men's Shoes | 63 | 28.7% | **26.0%** | $89.54 |
| Men's Fragrances | 49 | 42.2% | **46.7%** | $56.01 |
| Moisturizers | 44 | 7.7% | **2.6%** | $4.02 |
| Skincare | 42 | 9.6% | **1.8%** | $2.11 |

## Brand Highlights

| Brand | Products | Average Spread | Median Spread | Average Savings (USD) |
|---|---:|---:|---:|---:|
| Pinko | 76 | 21.9% | 16.5% | $98.32 |
| Nike | 47 | 18.4% | 19.8% | $24.53 |
| Adidas | 45 | 40.6% | 40.0% | $30.90 |
| Golden Goose | 33 | 32.6% | 30.4% | $300.02 |
| Dolce & Gabbana | 32 | 35.7% | 41.1% | $498.95 |
| Diesel | 28 | 31.2% | 29.4% | $177.91 |
| Brunello Cucinelli | 26 | 36.3% | 32.7% | $960.28 |
| Dermalogica | 26 | 11.5% | 12.3% | $7.46 |
| Marc Jacobs | 25 | 28.1% | 23.0% | $132.81 |
| Oribe | 25 | 9.9% | 1.8% | $10.24 |
| Isabel Marant | 23 | 17.5% | 16.5% | $135.63 |
| Versace | 22 | 38.1% | 38.9% | $228.39 |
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
