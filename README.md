# Odontoform

An interactive 3D atlas of human teeth that runs entirely in the browser. None of the 52 teeth come from a scanned or hand-modeled mesh: each one is generated from a table of published measurements (crown length, root length, mesiodistal and buccolingual widths, CEJ curvature) and built into geometry at load time.

**Live demo:** https://berkaysalmannn.github.io/odontoform/

![Full permanent dentition](docs/overview.jpg)

> **Disclaimer:** This is an educational and wax-up tool, not a medical device. Do not use it for diagnosis, treatment planning or producing restorations for patients.

## Features

- **Full dentition:** 32 permanent and 20 primary teeth, with FDI, Universal and Palmer numbering
- **Layers:** enamel, dentin, pulp chamber and root canals; X-ray mode and MD/BL cross-sections with solid caps
- **Tooth inspection:** isolate any tooth, preset views (occlusal, buccal, lingual, mesial, distal), spin on its long axis, point-to-point measurement in mm, surface and cusp labels
- **Reference data:** mean dimensions, calcification, crown and root completion, eruption and exfoliation ages, canal variations and clinical notes for every tooth, each marked with how well it matched its source
- **Anatomic variations:** cusp of Carabelli, MB2 canal, radix entomolaris
- **Parametric design:** change dimensions and cusp heights/positions, save and load designs as JSON
- **Crown preparation:** material presets (full metal, metal-ceramic, lithium disilicate (conventional and 1 mm adhesive), 3Y/4Y/5Y zirconia), reduction-thickness and remaining-dentin color maps, and checks for total occlusal convergence, occlusocervical height and undercuts
- **Occlusion analysis:** contact and interference map against the opposing teeth in an idealized Class I setup
- **STL export:** millimeter-scaled meshes with a watertightness check, ready for slicing
- **Languages:** English, Turkish and Latin anatomical terms (defaults to English unless your browser is set to Turkish)

| X-ray mode | Occlusal view with cusp labels | Crown preparation |
|---|---|---|
| ![X-ray mode](docs/xray.jpg) | ![Occlusal view](docs/tooth.jpg) | ![Crown preparation](docs/prep.jpg) |

## How it works

**Geometry as distance fields.** Each tooth is described as a signed distance field (SDF): a function that returns how far any point in space is from the tooth's surface. The crown is assembled from developmental lobes (cusps, triangular ridges, marginal ridges, the oblique ridge on upper molars) joined with smooth min/max operations, and fissures are carved along the boundaries where neighboring cusps meet. Roots and canals are tapered, curved profiles blended into the cervical trunk.

**Meshing with Surface Nets.** The SDF is sampled on a grid and turned into triangles with the Surface Nets algorithm. To keep it fast, a coarse pass first finds which cells are near the surface, and only those are evaluated at full resolution. Vertices are then projected onto the true surface with a couple of Newton steps, and normals come from the SDF gradient. An optional pass fixes ambiguous grid cases so exported meshes are manifold.

**Fitting to the data.** After a first build, the mesh is measured and the crown and root are rescaled separately until they match the table values. The fitted scale factors are cached in `localStorage`, so later visits load much faster.

**Off the main thread.** All geometry work runs in a pool of Web Workers sized to the CPU core count, so the interface stays responsive while 52 teeth are generated.

**Rendering.** Three.js with physically based materials. Cross-sections use the stencil buffer to draw solid caps for each layer. The scene only re-renders when something changes, the selected tooth is upgraded to a higher-detail mesh, and the pixel ratio drops automatically if the frame rate falls.

**Occlusion setup.** Lower teeth stay fixed. Each upper tooth is moved as a rigid body over a height map of the lower arch to find the position near a Class I molar key with the widest contact, then seated at first contact.

## Running locally

Everything is in a single `index.html`; there is no build step. Three.js r160 is loaded from a CDN, so an internet connection is needed.

```bash
python -m http.server 8765
```

Then open `http://localhost:8765/`. Opening the file directly also works in most browsers.

Measurement data lives in a JSON block at the top of `index.html` (`<script id="olcu-tablosu">`), so values can be corrected without touching the geometry code.

## Known limitations

- Tooth shapes are procedural, not real scans, and the model has not been reviewed by a dentist or dental faculty member.
- Dimensions were cross-checked against secondary publications that cite Wheeler's Dental Anatomy, not line by line against the printed textbook. Each tooth shows its verification status in the info panel.
- In a limited CBCT comparison, lower molar cusp heights came out about 0.5–0.7 mm lower than real teeth.
- Premolar positions in the occlusion setup can be about 1 mm off the ideal relationship.
- The occlusion analysis does not represent a patient's bite or chewing movements.
- STL meshes pass the watertightness check but have not been tested on a real 3D printer.
- Preparation values are compiled from teaching sources; the current manufacturer instructions for a material always take precedence.

## Sources

All sources are linked in the app's info panel. The main ones:

- [AAPD: Dental Growth and Development](https://www.aapd.org/media/Policies_Guidelines/R_DentalGrowth.pdf) (calcification, crown and root completion, eruption and exfoliation ages)
- [Medical Sutras: Dimensions of Teeth](https://medicalsutras.in/post/dimensions-of-teeth-methods-of-measurement) (permanent tooth dimensions, citing Wheeler)
- [Goodacre et al. 2001: Tooth preparations for complete crowns](https://pubmed.ncbi.nlm.nih.gov/11319534/) (preparation geometry targets)
- CBCT meta-analyses on MB2, radix entomolaris, second distal and middle mesial canals, C-shaped canals, and premolar and anterior canal configurations

## License

Code is released under the [MIT License](LICENSE). Three.js is under its own MIT license. Linked publications remain the property of their respective owners.
