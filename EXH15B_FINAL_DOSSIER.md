# EXH-15B Final Dossier — `GAIA-DR4-5415437921806122880-CODEX-6FIX-SURGICAL-REPAIR-01`

**Target:** `Gaia DR4 5415437921806122880` (`AllWISE J100936.52-432230.2`, `TIC 375470904`, `ASAS-SN V3 108650748`)  
**Coordinates (ICRS, Gaia DR4 Epoch 2017.5):** `RA = 152.4021661°`, `Dec = -43.3750749°`  
**Proper Motion (Gaia DR4):** `pmRA = -9.166 mas/yr`, `pmDec = +5.488 mas/yr` (`10.683 mas/yr` total → **`0.107"`** motion over 2014–2024)  
**Host Star (Gaia DR4 GSP-Phot):** `G = 16.035`, `Teff = 5336 K`, `log g = 4.515`, `d = 1271.4 pc`, `L* = 0.692 L☉`, `R* = 0.974 R☉`, `RUWE = 1.029`  
**Approved SkyDex Classification:** `claim_type: measurement`  
**Approved Headline Ceiling (verbatim):**

> **Gaia DR4 5415437921806122880 shows a second prolonged optical fading episode in 2025–2026 and sustained infrared brightening near its position during 2016–2024.**

**Open Cold-Case Question:**  
> *Are both fades and the infrared brightening caused by the same star? Resolved optical/IR imaging during and outside a fade would settle it.*

**Audit Repair Status:** All 6 surgical repairs requested in the prior EXH-15 Codex adversarial re-audit — plus all 5 follow-up final-audit code/prose fixes — are **COMPLETE** and verified by a 100% dynamic zero-shared-code independent recount (**15/15 checks PASSED**, including **300/300 fresh live independent planted injections** and **3/3 automated counterexample mutation self-tests** in both `independent_recount.py` and `make_clean_6panel_plot.py`).

![EXH-15B Clean 6-Panel Proof Figure](plots/exh15b_clean_proof.png)

---

## Executive Summary of All 6 Codex Repairs

| Repair | Defect Identified in EXH-15 Audit | EXH-15B Surgical Fix & Verified Outcome | Receipt |
|---|---|---|---|
| **#1** | 3 bright-contaminated ASAS-SN peers (`3`, `39`, `156 mJy`); wrong Feb window (`Jan 30–Mar 4`); BJD treated as UTC; overstated simultaneity & recovery | Replaced with **10 verified clean brightness-matched peers** (`0.40–1.38 mJy`, zero Gaia `<20"` contamination, selected 100% blind to 2025–2026) in BOTH AP and SUB. Applied exact **`BJD_TDB → geocentric JD_UTC`** conversion (barycentric light-travel time + TDB→UTC leap seconds) independently in both primary and recount scripts. Exact calendar Feb (`2026-02-01`..`28` UTC): **`15.0%` AP** (`N=81`, `bG+bk`, `bo=0`) & **`36.0%` SUB** (`N=104`, `bG=48`, `bk=53`, `bo=3`). Exact all-3-cam UTC days in 2026: **`Jan 18` & `Mar 30`** (`2` days). Both 2024.8–2026 (`r=0.6770`) and 2026-only (`r=0.3131`) correlations reported. Dec 2026 labeled *plausible partial recovery* (`67.7%` AP / `83.8%` SUB; full recovery unconfirmed). | [REPAIR12_OPTICAL_CLEAN.json](receipts/REPAIR12_OPTICAL_CLEAN.json) |
| **#2** | Non-reproducible neighbor-wing flux-loss triangulation (`108650747`/`108650743`) | **Formally retracted** all neighbor-wing triangulation claims. Queried live public optical archives (SkyMapper DR4 ends `2021-05-17`, ESO `0` rows in 2025–2026, ZTF north of `-30°`, Legacy DR10/DECaPS2 pre-2025, ATLAS login-gated, TESS `21"/pix` crowded, ASAS-SN `8"/pix`, NOIRLab Astro Archive API timed out / `UNAVAILABLE`): **none located in queried public archives (NOIRLab Astro Archive API timed out)**. Quantified static dominance: `5415437921806122880` contributes **`98.81%`** of DECaPS2 optical flux inside `r=8"` (`0` neighbors within `4.973"`, nearest `5.75 mag` fainter = `0.50%`). Framed localization as the explicit cold-case question. | [REPAIR12_OPTICAL_CLEAN.json](receipts/REPAIR12_OPTICAL_CLEAN.json) |
| **#3** | Clipped `±7"` IR fitter failed on `8.47"` plant; omitted `9.84"` & `12.27"` neighbors; NaN-to-0 leak; no PM tracking; no `dd00` diffraction-spike model; invalid `15–28σ` claims | Processed ALL `384` unique NASA NEOWISE L1b FITS frames on disk (`380` in `A1` + `4` extra in `A2` → `190` W1 + `192` W2 clean strict-masked frames; **strict 4-corner finite bilinear resampling `strict_bilinear_sample()` with zero missing-pixel zero-filling or threshold bleed**) with exact **`0.107"` Gaia PM tracking**. Built **unbounded `±15"` 2D PSF fitter** (`22"` fitting radius, global FFT + sub-pixel GN) covering ALL **10** sources inside `15"` (including `9.84"`, `12.25"`, `13.38"`). **500-injection planted-truth proof at ALL 10 positions:** **`5,000/5,000 (100.0%)` W2 + `5,000/5,000 (100.0%)` W1**, **`0` box-edge clippings, `0` negative-flux failures** (+ **300/300 fresh live independent planted injections** in `independent_recount.py` + **3/3 counterexample mutation tests caught**). Modeled `dd00` spike (`J100946.40-432207.7`, `110.07"`, `PA=78.21°`) + `33°/213°` scan splits: W2 brightening survives at **`+23.8%–26.4%` spike-subtracted** (`+24.93%` joint PSF+spike, `+26.50%` raw L1b, `+29.99%` indep. 6" ap, `+31.95%` 10-peer cat). Honest native-pixel `Δχ²` + 500-bootstrap (`100.0%` prefer target). Visit 22 & 10-peer W2 trend audited honestly. | [REPAIR3_IR_UNBOUNDED_SPIKE_500.json](receipts/REPAIR3_IR_UNBOUNDED_SPIKE_500.json) |
| **#4** | Date split started `2019-11-13` (putting 17 Dec 2019 exposures in 2020–2024); lacked whole-visit uncertainty | Fixed split strictly at **`2020-01-01T00:00:00Z` (`MJD 58849.0`)**, placing Visit 13 (`17` exposures, `2019-12-17..21`) in `2016–2019` (`2016-06-02`..`2019-12-21`, `N=75`, 8 visits: `791.6 K`, `3.68 R☉`, `0.692%`) vs `2020–2024` (`2020-05-24`..`2024-05-26`, `N=53`, 9 visits: `693.9 K`, `5.43 R☉`, `0.888%`). **Whole-visit block-bootstrap (`N=2,000`):** `ΔT = -91.3 [-245.4, +66.8] K` (`P[no cooling] = 26.9%`), `ΔR = +1.52 [-0.33, +4.51] R☉` (`P[no expansion] = 22.6%`), `Δ(L_IR/L*) = +0.229 [+0.042, +0.485]%` → **explicitly allows zero cooling and zero expansion**. | [REPAIR4_BLACKBODY_VISIT_BOOTSTRAP.json](receipts/REPAIR4_BLACKBODY_VISIT_BOOTSTRAP.json) |
| **#5** | Collision ranked #1; expanding-remnant claim; strict `9.93-yr` recurrence prediction; universal novelty wording | **Retired all overclaims.** Uses Codex's exact `claim_type: measurement` classification and exact headline ceiling verbatim. Presents all competing astrophysical hypotheses neutrally without ranking a giant impact first. | [EXH15B_SUMMARY.json](receipts/EXH15B_SUMMARY.json) |
| **#6** | Unclosed TNS coverage window & prior-art ledger | Verified MD5 checksums of Zenodo deposits **`24912343`, `24943347`, `25107130`** (`3/3` exact match); scanned `215,418` TNS bulk + **`117`** hourly rows (`0` matches); checked 7 reachable live archives returning HTTP 200 OK (SkyDex `main` `c62d0e40f4...` + 100 PRs, arXiv, ATel POST, Zenodo live search, SIMBAD 30" CfA Harvard TAP `http_status: 200`, Crossref `http_status: 200`, ASAS-SN Transients — all `0` matches). Explicitly marks rate-limited/timed-out services (**OpenAlex HTTP 429**, **Gaia Science Alerts timeout**) as **`UNAVAILABLE`** (never counted as zero matches), and states exact UTC timestamps + remaining TNS export gap (`2026-12-12 00:00–15:00 UTC` + post-`15:00 UTC`); zero universal-novelty claims. | [REPAIR6_PRIOR_ART_AND_TNS.json](receipts/REPAIR6_PRIOR_ART_AND_TNS.json) |

---

## 1. Repair #1 — Optical Fading Episode (2025–2026) with 10 Clean Brightness-Matched Peers & Exact `BJD_TDB → UTC`

### 1.1 Exact Iterative Timescale Handling (`BJD_TDB → geocentric JD_UTC`)
All ASAS-SN V3 `bjd` timestamps were converted strictly from barycentric dynamical time (`BJD_TDB`) to geocentric `UTC` calendar dates via **3 fixed-point iterations** solving `t_geo + ltt_bary(t_geo) = t_bjd` (`< 0.004 ms` round-trip error verified on the `2026-02-01T00:00:00.005Z` boundary test!) before applying the `2018-01-01`..`2024-06-30`, `2026-01-01`..`2026-12-31`, `2026-02-01`..`2026-02-28`, and `2026-12-01`..`2026-12-31` UTC windows:
- Primary pipeline (`repair12_optical_clean.py`): 3-iteration `astropy.time.Time(..., scale='tdb').light_travel_time(SkyCoord, kind='barycentric')` inversion → `.utc` (`0.0038 ms` round-trip error).
- Independent recount (`independent_recount.py`): 3-iteration Earth barycentric vector `get_body_barycentric('earth', t_geo)` dot-producted with `n_hat / c` → `TDB → UTC` → Fliegel–Van Flandern JD→Gregorian conversion (`< 0.001 ms` round-trip error). Both implementations agree identically to 5 decimal places across all target and peer metrics.

### 1.2 Retirement of Contaminated Peers & Blind Selection of 10 Clean Field Peers
Three peers in the prior EXH-15 run were heavily contaminated by bright neighbors inside the `16"` ASAS-SN aperture and have been retired:
- `108646056`: baseline `bG/bk/bo = 3.13 / 2.70 / 3.21 mJy` (~4× target)
- `108650772`: baseline `bG/bk/bo = 39.51 / 38.67 / 39.04 mJy` (~52× target)
- `108650752`: baseline `bG/bk/bo = 156.08 / 156.21 / 162.07 mJy` (~210× target)

We screened 75 ASAS-SN V3 stars (`15.3 <= mag <= 17.3`, `n_epochs_g >= 4000`) within `~9'` of the target in field `F1010-42_2335` against **5,264 Gaia DR3 field stars** using strictly **pre-2025 / static criteria (100% blind to 2025–2026 data)**:
1. Zero Gaia DR3 neighbor within `20"` brighter than `G = 15.5` or brighter than `G_peer + 0.8`, and total Gaia neighbor flux within `20"` `< 20%` of the peer's own flux.
2. Pre-2025 (`2018-01-01` to `2024-06-30` UTC) median aperture flux strictly within **`0.35–1.50 mJy`** in all three cameras (`bG`, `bk`, `bo`), with inter-camera ratio `< 1.35` and `MAD/med < 0.35`.

| ASAS-SN V3 ID | Gaia DR3 `G` | Sep (`"`) | `bG` Base (mJy) | `bk` Base (mJy) | `bo` Base (mJy) | 2026 AP | Cal Feb 2026 AP | 2026 SUB | Cal Feb 2026 SUB |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| `108641586` | 16.02 | 369.9 | 0.713 | 0.727 | 0.694 | 94.3% | 93.0% | 100.4% | 98.1% |
| `108636942` | 16.20 | 356.7 | 0.772 | 0.781 | 0.772 | 99.7% | 99.7% | 100.7% | 100.8% |
| `108641509` | 16.11 | 169.0 | 0.744 | 0.770 | 0.745 | 94.7% | 94.1% | 100.2% | 98.6% |
| `108650763` | 15.97 | 126.3 | 0.658 | 0.661 | 0.669 | 94.9% | 94.0% | 97.8% | 97.7% |
| `108641534` | 16.06 | 238.4 | 0.889 | 0.894 | 0.892 | 93.4% | 93.2% | 98.5% | 98.9% |
| `108650767` | 15.75 | 133.1 | 0.927 | 0.957 | 0.931 | 97.4% | 95.9% | 100.9% | 99.6% |
| `108650803` | 16.55 | 192.0 | 0.490 | 0.498 | 0.495 | 95.9% | 94.7% | 101.0% | 102.4% |
| `108650835` | 16.52 | 351.6 | 0.474 | 0.496 | 0.464 | 94.1% | 89.8% | 101.9% | 100.9% |
| `108646050` | 16.61 | 141.6 | 0.402 | 0.418 | 0.400 | 89.3% | 92.1% | 98.8% | 102.5% |
| `108646094` | 15.37 | 207.3 | 1.366 | 1.382 | 1.337 | 94.0% | 91.7% | 100.3% | 98.1% |
| **10 Clean Peers Mean ± SD** | **15.37–16.61** | — | **0.40–1.37** | **0.42–1.38** | **0.40–1.34** | **94.8 ± 2.7%** | **93.8 ± 2.7%** | **100.1 ± 1.3%** | **99.8 ± 1.8%** |
| **TARGET (`108650748`)** | **16.03** | **0.0** | **0.750** | **0.765** | **0.758** | **42.3%** | **15.0%** | **59.7%** | **36.0%** |

*Note on peer-anchored statistics:* The target ranks **1/11 (faintest)** across every metric, far outside the full peer range (`89.3–99.7%` AP; `97.7–102.5%` SUB). Descriptive peer-anchored Z-scores are `Z = -19.55` (2026 AP), `Z = -29.41` (Cal Feb 2026 AP), `Z = -31.61` (2026 SUB), and `Z = -35.72` (Cal Feb 2026 SUB); planted-truth tests injecting a `-65%` dip into the 10 peers yield **`0/10` FP unplanted, `10/10` TP planted** at `Z < -5`. Because `N = 10` peers is a small sample, these Z-scores are reported strictly as descriptive separation from the peer distribution (not literal Gaussian tail probabilities).

### 1.3 Target Per-Camera Brightness, Exact Calendar February (`2026-02-01`..`2026-02-28` UTC), Simultaneity, Correlations & December Status

| Camera | 2026 AP (`N`) | Cal Feb 2026 AP (`N`) | 2026 SUB (`N`) | Cal Feb 2026 SUB (`N`) | Reference ID (SUB `g`) |
|---|---:|---:|---:|---:|---|
| **`bG`** | **45.5%** (`196`) | **18.3%** (`43`) | **60.9%** (`239`) | **33.0%** (`48`) | `5c3618cbc0f1a910bb0cf910` (single ref) |
| **`bk`** | **31.1%** (`182`) | **13.1%** (`38`) | **55.5%** (`288`) | **37.5%** (`53`) | `8c6bf0fe9b2607e93868b11c` (single ref) |
| **`bo`** | **57.4%** (`119`) | *none* (`0`) | **66.8%** (`137`) | **16.7%** (`3`) | `3f5230f94f5ed4d810ccad7f` (single ref) |
| **Combined** | **42.3%** (`497`) | **15.0%** (`81`) | **59.7%** (`664`) | **36.0%** (`104`) | — |

- **Exact 2026 Multi-Camera Simultaneity (UTC):** Only **`2` UTC dates** in 2026 have clean observations from all three cameras (`bG`, `bk`, `bo`) simultaneously: **`2026-01-18`** and **`2026-03-30`** (in both AP and SUB). Two-camera overlap occurs on `19` UTC dates (AP) / `32` UTC dates (SUB). During exact Calendar February (`2026-02-01` to `2026-02-28` UTC), the minimum is sampled by `bG` (`43` AP / `48` SUB) and `bk` (`38` AP / `53` SUB), with **`0` AP observations** and only `3` SUB observations from `bo`.
- **Cross-Camera Substructure Correlations (15-day SUB medians, `≥3` obs/cam):**
  - **2024.8–2026 (`MJD >= 60580`, `N=34` bins):** `bG` vs `bk` Pearson **`r = 0.6770`** (`p = 1.10 × 10⁻⁵`), Spearman `r = 0.6871` (`p = 7.19 × 10⁻⁶`). Shifting the 15-day bin boundaries by `0..14` days gives Pearson `r ∈ [0.649, 0.801]`. (`bG` vs `bo`: `r = 0.4486`, `N=24`; `bk` vs `bo`: `r = 0.3573`, `N=27`.)
  - **2026-only (original `60580` grid, `N=14` bins):** `bG` vs `bk` drops to Pearson **`r = 0.3131`** (`p = 0.276`), Spearman `r = 0.2879` (`p = 0.318`). On a fresh `MJD >= 61041` 2026-only grid (`N=13` bins): `bG` vs `bk` Pearson `r = 0.3322` (`p = 0.267`), Spearman `r = 0.5165` (`p = 0.071`); `bG` vs `bo` `r = 0.8294` (`N=13`).
- **December 2026 Status (Honest Assessment):** **Plausible partial recovery; full recovery remains unconfirmed.** Aperture photometry gives **`67.7%`** across `5` UTC nights (`N=15` obs); image subtraction gives **`83.8%`** across `6` UTC nights (`N=24` obs, all `24` in ASAS-SN's preliminary `subtracted-updates` live layer).

---

## 2. Repair #2 — Honest Optical Localization & Public Resolved 2025–2026 Imaging Check

1. **Formal Retraction of Neighbor-Wing Triangulation:** The earlier EXH-15 claims attributing specific PSF-wing flux losses (`-0.084` / `-0.081 mJy`) to ASAS-SN neighbors `108650747` (`15.4"` NW) and `108650743` (`16.8"` S) did not reproduce cleanly across the newly downloaded full subtraction light curves (`108650743` shows `-0.067 mJy` / `92.5%` in Cal Feb and `97.0%` in 2026) and are **formally retracted**.
2. **Static Optical Dominance Inside the ASAS-SN Aperture (DECaPS2):** Deep `1.3–1.5"` DECaPS2 imaging shows **`0` neighbors within `4.973"`** of `Gaia DR4 5415437921806122880`. The nearest optical neighbor (`4.973"`, PA `220.6°`) is **`5.75 mag` fainter** (`0.50%` of target flux). All DECaPS2 neighbors combined within `r = 8.0"` (`16"` diameter ASAS-SN aperture) total only **`1.20%`** of the target's optical flux, meaning `5415437921806122880` accounts for **`98.81%`** of the optical light inside the ASAS-SN aperture (`15.43%` summed out to `r = 15"`, dominated by the `12.07"` S star at `Δm = 2.33 mag` = `11.73%`).
3. **Live Archive Search for `<5"` Resolved 2025–2026 Optical Observations:**

| Public Archive / Survey | Status | `<5"` Resolved 2025–2026 Data? | Verified Finding (Checked `2026-12-13 UTC`) |
|---|---|---|---|
| **SkyMapper DR4** (TAP `dr4.images`) | `OK` | **No** | Latest covering image is `2021-05-17` (`MJD 59351.36`); DR4 ends in 2021. |
| **ESO Science Archive** (TAP `ivoa.ObsCore`) | `OK` | **No** | `0` public optical/NIR exposures at target position with `t_min >= 2025-01-01`. |
| **ZTF** | `OK` | **No** | Target `Dec = -43.375°` is south of Palomar/ZTF limit (`Dec > -30°`). |
| **DESI Legacy DR10 / DECaPS2** | `OK` | **No** | Static coadds predate 2025. |
| **ATLAS** | `LOGIN_GATED` | **Unverified** | Forced photometry server requires login; `1.86"/pix` (`~4–5"` PSF). |
| **NOIRLab / DECam** (`astroarchive`) | **`UNAVAILABLE`** | **Unverified (timeout)** | NOIRLab Astro Archive API timed out on `2026-12-13`; **not counted as zero**. |
| **TESS** | `OK` | **No** | `21"/pix`; crowded by `G = 9.72` and `G = 11.6–11.9` stars `85–110"` away. |
| **ASAS-SN V3** | `OK` | **Yes, but `8"/pix`** | Confirms the 2025–2026 fade strongly in 3 cameras, but cannot spatially resolve `<5"`. |

**Honest Conclusion:** **None located in queried public archives (NOIRLab Astro Archive API timed out / `UNAVAILABLE`).** Although `5415437921806122880` provides `98.81%` of the static optical light inside `r = 8"`, an unresolved companion or separate source cannot be excluded without resolved epoch imaging. This remains the explicit open cold-case question.

---

## 3. Repair #3 — Unbounded `±15"` NEOWISE L1b Difference Astrometry, Proper Motion, `dd00` Diffraction-Spike Modeling & 10,000-Injection Planted Proof

### 3.1 Full 384-Frame Raw L1b Processing, Zero Missing-Pixel Zero-Filling & `0.107"` Proper Motion
- **Complete Raw Frame Corpus:** Merged all unique NASA NEOWISE L1b FITS frames from the archived NEOWISE L1b FITS corpus (`380` frames) plus the `4` missing strict-clean frames retrieved by Codex (`49801a049` W1/W2 PRE and `82667a061` W1/W2 POST) = **`384` unique clean L1b frames** (`192` W1 + `192` W2).
- **Strict 4-Corner Invalid-Pixel Masking (Zero Missing-Pixel Zero-Filling or Threshold Bleed):** Native W2 L1b frames contain a median of `233` NaN pixels per `65×65` cutout (`143` in W1). Every resampling and registration step (native L1b resampling, POST-to-PRE WCS registration, and per-frame bootstrap registration) uses `strict_bilinear_sample()`, which evaluates exact bilinear weights ONLY where **all four corners `(floor(y), ceil(y)) × (floor(x), ceil(x))`** are in-bounds and strictly valid/finite — verified on Codex's exact `100.0` + 1-NaN-corner + `0.011"` shift test (`[nan, nan, nan, nan]`, zero `99.9164` bleed). Clean frame stacks used **`190` W1 frames** (`63` PRE, `127` POST; `2` rejected on `>60%` central NaNs) and **all `192` W2 frames** (`64` PRE, `128` POST; `0` rejected).
- **Gaia DR4 Proper Motion Tracking:** Evaluated every individual exposure in the star's exact comoving frame (`pmRA = -9.166`, `pmDec = +5.488 mas/yr`, ref epoch `2017.5`, moving **`0.107"`** across 2014→2024), registered to stationary field control stars (`ZP_scale = 0.9718` W1 / `0.9942` W2; static-field WCS registration POST−PRE = `(+0.011", -0.019")` W1, `(-0.069", -0.069")` W2).

### 3.2 Explicit `dd00` Diffraction-Spike Modeling (`AllWISE J100946.40-432207.7`) & Scan-Direction Splits
The AllWISE `dd00` flag arises from `AllWISE J100946.40-432207.7` (`W1 = 7.433`, `W2 = 7.567`), located **`110.07"`** away at **`PA = 78.21°`** (`dRA = +107.75"`, `dDec = +22.50"`), matching WISE's secondary spider diffraction spike (`PA_scan + 45° = 33.1° + 45° = 78.1°` to `0.1°`). We tested this artifact directly with three independent methods:

| Band | Raw PM-Tracked L1b PSF Jump | Method A (Off-Target Spike Strip Subtracted) | Method B (Joint 2D PSF + Spike Ridge Fit) | Indep. Zero-Shared-Code 6" Ap Jump | `PA ≈ 33°` (Dec Visits) Raw / Despiked | `PA ≈ 213°` (May/Jun Visits) Raw / Despiked |
|---|---:|---:|---:|---:|---:|---:|
| **W1 (3.4 µm)** | **+8.59%** | **+8.51%** | **+10.90%** | **+8.40%** | `+7.78%` / `+10.25%` | `+12.42%` / `+11.73%` |
| **W2 (4.6 µm)** | **+26.50%** | **+26.35%** | **+24.93%** | **+29.99%** | **`+24.34%` / `+23.79%`** | **`+29.92%` / `+31.64%`** |

- **Key Result:** Explicitly modeling and subtracting the `PA = 78.21°` diffraction spike leaves **`+23.8%` to `+26.4%` W2 brightening** (`+24.93%` full-mission joint PSF+spike fit; `+23.79%` in `PA ~ 33°` visits and `+31.64%` in `PA ~ 213°` visits), confirming that the `dd00` spike cannot explain the post-2016 brightening.

### 3.3 Unbounded `±15"` 2D PSF Difference-Image Fitter & Complete 15" Inventory (ALL 10 Sources)
The old `±7"` box-clipped fitter is completely replaced by `UnboundedPSFFitter` (`22.0"` circular fitting radius; global exact OLS FFT matched-filter search over the full `[-15", +15"]²` square = `3,721` grid points, followed by continuous sub-pixel Levenberg-Marquardt refinement with `±17.5"` guardrails so zero clipping occurs inside `±15"`).
- **W1 Raw DIFF Fit:** `dRA = +0.112"`, `dDec = -0.272"` (**`sep = 0.294"`**), `clipped = False`; 500-bootstrap **`R68 = 1.038"`, `R95 = 1.612"`, `R99 = 2.047"`**; **`100.0%` (`500/500`)** bootstraps prefer Target over every neighbor.
- **W2 Raw DIFF Fit:** `dRA = +1.000"`, `dDec = +0.979"` (`sep = 1.400"`, despiked `1.788"`), `clipped = False`; **Zero-shared-code independent W2 matched-filter flux-weighted centroid** (global `±15"` search): **`dRA = +0.262"`, `dDec = +0.065"` (`sep = 0.270"`)**; 500-bootstrap **`R68 = 1.098"`, `R95 = 2.017"`, `R99 = 2.691"`**; **`100.0%` (`500/500`)** bootstraps prefer Target over every neighbor.

#### Complete 15" Optical/NIR Source Model Comparison & 500-Injection Planted-Truth Proof (`10,000` Total Unbounded Fits!)
Invalid `15–28σ` claims are **retired**. Below are the honest oversampling-adjusted native-pixel `Δχ²` (`N_corr = (2.75"/0.5")² = 30.25` output pix per native WISE pixel), bootstrap preference fractions, and blind **500-injection planted-truth proofs** at the Target AND **every single optical/NIR neighbor within `15"`** (including `8.46"`, `9.84"`, `12.25"`, and `13.38"`):

| Source inside `15"` | `ΔRA` (`"`) | `ΔDec` (`"`) | Sep (`"`) | W2 `Δχ²_native` vs Target | W1 `Δχ²_native` vs Target | W2 Boot Pref Target | W2 Planted (`N=500`) Rec `<2.5"` / Nearest | W2 Planted RMSE / `R95` (`"`) | W1 Planted (`N=500`) Rec `<2.5"` / Nearest | Clipped / Neg-Flux (W1+W2) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **TARGET (`5415437921806122880`)** | `+0.00` | `+0.00` | `0.00` | **`0.00`** | **`0.00`** | — | **`500/500 (100%)`** | `0.131` / `0.450` | **`500/500 (100%)`** | `0 / 0` |
| `NB01` (DECaPS2) | `-3.25` | `-3.76` | `4.97` | `+53.18` | `+194.06` | `100.0%` | **`500/500 (100%)`** | `0.346` / `0.366` | **`500/500 (100%)`** | `0 / 0` |
| `NB02` (DECaPS2) | `-5.41` | `-0.16` | `5.41` | `+61.05` | `+237.43` | `100.0%` | **`500/500 (100%)`** | `0.326` / `0.352` | **`500/500 (100%)`** | `0 / 0` |
| `NB03` (DECaPS2+VHS) | `-4.35` | `+6.68` | `7.97` | `+64.56` | `+288.24` | `100.0%` | **`500/500 (100%)`** | `0.275` / `0.354` | **`500/500 (100%)`** | `0 / 0` |
| `NB04` (DECaPS2) | `+0.41` | `+8.32` | `8.33` | `+60.71` | `+284.91` | `100.0%` | **`500/500 (100%)`** | `0.607` / `0.915` | **`500/500 (100%)`** | `0 / 0` |
| `NB05` (DECaPS2+VHS) | `-7.39` | `-4.11` | `8.46` | `+59.90` | `+284.60` | `100.0%` | **`500/500 (100%)`** | `0.370` / `0.409` | **`500/500 (100%)`** | `0 / 0` |
| `NB06` (DECaPS2 `z`) | `-9.80` | `-0.86` | `9.84` | `+64.69` | `+291.93` | `100.0%` | **`500/500 (100%)`** | `0.282` / `0.409` | **`500/500 (100%)`** | `0 / 0` |
| `NB07` (DECaPS2+VHS) | `+1.39` | `-12.00` | `12.08` | `+64.78` | `+296.45` | `100.0%` | **`500/500 (100%)`** | `0.578` / `0.634` | **`500/500 (100%)`** | `0 / 0` |
| `NB08` (DECaPS2 `z`+VHS) | `-6.98` | `+10.06` | `12.25` | `+65.15` | `+296.22` | `100.0%` | **`500/500 (100%)`** | `0.468` / `0.936` | **`500/500 (100%)`** | `0 / 0` |
| `NB09` (DECaPS2) | `-11.97` | `+5.97` | `13.38` | `+65.15` | `+296.45` | `100.0%` | **`500/500 (100%)`** | `0.422` / `0.471` | **`500/500 (100%)`** | `0 / 0` |
| **TOTAL (10 Positions)** | — | — | — | — | — | **`100.0%`** | **`5,000/5,000 (100.0%)`** | `0.13–0.61"` | **`5,000/5,000 (100.0%)`** | **`0 / 0`** |

### 3.4 2016–2024 W2 Trend, Visit 22 Sensitivity, Sky Background Rise & 10-Peer NEOWISE Correction
- **Native L1b Sky Background Rise:** W1 native sky rises `+11.2%` (`18.41 → 20.47 DN`, 2013–2015 vs 2022–2024); W2 native sky rises **`+23.7%`** (`40.18 → 49.71 DN`).
- **10 Clean Isolated NEOWISE Comparison Stars** (within `240"`, `W2 = 13.68–14.77`, `cc_flags = '0000'`, `ext_flg = 0`, `>15"` isolated, 22 visits each) drift slightly faintward by `+0.0039 mag/yr` during 2016–2024.
- **2016–2024 Target W2 Trend Audit:**
  - **Raw W2 WITH Visit 22 (`N=17` visits):** slope = **`-0.0255 mag/yr`**, Spearman `r = -0.571` (**`p = 0.0166`**), consecutive faintward reversals = **`6/16`**.
  - **Raw W2 WITHOUT Visit 22 (`N=16` visits, removing `3` May 2024 exposures):** slope = **`-0.0197 mag/yr`**, Spearman `r = -0.485` (**`p = 0.0567`**), reversals = `6/15`.
  - **10-Peer-Corrected W2 WITH Visit 22:** slope = **`-0.0295 mag/yr`**, Spearman `r = -0.662` (`p = 0.0038`), reversals = `4/16`, POST-vs-PRE jump = **`+31.95%`**.
  - **10-Peer-Corrected W2 WITHOUT Visit 22:** slope = **`-0.0269 mag/yr`**, Spearman `r = -0.612` (`p = 0.0118`), reversals = `4/15`.
- **Honest Statement:** **Sustained post-2016 infrared brightening survives** across all tests (`+23.8–26.4%` spike-subtracted L1b, `+26.50%` raw L1b, `+29.99%` independent 6" aperture, `+30.4%` raw catalog, `+31.95%` 10-peer-corrected), **while a strictly continuous monotonic 8-year rise and exact March 2016 synchronization remain unproven.**

---

## 4. Repair #4 — Exact Calendar `2016–2019` vs `2020–2024` Split & Whole-Visit Block Bootstrap (`N = 2,000`)

The prior MJD `58800` (`2019-11-13`) split error is fixed strictly to **`2020-01-01T00:00:00Z` (`MJD 58849.0`)**, moving Visit 13 (`17` exposures on `2019-12-17..21`) cleanly into `2016–2019`. Uncertainties are computed via **`N = 2,000` whole-visit block-bootstrap** iterations resampling entire ~6-month NEOWISE visits (`5` PRE, `8` Early-POST, `9` Late-POST) with replacement (synced digit-for-digit with [REPAIR4_BLACKBODY_VISIT_BOOTSTRAP.json](receipts/REPAIR4_BLACKBODY_VISIT_BOOTSTRAP.json)):

| Period (Exact Calendar UTC) | Exposures (Visits) | Point `T_dust` (K) | Bootstrap `T_dust` 50th `[16th, 84th]` (K) | Point `R_eff` (`R☉`) | Bootstrap `R_eff` 50th `[16th, 84th]` (`R☉`) | Point `L_IR/L*` | Bootstrap `L_IR/L*` 50th `[16th, 84th]` |
|---|---:|---:|---:|---:|---:|---:|---:|
| **`2016–2019`** (`2016-06-02`..`2019-12-21`) | `75` (`8`) | **`791.6`** | `795.6 [726.2, 928.6]` | **`3.68`** | `3.63 [2.43, 4.52]` | **`0.692%`** | `0.697 [0.566, 0.785]%` |
| **`2020–2024`** (`2020-05-24`..`2024-05-26`) | `53` (`9`) | **`693.9`** | `719.5 [598.4, 893.9]` | **`5.43`** | `4.97 [3.03, 8.26]` | **`0.888%`** | `0.899 [0.739, 1.168]%` |
| **Full `2016–2024`** (`2016-06-02`..`2024-05-26`) | `128` (`17`) | `764.3` | `758.3 [697.5, 860.0]` | `4.07` | `4.15 [3.04, 5.10]` | `0.734%` | `0.747 [0.642, 0.835]%` |
| **Difference (`2020–2024` − `2016–2019`)** | paired | `-97.7` | **`-91.3 [-245.4, +66.8]`** | `+1.75` | **`+1.52 [-0.33, +4.51]`** | `+0.196%` | **`+0.229 [+0.042, +0.485]%`** |

- **Probability of Zero Cooling (`ΔT >= 0`):** **`26.9%`** (pooled visits; **`43.5%`** under equal-visit weighting; `27.1%` in independent `brentq` recount).
- **Probability of Zero Expansion (`ΔR_eff <= 0`):** **`22.6%`** (pooled visits; **`37.5%`** under equal-visit weighting; `21.0%` in independent `brentq` recount).
- **Probability of Zero Luminosity Increase (`ΔL <= 0`):** `8.3%` (pooled visits; `6.9%` equal-visit weighting; 5th percentile `-0.034%`).
- **Explicit Verdict:** **Whole-visit uncertainty squarely allows zero cooling and zero expansion.** The expanding-remnant claim is **formally retired**.
- *Illustrative equilibrium note:* For an illustrative circular orbit at `a = 4.46 AU`, blackbody equilibrium is `120.2 K` (whereas `179.8 K` requires an assumed small-grain superheating ratio `Q_abs/Q_em = 5`, not a direct measurement). Because two fades do not establish a periodic orbit, no orbital period is claimed.

---

## 5. Repair #5 — Strict Honest Claim Ceiling & Neutral Competing Hypotheses

All previous interpretive overclaims have been **formally retired**:
- ❌ Planetary-collision / giant-impact ranking as the leading physical explanation — **RETIRED**.
- ❌ Expanding or cooling collision remnant — **RETIRED**.
- ❌ Strict `9.93-yr` periodicity or next-eclipse prediction — **RETIRED**.
- ❌ `11.1σ` optical peer confidence, `15–28σ` IR neighbor exclusions, neighbor-wing triangulation, and universal-novelty phrasing — **RETIRED**.

**Competing Physical Interpretations (Presented Neutrally, Unranked):**
1. **Dusty orbiting companion** (e.g., an object surrounded by an extended circumsecondary disk or dust envelope producing prolonged occultations).
2. **Uneven inner circumstellar dust disk** producing irregular, variable-duration dimming events alongside warm mid-IR thermal emission.
3. **Unresolved close companion or background infrared variable** blended within WISE (`~6.5"` PSF) or ASAS-SN (`~16"` aperture) — directly motivating the open cold-case test.
4. **Misclassified young dusty star** whose available Gaia GSP-Phot parameters did not flag youth or circumstellar activity.
5. **Post-impact debris** from a planetesimal or planetary collision — remains physically possible, but current data provide no defensible basis to rank it ahead of the alternatives above.

---

## 6. Repair #6 — Prior-Art Ledger, Zenodo Checksums & Strict `OK` vs `UNAVAILABLE` Coverage

| Archive / Deposit | Checked UTC | Status | Exact Verification Result |
|---|---|---|---|
| **Zenodo `24912343`** (Apples 2026-12-07) | `2026-12-13T15:58Z` | `OK` | **MD5 verified (`2/2` files exact match: zip `aaefe05f...`, pdf `9a862eff...`).** `fullsky_shortlist_vetted.csv L21`: Grade B, single 2016 Gaia dip; static AllWISE 2010 only. Neither extension reported. |
| **Zenodo `24943347`** (Frostbyrne 2026-12-07) | `2026-12-13T15:58Z` | `OK` | **MD5 verified (`1/1` zip `a87c2428...`).** `catalog/all_candidates.csv L585`: 1 event, depth `0.807`, flagged, `ir_excess=False` (static AllWISE 2010). Neither extension reported. |
| **Zenodo `25107130`** (Mathur 2026-12-11) | `2026-12-13T15:58Z` | `OK` | **MD5 verified (`2/2` files: zip `93ca0bb7...`, pdf `37ee46ad...`).** `S2_classified.parquet`: depth `0.796`, sustained dip, `highlat=False`, `IRX=False` (static AllWISE 2010). Neither extension reported. |
| **SkyDex `macrogrants/skydex`** (`main` + 100 PRs) | `2026-12-13T16:07Z` | `OK` | Commit `c62d0e40f4a6de364c5d2393db80bd113968bcc0` (`15,253` tree entries + `100` PRs): **`0` matches**. |
| **arXiv API** | `2026-12-13T16:07Z` | `OK` | Live queries (`5415437921806122880`, `375470904`, `100936.52-432230`): **`0` matches**. |
| **ATel Archive** (live POST search) | `2026-12-13T16:07Z` | `OK` | Live queries (`5415437921806122880`, `100936.52`, `375470904`): **`0` matches**. |
| **Zenodo Live API Search** | `2026-12-13T16:07Z` | `OK` | Live queries (`5415437921806122880`, `375470904`, `100936.52-432230`): **`0` new records**. |
| **SIMBAD TAP (CfA Harvard mirror, 30" cone)** | `2026-12-13T16:07Z` | `OK` (`http_status: 200`) | Live ADQL query returned HTTP `200 OK`: **`0` objects** within `30"`. |
| **Crossref REST API** | `2026-12-13T16:07Z` | `OK` (`http_status: 200`) | Live queries (`5415437921806122880`, `J100936.52-432230`) returned HTTP `200 OK`: **`0` exact DOI matches**. |
| **ASAS-SN Transients HTML** (`8.7 MB`) | `2026-12-13T15:58Z` | `OK` | Live scan: **`0` matches**. |
| **TNS Public Bulk + 24 Hourly CSVs** | `2026-12-13T15:58Z` | `OK_WITH_EXPLICIT_GAP` | Scanned **`215,418`** bulk objects (`<= 2026-12-11 23:38:10 UTC`) + **`117`** hourly objects (`2026-12-12 15:00:00` through `2026-12-13 15:00:00 UTC`): **`0` matches** within `60"` or by identifier. |
| **OpenAlex REST API** | `2026-12-13T15:58Z` | **`UNAVAILABLE`** | Returned HTTP `429 Too Many Requests` (`n_matches: null`); **NOT counted as zero matches**. |
| **Gaia Science Alerts Web CSV** | `2026-12-13T15:58Z` | **`UNAVAILABLE`** | `gsaweb.ast.cam.ac.uk` timed out (`n_matches: null`); **NOT counted as zero matches**. |

**Explicit Coverage Limits (No Universal Novelty Claim):** Unauthenticated live GET access to `wis-tns.org` bulk exports returns HTTP `401/403` without a registered TNS API key, leaving an explicit **15-hour TNS export gap (`2026-12-12 00:00–15:00 UTC`)** plus post-`2026-12-13 15:00 UTC` real-time alerts. Services returning errors/timeouts (**OpenAlex**, **Gaia Science Alerts**, **NOIRLab Astro Archive**) are explicitly labeled `UNAVAILABLE` and excluded from zero-match claims. Private/embargoed or unindexed venues are outside scope; no universal novelty claim is made.

---

## 7. Zero-Shared-Code Dynamic Independent Recount, Live Planted Proof & Counterexample Self-Tests

An independent verification script (`independent_recount.py`), sharing **zero code** with the repair scripts (independent Earth barycentric vector `BJD_TDB → JD_UTC`, manual 4-corner finite-masked bilinear interpolation + direct 6" aperture photometry + Gaussian matched-filter global `±15"` centroiding on all `384` L1b FITS frames, `brentq` root-finding for blackbody temperatures, separate RNG seed for the `2,000`-visit bootstrap, and direct MD5 hashing), passed **15/15 dynamic checks**:

- **Live Independent Planted Injections (`300` fresh fits, zero reliance on `r3` caches):**
  - W1 (`50` each): `TARGET (0.00")` **`50/50`** (`RMSE 1.033"`), `NB05 (8.46")` **`50/50`** (`RMSE 0.490"`), `NB08 (12.25")` **`50/50`** (`RMSE 0.550"`), `0` neg-flux.
  - W2 (`50` each): `TARGET (0.00")` **`50/50`** (`RMSE 0.661"`), `NB05 (8.46")` **`50/50`** (`RMSE 0.493"`), `NB08 (12.25")` **`50/50`** (`RMSE 0.553"`), `0` neg-flux.
- **Automated 3-Codex-Counterexample Mutation Self-Tests (in BOTH `independent_recount.py` AND `make_clean_6panel_plot.py`):**
  - `mut1` (`W1[0].n_box_edge_clipped = 500`): **CAUGHT AS FAIL** (`check_ir_w1_5000_plants_zero_clip_zero_neg_full_recovery` → `FAIL`; `EXH15B_SUMMARY.json` `repair3` → `FAILED`, `total_box_edge_clipped = 500`).
  - `mut2` (`W2[0].nearest_source_correct = 0`): **CAUGHT AS FAIL** (`check_ir_w2_5000_plants_zero_clip_zero_neg_full_recovery` → `FAIL`; `EXH15B_SUMMARY.json` `repair3` → `FAILED`, `W2_total_recovered_pct = 90.0%`).
  - `mut3` (`tns_audit.bulk_matches.append({"example": "synthetic"})`): **CAUGHT AS FAIL** (`check_tns_zero_matches_dynamic` → `FAIL`; `EXH15B_SUMMARY.json` `repair6` → `FAILED`, `tns_matches = 1`).
- **All 15 Dynamic Checks:** `check_10_clean_peers_in_0p35_1p50_mJy`, `check_ap_calfeb26_matches_exact_utc`, `check_sub_calfeb26_matches_exact_utc`, `check_all3_simultaneous_dates_exact_utc`, `check_ir_384_frames_loaded`, `check_ir_w2_independent_centroid_within_1arcsec` (`0.270"`), `check_ir_w1_5000_plants_zero_clip_zero_neg_full_recovery`, `check_ir_w2_5000_plants_zero_clip_zero_neg_full_recovery`, `check_live_independent_300_plants_passed`, `check_bb_exact_2020_split_reproduces`, `check_bb_allows_zero_cooling_and_zero_expansion`, `check_zenodo_3_checksums_verified`, `check_tns_zero_matches_dynamic`, `check_live_archives_ok_zero_and_unavailable_honest`, and `check_counterexample_3_mutations_all_caught` — **ALL 15 PASS**.

### Saved Artifacts
- Master Dynamic Summary Receipt: [EXH15B_SUMMARY.json](receipts/EXH15B_SUMMARY.json)
- Zero-Shared-Code Dynamic Recount: [EXH15B_INDEPENDENT_RECOUNT.json](receipts/EXH15B_INDEPENDENT_RECOUNT.json)
- Repair Receipts: [REPAIR12_OPTICAL_CLEAN.json](receipts/REPAIR12_OPTICAL_CLEAN.json), [REPAIR3_IR_UNBOUNDED_SPIKE_500.json](receipts/REPAIR3_IR_UNBOUNDED_SPIKE_500.json), [REPAIR4_BLACKBODY_VISIT_BOOTSTRAP.json](receipts/REPAIR4_BLACKBODY_VISIT_BOOTSTRAP.json), [REPAIR6_PRIOR_ART_AND_TNS.json](receipts/REPAIR6_PRIOR_ART_AND_TNS.json)
- 6-Panel Proof Figure: [exh15b_clean_proof.png](plots/exh15b_clean_proof.png)
- Scripts: `repair12_optical_clean.py`, `repair3_ir_unbounded_spike_500.py`, `repair4_blackbody_visit_bootstrap.py`, `repair6_prior_art_tns_closure.py`, `independent_recount.py`, `make_clean_6panel_plot.py`

---

**What this lends credence to:** A Sun-like star (`Gaia DR4 5415437921806122880`) exhibits a second prolonged optical fading episode in 2025–2026 across three independent ASAS-SN cameras (with 10 clean brightness-matched field peers remaining flat under exact `BJD_TDB → UTC` timing) alongside a sustained ~24–32% mid-infrared (W2) brightening near its position during 2016–2024 that persists after explicit `dd00` diffraction-spike modeling, proper-motion tracking, strict NaN masking with zero missing-pixel zero-filling, 10,000 unbounded planted-truth fits, and 300 live independent planted checks.

**What it does NOT prove yet:** That a planetary collision occurred, that any dust cloud cooled or expanded, that an eclipse recurs periodically every 9.93 years, that the 2025–2026 optical fade has fully recovered, or (without `<5"` resolved epoch imaging) that the optical fades and the infrared brightening necessarily originate from the exact same unresolved star.
