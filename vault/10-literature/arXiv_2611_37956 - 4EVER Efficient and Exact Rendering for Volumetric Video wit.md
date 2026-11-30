---
aliases: ["4EVER: Efficient and Exact Rendering for Volumetric Video with 4D Ellipsoids"]
tags: [literature/arxiv, status/triage]
arxiv_id: "2611.37956"
url: "http://arxiv.org/abs/2611.37956v1"
published: "2026-11-27T18:59:54Z"
ingested: "2026-11-30T18:19:07Z"
authors:
  - "Florian Hahlbohm"
  - "Linus Franke"
  - "Vladislav Golyanik"
  - "Martin Eisemann"
  - "Marcus Magnor"
---

# 4EVER: Efficient and Exact Rendering for Volumetric Video with 4D Ellipsoids

## Abstract

> Dynamic scene reconstruction methods based on 4D Gaussians suffer from popping, aliasing, and
> flickering because they inherit the rasterizer approximations of 3D Gaussian Splatting (3DGS).
> They project primitives instead of integrating them along the ray, blend them in a per-view
> global order, and sample them without regard to the pixel footprint or the frame rate. Exact
> Volumetric Ellipsoid Rendering (EVER) removes the first two approximations for static scenes,
> but it requires a ray tracer, and its hard-edged primitives represent fire and smoke poorly. We
> present 4EVER, which builds on the observation that exact rendering is affordable in a
> rasterizer if it is limited to where it matters. First, to render every frame exactly, we
> represent the scene with 4D ellipsoids, whose temporal slices are 3D ellipsoids, and give them
> soft Epanechnikov edges and anti-aliasing in space and time. Second, to render in real time, our
> rasterizer integrates the nearest primitives of every pixel exactly, including their overlap,
> and blends the remainder in a per-tile depth order, and we regularize our models to concentrate
> the opacity in the nearest primitives. Third, to capture fast motion, we initialize moving
> content densely with velocities and give every primitive its own optimizer clock, so that short-
> lived primitives do not fade out between their observations. On established benchmarks, 4EVER
> reduces mean squared error over prior art by more than 10% on average, both on full frames and
> in moving regions. Complemented by a controlled comparison with 4D Gaussians and a WebGL viewer
> for mobile devices, 4EVER makes exact rendering practical for volumetric video.

---
## Reading Notes
*Annotations below. Update the status tag as you triage; the arxiv_id frontmatter must survive edits - it is the dedup key.*

