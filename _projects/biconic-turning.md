---
layout: page
title: "Compensation Single-Point Diamond Turning of Large Aperture Optics"
description: "I used measured form errors to calculate compensated tool paths for a shallow concave copper mirror and large-aperture biconic mirrors."
img: assets/img/projects/large-aperture-optics-cover.png
importance: 2
_styles: >
  #copper-mirror, #biconic-mirrors { scroll-margin-top: 5rem; }
  .mirror-plots { display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 1rem; text-align: center; font-size: .95rem; }
  .mirror-plots figure { margin: 0; }
  .mirror-plots img[data-zoomable] { background: white; }
  .mirror-modes { grid-template-columns: repeat(5, minmax(0, 1fr)); gap: .75rem; }
  .mirror-scale { display: flex; align-items: center; justify-content: center; gap: .35rem; white-space: nowrap; font-size: .8rem; }
  .mirror-scale img { width: 45%; min-width: 0; max-width: 14rem; height: .5rem; }
  @media (max-width: 740px) {
    .mirror-modes { grid-template-columns: repeat(2, minmax(0, 1fr)); }
    .mirror-modes > :first-child { grid-column: 1 / -1; width: 50%; justify-self: center; }
  }
  @media (max-width: 560px) { .mirror-results { grid-template-columns: 1fr; } }
---

<div class="row">
    <div class="col-12">
        {% include figure.liquid loading="eager" path="assets/img/projects/large-aperture-optics-cover.png" alt="Ultra-precision diamond-turning lathe (left) and LuphoScan optical profilometer (right)" class="img-fluid rounded z-depth-1" zoomable=true %}
    </div>
</div>

[Concave copper mirror](#copper-mirror) · [Biconic mirrors](#biconic-mirrors)

<h2 id="copper-mirror">Concave copper mirror with a large radius of curvature</h2>

**Industry-Facing Engineering Project** | Dec. 2026 | Role: Key Contributor

**Keywords:** slow-tool-servo single-point diamond turning · form error decomposition · cut-to-cut repeatability · Z-axis servo tracking

- Developed a compensation algorithm using LuphoScan 420 HD measurements to control the overall curvature and residual form error of a 220 mm × 180 mm concave copper mirror.
- Designed basis functions to separate deviations from the best-fit sphere into a radial component and the first three azimuthal harmonics. Compared radial profiles and the amplitude and phase of each harmonic across cuts to assess repeatability and determine how much of each component to compensate.
- Constructed a smooth precompensation surface using basis functions that are infinitely differentiable in the radial direction. The surface has no cusp at the mirror center, which helps the Z-axis servo track the commanded motion smoothly.
- Calculated compensated tool paths and generated slow tool servo (STS) NC programs for the 250UPL lathe. In our best trial, compensation reduced RMSi by **74.2%**, from 89 nm to **23 nm**, below the 50 nm limit. Both concave power (PWR) readings, 1401 nm and 1384 nm, fell within the specified range of 900–1500 nm.

<div class="mirror-plots mirror-modes">
    <div>
        <strong>Measured residual</strong>
        {% include figure.liquid loading="lazy" path="assets/img/projects/copper-mirror-residual.png" alt="Measured deviations from the best-fit sphere" class="img-fluid rounded" zoomable=true %}
        <div class="mirror-scale"><span>−320</span><img src="{{ '/assets/img/projects/copper-mirror-component-scale.png' | relative_url }}" alt=""><span>+320 nm</span></div>
    </div>
    <div>
        <strong>Radial component</strong>
        {% include figure.liquid loading="lazy" path="assets/img/projects/copper-mirror-radial.png" alt="Radial error with concentric bands" class="img-fluid rounded" zoomable=true %}
        <div class="mirror-scale"><span>−180</span><img src="{{ '/assets/img/projects/copper-mirror-component-scale.png' | relative_url }}" alt=""><span>+180 nm</span></div>
    </div>
    <div>
        <strong>1 cycle/rev</strong>
        {% include figure.liquid loading="lazy" path="assets/img/projects/copper-mirror-harmonic-1.png" alt="First azimuthal harmonic with one high and one low region" class="img-fluid rounded" zoomable=true %}
        <div class="mirror-scale"><span>−120</span><img src="{{ '/assets/img/projects/copper-mirror-component-scale.png' | relative_url }}" alt=""><span>+120 nm</span></div>
    </div>
    <div>
        <strong>2 cycles/rev</strong>
        {% include figure.liquid loading="lazy" path="assets/img/projects/copper-mirror-harmonic-2.png" alt="Second azimuthal harmonic with a saddle shape" class="img-fluid rounded" zoomable=true %}
        <div class="mirror-scale"><span>−120</span><img src="{{ '/assets/img/projects/copper-mirror-component-scale.png' | relative_url }}" alt=""><span>+120 nm</span></div>
    </div>
    <div>
        <strong>3 cycles/rev</strong>
        {% include figure.liquid loading="lazy" path="assets/img/projects/copper-mirror-harmonic-3.png" alt="Third azimuthal harmonic with three high and three low regions" class="img-fluid rounded" zoomable=true %}
        <div class="mirror-scale"><span>−40</span><img src="{{ '/assets/img/projects/copper-mirror-component-scale.png' | relative_url }}" alt=""><span>+40 nm</span></div>
    </div>
</div>
<div class="caption">
    Decomposition of the measured form error into a radial component and the first three azimuthal harmonics. Each map has its own color scale.
</div>

<div class="mirror-plots mirror-results">
    <div>
        <strong>Before compensation</strong> · RMSi 89 nm
        {% include figure.liquid loading="lazy" path="assets/img/projects/copper-mirror-before.png" alt="Form error before compensation, with a central depression and pronounced variations around the rim" class="img-fluid rounded" zoomable=true %}
    </div>
    <div>
        <strong>After compensation</strong> · RMSi 23 nm
        {% include figure.liquid loading="lazy" path="assets/img/projects/copper-mirror-after.png" alt="Form error after compensation, with smaller variations across the mirror" class="img-fluid rounded" zoomable=true %}
    </div>
</div>
<div class="mirror-scale"><span>−320</span><img src="{{ '/assets/img/projects/copper-mirror-error-scale.png' | relative_url }}" alt=""><span>+320 nm</span></div>
<div class="caption">
    Measured deviations from the best-fit sphere before and after STS compensation, shown on the same color scale.
</div>

---

<h2 id="biconic-mirrors">Biconic mirrors</h2>

**Industry-Facing Engineering Project** | Apr. 2026 – Jul. 2026 | Role: Key Contributor

**Keywords:** slow-tool-servo single-point diamond turning · LUPHOScan optical profilometer · curvature error below 1% in both directions · RMSi below 30 nm

- Led the diagnosis of systematic surface-form errors in the production machining of biconic optical components and established corresponding compensation strategies.
- Developed feature-specific surface-error fitting algorithms for different error morphologies, enabling accurate representation of measured form errors with low fitting residuals.
- Generated compensated tool paths for biconic surfaces with varying design parameters and supported their implementation in ultra-precision diamond-turning production.
- Developed the core dynamic-link libraries for error-source identification, surface-error fitting, and compensated tool-path generation, which were integrated into a production-oriented software system delivered for routine use by laboratory engineers.

{% comment %}
  The before/after pair sits side by side on purpose (it is meant to be compared); click an image to zoom. The two software screenshots are stacked
  (one per row) like in the CSI project, because side by side the interface text would be unreadable.
{% endcomment %}
<div class="row">
    <div class="col-12 col-md-6 mt-3">
        {% include figure.liquid loading="eager" path="assets/img/projects/biconic-turning-before.jpg" alt="LuphoScan measurement of a machined biconic surface before compensation: deviation map, 3D view, profiles and form-error statistics" class="img-fluid rounded z-depth-1" zoomable=true %}
    </div>
    <div class="col-12 col-md-6 mt-3">
        {% include figure.liquid loading="eager" path="assets/img/projects/biconic-turning-after.jpg" alt="LuphoScan measurement of the same biconic surface after compensation" class="img-fluid rounded z-depth-1" zoomable=true %}
    </div>
</div>
<div class="caption">
    LuphoScan form measurements of an example biconic surface before (left) and after (right) compensated machining: deviation maps, X/Y profiles and form-error statistics.
</div>
<div class="row">
    <div class="col-12 mt-3">
        {% include figure.liquid loading="eager" path="assets/img/projects/biconic-turning-software-pathplan.png" alt="Screenshot of the CAM software: tool-path planning window" class="img-fluid rounded z-depth-1" zoomable=true %}
    </div>
</div>
<div class="caption">
    Tool-path planning in the CAM software: biconic workpiece and process parameters, the surface model with its spiral tool path, and the planned X/Z-axis motion and tool-edge contact angles (software interface in Chinese).
</div>
<div class="row">
    <div class="col-12 mt-3">
        {% include figure.liquid loading="eager" path="assets/img/projects/biconic-turning-software-compensation.png" alt="Screenshot of the CAM software: path-compensation window" class="img-fluid rounded z-depth-1" zoomable=true %}
    </div>
</div>
<div class="caption">
    Path compensation in the same software: load the measured data, calculate the form error, fit it with a sinusoidal-harmonic superposition and export the compensated tool path; the panels show the error map, the fitted point cloud and the fit residual (software interface in Chinese).
</div>
