# Mapping JDBC

In order to map data from a JDBC data source our mapping file will look something like this: 
```json
{
  "class": "org.unipop.jdbc.JdbcSourceProvider",
  "driver": "your.jdbc.driver",
  "address": ["connection string"],
  "sqlDialect": "sql dialect",
  "vertices": [],
  "edges": []
}
```

You'll need to specify your JDBC driver class, your connection strings and the sql dialect used  
by your database (you can find a list of supported dialects in [JOOQ](https://www.jooq.org/legal/licensing#databases)).  

#### Mapping Elements from JDBC
Each element we map requires some more information from us about it's whereabouts,
we'll need to provide a table.

So elements will look like:
```json
{
  "table": "table_name"
}
```

A vertex will look like:
```json
{
  "table": "vertex_table",
  "id": "@vertex_id",
  "label": "vertex_label",
  "properties": {}
}
```

In JDBC we have two ways to map edges depending on how your data is structured.

#### Row Edges
Each edge is represented by a row in our table:
```json
{
  "table": "edge_table",
  "id": "@edge_id",
  "label": "edge_label",
  "properties": {},
  "outVertex": {
      "ref": true,
      "id": "@out_vertex_id",
      "label": "@out_vertex_label"
    },
    "inVertex": {
        "ref": true,
        "id": "@in_vertex_id",
        "label": "@in_vertex_label"
      }

}
```

#### Inner Edges
Each edge is represented by a set of columns from our vertex row.
```json
{
  "table":"vertex_table",
  "id": "@_id",
  "label": "my_vertex_label",
  "properties": {},
  "edges": [
    {
      "id": "@edgeId",
      "label": "@edgeLabel",
      "direction": "OUT",
      "properties": {},
      "vertex":{
        "ref": true,
        "id": "@inner_vertex_id",
        "label": "@inner_vertex_label"
      }
    }
  ]
}
```
Because this edge is a child within our vertex we need to specify its direction.
