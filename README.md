# Real Estate Analytics Dashboards
An interactive Tableau dashboard analyzing residential
real estate market trends, sales performance, and
agent productivity.

### Explore the Dashboards
Buyer Demand Dashboard:  
https://public.tableau.com/views/buyer_demand_overview/BuyerDemandDashboard?:language=en-US&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link \
Market Analysis Dashboard: 
https://public.tableau.com/views/market_analysis_17967949835060/MarketAnalysisDashboard?:language=en-US&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link \
Market Competition Dashboard: 
https://public.tableau.com/views/competitive_overview/MarketCompetitionDashboard?:language=en-US&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link \
Competitive Overview Dashboard: 
https://public.tableau.com/views/competitive_analysis_17974814205780/CompetitiveAnalysis?:language=en-US&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link

# CRMLS data flow and outputs

The pipeline processes listing and sold extracts in parallel through Week 4, combines them for school-district enrichment in Week 6, and publishes flagged and outlier-filtered views in Week 7. This map traces the six supplied Python scripts and their declared writes. The pipeline was not run for this inventory.

## Extracts to validated datasets

Each paired node shows the listings file first and the sold file second.

```mermaid
flowchart TD
    A["new_extracts/CRMLSListing*.csv<br/>new_extracts/CRMLSSold*.csv"] --> W1["W1 · Add file metadata and concatenate"]
    W1 --> R["raw_data_listing.csv<br/>raw_data_sold.csv"]
    W1 -->|Filter Residential rows| RR["raw_residential_listing.csv<br/>raw_residential_sold.csv"]
    R --> W2["W2 · Reconcile duplicate listing columns and prune columns"]
    W2 --> C["cleaned_raw_listing_data.csv<br/>cleaned_raw_sold_data.csv"]
    W2 --> P["Null distribution plots"]
    C --> E["Numeric review and EDA"]
    F["FRED MORTGAGE30US"] -->|Fetch and save on success| K["MORTGAGE30US.csv"]
    F -->|Use fetched observations| M["W3 · Average rates by month"]
    K -->|Fallback if fetch or save fails| M
    C --> J["W3 · Left join by extract year and month"]
    M --> J
    J --> EN["listings_mortgage_enriched.csv<br/>sold_mortgage_enriched.csv"]
    EN --> W4["W4 · Parse dates, deduplicate, reject invalid numerics, add flags"]
    W4 --> S["listings_stage.csv<br/>sold_stage.csv"]
    W4 -->|Tally flags from staged data| FS["listing_flag_summary.csv<br/>sold_flag_summary.csv"]
    W4 -->|Filter flagged rows and drop flag columns| V["listings_final.csv<br/>sold_final.csv"]
```

Week 2 reads the full raw extracts. The Week 1 residential-only files have no downstream reader in the supplied scripts. Week 4 writes its staging, flag summaries, and final CSVs from in-memory data.

## Validated datasets to analysis views

```mermaid
flowchart TD
    V["listings_final.csv<br/>sold_final.csv"] --> W6["W6 · Label, concatenate, and calculate property metrics"]
    W6 --> J["W6 · Spatial left join using point within district"]
    D["DistrictAreas2425"] --> J
    J --> S["sold_and_listings_school_districts_view.csv"]
    J --> G["Console summaries for sold records"]
    S --> W7["W7 · Calculate 1.5×IQR flags across the combined view"]
    W7 --> F["sold_and_listings_view_flagged.csv"]
    W7 -->|Keep rows with no outlier flags and drop flag columns| C["sold_and_listings_view_cleaned.csv"]
```

## Output inventory

| Stage | Dataset or output | Contents and use |
| --- | --- | --- |
| W1 | `raw_data_listing.csv`, `raw_data_sold.csv` | Concatenated extracts with source filename, filename-derived year and month, and processing timestamp. Feed W2. |
| W1 | `raw_residential_listing.csv`, `raw_residential_sold.csv` | Residential rows from each raw dataset. |
| W2 | `cleaned_raw_listing_data.csv`, `cleaned_raw_sold_data.csv` | Selected fields after dropping specified columns and columns with at least 90% nulls. Listings also fill missing base-column values from corresponding `.1` columns. Feed W3. |
| W2 | `week_2_final_deliverables/listing_null_count_dist.png`, `week_2_final_deliverables/sold_null_count_dist.png` | Column null-percentage histograms before the high-null columns are dropped. |
| W2 | `week_2_final_deliverables/listing_figures/`, `week_2_final_deliverables/sold_figures/` | Directories passed to the numeric plotting helper. The script also invokes the EDA helper for both cleaned CSVs. The helper implementation is outside the supplied files. |
| W2 | `residential_<name>.csv`, `<name>_null_summary.csv`, `<name>_numeric_summary.csv`, `<name>_report.txt` | Outputs described in W2's comment for `w2_generate_residential_report.py`. Exact inputs, filenames and output directory depend on that separate script. |
| W3 | `MORTGAGE30US.csv` | Local copy of the FRED 30-year fixed mortgage observations and offline fallback. Monthly averages are computed in memory. |
| W3 | `listings_mortgage_enriched.csv`, `sold_mortgage_enriched.csv` | W2 outputs with monthly `rate_30yr_fixed` attached. Unmatched rows remain and their count is printed. Feed W4. |
| W4 | `listings_stage.csv`, `sold_stage.csv` | Deduplicated records after invalid numeric rows are removed, with date-order and coordinate flags retained for review. |
| W4 | `listing_flag_summary.csv`, `sold_flag_summary.csv` | Counts of flagged rows per flag column in each staging dataset. |
| W4 | `listings_final.csv`, `sold_final.csv` | Rows passing the date and geographic flag filters. W4 drops columns whose names contain lowercase `flag`. Feed W6 directly. |
| W6 | `sold_and_listings_school_districts_view.csv` | Combined records labeled by source, with close-date fields, price ratios, price per square foot, transaction durations, and matched school-district attributes. Feed W7. |
| W6 | Console tables | Sold-only summaries by property type/subtype, county/MLS area, listing office, and buyer office. |
| W7 | `sold_and_listings_view_flagged.csv` | All W6 rows with flags for `ClosePrice`, `LivingArea`, `DaysOnMarket`, and a combined flag. |
| W7 | `sold_and_listings_view_cleaned.csv` | Rows with no W7 outlier flags, with the four outlier columns removed. |
| Across stages | Transformation log | All six scripts call `update_transform_log`. W2 names `transform_log.csv` in its comment. The helper controls the actual log write. |
