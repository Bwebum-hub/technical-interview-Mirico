# KTP Data Analysis Challenge — Flat Threshold Methane Anomaly Detection

## Overview

This task implements a pragmatic baseline anomaly detection method for methane concentration monitoring using a simple flat threshold approach. The dataset consists of high-frequency methane measurements and known controlled release windows representing anomalous emission events.

In line with the instructions, the dataset was treated as a single flat time series (no breakdown by retro reflector), and only measurements with `measurement_validity == 10` were considered.

## Exploratory Data Analysis (EDA)

The methane concentration distribution is strongly right-skewed:

- Most values cluster tightly around the global background level (~2ppm).
- The 95th percentile is approximately 2.62ppm.
- Large spikes occur intermittently, reaching over 100ppm.
- Sampling is sub-second and irregular, which introduces fragmentation when applying hard thresholding.

Visual inspection of the time series with truth windows overlaid confirms that large methane spikes align with controlled release periods. However, methane concentration fluctuates significantly during releases due to plume dispersion and wind variability, meaning concentration is not continuously elevated throughout each truth window.

## Detection Approach

A simple flat threshold detector was implemented:

To evaluate performance robustly despite irregular sampling intervals, each measurement was weighted by the time to the next sample. This enabled time-based comparison between predicted anomaly time and truth-window time.

Metrics used:

- **True Positive Time Fraction** = overlap_time / truth_time
- **False Positive Time** = detected_time - overlap_time

## Threshold Selection

A sweep of thresholds between 2.2 ppm and 8.0 ppm was performed.

Selected threshold: **2.8 ppm**

Performance at 2.8 ppm:

- True Positive Time Fraction: **0.153**
- False Positive Time: **2842.78 seconds**
- Total Detected Time: **18169.42 seconds**
- Overlap Time with Truth: **15326.65 seconds**

Lower thresholds (e.g., 2.2–2.4 ppm) resulted in substantial false positive time, indicating excessive sensitivity to background variability. Higher thresholds (>3.5 ppm) significantly reduced true positive time, detecting only extreme plume peaks.

2.8 ppm provided a balanced trade-off between sensitivity and robustness.

It is important to note that flat thresholding captures plume intersections at the sensor rather than continuous emission duration. As a result, true positive time fraction reflects plume detection events rather than full release-window coverage.

## What Worked Well

- Simple, transparent detection logic
- Clear visual alignment between large methane spikes and release windows
- Robust time-weighted evaluation accounting for irregular sampling

## Limitations

- Fragmentation due to sub-second fluctuations
- Thresholding cannot capture full emission duration because plume concentration varies with wind conditions
- No use of environmental context (wind direction/speed)

## Proposed Improvements

If given more time, improvements would include:

- Rolling baseline subtraction to detect deviations above local background
- Hysteresis thresholding to reduce rapid toggling
- Incorporation of wind vector information to improve plume attribution
- Event-based evaluation metrics in addition to time-overlap
- Probabilistic or Bayesian detection framework for uncertainty quantification

## AI Usage

AI tools (ChatGPT) were used to assist with structuring the notebook, debugging evaluation logic, and improving clarity of explanations. All modelling decisions, threshold selection, and interpretation of results were independently validated through direct inspection of the data and performance outputs.
