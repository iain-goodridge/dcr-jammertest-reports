# DCR x Jammertest 2025 - share links

## Canonical: GitHub Pages

**Live site (share this link):** <https://iain-goodridge.github.io/dcr-jammertest-reports/>

- Permanent, free, no expiry.
- Source repo: <https://github.com/iain-goodridge/dcr-jammertest-reports>
  (public, owned by `iain-goodridge`; not published under an ICEYE
  org).
- Contents: `index.html` with capture table, per-capture interactive
  reports under `<image_id>/report.html`, flat summary in
  `detections.csv` / `detections.md`, and source manifests under
  `data/` (capture manifest, schedule overlap, Jammertest plan).
- Plotly charts render via the Plotly CDN in the recipient's browser.

### How to refresh the site after a re-run

From the analysis workspace:

```bash
python3 scripts/make_all_reports.py      # regenerate out/<id>/report.html
python3 scripts/publish_share.py         # rebuild share/ + commit + push
```

`publish_share.py` is a no-op when nothing changed; otherwise it
commits with a UTC-stamped message and pushes to `main`.  Pages
rebuilds in 20-60 s.

## Deprecated: zip uploads (earlier attempts)

These were created while we were still evaluating hosting options and
are retained here only for reference.  Prefer the GitHub Pages URL
above.

| Host | URL | Status |
|------|-----|--------|
| GoFile | <https://gofile.io/d/eb8P4t> | Anonymous zip upload. Deletion via API rejected ("error-token"); file auto-deletes after ~10 days idle. |
| Litterbox (catbox.moe) | <https://litter.catbox.moe/5r0z89.zip> | Expires ~2026-04-24 12:10 UTC (72 h from upload). No delete endpoint for anonymous uploads. |

Both served the same 19.6 MB zip. Any recipient should use the GitHub
Pages URL instead.
