# 2DCAD engine runtimes

Downloads for the native geometry engine of 2DCAD (a CAD/CAM app). Each release holds one ready-to-run runtime per
platform: a standalone Python with OpenCascade (through OCP, the `cadquery-ocp` package), the VTK libraries OCP links,
and numpy, trimmed to what the engine loads.

2DCAD downloads the runtime for the machine it runs on by itself and checks its SHA-256 before using it. 2DCAD's own
code is not here: it ships inside the app.

Each release lists its exact versions and SHA-256 sums in `manifest.json`.

## What is inside, and its licences

| Part | Licence | Source |
|---|---|---|
| CPython (standalone build) | PSF License | https://github.com/astral-sh/python-build-standalone |
| OpenCascade (OCCT) | LGPL 2.1 with the Open CASCADE exception | https://dev.opencascade.org |
| OCP (`cadquery-ocp`) | Apache 2.0 | https://github.com/CadQuery/OCP |
| VTK | BSD 3-Clause | https://vtk.org |
| numpy | BSD 3-Clause | https://numpy.org |

The runtimes are these projects' published builds, unchanged, with unused parts left out. Their licence files are kept
inside each runtime.
