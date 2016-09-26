# Query Language

This query language is a subset of the [Giles query language](https://github.com/gtfierro/giles2/wiki/Query-Language) which is itself a superset of the sMAP query language. The motivation for the subset is removing the "editing" capabilities from the query language; the BOSSWAVE archiver simply *views* data and metadata.

## Metadata Queries

Metadata queries take the form

```
query : SELECT <target> WHERE <where-clause>
target : <taglist>
       | <distinct>
taglist : tag
        | tag , taglist
distinct: DISTINCT tag
```

`tag`s are simply the names of the keys, e.g. "UnitofTime", "UnitofMeasure", "UUID", "Location", etc. Note that here, we no longer maintain the distinction between "Metadata" and "Properties" like was seen in sMAP. 

Removing this distinction makes it easier to reason about how your key-value pairs will be represented by the archiver. For example, if a stream inherits metadata from a URI `a/b/c/!meta/keyname`, that metadata will be made available under the name `keyname` rather than `Metadata/keyname`.

#### Examples

Retrieving the list of all UUIDs:

```
select distinct uuid;
```

Retrieving the rooms and UUIDs of temperature sensors in Soda Hall:

```
select Room, uuid where Building="Soda Hall" and SensorType="Temperature"
```

## Data Queries



## Where Clause