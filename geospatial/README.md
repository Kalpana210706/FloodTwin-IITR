# Geospatial workflows

Reserved for terrain, drainage, raster / vector processing, coordinate transformations, spatial overlays, and GIS utilities.

Every workflow must declare its coordinate reference system, vertical datum where relevant, units, pixel size / scale, no-data handling, resampling method, and source lineage.

## Dataset validation

The validation package provides read-only raster and vector inspection with
structured reports. Install the core Rasterio dependency with
`python -m pip install -r requirements.txt`. Vector support is optional; install
Fiona and Shapely with `python -m pip install -r requirements-vector.txt`.
Shared models, the unified API, and manifest checks do not require those vector
dependencies. Raster validation reads metadata only, without scanning pixels.
Vector validation is available from
`geospatial.validation.vector.validate_vector`; it streams features and reports
layer metadata, attribute schema, and aggregate null, empty, invalid, or
unreadable geometry findings. It does not repair geometries, change CRS, or
write to source datasets.

Fiona and Shapely are imported only when vector validation is called.

Manifest metadata can be checked with
`geospatial.validation.manifest.validate_manifest(mapping)`. Pass it a mapping
loaded from `data/manifests/dataset-template.yml`; YAML parsing is left to the
caller, so this check adds no parser dependency. Missing required provenance
fields (including licence terms) and untouched template values are warnings.
Invalid dates, SHA-256 syntax, and documented list fields are errors. It does
not enforce a target CRS, resolution, licence choice, or other project-specific
dataset value. It does not calculate a checksum or compare manifest claims with
the dataset; use the raster or vector report for file metadata. Manifest input
must already be a mapping loaded by the calling application.

### Unified entry point

Use the package-level `validate_dataset` function when the input type is known:

```python
from geospatial.validation import validate_dataset

raster_report = validate_dataset("data/raw/dem.tif", input_type="raster")
vector_report = validate_dataset(
    "data/raw/rivers.gpkg", input_type="vector", layer="rivers"
)

# This abbreviated mapping demonstrates dispatch; missing fields warn.
manifest_report = validate_dataset(
    {"dataset_id": "dem-2025", "name": "Elevation"},
    input_type="manifest",
)
```

The manifest mapping above is abbreviated, so required-field warnings are
expected. A full manifest should be loaded by the application with its chosen
YAML parser before passing it to the validator; no YAML library is required by
this package.

All three calls return the shared `ValidationReport`. The `layer` argument is
only accepted for vector inputs. The dispatcher imports Rasterio, Fiona, and
Shapely only when the corresponding validator is selected.
