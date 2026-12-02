# Create a new multidimensional raster dataset

`mdim_create()` creates a new, empty dataset in a format that supports
the GDAL Multidimensional Raster Data Model (e.g., netCDF, Zarr, or the
in-memory MEM format), and returns it open for update as an object of
class
[`GDALMultiDimRaster`](https://firelab.github.io/gdalraster/reference/GDALMultiDimRaster-class.md).
Dimensions, arrays, groups and attributes are then added with methods of
that class. Wrapper of `GDALCreateMultiDimensional()` in the GDAL API.
Requires GDAL \>= 3.2. **This function is experimental**. Its interface
may change in future releases.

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
ds
#> C++ object of class <GDALMultiDimRaster>
#>   • Driver: Network Common Data Format (netCDF)
#>   • Filename: "/tmp/RtmpX2TAHo/file217625a7566a.nc"
#>   • Access: update
#>   • Groups in root: 0
#>   • Arrays in root: 0

ds$createDimension("/", "time", "TEMPORAL", "", 2, NULL)
ds$createDimension("/", "lat", "HORIZONTAL_Y", "NORTH", 2, NULL)
ds$createDimension("/", "lon", "HORIZONTAL_X", "EAST", 3, NULL)

# coordinate arrays, named as their dimensions
time <- ds$createMDArray("/time", "/time", "Int32", NULL)
ds$setAttribute("/time", "units", "days since 2020-01-01", "")
lat <- ds$createMDArray("/lat", "/lat", "Float64", NULL)
ds$setAttribute("/lat", "units", "degrees_north", "")
lon <- ds$createMDArray("/lon", "/lon", "Float64", NULL)
ds$setAttribute("/lon", "units", "degrees_east", "")

# a data array of Int16, one block per time step, compressed
sst <- ds$createMDArray("/sst", c("/time", "/lat", "/lon"), "Int16",
                        c("BLOCKSIZE=1,2,3", "COMPRESS=DEFLATE"))
ds$setAttribute("/sst", "long_name", "sea surface temperature", "")
ds$setAttribute("/sst", "valid_range", c(-200L, 4000L), "Int16")
ds$setAttribute("/", "title", "mdim_create() example", "")
sst
#> C++ object of class <GDALMDArray>
#>   • Name: /sst
#>   • Data type: Int16
#>   • Dimensions: time=2, lat=2, lon=3
#>   • Block size: 1 x 2 x 3

# close the arrays and the dataset to write the file
time$close()
lat$close()
lon$close()
sst$close()
ds$close()

ds <- new(GDALMultiDimRaster, f)
ds$getMDArrayNames("/")
#> [1] "time" "lat"  "lon"  "sst" 
ds$getDimensions("/sst")
#>   name full_name size         type direction indexing_variable
#> 1 time     /time    2     TEMPORAL                       /time
#> 2  lat      /lat    2 HORIZONTAL_Y     NORTH              /lat
#> 3  lon      /lon    3 HORIZONTAL_X      EAST              /lon
ds$getAttributes("/sst")
#> $long_name
#> [1] "sea surface temperature"
#> 
#> $valid_range
#> [1] -200 4000
#> 
ds$close()
```
