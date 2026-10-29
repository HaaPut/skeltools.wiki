# Computing Loops in Skeletons

> Pipeline for extracting a medial curve from a volumetric object, reducing the
> voxel skeleton to a simplified graph, and counting topological loops using a
> minimal spanning tree (MST).

## Overview

The number of loops in a 3D object is a fundamental
topological invariant. This pipeline computes it in three stages:

1. **Medial curve extraction** — Collapse the object to its curve skeleton
   (voxels). This can be done using distance ordered thinning of the object with 
   average outward flux (AOF) used for end point anchoring.
2. **Graph construction & reduction** — Convert resulting voxel curve skeleton to a graph
 and simplify it, removing redundant degree-2 vertices.
3. **Loop enumeration** — Finally, count loops on the reduced graph via a minimal
   spanning tree.

For a connected graph, the number of independent loops is:

```
L = E − V + 1
```

An MST on a connected graph has exactly `V − 1` edges; every remaining edge
closes exactly one independent cycle. So `enumerateLoops` counts
`E − (V − 1)` = `E − V + 1`.

## Visual Pipeline

| Stage | Image | Description |
|-------|-------|-------------|
| 1. Original Object | ![Original Object](images/donuts.png) | Input binary volume (here: `donuts.tif`) |
| 2. Voxel Skeleton | ![Voxel Skeleton](images/donuts-voxel-skeleton.png) | Medial curve anchored by AOF |
| 3. Reduced Skeleton Graph | ![Reduced Skeleton](images/donuts-reduced-skeleton.png) | Simplified graph used for loop counting |

## Step 1 — Compute the Medial Curve via CLI

The `skeltools` executable generates the initial medial curve from the input
image. The skeleton is prioritized by distance and anchored by the Average
Outward Flux (AOF), which keeps the skeleton robust and centered within the
object.

```bash
./skeltools -priority distance \
            -curve \
            -input data/donuts.tif \
            -anchor aof \
            -output results/donut_curve.tif
```

| Flag | Meaning |
|------|---------|
| `-priority distance` | Distance ordered thinning for skeleton computation |
| `-curve` | Compute a curve skeleton (1-D medial curve) |
| `-anchor aof` | Use Average Outward Flux for anchoring the skeleton |
| `-input` / `-output` | Input volume / output skeleton volume |

## Step 2 — Programmatic Pipeline

The full programmatic execution lives in `examples/loops/count_loops.cpp` and
consists of three ITK-based phases.

### 2.1 Curve generation

The input volume is read and the AOF-anchored medial curve is computed via
`computeAOFAnchoredMedialCurve`:

```cpp
using VoxelSkeltonImageType = ObjectImageType;
using OutputImageType = VoxelSkeltonImageType;

auto voxelSkeleton = computeAOFAnchoredMedialCurve<ObjectImageType, OutputImageType>(
    objectImage, params, logger
);
```

*(Optional)* — uncomment the writer block in `count_loops.cpp` to save the
voxel skeleton to disk.

### 2.2 Graph construction & reduction

`voxelSkeletonToGraph` converts the voxel skeleton into a mathematical graph, then
successively removes redundant vertices to produce a simplified representation:

```cpp
if (voxelSkeletonToGraph<VoxelSkeletonImageType>(
        voxelSkeleton, reduction, distanceThreshold, outputFolderpath, logger)
    != EXIT_SUCCESS) {
    logger->Critical("VoxelSkeleton To Graph Construction failed.\n");
    return EXIT_FAILURE;
}
```

> **Tip:** higher `reduction` values yield smaller, cleaner adjacency lists,
> which makes loop counting faster and less sensitive to skeleton noise. If the
> reported loop count is suspiciously high, increase `reduction`; if real loops
> disappear, decrease it.

### 2.3 Loop enumeration

`enumerateLoops` reads the reduced adjacency list and counts the loops via a
minimal spanning tree algorithm:

```cpp
std::string adjacencyListPath = "./data/skeletonGraphList-" + std::to_string(reduction) + ".txt";
if (enumerateLoops(adjacencyListPath, logger) != EXIT_SUCCESS) {
    logger->Critical("Loop Enumeration failed.\n");
    return EXIT_FAILURE;
}
```

## Parameters

| Parameter | Type | Default | Effect |
|-----------|------|---------|--------|
| `reduction` | `unsigned` | `4` | Simplification level of the voxel graph |
| `distanceThreshold` | `double` | `1e3` | Max distance tolerated when merging graph vertices |
| `spacing` | `vector<double>` | `{1.0, 1.0, 1.0}` | Voxel spacing (anisotropic data support) |
| `inputFileName` | `string` | `./data/donuts.tif` | Input binary volume |
| `outputFoldername` | `string` | `./data` | Output directory (adjacency list, logs) |

## Outputs

* `skeletonGraphList-<reduction>.vtk` produced by `voxelSkeletonToGraph`.
*  Console log of `enumerateLoops`, listing the detected loops.

## Expected Result

For `donuts.tif`, `enumerateLoops` reports one loop per donut handle.

## Troubleshooting

- **`Failed to read input object image`** — check that the path in
  `inputFileName` is correct and the image is readable by ITK.
- **Missing loops** — over-aggressive reduction can erase short loop handles.
  Decrease `reduction` and verify the skeleton visually before counting.

## See Also

- `examples/loops/count_loops.cpp` — full implementation, parameter setup,
  and logging configuration.

<video src="videos/donuts.mp4" width="100%" autoplay loop muted playsinline></video>