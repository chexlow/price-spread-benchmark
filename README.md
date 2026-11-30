# Chexlow Cross-Store Price Spread Benchmark

Open aggregated pricing benchmark measuring how much identical fashion, beauty, handbags, footwear, and sports apparel items vary across verified online retailers on [Chexlow](https://chexlow.com).

- **Live interactive report**: https://chexlow.com/research/price-spread
- **Hugging Face dataset**: https://huggingface.co/datasets/mkan/chexlow-price-spread-benchmark
- **Live read-only API endpoint** (`GET`, no auth): `https://api.chexlow.com/api/v1/catalog/discovery/price-spread-report?siteDomain=chexlow&minStoreCount=3`
- **Developer docs, OpenAPI & Remote MCP**: https://chexlow.com/developers (`https://chexlow.com/openapi.json`, `https://chexlow.com/mcp`)

<!-- SNAPSHOT_START -->
## Snapshot Summary (`2026-11-30T17:50:00.206Z`)

| Metric | Value |
|---|---|
| Products analyzed (`store_count >= 3`) | **1,551** |
| Outliers excluded (`highest / lowest > 4x`) | **10** |
| Products with cross-store spread | **1,502 (96.8%)** |
| Distinct verified merchants | **27** |
| Distinct brands | **257** |
| Median price spread | **22.2% ($79.01 USD)** |
| Average price spread | **23.8% ($151.72 USD)** |

## Category Breakdown (Top 10 by Product Count)

| Category | Products | Average Spread | Median Spread | Median Savings (USD) |
|---|---:|---:|---:|---:|
| Women's Clothing | 310 | 25.5% | **22.2%** | $109.04 |
| Handbags | 185 | 25.3% | **25.1%** | $168.35 |
| Men's Clothing | 174 | 26.6% | **25.5%** | $109.63 |
| Fashion | 160 | 24.3% | **22.2%** | $98.13 |
| Women's Shoes | 154 | 24.7% | **22.4%** | $111.26 |
| Men's Shoes | 82 | 26.2% | **25.2%** | $74.85 |
| Fragrances | 55 | 32.9% | **29.9%** | $53.98 |
| Moisturizers | 45 | 8.3% | **3.5%** | $3.28 |
| Skincare | 44 | 13.0% | **3.6%** | $2.77 |
| Hair Styling | 27 | 22.7% | **13.8%** | $7.08 |

## Brand Highlights

| Brand | Products | Average Spread | Median Spread | Average Savings (USD) |
|---|---:|---:|---:|---:|
| Pinko | 99 | 25.1% | 24.9% | $101.33 |
| Adidas | 53 | 32.7% | 30.0% | $25.14 |
| Golden Goose | 45 | 24.0% | 21.4% | $168.19 |
| Dolce & Gabbana | 44 | 30.0% | 29.4% | $385.00 |
| Nike | 44 | 18.5% | 21.2% | $23.91 |
| Brunello Cucinelli | 33 | 24.9% | 31.3% | $865.23 |
| Diesel | 28 | 41.3% | 41.3% | $240.94 |
| Oribe | 26 | 12.5% | 6.8% | $11.85 |
| Autry | 25 | 23.9% | 24.0% | $56.80 |
| Gucci | 23 | 26.2% | 31.0% | $347.54 |
| Marc Jacobs | 23 | 22.8% | 21.2% | $114.80 |
| Isabel Marant | 23 | 15.9% | 16.2% | $117.36 |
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
