# Geospatial workflows

Reserved for terrain, drainage, raster / vector processing, coordinate transformations, spatial overlays, and GIS utilities.

Every workflow must declare its coordinate reference system, vertical datum where relevant, units, pixel size / scale, no-data handling, resampling method, and source lineage.

## Dataset validation

The optional validation package provides read-only raster and vector inspection
with structured reports. Vector validation is available from
`geospatial.validation.vector.validate_vector`; it streams features and reports
layer metadata, attribute schema, and aggregate null, empty, invalid, or
unreadable geometry findings. It does not repair geometries, change CRS, or
write to source datasets.

Install the optional vector dependencies with
`python -m pip install -r requirements-vector.txt`. Fiona and Shapely are
imported only when vector validation is called; the shared report models do not
require them.
