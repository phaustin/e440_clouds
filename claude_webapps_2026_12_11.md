---
jupyter:
  jupytext:
    text_representation:
      extension: .md
      format_name: pandoc
      format_version: 3.14
      jupytext_version: 1.19.7
  kernelspec:
    display_name: Python 3 (ipykernel)
    language: python
    name: python3
  nbformat: 4
  nbformat_minor: 5
---

::: {#c2fc3f23-b007-4f5c-a2b2-2778d203502e .cell .markdown}
# Claude discussion: interactive web apps for the course notes

Date of discussion: 2026-12-12

## Summary

- MyST pages can hold interactive widgets through the built-in `{anywidget}`
  directive, with no change of site framework.
- For the entraining plume app, marimo is the suggested tool, because it reuses
  the existing Python and `cloudlib`.
- A MODTRAN-style page is possible without MODTRAN: precompute optical depths
  offline, then solve for the spectrum in the browser.
- Suggested order: plume app first, to work out marimo inside the MyST site, then
  a clear-sky radiation prototype.

Nothing has been built in this repo yet.

## Example 1: the 4% rule calculator

<https://robberger.com/4-percent-rule-calculator/>

- The calculator is plain JavaScript with no framework or chart library: one
  inline script of about 54 KB, with HTML sliders and SVG charts.
- All the math runs in the browser. The historical data is written into the
  script.
- The surrounding site is WordPress (Kadence theme, WP Engine, Cloudflare).
- The same approach suits course notes: no server and no build step.

## Interactive content in MyST

The MyST `book-theme` is already a React app. Widgets are added page by page with
`{anywidget}`, which is included in the installed mystmd 1.15.0.

`widgets/adiabat.mjs`:

``` js
function render({ model, el }) {
  el.innerHTML = `
    <label>Temperature: <output></output> °C
      <input type="range" min="-10" max="40" step="1">
    </label>
    <p></p>`;
  const slider = el.querySelector("input");
  const update = () => {
    const T = Number(slider.value);
    const es = 6.112 * Math.exp((17.67 * T) / (T + 243.5)); // Bolton (1980), hPa
    el.querySelector("output").textContent = T;
    el.querySelector("p").textContent = `Saturation vapor pressure: ${es.toFixed(1)} hPa`;
  };
  slider.value = model.get("temp");
  slider.addEventListener("input", update);
  update();
}
export default { render };
```

In a file under `pages/`:

``` markdown
:::{anywidget} ../widgets/adiabat.mjs
{"temp": 20}
:::
```

**Tested:** a throwaway site with this widget built with `myst build --html`, and
the widget file was copied into the output. **Not tested:** the widget running in
a browser.

  ---------------------------------------------------------------------------------------------------------------------
  Choice                                            When to use it
  ------------------------------------------------- -------------------------------------------------------------------
  Plain JS                                          A few sliders and a plot; no build step

  Plain JS + Observable Plot or Plotly from a CDN   Better charts, still no build step

  Svelte, Preact or React                           Larger widgets with linked state; bundle to one `.mjs` file first

  Custom MyST theme                                 Only to redesign the whole site
  ---------------------------------------------------------------------------------------------------------------------

Limitations:

- MyST copies only the named `.mjs` file and an optional `:css:` file, so relative
  imports of other local files will break. Use one file, a bundle or full CDN
  URLs.
- Widgets are isolated from page styles, so `css/custom.css` does not reach them.
- The math runs in JavaScript. Python formulas must be ported, or results
  precomputed and passed in the JSON body.
- MyST labels widgets experimental, and its docs don't cover PDF export.

## The entraining plume app: marimo or Panel?

Source notebook: `pages/entraining_plume.md`.

The main advantage of either tool is that the Python stays as it is. A JavaScript
widget would need `find_Tmoist`, `find_thetaep`, `find_rsat` and the RK45
integrator rewritten.

  -----------------------------------------------------------------------------------------------------------
                           marimo                       Panel                          `{anywidget}` (JS)
  ------------------------ ---------------------------- ------------------------------ ----------------------
  Reuses `cloudlib`        Yes                          Yes                            No, needs porting

  Updating                 Cells rerun automatically    Connect widgets to functions   Write it all

  Static site, no server   `marimo export html-wasm`    `panel convert`                Built in

  First load               Slow (downloads Python)      Slow (same reason)             Instant

  In a MyST page           `{iframe}` or a link         `{iframe}` or a link           Native

  Best for                 Teaching, showing the code   Dashboards, large data         Small, quick widgets
  -----------------------------------------------------------------------------------------------------------

**Suggestion: marimo.** This is one model with a few sliders, and students could
edit the physics in an editable export. Panel fits better for browsing large model
output.

Speed: `integ_entrain` takes about 0.1 s per run in native Python (measured at
entrainment rates from 0 to 3e-3 s⁻¹). Python in the browser is usually several
times slower, so under a second per slider change is a guess, not a measurement.

To plan for:

- marimo uses its own `.py` notebooks and doesn't allow a variable to be defined
  in two cells. The MyST page would keep the derivation and embed the app.
- `cloudlib` must be supplied to the browser as a wheel or local modules. This is
  untested and is the main unknown.
- Ship the 9 July 2012 Little Rock sounding as a small data file instead of using
  `wyominglib`.
- The first load will be noticeably slow on phones and slow connections.

Alternative if instant loading matters: precompute the plume for about 50
entrainment rates and flip through them with a small JS widget. This gets unwieldy
beyond one or two sliders.

### marimo license

Apache License 2.0 (checked against the LICENSE file in its repository). It is
free to use, modify and share, and notebooks you write are yours. Exported apps
contain some marimo front-end code, so include a short credit and a link to the
license when publishing one. Self-hosted exports don't need marimo's hosted
services, which have their own terms.

## Example 2: replicating the UChicago MODTRAN page

<https://climatemodels.uchicago.edu/modtran/modtran.html>

The page is a thin shell. JavaScript sends the settings to
`cgi-bin/modtran/modtran.cgi` on UChicago's server, and Google Charts plots the
result. The model is MODTRAN 3, version 1.3 (1995), a Fortran code.

Running MODTRAN itself is not attractive:

- It needs a server, or a port of the Fortran.
- It is licensed by Spectral Sciences and the US Air Force. No terms allowing
  redistribution were found, so ask first.
- Don't build on UChicago's server without asking.

### Suggested approach

For a fixed temperature and pressure profile, each gas's optical depth is nearly
proportional to its amount.

1.  **Offline:** compute optical depths per gas and layer from HITRAN (RADIS or
    HAPI), plus the water vapor continuum.
2.  **In the browser:** scale the tables with the sliders, add them up and solve
    the Schwarzschild equation, about 30 lines of numpy.

Estimated size: 5 MB per atmosphere at 0.1 cm⁻¹ resolution, 30 layers and 4 gases.
Both the size and near-instant updates are estimates.

  ------------------------------------------------------------------------------------------------------------------------
  MODTRAN feature                               Difficulty
  --------------------------------------------- --------------------------------------------------------------------------
  CO₂, CH₄, ozone scaling                       Easy

  Looking up or down, sensor altitude           Easy

  Standard atmospheres                          Easy: one table each

  Water vapor scaling                           Moderate: the self-continuum isn't linear

  Temperature offset, fixed relative humidity   Moderate: tables at several temperatures

  Clouds                                        Easy as a blackbody layer; hard to match MODTRAN's cloud and rain models

  Freons                                        Moderate: separate cross-section data
  ------------------------------------------------------------------------------------------------------------------------

It won't match MODTRAN exactly. Compare with UChicago's results, especially the
change in outgoing flux when CO₂ doubles.

### Existing code

- **climlab RRTMG**, used in `pages/lab13_rce.md`, gives broadband fluxes, not a
  detailed spectrum. Useful for checking totals.
- **PyRADS** (MIT license) is a line-by-line reference for H₂O and CO₂. It needs a
  Fortran build and pins Python 3.7. Its docs don't mention CH₄, ozone or clouds.

### First prototype

Clear sky, one atmosphere, H₂O, CO₂ and O₃, with a CO₂ slider and Planck curves
behind the spectrum. This shows the 15 µm CO₂ band and why its effect is
logarithmic.

## Next steps

1.  Test exporting a marimo notebook that imports `cloudlib` to the browser.
2.  Build the plume app with sliders for entrainment rate, initial velocity and
    starting pressure, and embed it in a MyST page.
3.  Build the clear-sky radiation prototype.

## Sources

- [MyST widgets guide](https://mystmd.org/guide/widgets)
- [MyST theme developer guide](https://mystmd.org/guide/theme-developer)
- [marimo WASM export](https://docs.marimo.io/guides/exporting/webassembly_html/)
- [marimo WASM guide](https://docs.marimo.io/guides/wasm/)
- [marimo license](https://github.com/marimo-team/marimo/blob/main/LICENSE)
- [Panel convert](https://panel.holoviz.org/how_to/wasm/convert.html)
- [AMS abstract on the UChicago MODTRAN site](https://ams.confex.com/ams/98Annual/webprogram/Paper321665.html)
- [Spectral Sciences licensing](https://www.spectral.com/?p=163)
- [PyRADS](https://github.com/danielkoll/PyRADS)
:::