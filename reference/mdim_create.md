# Create a new multidimensional raster dataset

`mdim_create()` creates a new, empty dataset in a format that supports
the GDAL Multidimensional Raster Data Model (e.g., netCDF, Zarr, or the
in-memory MEM format), and returns it open for update as an object of
class
[`GDALMultiDimRaster`](https://firelab.github.io/gdalraster/reference/GDALMultiDimRaster-class.md).
Dimensions, arrays, groups and attributes are then added with methods of
that class, and values are written with `$write()` of class
[`GDALMDArray`](https://firelab.github.io/gdalraster/reference/GDALMDArray-class.md).
Wrapper of `GDALCreateMultiDimensional()` in the GDAL API. Requires GDAL
\>= 3.2. **This function is experimental**. Its interface may change in
future releases.

## Usage

``` r
mdim_create(format, dst_filename, root_group_options = NULL, options = NULL)
```

## Arguments

- format:

  Character string giving a format driver short name (e.g., `"netCDF"`,
  `"Zarr"`, `"MEM"`).

- dst_filename:

  Character string giving the filename to create (may be an empty string
  for the MEM format).

- root_group_options:

  Optional character vector of driver-specific `NAME=VALUE` options for
  the creation of the root group.

- options:

  Optional character vector of driver-specific `NAME=VALUE` dataset
  creation options (e.g., `"FORMAT=NC4"` for netCDF).

## Value

An object of class
[`GDALMultiDimRaster`](https://firelab.github.io/gdalraster/reference/GDALMultiDimRaster-class.md),
open for update.

## Details

Data may not be written to the file until the dataset is closed, which
happens when `$close()` has been called on the returned object and on
every array object obtained from it.

Only some of the formats with multidimensional support can be created
(currently netCDF, Zarr, TileDB, VRT and MEM, depending on the GDAL
version and build). A format driver can be checked with
`gdal_get_driver_md(format, "DCAP_CREATE_MULTIDIMENSIONAL")`, which
returns `"YES"` if it supports this. Note that the `rw_flag` column of
[`gdal_formats()`](https://firelab.github.io/gdalraster/reference/gdal_formats.md)
describes the driver as a whole, including its classic raster and vector
support. To convert an existing dataset to another format, or to subset
it, see
[`mdim_translate()`](https://firelab.github.io/gdalraster/reference/mdim_translate.md).

## See also

[GDALMultiDimRaster](https://firelab.github.io/gdalraster/reference/GDALMultiDimRaster-class.md),
[GDALMDArray](https://firelab.github.io/gdalraster/reference/GDALMDArray-class.md),
[`mdim_translate()`](https://firelab.github.io/gdalraster/reference/mdim_translate.md),
[`mdim_read()`](https://firelab.github.io/gdalraster/reference/mdim_read.md)

## Examples

``` r
f <- tempfile(fileext = ".nc")
ds <- mdim_create("netCDF", f)

ds$createDimension("/", "time", "TEMPORAL", "", 2, NULL)
ds$createDimension("/", "lat", "HORIZONTAL_Y", "NORTH", 2, NULL)
ds$createDimension("/", "lon", "HORIZONTAL_X", "EAST", 3, NULL)

# coordinate arrays, named as their dimensions
time <- ds$createMDArray("/time", "/time", "Int32", NULL)
time$write(c(0, 1), NULL, NULL, NULL)
time$setUnit("days since 2020-01-01")
#> [1] TRUE
lat <- ds$createMDArray("/lat", "/lat", "Float64", NULL)
lat$write(c(-42, -43), NULL, NULL, NULL)
lat$setUnit("degrees_north")
#> [1] TRUE
lon <- ds$createMDArray("/lon", "/lon", "Float64", NULL)
lon$write(c(146, 147, 148), NULL, NULL, NULL)
lon$setUnit("degrees_east")
#> [1] TRUE

# a data array, stored as Int16 with a scale and offset
sst <- ds$createMDArray("/sst", c("/time", "/lat", "/lon"), "Int16",
                        c("BLOCKSIZE=1,2,3", "COMPRESS=DEFLATE"))
sst$setNoDataValue(-32768)
#> [1] TRUE
sst$setScale(0.01)
#> [1] TRUE
sst$setOffset(273.15)
#> [1] TRUE
sst$setUnit("K")
#> [1] TRUE
sst$setSpatialRef("EPSG:4326")
#> [1] TRUE
ds$setAttribute("/sst", "long_name", "sea surface temperature", "")
ds$setAttribute("/", "title", "mdim_create() example", "")

# one time step at a time, values in C order (lon varies fastest)
sst$write(c(1510, 1520, NA, 1410, 1420, 1430), c(0, 0, 0), c(1, 2, 3), NULL)
sst$write(c(1515, 1525, NA, 1415, 1425, 1435), c(1, 0, 0), c(1, 2, 3), NULL)

# close the arrays and the dataset to write the file
time$close()
lat$close()
lon$close()
sst$close()
ds$close()

# the first time step, as stored
x <- mdim_read(f, "sst", start = c(0, 0, 0), count = c(1, 2, 3))
matrix(x, nrow = 2, byrow = TRUE)
#>      [,1] [,2] [,3]
#> [1,] 1510 1520   NA
#> [2,] 1410 1420 1430
```
