# 3D Reconstruction Viewer

Browser viewers for underwater 3D reconstructions made with the Mantis ROV
(BlueROV2 with ZED stereo cameras). Models are built with COLMAP (structure from motion)
and OpenMVS (dense reconstruction, meshing, texturing). Built with [Three.js](https://threejs.org/)
and hosted on GitHub Pages. No install or login is needed.

## KAUST reef surveys 2025

**[nycjikm.github.io/3d-viewer/reef/](https://nycjikm.github.io/3d-viewer/reef/)**

An interactive report on four coral reef surveys filmed with the downward-looking camera:

| Survey | Area covered |
|---|---|
| Transect 1 | 9 m transect |
| Transect 2 | 26 m transect |
| Dive 2, slope A | about 14 × 13 m reef slope |
| Dive 2, long survey | about 21 × 35 m |

On each model you can:
- rotate and zoom it, or switch to a top view;
- measure distance, path length, area and a rugosity line, in metres;
- show the vehicle track, linked to the survey video.

The page explains how scale and orientation were obtained and which measurements to trust.

## Model gallery

**[nycjikm.github.io/3d-viewer/](https://nycjikm.github.io/3d-viewer/)**

A layer viewer for earlier test reconstructions: two tree structures and two reef transects at
Abo Shosha. Textured meshes (OBJ) and point clouds (PLY) can be toggled on and off, with free
360° rotation.

## Repository layout

| Path | Content |
|---|---|
| `reef/` | Reef survey report (single page, models, videos) |
| `index.html`, `app.js`, `styles.css` | Model gallery |
| `models/` | Gallery model files |

## Adding a model to the gallery

1. Copy the OBJ/MTL/texture or PLY files into `models/<name>/`.
2. Add an entry to the `MODELS` array in `app.js`: a name, a description and one entry per
   layer (`type`, file paths, size, colour, visible).
3. Push. GitHub Pages redeploys automatically.
