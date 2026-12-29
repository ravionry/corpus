<div align="center">

<a href="https://anatomy-corpus.pages.dev/">
  <img src="docs/showcase/corpus-banner.webp" alt="Corpus — Human Anatomy Atlas" width="100%">
</a>

# corpus.

**The human body, from structure to function.**

A browser-based, interactive anatomy atlas built for medical students.
Explore real 3D anatomy, CT and MRI scans, digitized histology, physiology, and active-recall exercises in a single workspace.

[**Explore the live atlas**](https://anatomy-corpus.pages.dev/) · [Features](#features) · [Gallery](#gallery) · [Data & credits](#data--credits)

![Release](https://img.shields.io/badge/release-v5-FFE19A?style=flat-square&labelColor=0B1C2D&color=FFE19A)
![Browser](https://img.shields.io/badge/platform-Web-213F58?style=flat-square&labelColor=0B1C2D)
![Rendering](https://img.shields.io/badge/rendering-Three.js-213F58?style=flat-square&labelColor=0B1C2D)
![Responsive](https://img.shields.io/badge/design-touch%20%26%20desktop-FFE19A?style=flat-square&labelColor=0B1C2D)
![Education](https://img.shields.io/badge/purpose-medical%20education-213F58?style=flat-square&labelColor=0B1C2D)

</div>

---

## A connected anatomy workspace

Anatomy is more than memorizing names. **Corpus connects anatomical location, structure, relationships, imaging, microscopic appearance and physiological function.** It brings multiple learning modalities together without requiring students to leave the atlas.

| 12 | 2,981 | 8 | 316 |
| :---: | :---: | :---: | :---: |
| **Body-system categories** | **Anatomical catalog entries** | **CT/MRI teaching volumes** | **Whole-slide catalogue records** |

> Counts describe the included v5 catalogue, not a claim that all structures have comprehensive annotations. Whole-slide data is streamed from its educational source, with selected overviews cached.

## Features

| Workspace | What you can explore |
| --- | --- |
| **3D Atlas** | Real anatomical meshes across 12 body-system categories; search, select, isolate, hide, layer, adjust opacity, focus regions, and study related structures. |
| **Model Studio** | Orbit and hand tools, cross-sections, virtual dissection, exploded views, annotations, saved views, and PNG export. |
| **Integrated Atlas** | Six organ and region study workspaces bring gross anatomy, radiology, histology and physiology together. Compare reference models or CT/MRI scans with synchronized relative slice navigation. |
| **Radiology Lab** | Eight embedded teaching volumes with axial, coronal and sagittal views; contrast adjustment, crosshairs, pan, zoom and measurement. A local DICOM viewer supports a limited set of compatible uncompressed series. |
| **Virtual Microscope** | Browse 316 whole-slide catalogue records, use pan and zoom, inspect tissue at higher magnification, and review specimen notes and source attribution. |
| **Living Anatomy** | Interactive teaching diagrams for the cardiac cycle, breathing, movement, neural signals, development, neuroanatomy, dental anatomy, cells, renal and hepatic physiology. |
| **Corpus Academy** | Fourteen guided lessons, 71 assessment items, timed review, 3D spotters, radiology and histology stations, flashcards, clinical anatomy, surface and root maps, and pronunciation. |
| **Study & Review** | Muscle maps, regional diagrams, embryology, pathway exploration, glossary, saved structures and local learning progress. |

## Gallery

Screenshots captured directly from the deployed Corpus v5 web application, not design mockups.

| **3D anatomical atlas** | **Integrated organ study** |
| :--- | :--- |
| [![3D atlas with the skeletal system](docs/showcase/corpus-v5-atlas.jpg)](https://anatomy-corpus.pages.dev/) | [![Integrated kidney study with an actual CT image](docs/showcase/corpus-v5-integrated.jpg)](https://anatomy-corpus.pages.dev/) |
| Explore anatomical models, collapse panels and locate structures. | Connect gross anatomy and cross-sectional imaging within one workspace. |

| **CT/MRI comparison** | **Virtual histology** |
| :--- | :--- |
| ![Side-by-side T1 and T2 brain MRI](docs/showcase/corpus-v5-mri.jpg) | ![Digitized trachea specimen in the microscope](docs/showcase/corpus-v5-histology.jpg) |
| Compare actual source scans in matching planes. Relative slice matching is not spatial registration. | Navigate a digitized trachea specimen with slide controls and contextual notes. |

| **Interactive physiology** | **Corpus Academy** |
| :--- | :--- |
| ![Interactive cardiac cycle teaching schematic](docs/showcase/corpus-v5-physiology.jpg) | ![Academy dashboard showing lessons and assessment progress](docs/showcase/corpus-v5-academy.jpg) |
| Explore blood flow, valve states and the cardiac cycle with an animated teaching model. | Move from guided learning to practical identification, recall and self-assessment. |

## Designed to stay out of the way

- Minimal graphite-navy interface with restrained golden accents and an optional light theme.
- A desktop workspace with independently collapsible panels, expandable viewers and a dedicated command palette.
- Responsive navigation with a mobile bottom bar and a More menu, touch-friendly controls, and model-first compact layouts.
- On-demand rendering, compressed meshes, and lightweight teaching volumes keep the experience practical for browser use.

## Under the hood

| Layer | Implementation |
| --- | --- |
| Interface | HTML, CSS, native JavaScript modules |
| 3D | Three.js, GLB geometry, Draco / Meshopt decoding; CPU fallback renderer |
| Imaging | Compressed local teaching volumes, canvas rendering, compatible local DICOM parsing |
| Microscopy | Multi-resolution JPEG slide tiles, selected cached overviews |
| Study state | Browser-local storage for bookmarks, progress, annotations and saved views |
| Hosting | Static Cloudflare Pages |

## Data & credits

Corpus combines original interface and educational interactions with independently licensed anatomical and scientific resources.

- **[Z-Anatomy](https://www.z-anatomy.com/) and [BodyParts3D](https://dbarchive.biosciencedbc.jp/en/bodyparts3d/desc.html)** — anatomical geometry and derived structure data. See the bundled [model licenses and credits](dist/models/License.txt).
- **[HuBMAP Human Reference Atlas](https://humanatlas.io/)** — female reference geometry. See [HuBMAP attribution](dist/models/HUBMAP-ATTRIBUTION.md).
- **[The Open Anatomy Project](https://www.openanatomy.org/)** — real CT/MRI teaching volumes, reoriented and resampled for web learning. See [scan attribution](dist/data/imaging/ATTRIBUTION.txt) and [Slicer licensing](dist/data/imaging/SLICER-LICENSE.txt).
- **[Anatome](https://github.com/Rippy1911/anatome)** — muscle-map data and related anatomical paths. See [notice](dist/data/anatome/NOTICE), [Apache license](dist/data/anatome/LICENSE) and [MIT notice](dist/data/anatome/MIT-LICENSE).
- **[The Open University virtual microscope](https://learn5.open.ac.uk/course/format/sciencelab/section.php?name=histology_microscope)** and its contributing institutions — digitized histology imagery under CC BY-NC-SA 4.0; see [slide attribution](dist/data/histology/ATTRIBUTION.txt).
- **[OpenStax Anatomy and Physiology 2e](https://openstax.org/books/anatomy-and-physiology-2e)** — foundational educational reference.
- **[Three.js](https://threejs.org/)** — visualization engine; see [license](dist/THREE-LICENSE.txt).

Source-specific licenses and attribution must be retained. Some underlying assets carry non-commercial and/or share-alike conditions. This repository should not be treated as a blanket license for all included data.

## Educational scope

Corpus is a study aid, not a diagnostic application, a complete medical curriculum, or a substitute for validated clinical references. Models, scans and slides can represent different individuals and specimens. Embedded scan volumes have been downsampled for teaching; imported DICOM support is limited. High-resolution histology details depend on the source tile server.

---

<div align="center">

**Build a better mental map of the human body.**

[Open Corpus](https://anatomy-corpus.pages.dev/) · A project for **ry's scraps**

</div>
