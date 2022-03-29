## ACTINIA STAC PLUGIN
STAC plugin empowers Actinia with the possibility to organize and access STAC collections components. The plugin has two main concepts:

* **Instances**: The concept refers to a virtual space where the user can store multiples STAC Collections.
* **Collections**: it refers to the STAC Collections stored inside an instance. Noteworthy to mention that the collection appropriate an internal ID structured as  _stac.<stac_instance_id>.rastercube.<stac_collection_id>_

### GET Method

#### Instances Endpoint


* _Structure_ : `/api/<version>/stac/instances` or `/api/<version>/stac/instances/<stac_instance_id>`
* _Definition_: Users get to know which instances are set up and theirs content. The specific instance shows the collections stored and list the collection's ID with the respective `href` and `root` of the collection.
* _Retrieval_: 
* **Comments**: the instances are created with the name given.

#### Collections Endpoint

* _Structure_ : `/api/<version>/stac/collecions` or `/api/<version>/stac/collecions/<stac_collection_id>`
* _Definition_: Users can get the list of all collections as well as access the content of specific collection using the right ID structure. When the user access a specific Collection, the JSON of the collection is display as the same as it is established in the root URL.
* _Retrieval_: 
* **Comments**: The ID of the collections is change on the fly and adjusted to Actinia naming structure

***
### POST Method

#### Instances Endpoint


* _Structure_ : `/api/<version>/stac/instances`
* _Body_: `{`
    `"stac_instance_id":"STAC_Others_2"`
`}`
* _Definition_: Users are allowed to add new instances into their storage capacity.
This stage of management allow the user to organize the collections by topics, thematics or any level of organization they wish.
* _Retrieval_: 
* **Comments**: For this method the only parameter required is the `stac_instance_id`, This parameter creates an empty space in the REDIS-DB with such ID, on this instance the different collections will be stored.

#### Collections Endpoint


* _Structure_ : `/api/<version>/stac/collecions`
* _Body_: `{`
    `"stac_instance_id":"STAC_Others_2",`
    `"stac_url": "https://earth-search.aws.element84.com/v0/collections/sentinel-s2-l2a"`
`}`
* _Definition_: Users are allowed to add new Collections into one instance. This stage of management allow the user to add the collections to the instance thought the shown body in the example.
* _Retrieval_: 
* **Comments**: The ID in the STAC Collection (JSON Document) cached is modified and assigned to a new internal structured designed for Actinia (stac.<stac_instance_id>.rastercube.<stac_collection_id>)
***
## STAC IMPORTER



## STAC EXPORTER

## STAC IN OpenEO