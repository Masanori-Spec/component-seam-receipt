# ComponentSeamReceipt

[配布ZIPをダウンロード](./ComponentSeamReceipt-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


**Audit tiled region labels, explain seam connections, and repair an ID mapping with the fewest changed records.**

A batch system labels classified warehouse-grid or thematic raster cells tile by tile. Two records named A may describe unrelated regions; one connected region crossing a seam may instead be called A in one tile and B in another. Merely rebasing the numeric labels does not preserve existing business IDs, and the diagonal rules matter.

ComponentSeamReceipt accepts a small, explicit rectangular grid split into nonoverlapping rectangular tiles. Each tile supplies category values, existing tile-local component labels, and a table of proposed global IDs. The tool checks the local labeling against the declared 4- or 8-neighbor rule, joins same-category contacts across tile seams, reports splits/collisions/missing IDs and fixed-ID contradictions, and proposes the minimum permitted mapping change. It never edits source category or local label pixels. No large production GIS or image import is assumed.

Japanese: README.ja.md. MIT. Python 3.10+ standard library only for ordinary audit and export; no network, account or package install. Optional actual SciPy verification needs installed NumPy/SciPy. Optional actual GDAL polygonization checker needs installed GDAL/OGR Python bindings. Tested on Python 3.12.16/SciPy 1.17.0 and system Python 3.13.5/SciPy 1.15.3 with GDAL 3.10.3.

## Start here

From the complete extracted ZIP:

    python component_seam.py examples/01-orthogonal-seam/contract.json --out my-review
    python component_seam.py my-review/repaired-contract.json
    python component_seam.py examples/10-global-matching/contract.json --native-check --out native-review

The first case contains one four-cell true region across two tiles, both with local label 9 (local labels are namespaced by tile), but different global IDs. A single remap joins the region while retaining one existing ID. The recheck reports already_matches.

The tenth case is a deliberate counterexample to locally greedy ID selection: one region prefers X (3 records) to Y (2), another prefers X (3) to Z (1). Selecting X for the first and Z for the second retains 4 records; the exact shared unique-ID assignment selects Y then X and retains 5. No source category or local labels are altered.

Read the output:

- receipt.json (also stdout): local validity/status, witnesses, seam edges and spanning-forest joins, true region area/category/anchor/bbox, candidate-ID split/collision/missing and lock conflict lists, matching clusters, proposed remap and exact changed/retained record and pixel counts.
- seams.csv: pair of tile/local labels, orthogonal and diagonal contact counts, one actual cross-tile contact witness, and whether the edge belongs to the deterministic joining forest. Present only if local segmentation is valid.
- mapping.csv: every local record, original/repaired ID, canonical numeric region, lock, area and change flag.
- repaired-contract.json: the same input structure except the mapped global IDs. Re-audit it before applying the mapping elsewhere; independently inspect other application references. No source edit is performed.
- region-index.asc: ESRI ASCII grid, one canonical numeric region index per feature cell; background and nodata both use 0 (NoData). region-index.csv maps numeric index to chosen string ID, category, area, anchor and bounding box. Coordinates are **synthetic unit grid coordinates**, no CRS/geotransform from real data is assumed.
- global-id-grid.csv: chosen string ID for each feature cell; blank for nonfeature cells. classes.csv retains -1 vs 0 vs positive categories.
- Mapping/raster artifacts are present only when a feasible repair exists (including already_matches). In blocked or indeterminate results, no repaired contract or region raster is generated.

Use a fresh output directory and keep receipts as local data; tokens appear directly in them. CLI exit codes: 0=already_matches or repairable, 2=blocked_local or blocked_locks, 3=indeterminate (oversized matching cluster), 1=invalid input or operational/native disagreement. Input is read-only.

## Check with actual application engines

    python component_seam.py examples/02-diagonal-seam/contract.json --native-check --out checked
    /usr/bin/python3 gdal_check.py checked --connectivity 8

For other systems, run gdal_check.py with their Python interpreter that has GDAL bindings. --native-check runs actual scipy.ndimage.label per positive category and the specified 4/8 structure on each tile and the assembled grid, then scipy.optimize.linear_sum_assignment independently on the native partition's ID weights. It requires local validity, exact global partition, aggregate and optimal value agreement; lock feasibility and repaired ID bijection are checked. An indeterminate matching cluster is not claimed optimal. No code from SciPy or GDAL is copied into the portable tool.

The separate GDAL checker opens the **actual exported ASCII raster**, polygonizes only the valid cells through its mask and requested 4/8 connectivity, and requires exactly one feature per expected region index plus matching area and axis-aligned bounds in synthetic unit coordinates. The numerical geometry measurements match the exported sidecar, not real surveyed area. Eight-connected diagonal regions can produce corner-touching geometry; geometry validity/simplification/topology for downstream edits is not claimed.

## Input schema 1

See examples/01-orthogonal-seam/contract.json. Required fields only, no duplicates:

- schema: integer 1
- shape: [rows, columns], 1..128 each (maximum 16,384 cells)
- connectivity: 4 (side contacts) or 8 (side/corner contacts), applies both within and across tiles
- tiles: 1..256 nonoverlapping rectangular tiles exactly covering the declared grid. Each has id, top, left, classes, labels and ids.
  - id: unique token (1..32 ASCII letters, digits, underscore or hyphen). top and left are 0-based integer origin.
  - classes: nonempty rectangular integer rows. -1 = nodata, 0 = background, 1..255 = feature category. Only equal positive categories may connect.
  - labels: same dimensions. Every -1/0 cell must have 0 label; every positive cell a positive integer local label (1..2^31-1). Labels may be nonconsecutive and repeated across different tiles, not within disconnected components.
  - ids: exactly one {label, id, locked} record for each positive local label in that tile. id is an existing proposed global token or JSON null (missing); locked is boolean, and true requires a nonnull ID. Candidate IDs may be reused wrongly; that is audited, not rejected structurally.

Limits: at most 1,024 local label records and 2 MiB JSON. Input is a finite grid for audit/reconciliation, not a distributed large-raster processor. No georeferencing, rotation, overlapping halo tiles, resampling, periodic boundaries, 3-D, NaN/float/negative feature values, per-category neighbor rules, string label expressions, or arbitrary raster/GIS/ML models. Import real data via an explicit adapter after verifying these assumptions; do not pass secret or personal information.

## How the receipt works

1. Validate geometry, dimensions, label/category domain and one mapping record for every local component. Reject structural errors. Within each tile, a label must denote one connected component of one category, and equal-category neighboring pixels must not be split into separate local labels. This enforces maximal local components under the declared connectivity. For mixed-category, disconnected label or split contact faults, report counts and up to 32 concrete witnesses, then stop with blocked_local. A seam-only mapping cannot safely fix the upstream pixels. Even if an accidental global detour could connect a split local label, the local contract still fails.
2. Scan each side/corner contact exactly once and keep only same-category feature contacts across distinct tiles. Aggregate by pair of stable (tile ID, local label), count side/diagonal contacts separately, attach one coordinate witness. Union contact-connected local labels. The joining forest contains local-label-count minus region-count edges, sufficient to explain each component; redundant contacts remain in the receipt.
3. Assign deterministic numeric component indices ordered by the first cell in row-major order. Compute shape, category, count, anchor and [top,left,bottom-exclusive,right-exclusive] bounds. These indices are stable for the same grid/connectivity/valid segmentation, not permanent identifiers across grid edits. The global IDs remain separate.
4. For each true region, accumulate counts of local records and pixel areas by candidate ID. Missing IDs must be assigned. A split means multiple distinct nonnull IDs in one true region; a collision means one nonnull ID in distinct true regions. If locked local rows in one region demand distinct IDs, or one locked ID is demanded by multiple true regions, stop with blocked_locks and specific evidence. Otherwise each locked region is forced to its locked ID.
5. After reserving forced IDs, solve maximum-weight one-to-one matching between the remaining true regions and candidate IDs that occur in them. Each unmatched region receives a new deterministic R00001-style token that never collides with an existing candidate ID, even one abandoned by the plan. One distinct ID per true region, same ID for all its local rows.
6. Objective: maximize unchanged local ID records, then maximize unchanged feature pixels (equivalently minimize changed local records, then changed feature pixels). The weight of retaining an ID within a region is count*(total_feature_pixels+1)+pixel_count; no secondary gain can outweigh one record. Independent bipartite connected clusters are solved by the original rectangular Hungarian implementation with dummy columns for fresh IDs. Equal-score solutions use deterministic sorted iteration; no claim of lexicographically minimal ID sequence. If a connected assignment cluster exceeds 128 regions or 128 candidate IDs, return indeterminate and no partial repair. This bound is on a connected ambiguity cluster, not all regions. A missing-value row counts as changed when populated. The algorithm does not model costs for references elsewhere, nor does it rewrite them.

## Included examples

- 01-orthogonal-seam, 02-diagonal-seam: side and corner stitching.
- 03-four-separate: the same proposed ID in disconnected diagonal cells under 4-neighbor rule.
- 04-category-boundary: distinct positive categories must not join.
- 05-nodata-gap: mask/background distinguish disconnected regions.
- 06-pixel-tie-break: equal record retention, prefer retaining more area.
- 07-locked-split / 08-locked-collision: incompatible fixed IDs.
- 10-global-matching: exact assignment beats greedy selection.
- 11-fresh-id-collision: missing row, no collision with reserved ID.
- 12-all-background: zero features, valid empty mapping.
- 16–19: malformed local segmentation, blocked before mapping.
- 21-lock-preempts: locked ID prevents reuse by a different component.
- 22-redundant-seams: forest witness and redundant actual contacts.
- 35-cluster-limit: 145 disconnected regions contend for one old ID, no partial repair.
- 36-max-size: 128×128 with 256 tiles sharing one true region; exact record/pixel retention and seam counts.

## Primary sources and portfolio distinction

- SciPy ndimage.label: https://docs.scipy.org/doc/scipy/reference/generated/scipy.ndimage.label.html (nonzero features, connectivity structure). Separate class masks are necessary; labeling a multivalued array directly would not enforce equal-category regions.
- SciPy generate_binary_structure: https://docs.scipy.org/doc/scipy/reference/generated/scipy.ndimage.generate_binary_structure.html (2D connectivity).
- Dask Image ndmeasure label implementation: https://image.dask.org/en/stable/_modules/dask_image/ndmeasure.html (block labels, adjacency graph, connected components, relabeling). The seam-stitching method itself is established. This tool's workflow is auditing supplied tile-local labels and preexisting external ID assignments, locking IDs and remapping minimally with witnesses, not a faster Dask implementation.
- GDAL polygonize: https://gdal.org/en/stable/programs/gdal_polygonize.html and https://gdal.org/en/stable/api/gdal_alg.html (equal pixel value, validity mask and connectivity).
- SciPy linear_sum_assignment: https://docs.scipy.org/doc/scipy/reference/generated/scipy.optimize.linear_sum_assignment.html (rectangular weighted assignment, independent optimality engine).

Existing portfolio EdgeLedger compares classified grids with shifted origins and overlap area; RasterRangeBerth normalizes integer raster transparency rules; MaskTransitReceipt audits effective GeoTIFF masks; MapParcel packages Tiled map resources. None of these inspected workflows reconciles existing tile component IDs while preserving locked identifiers. No claim of exhaustive market search, patent novelty or legal status.

## Verification and limitations

    python -B tests/oracle.py --pure
    python -B tests/oracle.py
    python -B tests/guards.py

In a separate fresh extraction, move the included examples folder to a different name, then run:

    python -B tests/fixtures.py

This fixture script additionally requires /usr/bin/python3 with GDAL bindings, as tested on the Linux cloud. The main CLI does not require it. The actual GDAL output is checked numerically (record count, area, extent), not raster geolocation/projection or geometric validity. See verification/*.json and VERIFICATION.md. The included tests include independently generated data, direct flood-fill, complete small assignment enumeration, synthetic dense cases and native SciPy/GDAL. Real workloads, production scale, actual business IDs, other platforms, real coordinate systems and customer demand remain unverified. The tool emits a proposed mapping, not an authorization to change external databases or references.
