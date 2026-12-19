# Barnard’s Star · Gaia DR4

[中文研究指南 / Chinese PDF](Barnard_Star_Gaia_DR4_CN.pdf) · GJ 699 / HIP 87937

How much of a cold planet’s astrometric signal remains after fitting stellar motion?
This student project combines a literature review with a reproducible forecast.
No observed epochs or new orbital fits are included.

## Reproduce the forecast

Use Python 3.9+ and NumPy. From the repository root run

~~~sh
python3 -m pip install numpy
python3 -m unittest -v
python3 forecast.py > my_forecast.csv
~~~

Compare against [forecast.csv](forecast.csv). The first six columns reproduce
page 2, using 0.16 solar masses, 1.83 pc and the report’s rounded coefficient
of 10.26 microarcseconds per Earth mass per au. The function scales() uses
the unrounded conversion. These are full reflex semimajor axes for a faint,
low-mass companion. They cannot be read as detection thresholds.

The final column is a separate synthetic experiment. For each radius we reuse
60 random scan times and directions over 5.5 years and 500 circular orbits
with isotropic orientations and uniform phases (seed 699). We project each
orbit along scan, remove two position and two proper-motion components by
least squares and report the median residual RMS divided by input RMS.
This intentionally omits parallax, noise, perspective effects and the actual
Gaia scanning law. It measures geometric attenuation only.

## Observational work ahead

Follow page 3 before interpreting real residuals. Model light travel time and
perspective acceleration consistently across Hipparcos, Gaia and RV. Group
CCD measurements by transit. Calibrate false alarms on null simulations and
refit nuisance parameters for every injected orbit. Report trend detections
separately from period recovery.

本仓库复现理论估算，并用模拟扫描展示长周期信号的衰减。尚未独立拟合真实数据，也未给出行星质量上限。

## Sources and report build

- [Gaia Collaboration, nearest-star dynamics](https://arxiv.org/abs/2612.03619), section 3.9 and figures 1, 6, 18.
- [Basant et al., MAROON-X and ESPRESSO](https://arxiv.org/abs/2503.08095).

The PDF is a fixed snapshot. To rebuild it on macOS with ReportLab and
STHeiti Light/Medium installed, run python3 make_report.py in a temporary
directory containing the script. It writes the PDF in the working directory.
The report contains fixed tables and does not read the forecast CSV.
