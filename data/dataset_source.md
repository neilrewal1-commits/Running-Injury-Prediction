# Dataset source

Sofie Lövdal, Ruud J. R. den Hartigh, and George Azzopardi, *Replication Data for: Injury Prediction In Competitive Runners With Machine Learning*, DataverseNL (2021). [Dataset DOI](https://doi.org/10.34894/UWU9PV) · [University of Groningen record](https://research.rug.nl/en/datasets/replication-data-for-injury-prediction-in-competitive-runners-wit/) · [Original study](https://doi.org/10.1123/ijspp.2020-0518).

Download the two masked-ID time-series files from the dataset record into `data/raw/`:

- `day_approach_maskedID_timeseries.csv`
- `week_approach_maskedID_timeseries.csv`

The original release describes 74 runners. The committed split assigns 59 runners to development and 15 to held-out testing. `athlete_id` in the prediction export is the masked athlete identifier from the release. `date_offset` is the source record's relative date field.
