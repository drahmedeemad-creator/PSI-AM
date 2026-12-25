# PSI-AM – Plastic Sustainability Index for Analytical Methods

*Formerly PAPI (Pink Analytical Plastic Index), version 1.0.*

PSI-AM is a free, browser-based tool that assesses how an analytical method uses plastic with ten criteria (0–10 each, total 0–100) in three dimensions: consumption and prevention (1–3), material circularity (4, 5, 10) and waste and analytical risk (6–9). Criteria 8 and 9 are relative risk scores. PSI-AM is not a full life-cycle assessment.

1. Plastic mass per reportable sample
2. Single-use items per reportable sample
3. Reuse
4. Recyclability of the polymers
5. Recycled or bio-based content
6. Contamination of the plastic waste
7. End-of-life route
8. Micro- and nanoplastic release
9. Additive leaching into the sample
10. Packaging

Item masses can be weighed or taken from 37 reference masses traced to manufacturer specifications or published laboratory data. The result is a pink ten-segment pictogram with dimension subscores that can be downloaded as PNG or SVG; answers can be saved and reloaded as a JSON file.

**Use online:** https://drahmedeemad-creator.github.io/PSI-AM/ (mirror: https://psi-am.pages.dev/)

The tool is a single HTML file (`index.html`). It runs entirely in the browser and sends no data anywhere. To use it offline, download `index.html` and open it in any modern browser.

## Contents

- `index.html` – the PSI-AM tool (version 1.2)
- `reference_masses.csv` – the 37 reference masses with polymer and source
- `case_studies/` – PSI-AM answer files for the ten published methods assessed in the accompanying article (load them with "Load answers")

## Version history

- 1.2 – case-study answer files corrected after a second check against the source papers; scoring unchanged.
- 1.1 – renamed from PAPI to PSI-AM; dimension subscores added; scoring unchanged.
- 1.0 – first release as PAPI (Pink Analytical Plastic Index).

## Author

Ahmed Emad F. Abbas, Analytical Chemistry Department, Faculty of Pharmacy, October 6 University, 6 October City, Giza 12585, Egypt. ORCID: 0000-0002-7098-8662. E-mail: dr.ahmedeemad@gmail.com

## License

MIT License (see `LICENSE`).
