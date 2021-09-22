>concept (0/100)

* Will not be done for prototypical implementation
* Two approaches:
  * use filter and searches provided by external STAC catalogs
  * implement it in actinia, so that all collections can be filtered over multiple STAC instances

* Unsorted thoughts:
  * Filtern over space + time within collection? FeatureCollection? → STAC Instance needs to support this (Server: list filtered items)!
https://github.com/radiantearth/stac-api-spec/tree/master/item-search
  * STAC will support CQL filter soon - wait for it?