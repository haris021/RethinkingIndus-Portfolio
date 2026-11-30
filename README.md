# Rethinking Indus

A static portfolio for water, energy and climate research, hosted on GitHub Pages.

The gallery contains the Pakistan ERA5-Land June 2025 temperature anomaly animation,
all 30 daily maps and the country-average chart. Each day is compared with the mean
of all June days in 1990–2010. Height represents temperature anomaly, not terrain.

To add gallery items, add images under `assets/img/` or video under `assets/video/`,
then add a card inside `#gallery` in `index.html`. Use descriptive alternative text
and captions. Video uses native playback controls and a poster image.

Brand colour: `#014E75`, shared by the header and About background. The About text
stays white. The supplied logo is used in the header, favicon and touch icon.

Preview with `python -m http.server 8765`, then open http://localhost:8765/.
No build step is needed. The existing Bootstrap, DevFolio and VenoBox assets remain.

Climate media: contains modified Copernicus Climate Change Service information
(2026). Neither the European Commission nor ECMWF is responsible for any use that
may be made of the information. Boundary representation follows LSIB 2017.

The gallery also includes seven original visualizations by Haris Mushtaq: Pakistan
population density, Tarbela inflows, basin water availability, Dera Ismail Khan
temperatures, climate circles, global emissions per capita and the Indus Basin
Irrigation System. Originals are kept under `assets/img/visualizations/` and open
at full resolution from each card. Captions and alternative text describe the
figures; image contents and existing source credits are retained.

The Team section replaces Contact and presents the four names and portraits
supplied by Haris: Haris Mushtaq, Taimoor Akhtar, Muhammad Fraz Ismail and Muhammad
Umar Farooq. Original portraits are stored under `assets/img/team/`.
