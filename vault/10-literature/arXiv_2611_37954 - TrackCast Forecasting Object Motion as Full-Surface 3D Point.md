---
aliases: ["TrackCast: Forecasting Object Motion as Full-Surface 3D Point Tracks"]
tags: [literature/arxiv, status/triage]
arxiv_id: "2611.37954"
url: "http://arxiv.org/abs/2611.37954v1"
published: "2026-11-27T18:59:48Z"
ingested: "2026-11-30T18:19:07Z"
authors:
  - "Jacob Lin"
  - "Simon Weber"
  - "Ronald Clark"
---

# TrackCast: Forecasting Object Motion as Full-Surface 3D Point Tracks

## Abstract

> Anticipating how objects move is a fundamental capability of visual intelligence. Point tracks
> describe this motion independently of appearance, but most point-track forecasters either
> predict 2D trajectories of in-view pixels or lift those pixels to 3D with per-pixel depths. They
> track pixels, not objects, and therefore forecast only the visible part of an object's surface.
> We introduce the task of full-surface 3D point-track forecasting: predicting the future 3D
> tracks of every point on an object's surface, seen and unseen, from a short history of frames.
> These tracks cover the whole object, so they can be expressed in an object-centric canonical
> space. To leverage this, we present TrackCast, a flow-matching diffusion transformer that takes
> the tracks reconstructed from the context frames and forecasts every track jointly in the
> canonical space, which captures the object's deformation, and in world space, which captures its
> global motion. It can be conditioned on how much the object moves in world space and deforms in
> canonical space. Since no real-world dataset provides such tracks for training, we build an
> automatic pipeline that extracts them from in-the-wild videos, and release AiM-Track, over 7k
> full-surface track sequences of animals. On three animal datasets and on robotic manipulation of
> deformable objects, TrackCast forecasts deformation more accurately than state-of-the-art 3D
> forecasters trained on the same full-surface tracks.

---
## Reading Notes
*Annotations below. Update the status tag as you triage; the arxiv_id frontmatter must survive edits - it is the dedup key.*

