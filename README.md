# Single Cross-Section Analyzer | The Channel Restorationist

**[Open the Single Cross-Section Analyzer](https://billmcdavitt.github.io/single-xs-analysis-web/)**

Use a surveyed stream channel cross section to see how water depth, width, velocity and estimated discharge change as the water rises. Compare two surveys to see where the channel bed scoured or filled. The tool (also called Channel Lab) is an independent browser adaptation of WinXSPRO, developed with the U.S. Forest Service.

## How to use it

### Try the Cedar Creek survey

The tool opens with **Cedar Creek · XS-01**. Select **Restore sample** if you have already changed the settings.

1. Move the **Water stage** control below the cross-section profile. At the example's starting water-surface elevation of 103.5 ft, the water spans 44.18 ft and the estimated discharge is 384.72 ft³/s.
2. Raise the stage and watch how the wetted part of the channel changes.
3. Open **Rating curves** to see how discharge changes with stage. Open **Hydraulics** to see the results for the 25 sample stages.
4. Change Manning's roughness coefficient while keeping stage and slope fixed. Compare the estimated velocities and discharges.

### Bring your own data

Choose **US customary (ft)** or **Metric (m)** before importing. Select **Open file** to import a CSV, TXT or SEC survey file, or paste survey points into **Edit survey**. Files are processed locally in your browser.

```csv
station,elevation
0,106.6
12,105
30,100
48,104
65,106.6
```

1. Enter 2–5,000 points in consistent length units. The first column is distance across the channel; the second is bed or bank elevation. Include an optional header. Stations should increase unless you enable **Allow undercut banks** for local reversals.
2. If needed, select a **Field corrections** method for rod-and-level slope distances or sag-tape measurements.
3. Check the station and elevation columns, then select **Apply survey**.
4. Under **Analysis settings**, enter the low and high water-surface elevations and a positive stage increment. Stage is an elevation on your survey datum, not water depth.
5. Enter water-surface slope as a ratio (e.g., 2 ft of fall over 1,000 ft = 0.002). Choose Manning's n, Jarrett or Thorne & Zevenbergen, and enter the requested values.
6. Inspect the profile, rating curves and hydraulic results.

**Advanced settings** allow slope and roughness to vary with stage, divide the cross section at up to four stations, and estimate sediment transport using Parker (1990), Parker (1982) or Ackers–White for sand.

### Compare repeat surveys

Load the later survey as the current profile. Select **Compare** and paste the earlier survey with strictly increasing stations. Make sure the units, vertical datum and station reference agree. Apply offsets only when you have a known correction, then select **Calculate change**.

The results show scour, fill and net change over the shared station range. These are cross-sectional areas, not sediment volumes.

## Results and downloads

| To keep | Choose | Format |
| --- | --- | --- |
| Survey and analysis settings | **Save project**; reopen with **Open file** | JSON |
| Applied cross-section points | **Edit survey → Save applied SEC** | SEC |
| Hydraulic results for every stage, including extrapolation flags | **Download results** | CSV or Excel (.xlsx) |

## Methods and limitations

The estimates depend on the survey geometry, stage, water-surface slope and selected resistance method. Check the **Extrapolated** column: stages above the lower of the two survey endpoint elevations may extend beyond the survey. Extend the survey if needed before relying on the calculated width or discharge.

Repeat-survey differences are areas (ft² or m²). Estimating sediment volume also requires information about changes along the reach. Verify critical calculations independently before engineering use.

## Run locally

Download the repository and open `index.html` in a modern browser. No Windows software installation is needed.

## Sources and attribution

The U.S. Forest Service and its collaborators developed the original [WinXSPRO software](https://www.fs.usda.gov/biology/nsaec/products-tools.html). The Channel Restorationist developed this independent browser adaptation. The Forest Service has not endorsed it. No separate license file is included in this repository.

Hardy, Thomas, Palavi Panja, and Dean Mathias. 2005. [*WinXSPRO, a channel cross section analyzer, user's manual, version 3.0*](https://doi.org/10.2737/RMRS-GTR-147). General Technical Report RMRS-GTR-147. USDA Forest Service, Rocky Mountain Research Station.
