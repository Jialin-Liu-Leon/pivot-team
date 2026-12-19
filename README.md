# Team pivot: data and code

Data and code behind the main-text figures (Figs 1–5) and the appendix figures (S1–S9). `figures/fig1` is panel d of
Figure 1; panels a–c are a schematic drawn separately.

| Path | Content |
|---|---|
| `data/papers.parquet` | One row per paper (columns below) |
| `data/hit_cuts.csv` | 90th / 95th / 99th percentile of 5-year citations by year × subfield (S3) |
| `data/fields.csv` | OpenAlex field id → field name (S1) |
| `notebooks/01_analysis.ipynb` | Reads `data/` and writes every number behind the figures to `results/*.csv`: bin means with 95% CIs, heatmap cells, density curves and regression coefficients. About 2 hours on the server. |
| `notebooks/02_figures.ipynb` | Reads only `results/*.csv` and saves every figure as a vector PDF and a 600-dpi PNG in `figures/`. Colours, fonts and line widths are set in its first cells and at the top of each figure cell. About a minute. |
| `results/` | CSVs named after the figure and panel they belong to (`fig2a_deciles`, `s3_top5_c`, …) |
| `figures/` | fig1–fig5, s1–s9 (`.pdf` and `.png`) |

Run order: `01_analysis.ipynb` → `02_figures.ipynb`.

## `data/papers.parquet`

Rows: focal papers published 1980–2019 or 2023–2024 (for IEEE papers the year is taken from the DOI) with at least 2 authors,
every author identified by an OpenAlex author id, and an embedding of the paper itself. Rows are sorted by `work_id`.
Every sample in `01_analysis.ipynb` is a filter of this table.

| Columns | Content |
|---|---|
| `work_id`, `year`, `field`, `subfield`, `n_team` | Paper id, publication year, OpenAlex field and subfield, number of authors |
| `c5`, `c2n`, `c5n`, `c10n` | Citations within 5 years; citations within 2 / 5 / 10 years normalized by year × subfield |
| `node_fresh`, `edge_fresh` | Collaboration freshness of the team (node and edge definitions) |
| `first_author_id` | First author (lowest authorship position) |
| `nv5`, `avg5`, `min5`, `max5`, `sum5`, `hist5`, `fill5` | 5-year embedding pivot: number of authors with a pivot; team average (only when every author has a pivot); team min and max over authors with a pivot; sum of author pivots; authors' prior papers in the 5-year window (summed); year × subfield mean author pivot (fills missing author pivots in S5). In S6 the team measures are `sum5 / nv5`, `min5` and `max5` (authors with a pivot). |
| `avg_all`, `min_all`, `max_all`, `hist_all` | The same for the pivot over all prior years (S4) |
| `avg_ref`, `min_ref`, `max_ref`, `hist_ref` | Reference-based 5-year pivot (S7); `hist_ref` counts prior papers with references |
| `p_first`, `p_mid`, `p_last` | 5-year pivot of the first author, mean of the middle authors, last author (papers where every author has a pivot; `p_mid` for 3+ authors) |
| `p_first_f`, `p_mid_f`, `p_last_f` | The same with a missing author pivot replaced by `fill5` (all papers; S5) |
| `p_first_o`, `p_mid_o`, `p_last_o` | The same over authors with a pivot only: null if the first / last author has none; `p_mid_o` = mean of the middle authors that have one (S6) |
| `p_corr`, `n_corr_other`, `last_corr`, `first_corr` | Mean pivot of the corresponding authors other than the first author, their number, whether the last / first author is a corresponding author (S8) |
| `ai_kw` | Title or abstract contains a term from the AI term list (Fig 5) |

## Figures and result files

| Figure | CSV files in `results/` |
|---|---|
| Fig 1 | `fig1_kde`, `fig1_summary`, `fig1_team_sizes` |
| Fig 2 | `fig2a_deciles`, `fig2b_heatmap`, `fig2c_stepwise` |
| Fig 3 | `fig3a_position_by_size`, `fig3b_regressions`, `fig3c_gap_groups` |
| Fig 4 | `fig4a_pivot_by_freshness`, `fig4a_spearman`, `fig4b_c5n_by_new`, `fig4c_interactions` |
| Fig 5 | `fig5_groups`, `fig5a_kde`, `fig5b_deciles`, `fig5c_joint` |
| S1 min / max pivot coefficients by field | `s1_by_field` |
| S2 2-year and 10-year citation windows (10-year: papers published in or before 2015) | `s2_c2_{a,b,c}`, `s2_c10_{a,b,c}` |
| S3 hit papers (top 1% / 5% / 10%) | `s3_top1_{a,b,c}`, `s3_top5_{a,b,c}`, `s3_top10_{a,b,c}` |
| S4 pivot from all prior papers | `s4_{a,b,c}` |
| S5 Figs 2–5 with missing author pivots filled by the year × subfield mean (papers with at least one author with a pivot; two for the Fig 2 block) | `s5_summary`; `s5_fig2…`, `s5_fig3…`, `s5_fig4…`, `s5_fig5…` (same panel files as Figs 2–5, prefixed `s5_`) |
| S6 Figs 2–5 using only the authors with a pivot | `s6_summary`; `s6_fig2…`, `s6_fig3…`, `s6_fig4…`, `s6_fig5…` |
| S7 reference-based pivot | `s7_{a,b,c}` |
| S8 corresponding author in place of the last author (papers whose first author is a corresponding author excluded) | `s8_a`, `s8_b`, `s8_c`, `s8_coverage` |
| S9 Fig 4 by team size | `s9a_pivot_by_freshness`, `s9b_c5n_by_new`, `s9c_interactions`, `s9_sizes` |
