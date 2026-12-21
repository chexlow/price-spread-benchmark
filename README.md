# Chexlow Cross-Store Price Spread Benchmark

Open aggregated pricing benchmark measuring how much identical fashion, beauty, handbags, footwear, and sports apparel items vary across verified online retailers on [Chexlow](https://chexlow.com).

- **Live interactive report**: https://chexlow.com/research/price-spread
- **Hugging Face dataset**: https://huggingface.co/datasets/mkan/chexlow-price-spread-benchmark
- **Live read-only API endpoint** (`GET`, no auth): `https://api.chexlow.com/api/v1/catalog/discovery/price-spread-report?siteDomain=chexlow&minStoreCount=3`
- **Developer docs, OpenAPI & Remote MCP**: https://chexlow.com/developers (`https://chexlow.com/openapi.json`, `https://chexlow.com/mcp`)

<!-- SNAPSHOT_START -->
## Snapshot Summary (`2026-12-21T13:50:00.277Z`)

| Metric | Value |
|---|---|
| Products analyzed (`store_count >= 3`) | **1,384** |
| Outliers excluded (`highest / lowest > 4x`) | **4** |
| Products with cross-store spread | **1,278 (92.3%)** |
| Distinct verified merchants | **26** |
| Distinct brands | **250** |
| Median price spread | **22.2% ($64.97 USD)** |
| Average price spread | **24.4% ($127.29 USD)** |

## Category Breakdown (Top 10 by Product Count)

| Category | Products | Average Spread | Median Spread | Median Savings (USD) |
|---|---:|---:|---:|---:|
| Women's Clothing | 251 | 25.0% | **22.2%** | $108.97 |
| Handbags | 145 | 22.4% | **22.7%** | $149.45 |
| Men's Clothing | 130 | 25.3% | **25.3%** | $102.39 |
| Fashion | 128 | 25.3% | **24.9%** | $86.79 |
| Women's Shoes | 112 | 25.4% | **24.8%** | $100.39 |
| Fragrances | 108 | 37.1% | **38.7%** | $56.48 |
| Men's Shoes | 57 | 27.1% | **25.0%** | $80.74 |
| Men's Fragrances | 56 | 41.0% | **41.0%** | $58.42 |
| Women's Fragrances | 45 | 38.9% | **42.2%** | $58.54 |
| Moisturizers | 45 | 9.2% | **5.1%** | $6.05 |

## Brand Highlights

| Brand | Products | Average Spread | Median Spread | Average Savings (USD) |
|---|---:|---:|---:|---:|
| Pinko | 78 | 22.2% | 19.2% | $87.38 |
| Nike | 46 | 17.1% | 15.2% | $21.82 |
| Dolce & Gabbana | 39 | 31.0% | 29.5% | $336.30 |
| Adidas | 38 | 39.4% | 36.4% | $26.37 |
| Golden Goose | 31 | 29.6% | 27.4% | $244.54 |
| Diesel | 29 | 27.1% | 25.9% | $147.19 |
| Dermalogica | 27 | 11.5% | 11.5% | $7.21 |
| Brunello Cucinelli | 26 | 34.4% | 32.7% | $904.64 |
| Versace | 26 | 33.6% | 30.4% | $176.35 |
| Isabel Marant | 26 | 15.0% | 16.3% | $115.29 |
| Oribe | 26 | 9.5% | 0.8% | $9.78 |
| Marc Jacobs | 22 | 21.8% | 21.5% | $95.75 |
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
