> concept (70/100)

# General
* Reading of data has nothing to do with STAC but depends on where the items are and how they can be retrieved
* All needed data for retrieving it needs to be in STAC Metadata
* Type of storage (file mount, S3, copernicus API hub, ...)
  * will be implemented on-demand (first for one example, one after another for different storage types / STAC instances / collections
  * Determined by analyzing path to resource (e.g. content of item.assets.B01.href)
* Use common band names where possible when registering data [[https://github.com/stac-extensions/eo/#common-band-names|Common band names]]
  * Implement look-up table for "common not common band names", eg as seen [here](https://earth-search.aws.element84.com/v0/collections/sentinel-s2-l2a/items)

# In which location will be calculated?
## how it is now:
* usually determined by which endpoint is called (`/api/v1/locations/nc_spm_08/processing_async_export`)
* currently, location is determined by openeo-grassgis-driver depending on location of input dataset
  * what, if multiple inputs are used from different locations?
* currently, user is not allowed to create location, only mapser. Admin is allowed
  * TODO: enable user to create locations but with limit configurable

## possible solutions
* ~~not nice: change projection in current location on-the-fly~~
* Analyse input data and decide on this basis, in which location the processing should be done
  * consider projection of assets and filter spatially, so that location is clear before real processing starts
* in prototypical implementation, reduce complexity:
    * user should decide via openeo process `load_collections`
      * it is required to do any processing with openEO
      * Default for CRS for BBOX filter is `4326`
      * It is meant to define BBOX for filter, not data, so it could confuse user more than it helps
      * OpenEO API allows to define it, but can it be also manipulated with web editor?


# Read data by GRASS GIS or actinia?
* Should GRASS GIS be able to read STAC?
  * -> would be nice to have but currently no real requirement
  * for each data type, a different module would be used -> a lot of metadata analysis is needed
  * could be done by GRASS GIS addon (r.in.stac / t.in.stac ?) input would then be a URL to a Feature / FeatureCollection with bands.  [Example](https://earth-search.aws.element84.com/v0/collections/sentinel-s2-l2a/items/S2A_39VWH_20210716_0_L2A)
* Should actinia analyse the data?
  * If done via Importer, data would be cleaned
  * actinia is able to do everything that GRASS GIS can do, including forward to dedicated GRASS GIS import modules -> no disadvantage
  * Advantage of actinia: analysis of input data location can be done before processing
* => Decision for actinia-stac-plugin/actinia-stac-importer-plugin

# Pre-Checks
* only needed extent should be downloaded if possible - should be possible with COG
* pass Bandinformation
* in later stage, choose special GRASS GIS modules for metadata import (e.g. i.sentinel)

# How will the data be imported into GRASS GIS?
* r.in.gdal / r.external / special modules like i.sentinel / viscurl ?
* differentiate between storage (mount, local copy for landsat + Sentinel Copernicus, use GDAL for S3)
* prevent download where possible?
* where is the data stored? How large are the extents?
* do we need to determine by pixel limit?
  * little extent => r.exernal
  * if gdalinfo is able to read => r.external, else r.in.gdal
* => r.in.gdal wins for now. If we have problems in certain use cases later, we can use r.external for them

# when / how a mosaic will be build?
* For prototypical implementation, we focus on single szenes/bands
* actinia downloads everything, location is determined by `load_collection` (used actinia endpoint) and single szenes are registered directly as STRDS

