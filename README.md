# CT imaging, inside out

An interactive, single-page teaching app on the principles of computed tomography (CT). It runs entirely in the browser — no build step, no server.

### ▶ [Launch the app](https://shanem73.github.io/CT-principle/)

## What's inside

1. **3D CT scanner** (Three.js) — a see-through model you can orbit, fade and explode. Click any of 17 components (X-ray tube with rotating anode, collimator, bow-tie filter, fan beam, detector array, anti-scatter grid, DAS, HV generator, heat exchanger, rotor, slip ring, stator, drive motor, table, patient anatomy, positioning lasers) for its role, physics and equation. Axial and helical scan modes show the beam, table motion, the helical trajectory and a live detector readout / sinogram.
2. **Attenuation** — Monte Carlo photon simulation of the Beer–Lambert law through selectable tissue layers and X-ray energies.
3. **Projections & sinograms** — the Radon transform at an adjustable angle; click to add point objects and watch their sinusoids.
4. **Back-projection lab** — live filtered back-projection of a chest phantom, with controls for views, angular range, filter, photon noise, metal and beam hardening, plus an animated back-projection.
5. **Fourier slice theorem** — 1-D FFT of a projection vs. a slice through the image's 2-D FFT, and polar sampling density.
6. **Ramp filters** — Ram-Lak, Shepp-Logan, Cosine and Hann in frequency and space.
7. **Hounsfield units & windowing** — window width/level with presets, HU readout on hover, gray-mapping plot.
8. **Helical CT** — pitch, data coverage and dose index.
9. **Quiz**.

All equations are typeset with KaTeX, and each symbol is explained.

## Run it

Open `index.html` in a modern browser (internet access is needed to load Three.js, KaTeX and fonts from CDNs).

It is published with GitHub Pages at <https://shanem73.github.io/CT-principle/>.

## Notes

Attenuation coefficients and HU values are approximate textbook figures; the phantom is a simplified chest slice. Reconstructions use parallel-beam FBP (256 detector bins, 160 × 160 pixels) computed in the browser.
