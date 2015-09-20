# Java API
Osmapi-java library provides a set of methods to query and modify OSM based information.

There are four key API endpoints available:
- ```SearchAPI``` provides methods for address searching
- ```RoutingAPI``` provides methods for car route calculations
- ```PlacesAPI``` provides methods for location queries (reverse geocoding)
- ```OSMElementAPI``` provides methods for OSM source data manipulation (requires OSM account)

## Endpoint: ```SearchAPI```
```
SearchAPIPlace[] findAddress(SearchAPIQuery query)
```
### Arguments
Argument | Description
------------ | -------------
query | address search query (full or prefix)

### Returns
Object | Description
------------ | -------------
SearchAPIPlace[] | array of matching addresses

## Endpoint: ```RoutingAPI```
```
RoutingAPIPath findPath(RoutingAPIQuery query, Locale locale)
```
### Arguments
Argument | Description
------------ | -------------
query | query containing route calculation departure and arrival locations
locale | locale for manouvers guidance (when requested)

### Returns
Object | Description
------------ | -------------
RoutingAPIPath | calculated route (optionally with manouvers/guidance)

## Endpoint: ```PlacesAPI```
```
FeatureCollection queryPlace(PlacesAPIQuery query)
```
### Arguments
Argument | Description
------------ | -------------
query | query containing position of interesting place (single position or bounding box)

### Returns
Object | Description
------------ | -------------
FeatureCollection | places matching given position, three types of match are supported: "exact" means this is the place for given location, "within" meaning that the result encompasses location and "near" meaning that the result is in the neighbourhood of the location

```
FeatureImage imageForFeature(Feature feature)
```
### Arguments
Argument | Description
------------ | -------------
feature | feture returned from queryPlace method

### Returns
Object | Description
------------ | -------------
FeatureImage | image representation of a given place (300x225px, png image)

## Endpoint: ```OsmElementAPI```
```
OSMNode getNode(long id)
```
### Arguments
Argument | Description
------------ | -------------
id | OSM id of the node to retrieve

### Returns
Object | Description
------------ | -------------
OSMNode | node data from OSM database

```
OSMNode createNode(OSMNode node,String comment, OSMCredentials osmCredentials)
```
### Arguments
Argument | Description
------------ | -------------
node | node data to be stored in OSM database
comment | change commit message
osmCredentials | OSM account data

### Returns
Object | Description
------------ | -------------
OSMNode | created node in OSM database

```
OSMNode updateNode(OSMNode node,String comment, OSMCredentials osmCredentials)
```
### Arguments
Argument | Description
------------ | -------------
node | node data to be modified (full update) in OSM database
comment | change commit message
osmCredentials | OSM account data

### Returns
Object | Description
------------ | -------------
OSMNode | updated node in OSM database

```
OSMWay getWay(long id)
```
### Arguments
Argument | Description
------------ | -------------
id | OSM id of the way to retrieve

### Returns
Object | Description
------------ | -------------
OSMWay | node data from OSM database

```
OSMWay createWay(OSMWay way,String comment, OSMCredentials osmCredentials)
```
### Arguments
Argument | Description
------------ | -------------
way | way data to be stored in OSM database
comment | change commit message
osmCredentials | OSM account data

### Returns
Object | Description
------------ | -------------
OSMWay | created way in OSM database

```
OSMWay updateWay(OSMWay way,String comment, OSMCredentials osmCredentials)
```
### Arguments
Argument | Description
------------ | -------------
way | way data to be modified (full update) in OSM database
comment | change commit message
osmCredentials | OSM account data

### Returns
Object | Description
------------ | -------------
OSMWay | updated way in OSM database

```
OSMRelation getRelation(long id)
```
### Arguments
Argument | Description
------------ | -------------
id | OSM id of the relation to retrieve

### Returns
Object | Description
------------ | -------------
OSMRelation | relation data from OSM database

```
OSMRelation createRelation(OSMRelation relation,String comment, OSMCredentials osmCredentials)
```
### Arguments
Argument | Description
------------ | -------------
relation | relation data to be stored in OSM database
comment | change commit message
osmCredentials | OSM account data

### Returns
Object | Description
------------ | -------------
OSMRelation | created relation in OSM database

```
OSMRelation updateRelation(OSMRelation relation,String comment, OSMCredentials osmCredentials)
```
### Arguments
Argument | Description
------------ | -------------
relation | relation data to be modified (full update) in OSM database
comment | change commit message
osmCredentials | OSM account data

### Returns
Object | Description
------------ | -------------
OSMRelation | updated relation in OSM database