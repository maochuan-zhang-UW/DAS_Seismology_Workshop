# Filtered Matching Cross Correlation for Volcanic Earthquakes

![](./mt_st_helens.png)

Workshop materials for the **Seismological Society of America (SSA) 2026 Annual Meeting**, originally delivered in EarthScope's [GeoLab](https://earthscope.org/data/geolab) Jupyter environment. The workshop walks through an end-to-end seismology workflow — acquiring data from EarthScope's FDSN services, preprocessing, and detecting volcanic-tectonic earthquakes at Mount St. Helens with matched-filter cross-correlation using [EQcorrscan](https://eqcorrscan.readthedocs.io/).

The 2014 IMUSH (imaging Magma Under mount St. Helens) broadband deployment (network `XD`) is used throughout as the case study.

## Environment

The workshop pins specific versions; do not swap them without checking compatibility with `eqcorrscan=0.5.0`.

```bash
conda env create -f ssa_2026_environment.yml
conda activate ssa_2026
python -m ipykernel install --user --name=ssa_2026 --display-name="Python (ssa_2026)"
```

Key dependencies: `python=3.11`, `obspy=1.4.2`, `eqcorrscan=0.5.0`, `obsplus`, `folium`, `tqdm`.

## Repository structure

```
.
├── 1_efficient_data_access.ipynb    Serial vs. parallel FDSN downloads
├── 2_data_preprocessing.ipynb       Demean, detrend, bandpass on MiniSEED
├── 3_in_stream_processing.ipynb     Stream directly from the cloud — no disk writes
├── 4_cross_correlation.ipynb        Matched-filter detection with EQcorrscan + obsplus
├── 5_saving_work.ipynb              Reproducibility: env export, GitHub, S3
├── parallel_download.py             Reusable ThreadPoolExecutor FDSN downloader
├── IMUSH.csv                        69 IMUSH stations (network XD, 2014–2016)
├── ssa_2026_environment.yml         Pinned conda environment
├── mt_st_helens.png                 Cover image
├── SSA 2026 Workshop.pdf            Slide deck
├── seismic_data/                    Cached MiniSEED from 2014-07-17/18 (four stations)
└── images/                          Screenshots referenced by notebooks
```

## Workflow — what each notebook does

The notebooks are numbered and build on each other; run them in order.

### 1 — Efficient data access (`1_efficient_data_access.ipynb`)
Teaches **why concurrency matters** for FDSN I/O.
1. Build a station inventory around Mount St. Helens via `obspy.clients.fdsn.Client("https://service.earthscope.org")`.
2. Loop through stations and download MiniSEED sequentially — record the elapsed time.
3. Rewrite the same operation with `concurrent.futures.ThreadPoolExecutor` (the pattern lives in `parallel_download.py`).
4. Benchmark the two: the parallel version should be several times faster, bounded by the FDSN server's connection limits.

### 2 — Data preprocessing (`2_data_preprocessing.ipynb`)
Prepares raw waveforms so later cross-correlation is robust to noise and offsets.
1. Read a MiniSEED trace and plot it raw.
2. Apply the standard ObsPy chain: `detrend('demean')` → `detrend('linear')` → `taper` → `filter('bandpass', freqmin=1, freqmax=10)`.
3. Compare before/after spectrograms to see how out-of-band noise is suppressed.
4. Wrap the chain in a per-file function and fan it across files with a process pool (CPU-bound, unlike the I/O-bound download in notebook 1).

### 3 — In-stream processing (`3_in_stream_processing.ipynb`)
Shows the **cloud-native alternative** to download-then-process: stream from FDSN/S3 and compute on the fly, never touching disk.
1. Request waveforms through the FDSN client and pass the in-memory `Stream` directly into preprocessing.
2. Parallelize the stream-and-process function per station.
3. Discuss memory-management tradeoffs (streaming saves disk, costs RAM per worker).
4. Benchmark against the download-first approach from notebook 2.

### 4 — Matched-filter cross-correlation (`4_cross_correlation.ipynb`)
The scientific core of the workshop: find volcanic-tectonic events a traditional pick-based pipeline would miss.
1. **Inventory** — `get_stations` for high-gain vertical channels (`*HZ`) within 0.25° of the summit.
2. **Local database** — wrap the downloaded MiniSEED in an `obsplus.WaveBank` for fast indexed access.
3. **Catalog** — pull USGS events for the region, then inject one known VT event (sourced via [REDPy](https://code.usgs.gov/vsc/seis/tools/REDPy/)) to seed template construction.
4. **Synthetic picks** — for each event/station, compute 3-D hypocentral distance with `gps2dist_azimuth` and divide by an assumed 5 km/s P-velocity; attach `Pick` objects to the catalog.
5. **Templates** — `eqcorrscan.Tribe().construct(method="from_client", ...)` cuts 10 s windows around each pick, resamples to 50 Hz, applies a 1–10 Hz 4th-order Butterworth bandpass, and drops templates with SNR < 3.
6. **Detection** — `tribe.client_detect(threshold=10, threshold_type="MAD", trig_int=1.0)` cross-correlates every template against continuous data and flags detections above 10× the median absolute deviation.
7. **Inspect** — flatten the returned `Party` into a dataframe of detection times / correlation values, then plot per-template families.

### 5 — Saving work (`5_saving_work.ipynb`)
Reproducibility wrap-up.
1. `conda env export > environment.yml` to capture exact versions.
2. Push the project to GitHub; move large products to S3.
3. Convert notebooks to `.py` with `jupyter nbconvert`.
4. Save figures in publication-ready formats.

## The `parallel_download.py` module

Imported by notebooks 1 and 4. Two functions:
- `download_single_station(...)` — one FDSN `get_waveforms` call, writes `{network}_{station}_{yyyymmdd}_{yyyymmdd}.mseed` and returns `(success, filepath, error)`.
- `download_miniseed_parallel(station_rows, ...)` — fans the above over a `ThreadPoolExecutor`, returns `{"successful": [...], "failed": [...]}`. Defaults: `network=XD`, `channel=HHZ`, `max_workers=5`.

Preserve the structure and docstring style when editing — students read it as reference code.

## Data

`seismic_data/` ships four cached MiniSEED files (2014-07-17 → 2014-07-19) so the later notebooks can run without first re-downloading. The full IMUSH station list is in `IMUSH.csv`.

EarthScope's FDSN endpoint (`https://service.earthscope.org`) requires authenticated access for some holdings; cloud-native S3 paths used in notebook 3 are unauthenticated. The tutorials deliberately teach both.

## Credits

Workshop materials adapted from the EarthScope [GeoLab learning hub](https://github.com/EarthScope/GeoLab-learning-hub). The known volcanic event used to seed templates in notebook 4 was identified via [REDPy](https://code.usgs.gov/vsc/seis/tools/REDPy/).
