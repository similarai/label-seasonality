# Label Seasonality MCP Tools - Implementation Plan

## Overview

Add two new MCP tools to the `lonebizapi` repo that analyze label/topic seasonality from GSC impression data:

1. **`list_label_groups`** - Discover available label groups and their statistics
2. **`get_label_seasonality`** - Get time-series seasonality data for labels

## Repository Context

**Repo:** `similarai/lonebizapi`
**MCP Server location:** `mcp-server/src/similarai_mcp/`

### Key Files Reference

| File | Purpose | Key patterns |
|------|---------|--------------|
| `server.py:170-181` | Tool registration via imports | Add new import here |
| `tools/helpers.py:103-117` | `get_backend(ctx)` for authenticated HTTP client | Use for all backend calls |
| `tools/analysis.py:209-238` | `query_sql` tool - runs SQL via backend | Reference for SQL execution pattern |
| `backend/client.py:9-13` | `BackendError` exception class | Use for error handling |
| `tools/candidates.py:10-141` | Complex parameter handling example | Reference for optional params, filtering |
| `bigcommerce_scraper.py:240-257` | `asyncio.gather` with semaphore | Reference for parallel execution |
| `tests/conftest.py:11-39` | `MockBackendClient` for testing | Use for unit tests |
| `tests/test_analysis.py:8-42` | Test patterns | Reference for test structure |

---

## Tool 1: `list_label_groups`

### Purpose
Allow users to discover what label groups exist for a workspace and their relative sizes before running the main seasonality query.

### Parameters

```python
async def list_label_groups(
    ctx: Context,
    workspace_id: int,
    min_products: int = 3,
    min_impressions: int = 100,
) -> dict:
```

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `workspace_id` | int | yes | - | Workspace to analyze |
| `min_products` | int | no | 3 | Minimum products per label to include |
| `min_impressions` | int | no | 100 | Minimum daily impressions threshold |

### Response Schema

```json
{
  "workspace_id": 931,
  "sample_date": "2026-04-01",
  "label_groups": [
    {
      "name": "vertical",
      "label_count": 1488,
      "total_impressions": 566179.5,
      "top_labels": ["mathematics", "education", "language"]
    },
    ...
  ],
  "filters": {
    "min_products": 3,
    "min_impressions": 100
  }
}
```

### SQL Query (single day sample)

```sql
WITH label_products AS (
  SELECT label_group, label, COUNT(DISTINCT product_id) as product_count
  FROM datalake_product_labels
  WHERE index_id = {workspace_id}
  GROUP BY label_group, label
),
gsc_daily AS (
  SELECT url, SUM(impressions) as impressions
  FROM datalake_full_searchdata_url_impression
  WHERE index_id = {workspace_id} AND date = '{sample_date}'
  GROUP BY url
),
crawled_products AS (
  SELECT cp.url, unnest(cp.skus) as sku, len(cp.skus) as sku_count
  FROM datalake_crawled_pages cp
  WHERE cp.index_id = {workspace_id} AND len(cp.skus) > 0
),
proxy_products AS (
  SELECT pp.full_url as url, unnest(pp.product_ids) as product_id, len(pp.product_ids) as sku_count
  FROM datalake_proxy_pages pp
  WHERE pp.index_id = {workspace_id} AND len(pp.product_ids) > 0
),
crawled_impressions AS (
  SELECT p.id as product_id, g.impressions / c.sku_count as attr_impr
  FROM gsc_daily g
  JOIN crawled_products c ON g.url = c.url
  JOIN datalake_products p ON c.sku = p.sku AND p.index_id = {workspace_id}
),
proxy_impressions AS (
  SELECT pr.product_id, g.impressions / pr.sku_count as attr_impr
  FROM gsc_daily g
  JOIN proxy_products pr ON g.url = pr.url
),
all_impressions AS (
  SELECT product_id, attr_impr FROM crawled_impressions
  UNION ALL
  SELECT product_id, attr_impr FROM proxy_impressions
),
label_impressions AS (
  SELECT pl.label_group, pl.label, SUM(ai.attr_impr) as impressions
  FROM all_impressions ai
  JOIN datalake_product_labels pl ON ai.product_id = pl.product_id AND pl.index_id = {workspace_id}
  GROUP BY 1, 2
)
SELECT
  lp.label_group,
  lp.label,
  lp.product_count,
  COALESCE(ROUND(li.impressions, 1), 0) as impressions
FROM label_products lp
LEFT JOIN label_impressions li ON lp.label_group = li.label_group AND lp.label = li.label
WHERE lp.product_count >= {min_products}
  AND COALESCE(li.impressions, 0) >= {min_impressions}
ORDER BY impressions DESC
```

### Implementation Steps

1. Get most recent date from GSC data:
   ```sql
   SELECT MAX(date) FROM datalake_full_searchdata_url_impression WHERE index_id = {workspace_id}
   ```

2. Run the main query above

3. Aggregate results by label_group in Python:
   ```python
   groups = {}
   for row in results:
       group = row["label_group"]
       if group not in groups:
           groups[group] = {"name": group, "label_count": 0, "total_impressions": 0, "top_labels": []}
       groups[group]["label_count"] += 1
       groups[group]["total_impressions"] += row["impressions"]
       if len(groups[group]["top_labels"]) < 5:
           groups[group]["top_labels"].append(row["label"])
   ```

4. Sort by total_impressions descending

---

## Tool 2: `get_label_seasonality`

### Purpose
Return time-series impression data for labels, aggregated by the specified granularity.

### Parameters

```python
async def get_label_seasonality(
    ctx: Context,
    workspace_ids: list[int],
    label_groups: list[str] | None = None,
    start_date: str | None = None,
    end_date: str | None = None,
    top_n: int = 20,
    min_products: int = 3,
    granularity: str = "weekly",
) -> dict:
```

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `workspace_ids` | list[int] | yes | - | Workspaces to include |
| `label_groups` | list[str] | no | top 5 | Groups to include, or `["all"]` |
| `start_date` | str | no | earliest | ISO date (YYYY-MM-DD) |
| `end_date` | str | no | latest | ISO date (YYYY-MM-DD) |
| `top_n` | int | no | 20 | Max labels per group |
| `min_products` | int | no | 3 | Minimum products per label |
| `granularity` | str | no | "weekly" | One of: quarterly, monthly, weekly, daily, weekdaily |

### Response Schema

```json
{
  "periods": ["2026-01-06", "2026-01-13", ...],
  "groups": {
    "event": {
      "labels": [
        {
          "name": "easter",
          "data": [2429.7, 4006.2, ...],
          "total": 120795.6,
          "product_count": 3172,
          "peak": {
            "period": "2026-03-23",
            "value": 21432.9
          }
        }
      ]
    },
    "audience": { ... }
  },
  "metadata": {
    "workspace_ids": [931],
    "label_groups": ["event", "audience"],
    "date_range": ["2026-01-08", "2026-05-04"],
    "granularity": "weekly",
    "filters": {
      "top_n": 20,
      "min_products": 3
    }
  }
}
```

### Granularity SQL Expressions

| Granularity | SQL Expression | Period Format |
|-------------|----------------|---------------|
| quarterly | `DATE_TRUNC('quarter', date::DATE)` | "2026-01-01" |
| monthly | `DATE_TRUNC('month', date::DATE)` | "2026-01-01" |
| weekly | `DATE_TRUNC('week', date::DATE)` | "2026-01-06" |
| daily | `date::DATE` | "2026-01-08" |
| weekdaily | `DAYOFWEEK(date::DATE)` | "Monday", "Tuesday", etc. |

### Chunking Strategy

**Problem:** Full date range queries timeout (>30s). Single-week queries complete in ~1-1.2s.

**Solution:** Query week-by-week, aggregate in Python.

```python
import asyncio
from datetime import datetime, timedelta

async def _query_week(backend, workspace_id: int, week_start: str, week_end: str, params: dict) -> list[dict]:
    """Query a single week of data."""
    sql = build_seasonality_sql(workspace_id, week_start, week_end, params)
    result = await backend.post(
        f"index/{workspace_id}/query-sql/",
        json={"sql": sql, "limit": 10000}
    )
    return result.get("rows", [])

async def _query_workspace(ctx, workspace_id: int, weeks: list[tuple[str, str]], params: dict) -> list[dict]:
    """Query all weeks for a workspace sequentially."""
    backend = await get_backend(ctx)
    all_rows = []
    for week_start, week_end in weeks:
        rows = await _query_week(backend, workspace_id, week_start, week_end, params)
        all_rows.extend(rows)
    return all_rows

async def query_all_workspaces(ctx, workspace_ids: list[int], weeks: list, params: dict) -> dict[int, list]:
    """Query all workspaces in parallel."""
    tasks = [_query_workspace(ctx, ws_id, weeks, params) for ws_id in workspace_ids]
    results = await asyncio.gather(*tasks)
    return dict(zip(workspace_ids, results))
```

### Weekly Chunk SQL Query

```sql
WITH gsc_chunk AS (
  SELECT url, {period_expr} as period, SUM(impressions) as impressions
  FROM datalake_full_searchdata_url_impression
  WHERE index_id = {workspace_id}
    AND date >= '{week_start}' AND date < '{week_end}'
  GROUP BY url, {period_expr}
),
crawled_products AS (
  SELECT cp.url, unnest(cp.skus) as sku, len(cp.skus) as sku_count
  FROM datalake_crawled_pages cp
  WHERE cp.index_id = {workspace_id} AND len(cp.skus) > 0
),
proxy_products AS (
  SELECT pp.full_url as url, unnest(pp.product_ids) as product_id, len(pp.product_ids) as sku_count
  FROM datalake_proxy_pages pp
  WHERE pp.index_id = {workspace_id} AND len(pp.product_ids) > 0
),
crawled_impressions AS (
  SELECT p.id as product_id, g.period, g.impressions / c.sku_count as attr_impr
  FROM gsc_chunk g
  JOIN crawled_products c ON g.url = c.url
  JOIN datalake_products p ON c.sku = p.sku AND p.index_id = {workspace_id}
),
proxy_impressions AS (
  SELECT pr.product_id, g.period, g.impressions / pr.sku_count as attr_impr
  FROM gsc_chunk g
  JOIN proxy_products pr ON g.url = pr.url
),
all_impressions AS (
  SELECT product_id, period, attr_impr FROM crawled_impressions
  UNION ALL
  SELECT product_id, period, attr_impr FROM proxy_impressions
)
SELECT
  pl.label_group,
  pl.label,
  ai.period,
  ROUND(SUM(ai.attr_impr), 1) as impressions
FROM all_impressions ai
JOIN datalake_product_labels pl ON ai.product_id = pl.product_id AND pl.index_id = {workspace_id}
{label_group_filter}
GROUP BY 1, 2, 3
```

### Implementation Steps

1. **Determine date range:**
   ```sql
   SELECT MIN(date) as min_date, MAX(date) as max_date
   FROM datalake_full_searchdata_url_impression
   WHERE index_id = {workspace_id}
   ```

2. **Generate week boundaries:**
   ```python
   def generate_weeks(start_date: str, end_date: str) -> list[tuple[str, str]]:
       weeks = []
       current = datetime.fromisoformat(start_date)
       end = datetime.fromisoformat(end_date)
       while current < end:
           week_end = min(current + timedelta(days=7), end)
           weeks.append((current.isoformat()[:10], week_end.isoformat()[:10]))
           current = week_end
       return weeks
   ```

3. **Determine label groups (if not specified):**
   - Call `list_label_groups` logic internally
   - Take top 5 by total_impressions

4. **Query all workspaces in parallel, weeks sequentially**

5. **Aggregate results:**
   ```python
   def aggregate_results(all_rows: list[dict], granularity: str) -> dict:
       # Group by label_group -> label -> period
       # Calculate totals, find peaks
       # Format periods based on granularity
       pass
   ```

6. **Build response with metadata**

---

## File Structure

Create new file: `mcp-server/src/similarai_mcp/tools/seasonality.py`

```
mcp-server/src/similarai_mcp/tools/
├── __init__.py
├── analysis.py
├── candidates.py
├── contentgen.py
├── helpers.py
├── internallinking.py
├── new_pages.py
├── pricing.py
├── revenue.py
├── scrape.py
├── seasonality.py   # NEW
├── setup.py
└── sites.py
```

---

## Implementation Code Structure

```python
# mcp-server/src/similarai_mcp/tools/seasonality.py

from __future__ import annotations

import asyncio
from datetime import datetime, timedelta
from typing import Any

from mcp.server.fastmcp import Context
from similarai_mcp.backend.client import BackendError
from similarai_mcp.server import mcp
from similarai_mcp.tools.helpers import get_backend


# ---------------------------------------------------------------------------
# Constants
# ---------------------------------------------------------------------------

WEEKDAY_NAMES = ["Monday", "Tuesday", "Wednesday", "Thursday", "Friday", "Saturday", "Sunday"]

GRANULARITY_SQL = {
    "quarterly": "DATE_TRUNC('quarter', date::DATE)",
    "monthly": "DATE_TRUNC('month', date::DATE)",
    "weekly": "DATE_TRUNC('week', date::DATE)",
    "daily": "date::DATE",
    "weekdaily": "DAYOFWEEK(date::DATE)",
}


# ---------------------------------------------------------------------------
# SQL Builders
# ---------------------------------------------------------------------------

def _build_date_range_sql(workspace_id: int) -> str:
    """SQL to get min/max dates for a workspace."""
    return f"""
    SELECT MIN(date) as min_date, MAX(date) as max_date
    FROM datalake_full_searchdata_url_impression
    WHERE index_id = {workspace_id}
    """


def _build_label_groups_sql(workspace_id: int, sample_date: str, min_products: int, min_impressions: int) -> str:
    """SQL to list label groups with stats."""
    # ... (full SQL from Tool 1 section above)
    pass


def _build_seasonality_chunk_sql(
    workspace_id: int,
    week_start: str,
    week_end: str,
    period_expr: str,
    label_groups: list[str] | None,
) -> str:
    """SQL for a single week chunk of seasonality data."""
    label_filter = ""
    if label_groups and label_groups != ["all"]:
        groups_str = ", ".join(f"'{g}'" for g in label_groups)
        label_filter = f"WHERE pl.label_group IN ({groups_str})"

    # ... (full SQL from Tool 2 section above)
    pass


# ---------------------------------------------------------------------------
# Helper Functions
# ---------------------------------------------------------------------------

def _generate_weeks(start_date: str, end_date: str) -> list[tuple[str, str]]:
    """Generate week boundaries for chunked queries."""
    weeks = []
    current = datetime.fromisoformat(start_date)
    end = datetime.fromisoformat(end_date)
    while current < end:
        week_end = min(current + timedelta(days=7), end)
        weeks.append((current.isoformat()[:10], week_end.isoformat()[:10]))
        current = week_end
    return weeks


def _format_period(period_value: Any, granularity: str) -> str:
    """Format a period value based on granularity."""
    if granularity == "weekdaily":
        # DAYOFWEEK returns 1=Sunday, 2=Monday, etc.
        dow = int(period_value) if period_value else 1
        idx = (dow - 2) % 7  # Convert to 0=Monday
        return WEEKDAY_NAMES[idx]
    if isinstance(period_value, str):
        return period_value[:10]  # Trim timestamp to date
    return str(period_value)[:10]


def _aggregate_seasonality_data(
    all_rows: list[dict],
    granularity: str,
    top_n: int,
    min_products: int,
) -> dict:
    """Aggregate raw rows into the response structure."""
    # Group by label_group -> label -> {periods: {period: impressions}, total, product_count}
    groups: dict[str, dict[str, dict]] = {}

    for row in all_rows:
        lg = row["label_group"]
        label = row["label"]
        period = _format_period(row["period"], granularity)
        impressions = float(row["impressions"] or 0)

        if lg not in groups:
            groups[lg] = {}
        if label not in groups[lg]:
            groups[lg][label] = {"periods": {}, "total": 0}

        groups[lg][label]["periods"][period] = groups[lg][label]["periods"].get(period, 0) + impressions
        groups[lg][label]["total"] += impressions

    # Build final structure with top_n per group
    result_groups = {}
    all_periods = set()

    for lg, labels_dict in groups.items():
        # Sort by total, take top_n
        sorted_labels = sorted(labels_dict.items(), key=lambda x: x[1]["total"], reverse=True)[:top_n]

        labels_list = []
        for label_name, label_data in sorted_labels:
            periods_dict = label_data["periods"]
            all_periods.update(periods_dict.keys())

            # Find peak
            peak_period = max(periods_dict, key=periods_dict.get) if periods_dict else None
            peak_value = periods_dict.get(peak_period, 0) if peak_period else 0

            labels_list.append({
                "name": label_name,
                "periods": periods_dict,  # Will be converted to array later
                "total": round(label_data["total"], 1),
                "peak": {"period": peak_period, "value": round(peak_value, 1)} if peak_period else None,
            })

        result_groups[lg] = {"labels": labels_list}

    # Sort periods and convert to arrays
    if granularity == "weekdaily":
        sorted_periods = WEEKDAY_NAMES
    else:
        sorted_periods = sorted(all_periods)

    for lg in result_groups:
        for label in result_groups[lg]["labels"]:
            label["data"] = [round(label["periods"].get(p, 0), 1) for p in sorted_periods]
            del label["periods"]

    return {"periods": sorted_periods, "groups": result_groups}


# ---------------------------------------------------------------------------
# Query Functions
# ---------------------------------------------------------------------------

async def _run_sql(backend, workspace_id: int, sql: str, limit: int = 10000) -> list[dict]:
    """Execute SQL via backend and return rows."""
    try:
        result = await backend.post(
            f"index/{workspace_id}/query-sql/",
            json={"sql": sql, "limit": limit}
        )
        return result.get("rows", [])
    except BackendError:
        return []


async def _query_week(
    backend,
    workspace_id: int,
    week_start: str,
    week_end: str,
    period_expr: str,
    label_groups: list[str] | None,
) -> list[dict]:
    """Query a single week of seasonality data."""
    sql = _build_seasonality_chunk_sql(workspace_id, week_start, week_end, period_expr, label_groups)
    return await _run_sql(backend, workspace_id, sql)


async def _query_workspace_seasonality(
    ctx: Context,
    workspace_id: int,
    weeks: list[tuple[str, str]],
    period_expr: str,
    label_groups: list[str] | None,
) -> list[dict]:
    """Query all weeks for a workspace sequentially."""
    backend = await get_backend(ctx)
    all_rows = []
    for week_start, week_end in weeks:
        rows = await _query_week(backend, workspace_id, week_start, week_end, period_expr, label_groups)
        all_rows.extend(rows)
    return all_rows


# ---------------------------------------------------------------------------
# MCP Tools
# ---------------------------------------------------------------------------

@mcp.tool()
async def list_label_groups(
    ctx: Context,
    workspace_id: int,
    min_products: int = 3,
    min_impressions: int = 100,
) -> dict:
    """List available label groups for a workspace with impression statistics.

    Returns label groups sorted by total impressions, with counts of how many
    labels meet the minimum thresholds. Use this to discover what label groups
    are available before calling get_label_seasonality.

    Args:
        workspace_id: The workspace ID to analyze.
        min_products: Minimum number of products a label must have to be counted (default 3).
        min_impressions: Minimum daily impressions for a label to be counted (default 100).
    """
    backend = await get_backend(ctx)

    # Get most recent date
    date_sql = _build_date_range_sql(workspace_id)
    date_result = await _run_sql(backend, workspace_id, date_sql, limit=1)
    if not date_result:
        return {"error": "No GSC data found for this workspace", "workspace_id": workspace_id}

    sample_date = date_result[0]["max_date"]

    # Query label groups
    sql = _build_label_groups_sql(workspace_id, sample_date, min_products, min_impressions)
    rows = await _run_sql(backend, workspace_id, sql, limit=50000)

    # Aggregate by label_group
    groups: dict[str, dict] = {}
    for row in rows:
        lg = row["label_group"]
        if lg not in groups:
            groups[lg] = {"name": lg, "label_count": 0, "total_impressions": 0, "top_labels": []}
        groups[lg]["label_count"] += 1
        groups[lg]["total_impressions"] += float(row["impressions"] or 0)
        if len(groups[lg]["top_labels"]) < 5:
            groups[lg]["top_labels"].append(row["label"])

    # Sort by impressions
    sorted_groups = sorted(groups.values(), key=lambda x: x["total_impressions"], reverse=True)
    for g in sorted_groups:
        g["total_impressions"] = round(g["total_impressions"], 1)

    return {
        "workspace_id": workspace_id,
        "sample_date": sample_date,
        "label_groups": sorted_groups,
        "filters": {"min_products": min_products, "min_impressions": min_impressions},
    }


@mcp.tool()
async def get_label_seasonality(
    ctx: Context,
    workspace_ids: list[int],
    label_groups: list[str] | None = None,
    start_date: str | None = None,
    end_date: str | None = None,
    top_n: int = 20,
    min_products: int = 3,
    granularity: str = "weekly",
) -> dict:
    """Get label seasonality data showing how label impressions vary over time.

    Returns time-series impression data for labels, aggregated by the specified
    granularity. Data is attributed from GSC impressions on category pages to
    the products listed on those pages, then aggregated by label.

    Args:
        workspace_ids: List of workspace IDs to include. Data is combined across workspaces.
        label_groups: Label groups to include. Default returns top 5 by impression volume.
                      Pass ["all"] to include all label groups.
        start_date: Start date in YYYY-MM-DD format. Default is earliest available.
        end_date: End date in YYYY-MM-DD format. Default is latest available.
        top_n: Maximum number of labels to return per group (default 20).
        min_products: Minimum products a label must have to be included (default 3).
        granularity: Time aggregation: "quarterly", "monthly", "weekly", "daily", or
                     "weekdaily" (aggregates by day-of-week across all dates).
    """
    if granularity not in GRANULARITY_SQL:
        return {"error": f"Invalid granularity. Must be one of: {list(GRANULARITY_SQL.keys())}"}

    backend = await get_backend(ctx)
    period_expr = GRANULARITY_SQL[granularity]

    # Determine date range from first workspace
    date_sql = _build_date_range_sql(workspace_ids[0])
    date_result = await _run_sql(backend, workspace_ids[0], date_sql, limit=1)
    if not date_result:
        return {"error": "No GSC data found", "workspace_ids": workspace_ids}

    actual_start = start_date or date_result[0]["min_date"]
    actual_end = end_date or date_result[0]["max_date"]

    # If no label_groups specified, get top 5
    if not label_groups:
        await ctx.info("Determining top label groups...")
        lg_result = await list_label_groups(ctx, workspace_ids[0], min_products=min_products)
        if "error" in lg_result:
            return lg_result
        label_groups = [g["name"] for g in lg_result.get("label_groups", [])[:5]]

    # Generate week chunks
    weeks = _generate_weeks(actual_start, actual_end)
    await ctx.info(f"Querying {len(weeks)} weeks across {len(workspace_ids)} workspace(s)...")

    # Query all workspaces in parallel
    tasks = [
        _query_workspace_seasonality(ctx, ws_id, weeks, period_expr, label_groups)
        for ws_id in workspace_ids
    ]
    results = await asyncio.gather(*tasks)

    # Combine all rows
    all_rows = []
    for rows in results:
        all_rows.extend(rows)

    # Aggregate
    aggregated = _aggregate_seasonality_data(all_rows, granularity, top_n, min_products)

    return {
        "periods": aggregated["periods"],
        "groups": aggregated["groups"],
        "metadata": {
            "workspace_ids": workspace_ids,
            "label_groups": label_groups,
            "date_range": [actual_start, actual_end],
            "granularity": granularity,
            "filters": {"top_n": top_n, "min_products": min_products},
        },
    }
```

---

## Registration

Add import to `mcp-server/src/similarai_mcp/server.py` at line ~181:

```python
import similarai_mcp.tools.seasonality  # noqa: F401, E402  # isort:skip
```

---

## Tests

Create `mcp-server/src/tests/test_seasonality.py`:

```python
from __future__ import annotations

import pytest
from tests.conftest import MockBackendClient, make_ctx


@pytest.mark.asyncio
async def test_list_label_groups_returns_sorted_groups(mock_backend: MockBackendClient):
    """list_label_groups returns groups sorted by impressions."""
    from similarai_mcp.tools.seasonality import list_label_groups

    # Mock date range query
    mock_backend.set_response("POST", "index/931/query-sql/", {
        "rows": [{"min_date": "2026-01-08", "max_date": "2026-05-04"}]
    })

    ctx = make_ctx(mock_backend)

    # First call gets date range, need to handle second call for label groups
    # ... test implementation
    pass


@pytest.mark.asyncio
async def test_get_label_seasonality_chunks_by_week(mock_backend: MockBackendClient):
    """get_label_seasonality queries week-by-week."""
    from similarai_mcp.tools.seasonality import get_label_seasonality

    # ... test that multiple queries are made for date range spanning multiple weeks
    pass


@pytest.mark.asyncio
async def test_get_label_seasonality_weekdaily_aggregation(mock_backend: MockBackendClient):
    """weekdaily granularity aggregates by day of week."""
    from similarai_mcp.tools.seasonality import get_label_seasonality

    # ... test that periods are ["Monday", "Tuesday", ...]
    pass


@pytest.mark.asyncio
async def test_get_label_seasonality_parallel_workspaces(mock_backend: MockBackendClient):
    """Multiple workspaces are queried in parallel."""
    from similarai_mcp.tools.seasonality import get_label_seasonality

    # ... test that asyncio.gather is used for multiple workspace_ids
    pass
```

---

## Error Handling

Follow patterns from `tools/internallinking.py:106-111`:

```python
try:
    data = await backend.get(path)
except BackendError as e:
    return {"error": e.message, "status_code": e.status_code}
```

For SQL timeouts, catch and return partial results or error:

```python
async def _query_week(...) -> list[dict]:
    try:
        result = await backend.post(...)
        return result.get("rows", [])
    except BackendError as e:
        if "timed out" in str(e.message).lower():
            # Log but continue - partial data is acceptable
            return []
        raise
```

---

## Progress Reporting

Use `ctx.info()` for user feedback (see `tools/analysis.py:51`):

```python
await ctx.info(f"Querying {len(weeks)} weeks across {len(workspace_ids)} workspace(s)...")
await ctx.info(f"Processing workspace {workspace_id}...")
```

---

## Validation

1. `granularity` must be one of: quarterly, monthly, weekly, daily, weekdaily
2. `workspace_ids` must be non-empty list
3. `top_n` must be positive integer
4. `min_products` must be non-negative integer
5. Dates must be valid ISO format if provided

---

## Performance Expectations

| Scenario | Expected Time |
|----------|---------------|
| list_label_groups (single workspace) | 1-2s |
| get_label_seasonality (1 workspace, 17 weeks) | ~20s |
| get_label_seasonality (3 workspaces, 17 weeks, parallel) | ~20s |
| get_label_seasonality (1 workspace, 71 weeks / 500 days) | ~80s |

---

## Checklist

- [ ] Create `mcp-server/src/similarai_mcp/tools/seasonality.py`
- [ ] Add import to `server.py`
- [ ] Implement `_build_date_range_sql()`
- [ ] Implement `_build_label_groups_sql()`
- [ ] Implement `_build_seasonality_chunk_sql()`
- [ ] Implement `_generate_weeks()`
- [ ] Implement `_format_period()`
- [ ] Implement `_aggregate_seasonality_data()`
- [ ] Implement `_run_sql()`
- [ ] Implement `_query_week()`
- [ ] Implement `_query_workspace_seasonality()`
- [ ] Implement `list_label_groups` tool
- [ ] Implement `get_label_seasonality` tool
- [ ] Create `tests/test_seasonality.py`
- [ ] Test with real workspace (931)
- [ ] Test parallel workspace queries
- [ ] Test all granularity options
- [ ] Test error handling (timeout, no data)
