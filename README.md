# Haohan Sun · Beyond the Visible

A bilingual personal portfolio inspired by deep-space observation and scientific visualization. Original implementation in HTML, CSS, Canvas, WebGL and vanilla JavaScript. No framework, external dependencies, API keys or build step.

## Features

- Dark, cold-blue visual identity with a WebGL black hole renderer. The shader integrates an approximate Schwarzschild null-geodesic orbit and samples a procedural thin accretion disk with approximate Doppler brightening. This is a visual model, not a validated scientific simulator. Canvas fallback is provided.
- Canvas star field with pointer-controlled gravitational lensing based on the point-mass lens equation. Primary and secondary images use approximate magnifications; near-alignment arcs are an artistic approximation, not a ray-traced physical simulation.
- English/Chinese switch with local preference storage.
- Responsive navigation, keyboard focus indicators, motion toggle and system reduced-motion support.
- Public project links only. The observatory graphic is a procedural Canvas illustration, not an astrophotograph.

## Preview locally

Open `index.html` in a browser, or run `python -m http.server 8000` in the repository root and open http://localhost:8000.

## Publish on GitHub Pages

In repository **Settings → Pages**, choose **Deploy from a branch**, select **main** and **/ (root)**, then Save.

Expected project-site URL: https://haohan-sun.github.io/haohansun/

GitHub Pages must be enabled in repository settings. The source repository name is not the special user-site name `haohan-sun.github.io`; the project path is therefore required.

## Maintenance

Edit the HTML sections for profile, research, projects and observatory. The two language variants are stored in `data-en` and `data-zh` attributes. Styles and lens simulation are in the same file for easy static hosting. Replace the observatory illustration with attributed personal photographs when available.
