> concept (90/100)
* write out geodata result to configurable directory (should already be the case)
* add STAC conform JSON next to it
* (after prototpye?) register in STAC catalog
  * if this can be done simply via an HTTP POST command containing the STAC json, the webhook could be used for this. Then the postbody needs to be adjusted containing the STAC item and not the actinia resource.
  * this could be enabled via free result format from openEO in publish result
  * include "processor version", "input data", ...