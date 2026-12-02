# Agent instructions

## Project overview

- This repository is a static, single-page application. The main application is `index.html`; there is no package manager, build step, or test suite.
- The page uses plain HTML, CSS, and JavaScript, with Tailwind CSS, CesiumJS, satellite.js, and Phosphor Icons loaded from CDNs.
- Keep changes focused and preserve the existing single-file approach unless a task explicitly calls for an architectural change.

## Working in this repository

- Read the relevant parts of `index.html` before changing application behavior.
- Keep the French and English interfaces in sync when changing user-facing text. The selected language is stored in `localStorage` under `lookup_lang`.
- Be clear about data provenance: satellite TLEs and European aircraft states come from external APIs when available; the aircraft fallback is simulated, while debris, balloons, and near-Earth object entries are hard-coded illustrative data.
- Do not describe sample or fallback data as live tracking.
- Keep external service URLs and attribution accurate. Do not introduce credentials or API tokens into the page.

## Validation

- There are no repository-defined build or test commands. For application changes, serve the repository as a static site and check the page in a browser, including the affected interaction and both language settings where relevant.
- Browser geolocation requires user permission and a secure context, such as HTTPS or localhost.
- Check the browser console and network requests for errors when validating changes that interact with external services.
