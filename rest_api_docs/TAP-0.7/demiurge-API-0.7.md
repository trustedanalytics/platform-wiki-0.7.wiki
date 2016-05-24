

## Overview
### Version information
Version: 0.7.0

### License information
License: Apache 2.0
License URL: http://www.apache.org/licenses/LICENSE-2.0.html

## Paths
### GET /clusters
#### Responses
|HTTP Code|Description|Schema|
|----|----|----|
|200|Fetch a list of clusters|Clusters|


### PUT /clusters/{cluster_name}
#### Parameters
|Type|Name|Description|Required|Schema|Default|
|----|----|----|----|----|----|
|PathParameter|cluster_name||true|string||


#### Responses
|HTTP Code|Description|Schema|
|----|----|----|
|202|Create a new cluster|No Content|
|409|Create a new cluster|No Content|


### DELETE /clusters/{cluster_name}
#### Parameters
|Type|Name|Description|Required|Schema|Default|
|----|----|----|----|----|----|
|PathParameter|cluster_name||true|string||


#### Responses
|HTTP Code|Description|Schema|
|----|----|----|
|204|Delete a cluster by name|No Content|


### GET /clusters/{cluster_name}
#### Parameters
|Type|Name|Description|Required|Schema|Default|
|----|----|----|----|----|----|
|PathParameter|cluster_name||true|string||


#### Responses
|HTTP Code|Description|Schema|
|----|----|----|
|200|Fetch a cluster by name|Cluster|
|204|Fetch a cluster by name|No Content|
|404|Fetch a cluster by name|No Content|


## Definitions
### Cluster
|Name|Description|Required|Schema|Default|
|----|----|----|----|----|
|consul_http_api||false|string||
|api_server||false|string||
|cluster_name||false|string||
|password||false|string||
|username||false|string||


### Clusters
