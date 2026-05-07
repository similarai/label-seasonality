# Label Seasonality Analysis

Analyze seasonality patterns for labels and label groups using GSC impression data attributed to SKUs.

## Overview

This tool attributes Google Search Console impressions from collection pages to individual SKUs, then aggregates by label to reveal weekly seasonality patterns.

**Data flow:**
```
proxy_pages (product_ids)
  → JOIN searchdata_url_impression on URL
  → unnest product_ids
  → JOIN product_labels on product_id
  → attribute: impressions / sku_count per SKU
  → aggregate by week + label
```

## Attribution Model

- **Equal attribution**: A page with N impressions and M SKUs contributes N/M impressions to each SKU
- **Label accumulation**: Each label accumulates impressions from all SKUs that have that label
- **Weekly aggregation**: Data is grouped by ISO week for trend analysis

## Current Scope

- **Workspace**: 931 (twinkl.co.uk)
- **Data source**: `datalake_searchdata_url_impression` (collection pages only)
- **Date range**: 2025-12-29 to 2026-05-04 (~19 weeks)
- **Label group**: `event` (top 20 labels by total impressions)

## Files

- `seasonality-viewer.html` - Interactive visualization (open in browser)
- `data/event_seasonality.json` - Exported data for the event label group

## SQL Query

The core query to generate seasonality data:

```sql
WITH page_impressions AS (
  SELECT
    pp.full_url,
    pp.product_ids,
    len(pp.product_ids) as sku_count,
    DATE_TRUNC('week', gsc.date::DATE) as week,
    SUM(gsc.impressions) as impressions
  FROM datalake_proxy_pages pp
  JOIN datalake_searchdata_url_impression gsc
    ON pp.full_url = gsc.url AND pp.index_id = gsc.index_id
  WHERE pp.index_id = 931
    AND len(pp.product_ids) > 0
  GROUP BY 1, 2, 3, 4
),
sku_impressions AS (
  SELECT
    unnest(product_ids) as product_id,
    week,
    impressions / sku_count as attributed_impressions
  FROM page_impressions
),
label_totals AS (
  SELECT
    pl.label,
    SUM(si.attributed_impressions) as total_impressions
  FROM sku_impressions si
  JOIN datalake_product_labels pl
    ON si.product_id = pl.product_id AND pl.index_id = 931
  WHERE pl.label_group = 'event'
  GROUP BY 1
  ORDER BY 2 DESC
  LIMIT 20
)
SELECT
  pl.label,
  si.week,
  ROUND(SUM(si.attributed_impressions), 1) as impressions
FROM sku_impressions si
JOIN datalake_product_labels pl
  ON si.product_id = pl.product_id AND pl.index_id = 931
WHERE pl.label_group = 'event'
  AND pl.label IN (SELECT label FROM label_totals)
GROUP BY 1, 2
ORDER BY 1, 2
```

## Key Findings (Event Labels)

| Event | Peak Week | Peak Impressions | Pattern |
|-------|-----------|------------------|---------|
| Easter | 2026-03-23 | 21,433 | Sharp seasonal spike |
| Valentine's Day | 2026-02-09 | 5,274 | Sharp seasonal spike |
| St. Patrick's Day | 2026-03-16 | 4,208 | Sharp seasonal spike |
| Mother's Day | 2026-03-09 | 4,136 | Sharp seasonal spike |
| Ramadan | 2026-02-16 | 3,243 | Broad seasonal bump |
| Eid al-Fitr | 2026-03-16 | 3,016 | Sharp seasonal spike |
| Earth Day | 2026-04-20 | 1,758 | Gradual rise through April |
| Christmas | 2026-03-16 | 26,933 | Evergreen (high baseline) |
| Halloween | 2026-03-16 | 7,450 | Evergreen (moderate baseline) |

## Future Work

- Add `/resources/` category pages (requires GSC data expansion)
- Support additional label groups (subject, audience, theme)
- Longer date range for full-year seasonality
- Normalization options (% of total, z-score)
- Run on other workspaces
