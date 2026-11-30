---
title: "SpatialData from Scratch: From HDF5, AnnData, and Zarr to a GIS for Spatial Omics"
description: "An interactive primer for beginners on why SpatialData is designed the way it is, told through the history of HDF5, AnnData, Zarr, and OME-Zarr. Includes real Xenium and IMC samples showing how layers align by coordinates and link by IDs and gene or channel names, plus a close look at the uns[\"spatialdata_attrs\"] signpost."
pubDate: 2026-11-30
lang: en
heroImage: /images/spatialdata-primer/cover-en.png
---

The first time you open a SpatialData folder, the format names can be confusing: images are OME-Zarr, molecule coordinates are Parquet, cell outlines are GeoParquet, and the expression matrix is AnnData. Behind these names is one connected history. Supercomputing storage, microscopy image standards, and single-cell analysis developed separately for twenty years, until spatial omics forced them together.

This primer traces that history: why each format had to be invented, and why it later had to give way to the next. Once it reaches SpatialData itself, it focuses on three core ideas:

- **Coordinates handle alignment.** Each layer keeps its own coordinates and carries a transform into a shared coordinate system.
- **IDs link each cell across layers.** The table locates mask pixels or polygons through a "signpost" stored in `uns["spatialdata_attrs"]`.
- **Gene and channel names link molecules.** The table's column names are the gene names of the molecule points and the channel names of the image.

The primer includes 8 interactive demos. Two new sections use **real published data**: 174 cells from a Xenium kidney sample (with real outlines, real IDs, and real counts) and real channel images and segmentation masks from an IMC mouse liver sample. Click any cell and watch it light up in every layer and in the table at the same time.

<div class="not-prose my-10">
  <div class="overflow-hidden rounded-2xl border border-slate-200 shadow-xl dark:border-slate-700">
    <iframe
      src="/interactive/spatialdata-primer-en.html"
      title="SpatialData from Scratch: an interactive primer"
      loading="lazy"
      style="display:block;width:100%;height:min(85vh,900px);min-height:560px;border:0;background:#fcfbf8;"
    ></iframe>
  </div>
  <div class="mt-3 flex items-center justify-between gap-4 text-sm text-slate-500 dark:text-slate-400">
    <span>About 30 minutes · best read full screen</span>
    <a href="/interactive/spatialdata-primer-en.html" target="_blank" rel="noopener" class="font-medium text-indigo-600 hover:text-indigo-500 dark:text-indigo-400">Open full screen ↗</a>
  </div>
</div>

## Contents

1. **Timeline and pioneers**: HDF5, OME, Zarr, AnnData, OME-Zarr, and SpatialData, along with the groups behind them.
2. **HDF5**: a whole file system packed into one file, like a well-organized wardrobe.
3. **AnnData (.h5ad)**: why one cross-aligned table was enough in the single-cell era.
4. **Zarr**: chunked storage that works like parcel lockers, and why it took over modern scientific data.
5. **Microscopy and OME**: how the five-dimensional image model and physical units were settled.
6. **Spatial transcriptomics and spatial proteomics**: why even OME-Zarr was no longer enough.
7. **The core design of SpatialData**: five drawers, coordinates as ground truth, the ID bridge, plus two new sections: a close look at `spatialdata_attrs` and a reference figure with interactive demos built from real samples.
8. **Five core operations and common questions**: loading data into the drawers, cropping by coordinates, aggregating into an expression table, virtual registration, and three checks to run before you hand data over.
