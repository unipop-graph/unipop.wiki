In Unipop you map your datastores in what we call a "mapping file".  
The "mapping file" is a simple JSON file that maps your existing data to a graph model,  
it can also be used to map non existing data in some cases (ie. in elasticsearch we can dynamically create indices).  

In order to read the mapping files we have what we call a "source provider" (ie. ElasticSourceProvider).

#### Mapping File
A mapping file looks generally like this:
```json
{
  "class": "sourceProviderClass",
  "vertices":[],
  "edges":[]
}
```
source providers add specific information they require to the mapping file (ie. in elastic we require the cluster address).  
  
#### Mapping Elements  
We mapp elements using what we call "Element Schemas".  
We consider two things to be elements:
1. Vertices
2. Edges  

In order to map an element you'll need whatever the provider requires from an element mostly a resource name  
and some general information that an element needs.  

For vertices it will look generally like this:
```json
{
  "id": "an id",
  "label": "a label",
  "propeties": {}
}
```

For edges it will look generally like this:
```json
{
  "id": "an id",
  "label": "a label",
  "properties": {},
  "outVertex": {},
  "inVertex": {}
}
```
Each vertex in your edge mapping can be mapped in two ways a referenced vertex or not,
reference vertex means that the vertex is referring to a vertex from a different mapping while  
non reference vertex means that all the information we have about the vertex is contained within  
the edge data. You need to specify whether you vertex is referenced or not this is done by the "ref" property.

```json
{
  "id": "an id",
  "label": "a label",
  "properties": {},
  "outVertex": {
    "ref": true,
    "id": "@reference_id",
    "label": "@reference_label"
  },
  "inVertex": {
    "ref": false,
    "id": "@vertex_id",
    "label": "@vertex_label",
    "properties":{}
  }
}
```

#### Mapping Properties
We map properties using what we call "Properties Schemas".  
You can map your properties in many different ways that will fit your data.
The simplest two property schemas we have are:
1. Field Property Schema 
```json
{
  "properties":{
    "someProperty": "@field_name"
  }
}
```
Field property schema provides us with a way to map certain fields of our data and also rename if we want to.
2. Static Property Schema
```json
{
  "properties":{
    "someProperty": "some static value"
  }
}
```
Static property schema  provides us with a way to add some meta data to our elements that does`nt exists in our  
original data (ie. a table name).