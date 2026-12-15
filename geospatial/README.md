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

Manifest metadata can be checked with
`geospatial.validation.manifest.validate_manifest(mapping)`. Pass it a mapping
loaded from `data/manifests/dataset-template.yml`; YAML parsing is left to the
caller, so this check adds no parser dependency. Missing required provenance
fields (including licence terms) and untouched template values are warnings.
Invalid dates, SHA-256 syntax, and documented list fields are errors. It does
not enforce a target CRS, resolution, licence choice, or other project-specific
dataset value.

### Unified entry point

Use the package-level `validate_dataset` function when the input type is known:

```python
from geospatial.validation import validate_dataset

raster_report = validate_dataset("data/raw/dem.tif", input_type="raster")
vector_report = validate_dataset(
    "data/raw/rivers.gpkg", input_type="vector", layer="rivers"
)

# Pass a mapping already loaded by the application to avoid a YAML dependency.
manifest_report = validate_dataset(
    {"dataset_id": "dem-2025", "name": "Elevation"},
    input_type="manifest",
)
```

All three calls return the shared `ValidationReport`. The `layer` argument is
only accepted for vector inputs. The dispatcher imports Rasterio, Fiona, and
Shapely only when the corresponding validator is selected.
