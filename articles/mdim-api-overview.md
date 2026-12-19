# Multidimensional Raster API Overview

## Background

**gdalraster** includes bindings to the GDAL Multidimensional Raster
API, an R implementation of the [GDAL Multidimensional Raster Data
Model](https://gdal.org/en/stable/user/multidim_raster_data_model.html).
The model describes data that do not fit the classic two-dimensional
raster with bands: variables with a time, depth or ensemble axis,
several variables sharing the same axes, and hierarchies of groups. This
is the model of netCDF, HDF5 and Zarr, and of the cloud-native stores
built on them.

The classic raster API (class `GDALRaster`) can open many of these
files, but only as a set of 2D subdatasets with extra dimensions
flattened to bands. The multidimensional API keeps the structure: arrays
are read and written by index along each of their dimensions, and the
metadata that connects arrays to their coordinates is available as such.

Requires GDAL \>= 3.2. Some features need a more recent version, as
noted in each section. The formats available depend on the GDAL build.
[`gdal_formats()`](https://firelab.github.io/gdalraster/reference/gdal_formats.md)
has a column `multidim_raster` for the formats that can be opened this
way:

``` r

library(gdalraster)

fmt <- gdal_formats()
fmt$short_name[fmt$multidim_raster]
#>  [1] "VRT"    "MEM"    "netCDF" "HDF4"   "GRIB"   "BAG"    "S102"   "S104"  
#>  [9] "S111"   "HDF5"   "Zarr"
```

## The data model

A multidimensional dataset is a tree, much like a file system:

- A **group** contains arrays, dimensions, attributes and other groups.
  Every dataset has a root group, `"/"`.
- An **array** (`GDALMDArray`) is a variable: values of one data type,
  indexed along zero or more dimensions. It may have a nodata value,
  scale and offset, a unit, and a spatial reference system.
- A **dimension** has a name and a size, and optionally a type (e.g.,
  `HORIZONTAL_X`, `TEMPORAL`) and a direction. Dimensions are shared:
  several arrays can use the same `time` dimension.
- An **indexing variable** is a 1D array that holds the coordinate
  values of a dimension, e.g., the array `/time` for the dimension
  `/time`.
- An **attribute** is a named value (or small vector of values) attached
  to a group or an array.

Everything is addressed by its full path, such as `"/t2m"` or
`"/ocean/sst"`.

Two classes expose this in **gdalraster**:

- `GDALMultiDimRaster` is an open dataset. It lists and describes
  groups, dimensions and attributes, opens arrays, and creates new
  content.
- `GDALMDArray` is one array. It reads and writes values, and derives
  new arrays (views, masks, and so on).

A small set of functions with the prefix `mdim_` cover common tasks in
one call:
[`mdim_info()`](https://firelab.github.io/gdalraster/reference/mdim_info.md),
[`mdim_read()`](https://firelab.github.io/gdalraster/reference/mdim_read.md),
[`mdim_as_classic()`](https://firelab.github.io/gdalraster/reference/mdim_as_classic.md),
[`mdim_translate()`](https://firelab.github.io/gdalraster/reference/mdim_translate.md),
[`mdim_create()`](https://firelab.github.io/gdalraster/reference/mdim_create.md),
[`mdim_chunk_index()`](https://firelab.github.io/gdalraster/reference/mdim_chunk_index.md)
and
[`mdim_block_refs()`](https://firelab.github.io/gdalraster/reference/mdim_block_refs.md).

## Looking at a dataset

The examples use a small netCDF file included in the package.

``` r

f <- system.file("extdata/mdim_small.nc", package = "gdalraster")

ds <- new(GDALMultiDimRaster, f)
ds
#> C++ object of class <GDALMultiDimRaster>
#> • Driver: Network Common Data Format (netCDF)
#> • Filename: "/home/runner/work/_temp/Library/gdalraster/extdata/mdim_small.nc"
#> • Access: read-only
#> • Groups in root: 1
#> • Arrays in root: 4 (lat, lon, time, t2m)
```

Groups and arrays are listed by the path of their parent group:

``` r

ds$getGroupNames("/")
#> [1] "ocean"
ds$getMDArrayNames("/")
#> [1] "lat"  "lon"  "time" "t2m"
ds$getMDArrayNames("/ocean")
#> [1] "sst"
```

Dimensions of a group are returned as a data frame. The column
`indexing_variable` gives the path of the array with the coordinate
values of each dimension.

``` r

ds$getDimensions("/")
#>   name full_name size         type direction indexing_variable
#> 1  lat      /lat    5 HORIZONTAL_Y     NORTH              /lat
#> 2  lon      /lon    6 HORIZONTAL_X      EAST              /lon
#> 3 time     /time    4     TEMPORAL                       /time
```

Attributes are returned as a named list, with values converted by their
data type:

``` r

str(ds$getAttributes("/"))
#> List of 4
#>  $ Conventions: chr "CF-1.8"
#>  $ resolution : num 0.25
#>  $ title      : chr "gdalraster multidim test dataset"
#>  $ version    : int 1
```

[`mdim_info()`](https://firelab.github.io/gdalraster/reference/mdim_info.md)
gives the complete structure as JSON, the output of the `gdalmdiminfo`
command-line utility. It is long even for a small file, so it is not
shown here. It accepts a filename or an open dataset.

``` r

mdim_info(f)
```

## Reading an array

### In one call

[`mdim_read()`](https://firelab.github.io/gdalraster/reference/mdim_read.md)
reads an array, or part of it, and returns the values with a description
of what they are in the attribute `gis`:

``` r

x <- mdim_read(ds, "/t2m")
str(x)
#>  int [1:120] 1295 1305 NA 1325 1335 1345 1355 1365 1375 1385 ...
#>  - attr(*, "gis")=List of 13
#>   ..$ type     : chr "multidim"
#>   ..$ dim      : num [1:3] 6 5 4
#>   ..$ dim_names: chr [1:3] "lon" "lat" "time"
#>   ..$ coords   :List of 3
#>   .. ..$ lon : num [1:6] 145 145 146 146 146 ...
#>   .. ..$ lat : num [1:5] -41 -41.2 -41.5 -41.8 -42
#>   .. ..$ time: num [1:4] 0 6 12 18
#>   ..$ bbox     : num [1:4] 144.9 -42.1 146.4 -40.9
#>   ..$ srs      : chr ""
#>   ..$ datatype : chr "Int16"
#>   ..$ nodata   : num -32767
#>   ..$ scale    : num 0.01
#>   ..$ offset   : num 0
#>   ..$ unit     : chr "degC"
#>   ..$ dim_units: chr [1:3] "degrees_east" "degrees_north" "hours since 2000-01-01 00:00:00"
#>   ..$ calendar : chr "standard"
```

Two things in this output deserve attention.

First, the values are the *stored* values. This array is of type Int16
with a scale of `0.01`, so that `1295` means `12.95` degrees C. The
nodata value has been converted to `NA`, but scale and offset are left
for the caller to apply, as with `GDALRaster$read()`.

``` r

g <- attr(x, "gis")
head(x * g$scale + g$offset)
#> [1] 12.95 13.05    NA 13.25 13.35 13.45
```

Second, the dimensions are listed in the order `lon`, `lat`, `time`, the
reverse of their order in the file (`time`, `lat`, `lon`). This is
deliberate, and explained in the next section.

### Dimension order

The values of an array are stored and read with the *last* dimension
varying fastest (often called C order, or row-major). For an array with
dimensions `time`, `lat`, `lon`, the values arrive one row of longitudes
at a time, row after row, time step after time step.

An R array is laid out the other way: its *first* dimension varies
fastest. The same vector of values, given the dimensions in reverse
order, is therefore a correct R array with no copying or rearrangement.
That is what
[`mdim_read()`](https://firelab.github.io/gdalraster/reference/mdim_read.md)
does with `as_array = TRUE`, and why `gis$dim` and `gis$dim_names` are
reversed:

``` r

a <- mdim_read(ds, "/t2m", as_array = TRUE)
dim(a)
#> [1] 6 5 4

# the first time step, as [lon, lat]
a[, , 1]
#>      [,1] [,2] [,3] [,4] [,5]
#> [1,] 1295 1355 1415 1475 1535
#> [2,] 1305 1365 1425 1485 1545
#> [3,]   NA 1375 1435 1495 1555
#> [4,] 1325 1385 1445 1505 1565
#> [5,] 1335 1395 1455 1515 1575
#> [6,] 1345 1405 1465 1525 1585
```

To have the dimensions in file order instead, use
[`aperm()`](https://rdrr.io/r/base/aperm.html), which does copy:

``` r

dim(aperm(a))
#> [1] 4 5 6
```

### Hyperslabs

`start` and `count` select part of an array, with one value per
dimension *in file order*. Indexes are 0-based, as in GDAL. `step`
(optional) reads every n-th element. This reads the first time step
only:

``` r

x <- mdim_read(ds, "/t2m", start = c(0, 0, 0), count = c(1, 5, 6),
               as_array = TRUE)
dim(x)
#> [1] 6 5 1
attr(x, "gis")$coords$time
#> [1] 0
```

The coordinate values in `gis$coords` are those of the hyperslab that
was read.

### With an array object

For more than a single read, open the array as an object of class
`GDALMDArray`:

``` r

arr <- ds$openMDArray("/t2m")
arr
#> C++ object of class <GDALMDArray>
#>   • Name: /t2m
#>   • Data type: Int16
#>   • Dimensions: time=4, lat=5, lon=6
#>   • Unit: degC

arr$getDimensions()
#>   name full_name size         type direction indexing_variable
#> 1 time     /time    4     TEMPORAL                       /time
#> 2  lat      /lat    5 HORIZONTAL_Y     NORTH              /lat
#> 3  lon      /lon    6 HORIZONTAL_X      EAST              /lon
arr$getDataType()$numeric_type
#> [1] "Int16"
arr$getNoDataValue()
#> [1] -32767
arr$getScale()
#> [1] 0.01
arr$getUnit()
#> [1] "degC"
str(arr$getAttributes())
#> List of 2
#>  $ long_name  : chr "2 metre temperature"
#>  $ valid_range: int [1:2] -5000 5000
```

`$read()` takes `start`, `count` and `step`, or `NULL` for each to read
everything, and returns a plain vector:

``` r

# all time steps at one location (lat index 2, lon index 3)
arr$read(start = c(0, 2, 3), count = c(4, 1, 1), step = NULL)
#> [1] 1445 1545 1645 1745
```

The coordinate values of a dimension, by its 0-based index:

``` r

arr$getCoordinateValues(1)
#> [1] -41.00 -41.25 -41.50 -41.75 -42.00
```

## Units and time

Units are character strings, and **gdalraster** does not interpret them.
Time coordinates in particular are numbers relative to an origin,
following the [CF conventions](https://cfconventions.org/):

``` r

tm <- attr(a, "gis")$coords$time
tm
#> [1]  0  6 12 18
attr(a, "gis")$dim_units[3]
#> [1] "hours since 2000-01-01 00:00:00"
attr(a, "gis")$calendar
#> [1] "standard"
```

For the standard (Gregorian) calendar these convert exactly in base R:

``` r

as.POSIXct("2000-01-01 00:00:00", tz = "UTC") + tm * 3600
#> [1] "2000-01-01 00:00:00 UTC" "2000-01-01 06:00:00 UTC"
#> [3] "2000-01-01 12:00:00 UTC" "2000-01-01 18:00:00 UTC"
```

Model output often uses other calendars (`noleap`, `360_day`), for which
a package such as **CFtime** is needed.

## Derived arrays

Several methods of `GDALMDArray` return a new array object that is a
different way of looking at the same data. Nothing is read until
`$read()` is called on the result, and the methods can be chained.

`$getUnscaled()` applies scale and offset, and gives `NaN` for nodata:

``` r

unscaled <- arr$getUnscaled()
unscaled$read(c(0, 0, 0), c(1, 1, 6), NULL)
#> [1] 12.95 13.05    NA 13.25 13.35 13.45
```

`$getView()` takes a slicing expression in the style of NumPy. An
integer index drops that dimension:

``` r

# first time step, all latitudes, every second longitude
vw <- arr$getView("[0,:,::2]")
vw$getDimensions()[, c("name", "size")]
#>               name size
#> 1              lat    5
#> 2 subset_lon_0_2_3    3
vw$read(NULL, NULL, NULL)
#>  [1] 1295   NA 1335 1355 1375 1395 1415 1435 1455 1475 1495 1515 1535 1555 1575
```

`$getMask()` is `1` where the array has valid data and `0` elsewhere,
and `$transpose()` reorders dimensions:

``` r

mask <- arr$getMask(NULL)
mask$read(c(0, 0, 0), c(1, 1, 6), NULL)
#> [1] 1 1 0 1 1 1

tr <- arr$transpose(c(2, 1, 0))
tr$getDimensions()$name
#> [1] "lon"  "lat"  "time"
```

Also available are `$getResampled()`, which warps an array to a new grid
or coordinate reference system, and `$getGridded()`, which interpolates
an array whose coordinates are themselves 2D arrays (e.g., a curvilinear
ocean model grid) onto a regular grid. See the documentation of class
`GDALMDArray`.

Array objects hold the dataset open. Close those that are no longer
needed, including derived ones:

``` r

unscaled$close()
vw$close()
mask$close()
tr$close()
```

## Bridge to classic rasters

Two dimensions of an array can be exposed as a classic 2D raster, with
the remaining dimensions as bands. The result is an object of class
`GDALRaster`, so everything in the raster API applies to it: reading by
pixel window,
[`plot_raster()`](https://firelab.github.io/gdalraster/reference/plot_raster.md),
[`warp()`](https://firelab.github.io/gdalraster/reference/warp.md),
writing to GeoTIFF with
[`createCopy()`](https://firelab.github.io/gdalraster/reference/createCopy.md),
and so on.

`$asClassicDataset()` takes the 0-based index of the X dimension and of
the Y dimension:

``` r

r <- arr$asClassicDataset(idx_xdim = 2, idx_ydim = 1, options = NULL)
r
#> C++ object of class <GDALRaster>
#>   • Driver: (driverless dataset)
#>   • DSN: ""
#>   • Dimensions: 6, 5, 4
#>   • CRS: not set
#>   • Pixel resolution: 0.250000, 0.250000
#>   • Bbox: 144.875000, -42.125000, 146.375000, -40.875000

# one band per time step
r$getRasterCount()
#> [1] 4
r$getScale(band = 1)
#> [1] 0.01
```

[`mdim_as_classic()`](https://firelab.github.io/gdalraster/reference/mdim_as_classic.md)
does the same from a filename, and accepts a view expression. This is a
convenient way to get one time step as a single band:

``` r

r1 <- mdim_as_classic(f, "t2m", idx_xdim = 1, idx_ydim = 0,
                      view_expr = "[0,:,:]")
r1$dim()
#> [1] 6 5 1
r1$close()
```

``` r

r$close()
arr$close()
ds$close()
```

## Blocks and chunks

Formats such as netCDF-4, HDF5 and Zarr store an array in blocks
(chunks), each compressed separately. Reading any part of a block means
fetching and decoding all of it. This matters little for a local file,
but it dominates the cost of reading from a remote store: a request that
follows the block layout touches few blocks, and one that cuts across it
may touch thousands.

`$getBlockSize()` reports the block size along each dimension (`0` if
the array is not chunked), and
[`mdim_chunk_index()`](https://firelab.github.io/gdalraster/reference/mdim_chunk_index.md)
computes the set of chunk-aligned reads that cover an array or part of
it, as `start` and `count` values ready for `$read()`. The file used
above is not chunked, so the larger example below returns to this.

## Creating a dataset

[`mdim_create()`](https://firelab.github.io/gdalraster/reference/mdim_create.md)
creates a new dataset and returns it open for update. Dimensions, arrays
and attributes are then added with methods of the dataset. Formats that
can be created this way include netCDF, Zarr and the in-memory MEM
format (see
[`?mdim_create`](https://firelab.github.io/gdalraster/reference/mdim_create.md)).

The example creates a netCDF file with a week of synthetic daily sea
surface temperature, stored as Int16 with a scale and offset, one block
per day.

``` r

nc_file <- tempfile(fileext = ".nc")
ds <- mdim_create("netCDF", nc_file)

nt <- 7
lat_vals <- seq(-40, -45, by = -0.1)
lon_vals <- seq(142, 150, by = 0.1)

ds$createDimension("/", "time", "TEMPORAL", "", nt, NULL)
ds$createDimension("/", "lat", "HORIZONTAL_Y", "NORTH", length(lat_vals), NULL)
ds$createDimension("/", "lon", "HORIZONTAL_X", "EAST", length(lon_vals), NULL)
```

A 1D array with the same path as a dimension becomes its indexing
variable. `$write()` with `NULL` for `start` and `count` writes the
whole array.

``` r

time <- ds$createMDArray("/time", "/time", "Float64", NULL)
time$write(0:6, NULL, NULL, NULL)
time$setUnit("days since 2024-01-01")
#> [1] TRUE

lat <- ds$createMDArray("/lat", "/lat", "Float64", NULL)
lat$write(lat_vals, NULL, NULL, NULL)
lat$setUnit("degrees_north")
#> [1] TRUE

lon <- ds$createMDArray("/lon", "/lon", "Float64", NULL)
lon$write(lon_vals, NULL, NULL, NULL)
lon$setUnit("degrees_east")
#> [1] TRUE
```

The data array is given driver-specific creation options for the block
size and compression. Its properties are set with methods of the array.
Each returns `TRUE` on success, or `FALSE` with an alert if the format
driver could not set the property, so check the result where it matters.
With netCDF, set the nodata value before writing any data.

``` r

blocksize <- paste0("BLOCKSIZE=1,", length(lat_vals), ",", length(lon_vals))
sst <- ds$createMDArray("/sst", c("/time", "/lat", "/lon"), "Int16",
                        c(blocksize, "COMPRESS=DEFLATE"))

stopifnot(sst$setNoDataValue(-32768),
          sst$setScale(0.01),
          sst$setOffset(0),
          sst$setUnit("degC"),
          sst$setSpatialRef("EPSG:4326"))

ds$setAttribute("/sst", "long_name", "sea surface temperature", "")
ds$setAttribute("/", "title", "gdalraster multidim vignette", "")
```

### Writing values

`$write()` is the mirror of `$read()`: `data` is a vector with one value
per element of the hyperslab, the last dimension varying fastest. For
one time step of this array that is a row of longitudes at a time, from
the first latitude to the last. An R matrix `m[lon, lat]` is already in
that layout.

`NA` is written as the nodata value. As with reading, values are written
as given, so apply the scale and offset first.

``` r

# a synthetic field: cooler to the south, a warm tongue drifting west,
# and a block of missing values standing in for land
sst_day <- function(i) {
    m <- outer(lon_vals, lat_vals, function(x, y) {
        16 + 0.6 * (y + 42.5) + 2 * exp(-((x - 148 + 0.3 * i)^2 + (y + 41)^2))
    })
    m[lon_vals > 145 & lon_vals < 148, lat_vals < -41.5 & lat_vals > -43.2] <- NA
    m
}

for (i in seq_len(nt)) {
    stored <- round((sst_day(i) - 0) / 0.01)
    sst$write(stored, start = c(i - 1, 0, 0),
              count = c(1, length(lat_vals), length(lon_vals)), step = NULL)
}
```

Data may not be on disk until the dataset is closed. Close the arrays
first.

``` r

time$close()
lat$close()
lon$close()
sst$close()
ds$close()
```

### Reading it back

``` r

ds <- new(GDALMultiDimRaster, nc_file)
sst <- ds$openMDArray("/sst")
sst
#> C++ object of class <GDALMDArray>
#>   • Name: /sst
#>   • Data type: Int16
#>   • Dimensions: time=7, lat=51, lon=81
#>   • Block size: 1 x 51 x 81
#>   • Unit: degC

sst$getBlockSize()
#> [1]  1 51 81
head(mdim_chunk_index(sst), 3)
#>      chunkoff0 chunkoff1 chunkoff2 off0 off1 off2 size0 size1 size2
#> [1,]         0         0         0    0    0    0     1    51    81
#> [2,]         1         0         0    1    0    0     1    51    81
#> [3,]         2         0         0    2    0    0     1    51    81
```

Each row of the chunk index is one block: here, one day. A loop over its
rows reads the array a block at a time, which keeps memory use bounded
and never decodes a block twice.

``` r

day4 <- sst$getView("[3,:,:]")
r <- day4$asClassicDataset(1, 0, NULL)
pal <- grDevices::colorRampPalette(c("#313695", "#74add1", "#ffffbf",
                                     "#f46d43", "#a50026"))(256)
plot_raster(r, legend = TRUE, col_map_fn = function(x) pal[1 + round(255 * x)],
            main = "Synthetic SST, day 4 (stored values)")
```

![Map of synthetic sea surface temperature for one
day](mdim-api-overview_files/figure-html/unnamed-chunk-32-1.png)

``` r

r$close()
day4$close()
```

A time series at one location is a read along the first dimension:

``` r

unscaled <- sst$getUnscaled()
ts <- unscaled$read(c(0, 10, 55), c(nt, 1, 1), NULL)
unscaled$close()
plot(0:6, ts, type = "b", xlab = "days since 2024-01-01", ylab = "SST (degC)")
```

![Time series of synthetic sea surface temperature at one
point](mdim-api-overview_files/figure-html/unnamed-chunk-33-1.png)

``` r

sst$close()
ds$close()
```

### Other formats

The same code writes Zarr by changing the format name and the creation
options. A Zarr dataset is a directory.

``` r

zarr_file <- file.path(tempdir(), "vignette.zarr")
ds <- mdim_create("Zarr", zarr_file)
ds$createDimension("/", "y", "HORIZONTAL_Y", "NORTH", 2, NULL)
ds$createDimension("/", "x", "HORIZONTAL_X", "EAST", 3, NULL)
v <- ds$createMDArray("/v", c("/y", "/x"), "Float32", "BLOCKSIZE=1,3")
v$write(c(1.5, 2.5, NA, 4.5, 5.5, 6.5), NULL, NULL, NULL)
v$close()
ds$close()

mdim_read(zarr_file, "/v", as_array = TRUE) |> c()
#> [1] 1.5 2.5  NA 4.5 5.5 6.5
```

To convert an existing dataset between formats, or to subset it, use
[`mdim_translate()`](https://firelab.github.io/gdalraster/reference/mdim_translate.md).

## Appending to an array

Writing never extends an array: a hyperslab that reaches beyond the
current size of a dimension is an error. To add data along a dimension,
grow the array with `$resize()` and then write into the new part.
Requires GDAL \>= 3.7.

What can be resized depends on the format:

| Format | Grow                                                      | Shrink |
|:-------|:----------------------------------------------------------|:-------|
| netCDF | only a dimension created as unlimited (`"UNLIMITED=YES"`) | no     |
| Zarr   | any dimension                                             | no     |
| MEM    | any dimension                                             | yes    |

Other formats do not support resizing, and need the full size of each
dimension when it is created.

A netCDF unlimited dimension starts with size `0`, whatever size it was
given, so an array on it has to be resized before the first write:

``` r

log_file <- tempfile(fileext = ".nc")
ds <- mdim_create("netCDF", log_file)
ds$createDimension("/", "time", "TEMPORAL", "", 1, "UNLIMITED=YES")
ds$createDimension("/", "x", "HORIZONTAL_X", "EAST", 3, NULL)
v <- ds$createMDArray("/v", c("/time", "/x"), "Float64", NULL)
v$getDimensions()$size
#> [1] 0 3

# append three records, one at a time
for (i in 1:3) {
    v$resize(c(i, NA))                  # NA keeps the size of a dimension
    v$write(i * 10 + 1:3, start = c(i - 1, 0), count = c(1, 3), step = NULL)
}
v$getDimensions()$size
#> [1] 3 3
v$read(NULL, NULL, NULL)
#> [1] 11 12 13 21 22 23 31 32 33

v$close()
ds$close()
```

The dimension itself is resized, so every array that uses it grows too,
including its indexing variable.

## Notes on usage

- **Indexes are 0-based** wherever they refer to positions along a
  dimension, or to a dimension of an array, as in the GDAL API. Bands of
  a classic dataset are 1-based, as elsewhere in **gdalraster**.
- **Close what you open.** An array object, including one derived from
  another, keeps its dataset open until it is closed or garbage
  collected. A file may fail to re-open for update while such objects
  exist.
- **Stored values.** `$read()`, `$write()` and
  [`mdim_read()`](https://firelab.github.io/gdalraster/reference/mdim_read.md)
  deal in stored values. Use `$getUnscaled()`, or the `scale` and
  `offset` in the `gis` attribute, to convert.
- **Format drivers differ** in what they store and when. For example,
  with netCDF a unit that was just set may only be returned after the
  dataset is re-opened, and dimension types are derived from CF
  attributes rather than stored. Test the round trip for the format you
  write.
- **Remote data.** Any path GDAL can open works here, including
  `/vsicurl/`, `/vsis3/` and similar virtual file systems. See the
  article [GDAL Config Quick
  Reference](https://firelab.github.io/gdalraster/articles/gdal-config-quick-ref.html)
  for the configuration options that matter for network access.

## See also

- Class documentation:
  [`?GDALMultiDimRaster`](https://firelab.github.io/gdalraster/reference/GDALMultiDimRaster-class.md),
  [`?GDALMDArray`](https://firelab.github.io/gdalraster/reference/GDALMDArray-class.md)
- Functions:
  [`?mdim_info`](https://firelab.github.io/gdalraster/reference/mdim_info.md),
  [`?mdim_read`](https://firelab.github.io/gdalraster/reference/mdim_read.md),
  [`?mdim_as_classic`](https://firelab.github.io/gdalraster/reference/mdim_as_classic.md),
  [`?mdim_translate`](https://firelab.github.io/gdalraster/reference/mdim_translate.md),
  [`?mdim_create`](https://firelab.github.io/gdalraster/reference/mdim_create.md),
  [`?mdim_chunk_index`](https://firelab.github.io/gdalraster/reference/mdim_chunk_index.md),
  [`?mdim_block_refs`](https://firelab.github.io/gdalraster/reference/mdim_block_refs.md)
- [GDAL Multidimensional Raster Data
  Model](https://gdal.org/en/stable/user/multidim_raster_data_model.html)
- [Multidimensional raster API
  tutorial](https://gdal.org/en/stable/tutorials/multidimensional_api_tut.html)
  (GDAL, C++ and Python)
