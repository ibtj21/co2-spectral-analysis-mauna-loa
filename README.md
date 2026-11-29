# Spectral Analysis of Atmospheric CO₂ (Mauna Loa, 1958–2001)

Frequency-domain analysis of the Mauna Loa atmospheric CO₂ record. The project detrends the series, estimates its power spectrum, finds the dominant cycles, and rebuilds the signal from those cycles alone.

Group project for **Time Series Analysis & Forecasting (STA 3050)**, USIU-Africa (Spring 2026).

## The idea in one line

A time series plot shows *what happened and when*. A spectrum shows *which cycles are present and how strong they are*. It is the same data, viewed through the Fourier transform.

## Data

- **Source:** `statsmodels.datasets.co2`, weekly CO₂ concentration (ppm) measured at Mauna Loa Observatory, Hawaii
- **Period:** March 1958 – December 2001
- **Preprocessing:** time-based interpolation of missing weeks, then resampling to monthly means (526 observations)

## Method

1. **Visual inspection.** The plot shows a strong upward trend (about 315 → 375 ppm) and a clear 12-month seasonal cycle.
2. **Detrending.** STL decomposition (period = 12) removes the trend. Left in place, the trend would put almost all the power near zero frequency and hide every other cycle.
3. **Periodogram / power spectral density.** Computed with `scipy.signal.periodogram` and plotted on linear and log scales.
4. **Dominant frequencies.** The 5 strongest peaks were extracted and their periods computed (period = 1/frequency).
5. **Signal reconstruction.** The FFT was filtered to keep only the top 5 frequencies, then inverted with an inverse FFT and compared with the original series.

## Results

| Component | Period |
|---|---|
| Annual cycle (strongest peak) | ≈ 12 months |
| Semi-annual harmonic | ≈ 6 months |

- The top 5 frequencies alone reconstruct **92.1%** of the variance in the detrended (seasonal) signal.
- Adding the STL trend back explains **99.89%** of the variance in the original series.
- The remainder is irregular noise, such as short-term weather effects.

## Repository structure

```
├── README.md
├── Time_Series_Group_Work.ipynb   # full analysis
└── SpectralAnalysis_Week12.pptx   # theory presentation
```

## How to run

```bash
pip install numpy pandas matplotlib scipy statsmodels scikit-learn
jupyter notebook Time_Series_Group_Work.ipynb
```

The dataset ships with statsmodels, so nothing needs to be downloaded.

## Team and contributions

Team of four:

- **Hana Hailemariam Gashaw** and **<Teammate>**: full computational analysis (preprocessing, STL detrending, periodogram/PSD, dominant-frequency extraction, FFT reconstruction)
- **<Teammate>**, **<Teammate>**: theory and presentation (time vs. frequency domain, periodogram vs. PSD, Daniell kernel smoothing, AR(1) parametric spectral estimation)
