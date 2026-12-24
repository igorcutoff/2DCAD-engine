# 2DCAD engine runtimes

Downloads for the native geometry engine of 2DCAD (a CAD/CAM app). Each release holds one ready-to-run runtime per
platform: a standalone Python with OpenCascade (through OCP, the `cadquery-ocp` package), the VTK libraries OCP links,
and numpy, trimmed to what the engine loads.

2DCAD downloads the runtime for the machine it runs on by itself and checks its SHA-256 before using it. 2DCAD's own
code is not here: it ships inside the app.

Each release lists its exact versions and SHA-256 sums in `manifest.json`.

## What is inside, and its licences

**All the licence texts are in [ENGINE-LICENCES.txt](ENGINE-LICENCES.txt)**, also beside the downloads of each release.

| Part | Licence | Source |
|---|---|---|
| OpenCascade (OCCT) 8.0.1 | LGPL 2.1 with the Open CASCADE exception | https://github.com/Open-Cascade-SAS/OCCT/tree/V8_0_1 |
| OCP (`cadquery-ocp` 8.0.1.1.0), with pybind11 and RapidJSON | Apache 2.0; BSD; MIT | https://github.com/CadQuery/OCP |
| CPython 3.12 (standalone build) and the libraries inside it | PSF License; each its own | https://github.com/astral-sh/python-build-standalone |
| numpy 2.5.5, with OpenBLAS and LAPACK | BSD 3-Clause; each its own | https://numpy.org |
| VTK 9.6.2 and the libraries inside it | BSD 3-Clause; each its own | https://vtk.org |
| Picture and font libraries that come with OCP: FreeImage, LibRaw, FreeType, libjpeg-turbo, libpng, libtiff, libwebp, OpenJPEG, OpenJPH, OpenEXR, Imath, jxrlib, LERC, Little CMS, libdeflate, {fmt}, XZ Utils, zlib, Zstandard, libc++ | each its own | in the file above |
| Microsoft Visual C++ runtime (Windows) | Microsoft's redistributable terms | |

The runtimes are these projects' published builds, unchanged, with unused parts left out. OpenCascade and LibRaw are separate
library files in the runtime, so you can replace them with your own builds.

This software is based in part on the work of the Independent JPEG Group. Portions of this software are copyright (c) The FreeType
Project (https://freetype.org). This software uses the FreeImage open source image library, under the FIPL, version 1.0; see
http://freeimage.sourceforge.net.
