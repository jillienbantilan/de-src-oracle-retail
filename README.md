
# de-src-oracle-retail



## Purpose



This repository contains version-controlled technical assets for Oracle Retail source systems.



Included logical modules:



- RMS

- RPM

- REIM

- RESA



## Current Physical Dataset Note



Some Oracle Retail tables are currently stored in the BigQuery dataset named `TRAN_ORA_RMS`, even if the tables logically belong to RPM, REIM, or RESA.



The logical-to-physical mapping is maintained in:



`bigquery/mapping/table-module-dataset-mapping.csv`



## Main Assets



| Asset | Folder | Version File |

|---|---|---|

| Apache Hop | `apache-hop/` | `apache-hop/VERSION` |

| Datastream | `datastream/` | `datastream/VERSION` |

| BigQuery | `bigquery/` | `bigquery/VERSION` |

| Monitoring | `monitoring/` | `monitoring/VERSION` |

| Python | `python/` | `python/VERSION` |

| Scripts | `scripts/` | `scripts/VERSION` |



## Versioning Model



Each asset has its own independent version.



Examples:



- `apache-hop-v1.0.0`

- `datastream-v1.0.0`

- `bigquery-v1.0.0`

- `monitoring-v1.0.0`

- `python-v1.0.0`

- `scripts-v1.0.0`



Production releases are tracked under the `releases/` folder.



Example:



- `oracle-retail-release-2026.06.23`



## Standard Change Process



1. Create a feature branch.

2. Modify the affected asset folder.

3. Update the affected asset `VERSION`.

4. Update the affected asset `CHANGELOG.md`.

5. Create a pull request.

6. Merge to `main`.

7. Create an asset tag.

8. If deployed to production, create a release note under `releases/`.

9. Create a source release tag.



## Important Rules



- Do not commit passwords, service account keys, private keys, or production credentials.

- Use template files for environment-specific configs.

- Production changes must have release notes.

