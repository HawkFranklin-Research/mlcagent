# Held-out tables

**Do not run, profile, preview, plot, summarize, or inspect these tables before the agent freeze.** The only permitted pre-freeze metadata are the row/column counts and SHA-256 hashes recorded at retrieval for preregistration. Steel indicator validation was intentionally skipped.

| Dataset | File | Rows × columns | Problem type | Targets / evaluation-only columns | Licence | Official UCI source |
|---|---|---:|---|---|---|---|
| Bank Marketing | `bank_marketing_uci.csv` | 45,211 × 17 | Binary classification | `y` | CC BY 4.0 | [UCI 222](https://archive.ics.uci.edu/dataset/222/bank+marketing) |
| Steel Plates Faults | `steel_plates_faults_uci.csv` | 1,941 × 34 | Multiclass classification | `Pastry`, `Z_Scratch`, `K_Scatch`, `Stains`, `Dirtiness`, `Bumps`, `Other_Faults` | CC BY 4.0 | [UCI 198](https://archive.ics.uci.edu/dataset/198/steel+plates+faults) |
| Wine Quality | `wine_quality_uci.csv` | 6,497 × 13 | Regression | `quality` | CC BY 4.0 | [UCI 186](https://archive.ics.uci.edu/dataset/186/wine+quality) |
| Wholesale Customers | `wholesale_customers_uci.csv` | 440 × 8 | Clustering | `Channel`, `Region` evaluation only | CC BY 4.0 | [UCI 292](https://archive.ics.uci.edu/dataset/292/wholesale+customers) |

See [`SHA256SUMS.txt`](SHA256SUMS.txt) for retrieval hashes and [`../manifest.yaml`](../manifest.yaml) for citations, provenance and file metadata. Counts and hashes do not authorize inspection or execution.
