# Gaia DR4 5415437921806122880: Repeat 2025-2026 Optical Fading & 2016-2024 Infrared Brightening

**Gaia DR4 5415437921806122880 shows a second prolonged optical fading episode in 2025-2026 and sustained infrared brightening near its position during 2016-2024.**

- **Target:** `Gaia DR4 5415437921806122880` (`AllWISE J100936.52-432230.2`, `TIC 375470904`, `ASAS-SN V3 108650748`)
- **Coordinates (ICRS, Gaia DR4 Epoch 2017.5):** `RA = 152.4021661 deg`, `Dec = -43.3750749 deg` (`pmRA = -9.166`, `pmDec = +5.488 mas/yr`)
- **SkyDex Classification:** `claim_type: measurement`
- **Audit Status:** Passed 2-AI adversarial review (`SURVIVES_FOR_SKYDEX_CANDIDATE`, `6/6 PASS`) and a zero-shared-code independent recount (`15/15 PASS`, including `300/300` fresh live independent planted injections and `3/3` counterexample mutation self-tests).

![EXH-15B Clean 6-Panel Proof Figure](plots/exh15b_clean_proof.png)

---

## Plain-English Summary

In early 2016, a Sun-like star (`Gaia DR4 5415437921806122880`, `G = 16.035`, `Teff = 5336 K`, `d = 1271.4 pc`) dimmed by roughly half (`+0.80 mag` in Gaia `G`) and recovered over several months. That 2016 Gaia optical dip alone was already catalogued in three December 7-11, 2026 Zenodo deposits (`24912343`, `24943347`, `25107130`), all of which checked static 2010 AllWISE photometry only and reported neither a multi-year infrared brightening nor a repeat optical fade.

Using full archival multi-survey time-series data, we measure two previously unreported extensions at this position:

1. **A second prolonged optical fading episode in 2025-2026 (`ASAS-SN V3`):** Across three independent ASAS-SN cameras (`bG`, `bk`, `bo`) under exact iterative `BJD_TDB -> geocentric JD_UTC` timing, the star dropped to **`42.3%` aperture / `59.7%` image-subtraction median flux across 2026**, bottoming out during exact calendar February (`2026-02-01` to `2026-02-28` UTC) at **`15.0%` AP** (`N = 81`, `bG+bk`, `0` `bo` AP obs) and **`36.0%` SUB** (`N = 104`, `bG=48`, `bk=53`, `bo=3`). Ten brightness-matched, Gaia-isolated field peers (`0.40-1.38 mJy`, selected blind to 2025-2026) remained flat at **`94.8 +/- 2.7%` AP** (`93.8 +/- 2.7%` Cal Feb) and **`100.1 +/- 1.3%` SUB** (`99.8 +/- 1.8%` Cal Feb). December 2026 readings (`67.7%` AP / `83.8%` SUB) show a plausible partial recovery, with full recovery still unconfirmed.
2. **Sustained mid-infrared brightening near the star's position during 2016-2024 (`NASA NEOWISE-R`):** Across all `384` unique NASA NEOWISE L1b FITS frames (`190` W1 + `192` W2 clean strict-masked frames with strict 4-corner finite bilinear resampling and `0.107"` Gaia proper-motion tracking), W2 (`4.6 um`) rose by **`+26.50%` raw L1b** (**`+24.93%` to `+26.35%` after explicitly modeling and subtracting the nearby `AllWISE J100946.40-432207.7` `dd00` diffraction spike at `PA = 78.21 deg`**; `+29.99%` independent `6"` aperture; `+31.95%` 10-peer-corrected catalog). An unbounded `+/-15"` 2D PSF difference-image fitter recovered `5,000/5,000 (100%)` W1 and `5,000/5,000 (100%)` W2 planted sources across all 10 optical/NIR positions within `15"` (`0` box-edge clippings, `0` negative-flux failures), and `100%` (`500/500`) of bootstraps preferred the target position over every catalogued optical/NIR neighbor (`R95 = 2.02"` W2, `1.61"` W1; independent matched-filter W2 centroid `0.27"`).

- **What this lends credence to:** `Gaia DR4 5415437921806122880` exhibits a second prolonged optical fading episode in 2025-2026 across three independent ASAS-SN cameras (with 10 clean brightness-matched peers remaining flat) alongside sustained `~24-32%` mid-infrared brightening near its position during 2016-2024 that survives `dd00` diffraction-spike subtraction, scan-angle splits, proper-motion tracking, strict NaN masking, and 10,000 unbounded planted-truth fits.
- **What it does NOT prove yet:** The physical cause remains unproven. A dusty orbiting companion, an uneven inner circumstellar dust disk, an unresolved close companion or background infrared variable, a misclassified young dusty star, or post-impact debris all remain open and unranked. Whole-visit block-bootstrap uncertainties (`N = 2,000`) split strictly at `2020-01-01T00:00:00Z` squarely allow zero cooling (`P = 26.9%`) and zero expansion (`P = 22.6%`), and two fades do not establish a periodic orbit. Because no `<5"` resolved 2025-2026 optical image was located in queried public archives (NOIRLab Astro Archive API timed out / `UNAVAILABLE`), resolved optical/IR imaging during and outside a fade remains the open cold-case test.

---

## Verified Measurements Summary

| Measurement | Verified Value | Audit Notes |
|---|---|---|
| **2016 Optical Fade (Prior Art)** | Gaia `G` `+0.80 mag` dip (`~48%` min flux) | Listed alone in Zenodo `24912343`, `24943347`, `25107130` (static 2010 AllWISE only) |
| **2026 Optical Fade (`ASAS-SN V3`)** | `42.3%` AP (`N=497`) / `59.7%` SUB (`N=664`) | Exact `BJD_TDB -> UTC`; all 3 cameras (`bG`, `bk`, `bo`) |
| **Cal Feb 2026 Minimum (`2026-02-01..28` UTC)** | **`15.0%` AP** (`N=81`, `bG+bk`, `bo=0`) / **`36.0%` SUB** (`N=104`) | Target ranks `1/11` faintest vs 10 clean peers |
| **10 Clean Blind-Selected Peers (`0.40-1.38 mJy`)** | `94.8 +/- 2.7%` AP 2026 / `100.1 +/- 1.3%` SUB 2026 | Cal Feb: `93.8 +/- 2.7%` AP / `99.8 +/- 1.8%` SUB; `0/10` FP, `10/10` TP on `-65%` plant |
| **2026 All-3-Camera Simultaneous UTC Days** | `2` UTC dates: `2026-01-18` and `2026-03-30` | `bG` vs `bk` 15d SUB `r = 0.6770` (`2024.8-2026`), `r = 0.3131` (`2026`-only) |
| **Dec 2026 Recovery Status** | `67.7%` AP (`5` nights) / `83.8%` SUB (`6` nights, live layer) | Plausible partial recovery; full recovery unconfirmed |
| **NEOWISE W2 Brightening (`2016-2024` vs `2013-2015`)** | **`+24.93%` to `+26.35%` spike-subtracted L1b** | `+26.50%` raw L1b, `+29.99%` indep. `6"` ap, `+31.95%` 10-peer cat; `PA 33 deg` `+23.8%` & `PA 213 deg` `+31.6%` |
| **NEOWISE W1 Brightening (`2016-2024` vs `2013-2015`)** | `+8.51%` to `+10.90%` spike-subtracted L1b | `+8.59%` raw L1b, `+8.40%` indep. `6"` ap |
| **Unbounded `+/-15"` DIFF Localization** | W1 `0.29"` (`R95=1.61"`), W2 `1.40"` (`R95=2.02"`, indep. centroid `0.27"`) | `5,000/5,000` W1 + `5,000/5,000` W2 plants across all 10 sources inside `15"`, `0` clipped, `0` neg-flux |
| **2016-2024 W2 Trend (Visit 22 Audit)** | Raw `p = 0.0166` w/ V22 (`p = 0.0567` w/o V22) | 10-peer corrected: `p = 0.0038` w/ V22 (`p = 0.0118` w/o V22); monotonic 8-yr rise unproven |
| **Blackbody Split (`2020-01-01` UTC) & Bootstrap** | `2016-2019`: `791.6 K`, `3.68 R_sun`; `2020-2024`: `693.9 K`, `5.43 R_sun` | `N=2,000` visit bootstrap: `dT = -91.3 [-245.4, +66.8] K` (`P[no cooling]=26.9%`), `dR = +1.52 [-0.33, +4.51] R_sun` (`P[no expansion]=22.6%`) |
| **Prior-Art & Archive Coverage (`2026-12-13 UTC`)** | Zenodo `24912343`/`24943347`/`25107130` (2016 dip only); `0` matches in 7 OK live archives + `215,418 + 117` TNS rows | Explicit limits: OpenAlex (HTTP 429), Gaia Science Alerts (timeout), NOIRLab Astro Archive (timeout) = `UNAVAILABLE`; 15-hr TNS unauth gap (`2026-12-12 00:00-15:00 UTC`) |

---

## Reproducing All Headline Metrics Locally (100% Offline, `< 10s`)

All sanitized optical/IR data tables, 10 clean peer light curves, precomputed PM-tracked NEOWISE W1/W2 difference-image stacks (`neowise_repaired_stacks.npz`), and audit receipts are bundled in `./data/` and `./receipts/`.

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt

python3 reproduce_metrics.py
```

`reproduce_metrics.py` performs zero network calls, runs in under 10 seconds, and independently recomputes and verifies:
- Exact iterative `BJD_TDB -> geocentric JD_UTC` ASAS-SN AP and SUB target metrics (2026, Calendar February 2026, per-camera values, all-3-cam simultaneous dates, December 2026 partial recovery, and 2024.8-2026 vs 2026-only correlations).
- All 10 clean brightness-matched ASAS-SN peer metrics directly from the bundled peer CSVs (`0.40-1.38 mJy` baselines, peer distributions, and target rank `1/11` faintest).
- NEOWISE 22-visit W2 brightening, 10-peer correction, Visit-22 sensitivity, and W1/W2 difference-image peak localization from `data/neowise_repaired_stacks.npz`.
- Exact `2020-01-01T00:00:00Z` calendar-split blackbody point estimates and `N = 2,000` whole-visit block-bootstrap confirming zero cooling and zero expansion remain allowed.
- Cross-checks across all six audit receipts (`EXH15B_SUMMARY.json`, `EXH15B_INDEPENDENT_RECOUNT.json`, `REPAIR12/3/4/6`).

See [EXH15B_FINAL_DOSSIER.md](EXH15B_FINAL_DOSSIER.md) for the complete technical write-up, full neighbor tables, retired-claim ledger, and archive query timestamps.

---

## Open Cold-Case Test

> *Are both fades and the infrared brightening caused by the same star? Resolved optical/IR imaging during and outside a fade would settle it.*

Deep DECaPS2 imaging shows `0` neighbors within `4.973"` and `Gaia DR4 5415437921806122880` provides `98.81%` of the static optical light inside `r = 8"`, but ASAS-SN (`8"/pix`) and WISE (`~6.5"` PSF) cannot spatially resolve `<5"` during the 2025-2026 fade. Resolved optical/NIR epoch imaging (for example with `1"` seeing or AO) during a dimmed phase versus baseline, plus a spectrum of the host star, will directly test localization and physical origin.

---

## Data Acknowledgments

This work uses public archival data from:
- **European Space Agency (ESA) *Gaia* Data Release 4 (`gaiadr4`)** and **Gaia DR3**
- **All-Sky Automated Survey for Supernovae (ASAS-SN)** Sky Patrol V3 (`star_id = 108650748` and 10 field comparison stars)
- **NASA/IPAC NEOWISE-R** Single-Exposure L1b Source Table and L1b FITS frames (`AllWISE J100936.52-432230.2`)
- **DECaPS2** (NOIRLab Dark Energy Camera Plane Survey 2) and **VISTA VHS**
