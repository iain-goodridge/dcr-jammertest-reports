# DCR x Jammertest 2025 interactive reports

Live site: <https://iain-goodridge.github.io/dcr-jammertest-reports/>

This repo hosts a static bundle of interactive HTML reports produced
from seven ICEYE `SPOTLIGHT-PASSIVE-GNSS` DCR captures collected during
the Jammertest 2025 event in Andoya, Norway. Each report pairs the
capture's Welch PSD and STFT waterfall with the overlapping NPRA
[Jammertest 2025 plan](https://github.com/NPRA/jammertest-plan) slots,
and classifies the peak narrowband excess over a local 2 MHz median
noise floor inside GNSS L5/E5a, L2/G2, E6, and L1/E1/G1/B1 windows
covered by the capture.

## Entry points

- [`index.html`](index.html) - capture table with classification pills
- [`detections.csv`](detections.csv) / [`detections.md`](detections.md) -
  flat per-(capture x slot) summary of peak excess, band, and
  classification
- [`data/captures_manifest.md`](data/captures_manifest.md) - per-DCR
  metadata (timing, profile, geometry)
- [`data/overlap.md`](data/overlap.md) - DCR x Jammertest schedule
  overlap audit
- [`data/jammertest_2025.md`](data/jammertest_2025.md) - flattened
  Jammertest 2025 plan in UTC
- [`<image_id>/report.html`](.) - seven per-capture interactive reports
  (map, PSD, waterfall, per-slot cards)

## What the reports contain

Each per-capture report renders:

- summary header with UTC/CEST timing, profile (L1-narrow or wideband),
  fc/fs/bandwidth, BAQ or raw format, target location, and range/Doppler
  to the scheduled Jammertest emitters at the capture midpoint;
- classification pills summarising overlapping Jammertest slots
  (`strong` / `moderate` / `weak` / `absent`);
- orthographic mini-map of the Rx ground track and the known emitter
  positions (Bleik, Ramnan, Stave, Cemetery, Mountain Top, Area 3 West);
- wideband Welch PSD with GNSS band shading and expected
  Doppler-shifted slot carriers marked;
- STFT waterfall with horizontal stripes marking each overlapping
  Jammertest slot's time window;
- per-slot panels showing in-slot PSD, the local 2 MHz median noise
  floor, and the excess spectrum with 6 / 10 / 20 dB classification
  thresholds.

Plotly loads its JavaScript from the Plotly CDN, so the viewer must be
online.

## What's *not* in this repo

- No raw IQ samples or BAQ-compressed DCRs.
- No satellite predicted-state-vector ephemeris.
- No internal ICEYE tooling.

## Rebuild

From the analysis workspace that produced these reports:

```bash
python3 scripts/make_all_reports.py      # rebuilds out/<id>/report.html
python3 scripts/detection_summary.py     # rebuilds detections.csv / .md
python3 scripts/build_share.py           # refreshes share/
python3 scripts/publish_share.py         # commits + pushes to this repo
```
