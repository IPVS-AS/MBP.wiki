# Multi-purpose Binding and Provisioning Platform - REST API


<a name="overview"></a>
## Overview
REST API documentation for the Multi-purpose Binding and Provisioning Platform


### Version information
*Version* : 1.0


### Contact information
*Contact* : IPVS  
*Contact Email* : as@ipvs.uni-stuttgart.de


### License information
*License* : Apache License 2.0  
*License URL* : https://github.com/IPVS-AS/MBP/blob/master/LICENSE  
*Terms of service* : Terms of service


### URI scheme
*Host* : 193.196.52.234:8080  
*BasePath* : /MBP


### Tags

* Actuator entities : CRUD for actuator entities
* Adapter entities : CRUD for adapter entities
* Component filter : Retrieval of components that match given criteria
* Component state : Retrieval of component states
* Component types : Management of component types
* Deployment : Deployment management for actuators and sensors
* Device entities : CRUD for device entities
* Device state : Retrieval of device states
* Documentation : Provides documentation for the REST interface in different formats
* Monitoring : Monitoring of devices
* Monitoring adapter entities : CRUD for monitoring adapter entities
* Rule action entities : CRUD for rule action entities
* Rule entities : CRUD for rule entities
* Rule trigger entities : CRUD for rule trigger entities
* Sensor entities : CRUD for sensor entities
* Settings : Retrieval and modification of platform-wide settings
* Units : Provides means for working with physical units
* User entities : User management and CRUD for user entities
* User entity approval : Approval and disapproval of users for entities
* Value logs : Retrieval of recorded value logs
* Value logs statistics : Retrieval of statistics for recorded value logs


<a name="paths"></a>
## Resources

<a name="actuator-entities_resource"></a>
### Actuator Entities
CRUD for actuator entities


<a name="saveactuatorusingpost"></a>
#### Saves a new or modified entity
```
POST /api/actuators
```


##### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Body**|**body**  <br>*required*|body|[Actuator](#actuator)|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Successfully saved|[Resource«object»](#2bb3157edb6820ab3516cd1b16c99b50)|
|**201**|Successfully created|[Resource«object»](#2bb3157edb6820ab3516cd1b16c99b50)|
|**403**|Not authorized to save the entity|No Content|


##### Consumes

* `application/json`


##### Produces

* `\*/*`
* `application/hal+json`


<a name="findallactuatorusingget_1"></a>
#### Retrieves all actuator entities for which the user is authorized and which fit onto a given page
```
GET /api/actuators
```


##### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Query**|**page**  <br>*optional*|page|string|
|**Query**|**size**  <br>*optional*|size|string|
|**Query**|**sort**  <br>*optional*|sort|string|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Success|[Resources«Actuator»](#bb404b3350bd7304ce7f6e13bad2e469)|


##### Produces

* `application/json`
* `application/hal+json`
* `text/uri-list`
* `application/x-spring-data-compact+json`


<a name="findallactuatorusingget"></a>
#### Retrieves all actuator entities for which the user is authorized and which fit onto a given page
```
GET /api/actuators/search/findAll
```


##### Parameters

|Type|Name|Schema|
|---|---|---|
|**Query**|**page**  <br>*optional*|integer (int32)|
|**Query**|**size**  <br>*optional*|integer (int32)|
|**Query**|**sort**  <br>*optional*|string|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Success|[Resource«Page«Actuator»»](#1d560526a4bd43630d3768c2ea7a49f2)|


##### Produces

* `\*/*`
* `application/hal+json`


<a name="findoneactuatorusingget"></a>
#### Retrieves an entity by its ID
```
GET /api/actuators/{id}
```


##### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Path**|**id**  <br>*required*|id|string|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Success|[Resource«Actuator»](#e25c5acb7484ec8b52818fe3d2257555)|
|**403**|Not authorized to access the entity|No Content|
|**404**|Entity not found|No Content|


##### Produces

* `\*/*`
* `application/hal+json`


<a name="saveactuatorusingput"></a>
#### Saves a new or modified entity
```
PUT /api/actuators/{id}
```


##### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Path**|**id**  <br>*required*|id|string|
|**Body**|**body**  <br>*required*|body|[Actuator](#actuator)|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Successfully saved|[Resource«object»](#2bb3157edb6820ab3516cd1b16c99b50)|
|**201**|Successfully created|[Resource«object»](#2bb3157edb6820ab3516cd1b16c99b50)|
|**403**|Not authorized to save the entity|No Content|


##### Consumes

* `application/json`


##### Produces

* `\*/*`
* `application/hal+json`


<a name="deleteactuatorusingdelete"></a>
#### Deletes an actuator entity
```
DELETE /api/actuators/{id}
```


##### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Path**|**id**  <br>*required*|id|string|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|OK|No Content|
|**204**|Success|No Content|
|**403**|Not authorized to delete the actuator entity|No Content|
|**404**|Actuator entity not found|No Content|


##### Produces

* `\*/*`
* `application/hal+json`


<a name="saveactuatorusingpatch"></a>
#### Saves a new or modified entity
```
PATCH /api/actuators/{id}
```


##### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Path**|**id**  <br>*required*|id|string|
|**Body**|**body**  <br>*required*|body|[Actuator](#actuator)|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Successfully saved|[Resource«object»](#2bb3157edb6820ab3516cd1b16c99b50)|
|**201**|Successfully created|[Resource«object»](#2bb3157edb6820ab3516cd1b16c99b50)|
|**403**|Not authorized to save the entity|No Content|


##### Consumes

* `application/json`


##### Produces

* `\*/*`
* `application/hal+json`


<a name="adapter-entities_resource"></a>
### Adapter Entities
CRUD for adapter entities


<a name="saveadapterusingpost"></a>
#### Saves a new or modified entity
```
POST /api/adapters
```


##### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Body**|**body**  <br>*required*|body|[Adapter](#adapter)|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Successfully saved|[Resource«object»](#2bb3157edb6820ab3516cd1b16c99b50)|
|**201**|Successfully created|[Resource«object»](#2bb3157edb6820ab3516cd1b16c99b50)|
|**403**|Not authorized to save the entity|No Content|


##### Consumes

* `application/json`


##### Produces

* `\*/*`
* `application/hal+json`


<a name="findalladapterusingget_1"></a>
#### Retrieves all adapter entities for which the user is authorized and which fit onto a given page
```
GET /api/adapters
```


##### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Query**|**page**  <br>*optional*|page|string|
|**Query**|**size**  <br>*optional*|size|string|
|**Query**|**sort**  <br>*optional*|sort|string|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Success|[Resources«Adapter»](#fb666f66bddaa8172abe0b9d822febb3)|


##### Produces

* `application/json`
* `application/hal+json`
* `text/uri-list`
* `application/x-spring-data-compact+json`


<a name="findalladapterusingget"></a>
#### Retrieves all adapter entities for which the user is authorized and which fit onto a given page
```
GET /api/adapters/search/findAll
```


##### Parameters

|Type|Name|Schema|
|---|---|---|
|**Query**|**page**  <br>*optional*|integer (int32)|
|**Query**|**size**  <br>*optional*|integer (int32)|
|**Query**|**sort**  <br>*optional*|string|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Success|[Resource«Page«Adapter»»](#c70377dbcd372ca29ccb8d0f24fcfbc1)|


##### Produces

* `\*/*`
* `application/hal+json`


<a name="findoneadapterusingget"></a>
#### Retrieves an entity by its ID
```
GET /api/adapters/{id}
```


##### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Path**|**id**  <br>*required*|id|string|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Success|[Resource«Adapter»](#f12ad6afad6b6743414602791e874924)|
|**403**|Not authorized to access the entity|No Content|
|**404**|Entity not found|No Content|


##### Produces

* `\*/*`
* `application/hal+json`


<a name="saveadapterusingput"></a>
#### Saves a new or modified entity
```
PUT /api/adapters/{id}
```


##### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Path**|**id**  <br>*required*|id|string|
|**Body**|**body**  <br>*required*|body|[Adapter](#adapter)|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Successfully saved|[Resource«object»](#2bb3157edb6820ab3516cd1b16c99b50)|
|**201**|Successfully created|[Resource«object»](#2bb3157edb6820ab3516cd1b16c99b50)|
|**403**|Not authorized to save the entity|No Content|


##### Consumes

* `application/json`


##### Produces

* `\*/*`
* `application/hal+json`


<a name="deleteadapterusingdelete"></a>
#### Deletes an adapter entity
```
DELETE /api/adapters/{id}
```


##### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Path**|**id**  <br>*required*|id|string|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|OK|No Content|
|**204**|Success|No Content|
|**403**|Not authorized to delete the adapter entity|No Content|
|**404**|Adapter entity not found|No Content|


##### Produces

* `\*/*`
* `application/hal+json`


<a name="saveadapterusingpatch"></a>
#### Saves a new or modified entity
```
PATCH /api/adapters/{id}
```


##### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Path**|**id**  <br>*required*|id|string|
|**Body**|**body**  <br>*required*|body|[Adapter](#adapter)|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Successfully saved|[Resource«object»](#2bb3157edb6820ab3516cd1b16c99b50)|
|**201**|Successfully created|[Resource«object»](#2bb3157edb6820ab3516cd1b16c99b50)|
|**403**|Not authorized to save the entity|No Content|


##### Consumes

* `application/json`


##### Produces

* `\*/*`
* `application/hal+json`


<a name="component-filter_resource"></a>
### Component Filter
Retrieval of components that match given criteria


<a name="getcomponentsbyadapteridusingget"></a>
#### Retrieves the components which make use of a certain adapter and for which the user is authorized
```
GET /api/components/by-adapter/{id}
```


##### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Path**|**id**  <br>*required*|ID of the adapter|string|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Success|< [ComponentExcerpt](#componentexcerpt) > array|


##### Produces

* `\*/*`
* `application/hal+json`


<a name="getcomponentsbydeviceidusingget"></a>
#### Retrieves the components which make use of a certain device and for which the user is authorized
```
GET /api/components/by-device/{id}
```


##### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Path**|**id**  <br>*required*|ID of the device|string|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Success|< [ComponentExcerpt](#componentexcerpt) > array|


##### Produces

* `\*/*`
* `application/hal+json`


<a name="component-state_resource"></a>
### Component State
Retrieval of component states


<a name="getstatesallactuatorsusingget"></a>
#### Retrieves the component state of all actuators for which the user is authorized
```
GET /api/actuators/state
```


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Success|< string, string > map|


##### Produces

* `\*/*`
* `application/hal+json`


<a name="getactuatorstateusingget"></a>
#### Retrieves the component state for an actuator
```
GET /api/actuators/state/{id}
```


##### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Path**|**id**  <br>*required*|ID of the actuator|string|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Success|[Resource«string»](#9385e6230dc3cc4126e975ea3cfe6712)|
|**403**|Not authorized to access the actuator|No Content|
|**404**|Actuator not found|No Content|


##### Produces

* `\*/*`
* `application/hal+json`


<a name="getstatesallsensorsusingget"></a>
#### Retrieves the component state of all sensors for which the user is authorized
```
GET /api/sensors/state
```


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Success|< string, string > map|


##### Produces

* `\*/*`
* `application/hal+json`


<a name="getsensorstateusingget"></a>
#### Retrieves the component state for a sensor
```
GET /api/sensors/state/{id}
```


##### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Path**|**id**  <br>*required*|ID of the sensor|string|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Success|[Resource«string»](#9385e6230dc3cc4126e975ea3cfe6712)|
|**403**|Not authorized to access the sensor|No Content|
|**404**|Sensor not found|No Content|


##### Produces

* `\*/*`
* `application/hal+json`


<a name="component-types_resource"></a>
### Component Types
Management of component types


<a name="createcomponenttypeusingpost"></a>
#### Creates a new component type
```
POST /api/component-types
```


##### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Body**|**componentType**  <br>*required*|componentType|[ComponentType](#componenttype)|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|OK|object|
|**201**|Success|object|
|**400**|Component type does already exist|No Content|
|**403**|Not authorized to create a new component type|No Content|


##### Consumes

* `application/json`


##### Produces

* `\*/*`
* `application/hal+json`


<a name="getallcomponenttypesusingget"></a>
#### Retrieves all available component types
```
GET /api/component-types
```


##### Parameters

|Type|Name|Schema|
|---|---|---|
|**Query**|**page**  <br>*optional*|integer (int32)|
|**Query**|**size**  <br>*optional*|integer (int32)|
|**Query**|**sort**  <br>*optional*|string|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Success|< [ComponentType](#componenttype) > array|


##### Produces

* `\*/*`
* `application/hal+json`


<a name="getspecificcomponenttypesusingget"></a>
#### Retrieves a page of only specific component types
```
GET /api/component-types/{component}
```


##### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Path**|**component**  <br>*required*|Components to retrieve|string|
|**Query**|**page**  <br>*optional*||integer (int32)|
|**Query**|**size**  <br>*optional*||integer (int32)|
|**Query**|**sort**  <br>*optional*||string|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Success|< [ComponentType](#componenttype) > array|


##### Produces

* `\*/*`
* `application/hal+json`


<a name="deployment_resource"></a>
### Deployment
Deployment management for actuators and sensors


<a name="getallparametertypesusingget"></a>
#### Returns a list of all available parameter types
```
GET /api/adapter/parameter-types
```


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|OK|< enum (Text, Number, Switch) > array|


##### Produces

* `\*/*`
* `application/hal+json`


<a name="deployactuatorusingpost"></a>
#### Deploys an actuator
```
POST /api/deploy/actuator/{id}
```


##### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Path**|**id**  <br>*required*|ID of the actuator|string|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|OK|[ActionResponse](#actionresponse)|
|**201**|Success|[ActionResponse](#actionresponse)|
|**403**|Not authorized to deploy the actuator|No Content|
|**404**|Actuator not found|No Content|
|**500**|Deployment failed due to an unexpected I/O error|No Content|


##### Consumes

* `application/json`


##### Produces

* `\*/*`
* `application/hal+json`


<a name="isrunningactuatorusingget"></a>
#### Checks if an actuator is currently deployed
```
GET /api/deploy/actuator/{id}
```


##### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Path**|**id**  <br>*required*|ID of the actuator|string|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Success|boolean|
|**403**|Not authorized to access the actuator|No Content|
|**404**|Actuator not found|No Content|
|**500**|Check failed due to an unexpected I/O error|No Content|


##### Produces

* `\*/*`
* `application/hal+json`


<a name="undeployactuatorusingdelete"></a>
#### Undeploys an actuator
```
DELETE /api/deploy/actuator/{id}
```


##### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Path**|**id**  <br>*required*|ID of the actuator|string|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Success|[ActionResponse](#actionresponse)|
|**403**|Not authorized to undeploy the actuator|No Content|
|**404**|Actuator not found|No Content|
|**500**|Undeployment failed due to an unexpected I/O error|No Content|


##### Produces

* `\*/*`
* `application/hal+json`


<a name="deploysensorusingpost"></a>
#### Deploys a sensor
```
POST /api/deploy/sensor/{id}
```


##### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Path**|**id**  <br>*required*|ID of the sensor|string|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|OK|[ActionResponse](#actionresponse)|
|**201**|Success|[ActionResponse](#actionresponse)|
|**403**|Not authorized to deploy the sensor|No Content|
|**404**|Sensor not found|No Content|
|**500**|Deployment failed due to an unexpected I/O error|No Content|


##### Consumes

* `application/json`


##### Produces

* `\*/*`
* `application/hal+json`


<a name="isrunningsensorusingget"></a>
#### Checks if a sensor is currently deployed
```
GET /api/deploy/sensor/{id}
```


##### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Path**|**id**  <br>*required*|ID of the sensor|string|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Success|boolean|
|**403**|Not authorized to access the sensor|No Content|
|**404**|Sensor not found|No Content|
|**500**|Check failed due to an unexpected I/O error|No Content|


##### Produces

* `\*/*`
* `application/hal+json`


<a name="undeploysensorusingdelete"></a>
#### Undeploys a sensor
```
DELETE /api/deploy/sensor/{id}
```


##### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Path**|**id**  <br>*required*|ID of the sensor|string|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Success|[ActionResponse](#actionresponse)|
|**403**|Not authorized to undeploy the sensor|No Content|
|**404**|Sensor not found|No Content|
|**500**|Undeployment failed due to an unexpected I/O error|No Content|


##### Produces

* `\*/*`
* `application/hal+json`


<a name="startactuatorusingpost"></a>
#### Starts an actuator with optional deployment parameters
```
POST /api/start/actuator/{id}
```


##### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Path**|**id**  <br>*required*|ID of the actuator|string|
|**Body**|**parameters**  <br>*optional*|List of deployment parameter instances to use|< [ParameterInstance](#parameterinstance) > array|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|OK|[ActionResponse](#actionresponse)|
|**201**|Success|[ActionResponse](#actionresponse)|
|**400**|Invalid deployment parameters provided|No Content|
|**403**|Not authorized to start the actuator|No Content|
|**404**|Actuator not found|No Content|
|**500**|Starting attempt failed due to an unexpected I/O error|No Content|


##### Consumes

* `application/json`


##### Produces

* `\*/*`
* `application/hal+json`


<a name="startsensorusingpost"></a>
#### Starts a sensor with optional deployment parameters
```
POST /api/start/sensor/{id}
```


##### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Path**|**id**  <br>*required*|ID of the sensor|string|
|**Body**|**parameters**  <br>*optional*|List of deployment parameter instances to use|< [ParameterInstance](#parameterinstance) > array|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|OK|[ActionResponse](#actionresponse)|
|**201**|Success|[ActionResponse](#actionresponse)|
|**400**|Invalid deployment parameters provided|No Content|
|**403**|Not authorized to start the sensor|No Content|
|**404**|Sensor not found|No Content|
|**500**|Starting attempt failed due to an unexpected I/O error|No Content|


##### Consumes

* `application/json`


##### Produces

* `\*/*`
* `application/hal+json`


<a name="stopactuatorusingpost"></a>
#### Stops a running actuator
```
POST /api/stop/actuator/{id}
```


##### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Path**|**id**  <br>*required*|ID of the actuator|string|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Success|[ActionResponse](#actionresponse)|
|**403**|Not authorized to stop the actuator|No Content|
|**404**|Actuator not found|No Content|
|**500**|Stopping attempt failed due to an unexpected I/O error|No Content|


##### Consumes

* `application/json`


##### Produces

* `\*/*`
* `application/hal+json`


<a name="stopsensorusingpost"></a>
#### Stops a running sensor
```
POST /api/stop/sensor/{id}
```


##### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Path**|**id**  <br>*required*|ID of the sensor|string|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Success|[ActionResponse](#actionresponse)|
|**403**|Not authorized to stop the sensor|No Content|
|**404**|Sensor not found|No Content|
|**500**|Stopping attempt failed due to an unexpected I/O error|No Content|


##### Consumes

* `application/json`


##### Produces

* `\*/*`
* `application/hal+json`


<a name="serverdatetimeusingget"></a>
#### Returns the current server time
```
GET /api/time
```


##### Description
Format of the returned timestamp: yyyy-MM-dd HH:mm:ss


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Success|string|


##### Produces

* `\*/*`
* `application/hal+json`


<a name="device-entities_resource"></a>
### Device Entities
CRUD for device entities


<a name="savedeviceusingpost"></a>
#### Saves a new or modified entity
```
POST /api/devices
```


##### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Body**|**body**  <br>*required*|body|[Device](#device)|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Successfully saved|[Resource«object»](#2bb3157edb6820ab3516cd1b16c99b50)|
|**201**|Successfully created|[Resource«object»](#2bb3157edb6820ab3516cd1b16c99b50)|
|**403**|Not authorized to save the entity|No Content|


##### Consumes

* `application/json`


##### Produces

* `\*/*`
* `application/hal+json`


<a name="findalldeviceusingget_1"></a>
#### Retrieves all device entities for which the user is authorized and which fit onto a given page
```
GET /api/devices
```


##### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Query**|**page**  <br>*optional*|page|string|
|**Query**|**size**  <br>*optional*|size|string|
|**Query**|**sort**  <br>*optional*|sort|string|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Success|[Resources«Device»](#ec72ca96172690c987ce2b6d7c95d72f)|


##### Produces

* `application/json`
* `application/hal+json`
* `text/uri-list`
* `application/x-spring-data-compact+json`


<a name="findalldeviceusingget"></a>
#### Retrieves all device entities for which the user is authorized and which fit onto a given page
```
GET /api/devices/search/findAll
```


##### Parameters

|Type|Name|Schema|
|---|---|---|
|**Query**|**page**  <br>*optional*|integer (int32)|
|**Query**|**size**  <br>*optional*|integer (int32)|
|**Query**|**sort**  <br>*optional*|string|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Success|[Resource«Page«Device»»](#d56b61c9cda0d1843a3929b04f8ed84f)|


##### Produces

* `\*/*`
* `application/hal+json`


<a name="findonedeviceusingget"></a>
#### Retrieves an entity by its ID
```
GET /api/devices/{id}
```


##### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Path**|**id**  <br>*required*|id|string|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Success|[Resource«Device»](#c65d7032dc0db99db9a183d717dba8c5)|
|**403**|Not authorized to access the entity|No Content|
|**404**|Entity not found|No Content|


##### Produces

* `\*/*`
* `application/hal+json`


<a name="savedeviceusingput"></a>
#### Saves a new or modified entity
```
PUT /api/devices/{id}
```


##### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Path**|**id**  <br>*required*|id|string|
|**Body**|**body**  <br>*required*|body|[Device](#device)|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Successfully saved|[Resource«object»](#2bb3157edb6820ab3516cd1b16c99b50)|
|**201**|Successfully created|[Resource«object»](#2bb3157edb6820ab3516cd1b16c99b50)|
|**403**|Not authorized to save the entity|No Content|


##### Consumes

* `application/json`


##### Produces

* `\*/*`
* `application/hal+json`


<a name="deletedeviceusingdelete"></a>
#### Deletes a device entity
```
DELETE /api/devices/{id}
```


##### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Path**|**id**  <br>*required*|id|string|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|OK|No Content|
|**204**|Success|No Content|
|**403**|Not authorized to delete the device entity|No Content|
|**404**|Device entity not found|No Content|


##### Produces

* `\*/*`
* `application/hal+json`


<a name="savedeviceusingpatch"></a>
#### Saves a new or modified entity
```
PATCH /api/devices/{id}
```


##### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Path**|**id**  <br>*required*|id|string|
|**Body**|**body**  <br>*required*|body|[Device](#device)|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Successfully saved|[Resource«object»](#2bb3157edb6820ab3516cd1b16c99b50)|
|**201**|Successfully created|[Resource«object»](#2bb3157edb6820ab3516cd1b16c99b50)|
|**403**|Not authorized to save the entity|No Content|


##### Consumes

* `application/json`


##### Produces

* `\*/*`
* `application/hal+json`


<a name="device-state_resource"></a>
### Device State
Retrieval of device states


<a name="getstatusalldevicesusingget"></a>
#### Retrieves the availability state of all devices for which the user is authorized
```
GET /api/devices/state
```


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Success|< string, string > map|


##### Produces

* `\*/*`
* `application/hal+json`


<a name="getdevicestatususingget"></a>
#### Retrieves the availability state for a device
```
GET /api/devices/state/{id}
```


##### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Path**|**id**  <br>*required*|ID of the device|string|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Success|[Resource«string»](#9385e6230dc3cc4126e975ea3cfe6712)|
|**403**|Not authorized to access the device|No Content|
|**404**|Device not found|No Content|


##### Produces

* `\*/*`
* `application/hal+json`


<a name="documentation_resource"></a>
### Documentation
Provides documentation for the REST interface in different formats


<a name="getdocumentationurlsusingget"></a>
#### Retrieves meta data and descriptions about the documentation
```
GET /api/docs
```


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Success|[DocumentationMetaData](#documentationmetadata)|
|**403**|Not authorized to access the meta data|No Content|


##### Produces

* `\*/*`
* `application/hal+json`


<a name="exportasciidocusingget"></a>
#### Provides the documentation in AsciiDoc format
```
GET /api/docs/asciidoc
```


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Success|string|
|**403**|Not authorized to access the documentation|No Content|


##### Produces

* `\*/*`
* `text/asciidoc`


<a name="exportmarkdownusingget"></a>
#### Provides the documentation in Markdown format
```
GET /api/docs/markdown
```


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Success|string|
|**403**|Not authorized to access the documentation|No Content|


##### Produces

* `\*/*`
* `text/markdown`


<a name="monitoring_resource"></a>
### Monitoring
Monitoring of devices


<a name="getallmonitoringcomponentsusingget"></a>
#### Retrieves all monitoring components that are available for the current user, each consisting out of a device and a monitoring adapter
```
GET /api/monitoring
```


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Success|< [MonitoringComponentDTO](#monitoringcomponentdto) > array|


##### Produces

* `\*/*`
* `application/hal+json`


<a name="getcompatiblemonitoringadaptersfordeviceusingget"></a>
#### Retrieves all monitoring adapters that are available for a given device and the current user
```
GET /api/monitoring-adapters/by-device/{id}
```


##### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Path**|**id**  <br>*required*|id|string|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Success|< [MonitoringAdapterExcerpt](#monitoringadapterexcerpt) > array|
|**403**|Not authorized to monitor the device|No Content|
|**404**|Device not found or not authorized to access it|No Content|


##### Produces

* `\*/*`
* `application/hal+json`


<a name="getmonitoringstateusingget"></a>
#### Retrieves the monitoring state for a given device and monitoring adapter
```
GET /api/monitoring/state/{deviceId}
```


##### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Path**|**deviceId**  <br>*required*|ID of the device|string|
|**Query**|**adapter**  <br>*required*|ID of the monitoring adapter|string|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Success|[Resource«string»](#9385e6230dc3cc4126e975ea3cfe6712)|
|**403**|Not authorized to monitor the device|No Content|
|**404**|Device or monitoring adapter not found or not authorized to access them|No Content|


##### Produces

* `\*/*`
* `application/hal+json`


<a name="enablemonitoringusingpost"></a>
#### Enables monitoring for a given device and monitoring adapter with optional parameters
```
POST /api/monitoring/{deviceId}
```


##### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Path**|**deviceId**  <br>*required*|ID of the device|string|
|**Query**|**adapter**  <br>*required*|ID of the monitoring adapter|string|
|**Body**|**parameters**  <br>*optional*|List of monitoring parameter instances to use|< [ParameterInstance](#parameterinstance) > array|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|OK|[ActionResponse](#actionresponse)|
|**201**|Success|[ActionResponse](#actionresponse)|
|**400**|Invalid parameters provided|No Content|
|**403**|Not authorized to monitor the device|No Content|
|**404**|Device or monitoring adapter not found or not authorized to access them|No Content|
|**500**|Enabling failed due to an unexpected I/O error|No Content|


##### Consumes

* `application/json`


##### Produces

* `\*/*`
* `application/hal+json`


<a name="ismonitoringactiveusingget"></a>
#### Checks whether monitoring is active for a given device and monitoring adapter
```
GET /api/monitoring/{deviceId}
```


##### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Path**|**deviceId**  <br>*required*|ID of the device|string|
|**Query**|**adapter**  <br>*required*|ID of the monitoring adapter|string|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Success|boolean|
|**403**|Not authorized to monitor the device|No Content|
|**404**|Device or monitoring adapter not found or not authorized to access them|No Content|
|**500**|Check failed due to an unexpected I/O error|No Content|


##### Produces

* `\*/*`
* `application/hal+json`


<a name="disablemonitoringusingdelete"></a>
#### Disables monitoring for a given device and monitoring adapter
```
DELETE /api/monitoring/{deviceId}
```


##### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Path**|**deviceId**  <br>*required*|ID of the device|string|
|**Query**|**adapter**  <br>*required*|ID of the monitoring adapter|string|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Success|[ActionResponse](#actionresponse)|
|**403**|Not authorized to monitor the device|No Content|
|**404**|Device or monitoring adapter not found or not authorized to access them|No Content|
|**500**|Disabling failed due to an unexpected I/O error|No Content|


##### Produces

* `\*/*`
* `application/hal+json`


<a name="monitoring-adapter-entities_resource"></a>
### Monitoring Adapter Entities
CRUD for monitoring adapter entities


<a name="savemonitoringadapterusingpost"></a>
#### Saves a new or modified entity
```
POST /api/monitoring-adapters
```


##### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Body**|**body**  <br>*required*|body|[MonitoringAdapter](#monitoringadapter)|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Successfully saved|[Resource«object»](#2bb3157edb6820ab3516cd1b16c99b50)|
|**201**|Successfully created|[Resource«object»](#2bb3157edb6820ab3516cd1b16c99b50)|
|**403**|Not authorized to save the entity|No Content|


##### Consumes

* `application/json`


##### Produces

* `\*/*`
* `application/hal+json`


<a name="findallmonitoringadapterusingget_1"></a>
#### Retrieves all monitoring adapter entities for which the user is authorized and which fit onto a given page
```
GET /api/monitoring-adapters
```


##### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Query**|**page**  <br>*optional*|page|string|
|**Query**|**size**  <br>*optional*|size|string|
|**Query**|**sort**  <br>*optional*|sort|string|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Success|[Resources«MonitoringAdapter»](#d20665e2e94b19a28bec314a16a34d11)|


##### Produces

* `application/json`
* `application/hal+json`
* `text/uri-list`
* `application/x-spring-data-compact+json`


<a name="findallmonitoringadapterusingget"></a>
#### Retrieves all monitoring adapter entities for which the user is authorized and which fit onto a given page
```
GET /api/monitoring-adapters/search/findAll
```


##### Parameters

|Type|Name|Schema|
|---|---|---|
|**Query**|**page**  <br>*optional*|integer (int32)|
|**Query**|**size**  <br>*optional*|integer (int32)|
|**Query**|**sort**  <br>*optional*|string|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Success|[Resource«Page«MonitoringAdapter»»](#b93e501f4b7f31b00d180d2d6f534533)|


##### Produces

* `\*/*`
* `application/hal+json`


<a name="findonemonitoringadapterusingget"></a>
#### Retrieves an entity by its ID
```
GET /api/monitoring-adapters/{id}
```


##### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Path**|**id**  <br>*required*|id|string|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Success|[Resource«MonitoringAdapter»](#19a264a7f671d85abbbdc82186f5d32c)|
|**403**|Not authorized to access the entity|No Content|
|**404**|Entity not found|No Content|


##### Produces

* `\*/*`
* `application/hal+json`


<a name="savemonitoringadapterusingput"></a>
#### Saves a new or modified entity
```
PUT /api/monitoring-adapters/{id}
```


##### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Path**|**id**  <br>*required*|id|string|
|**Body**|**body**  <br>*required*|body|[MonitoringAdapter](#monitoringadapter)|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Successfully saved|[Resource«object»](#2bb3157edb6820ab3516cd1b16c99b50)|
|**201**|Successfully created|[Resource«object»](#2bb3157edb6820ab3516cd1b16c99b50)|
|**403**|Not authorized to save the entity|No Content|


##### Consumes

* `application/json`


##### Produces

* `\*/*`
* `application/hal+json`


<a name="deletemonitoringadapterusingdelete"></a>
#### Deletes a monitoring adapter entity
```
DELETE /api/monitoring-adapters/{id}
```


##### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Path**|**id**  <br>*required*|id|string|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|OK|No Content|
|**204**|Success|No Content|
|**403**|Not authorized to delete the monitoring adapter entity|No Content|
|**404**|Monitoring adapter entity not found|No Content|


##### Produces

* `\*/*`
* `application/hal+json`


<a name="savemonitoringadapterusingpatch"></a>
#### Saves a new or modified entity
```
PATCH /api/monitoring-adapters/{id}
```


##### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Path**|**id**  <br>*required*|id|string|
|**Body**|**body**  <br>*required*|body|[MonitoringAdapter](#monitoringadapter)|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Successfully saved|[Resource«object»](#2bb3157edb6820ab3516cd1b16c99b50)|
|**201**|Successfully created|[Resource«object»](#2bb3157edb6820ab3516cd1b16c99b50)|
|**403**|Not authorized to save the entity|No Content|


##### Consumes

* `application/json`


##### Produces

* `\*/*`
* `application/hal+json`


<a name="rule-action-entities_resource"></a>
### Rule Action Entities
CRUD for rule action entities


<a name="saveruleactionusingpost"></a>
#### Saves a new or modified entity
```
POST /api/rule-actions
```


##### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Body**|**body**  <br>*required*|body|[RuleAction](#ruleaction)|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Successfully saved|[Resource«object»](#2bb3157edb6820ab3516cd1b16c99b50)|
|**201**|Successfully created|[Resource«object»](#2bb3157edb6820ab3516cd1b16c99b50)|
|**403**|Not authorized to save the entity|No Content|


##### Consumes

* `application/json`


##### Produces

* `\*/*`
* `application/hal+json`


<a name="findallruleactionusingget_1"></a>
#### Retrieves all rule action entities for which the user is authorized and which fit onto a given page
```
GET /api/rule-actions
```


##### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Query**|**page**  <br>*optional*|page|string|
|**Query**|**size**  <br>*optional*|size|string|
|**Query**|**sort**  <br>*optional*|sort|string|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Success|[Resources«RuleAction»](#b6564eca2334b0a59315ec62da360cf0)|


##### Produces

* `application/json`
* `application/hal+json`
* `text/uri-list`
* `application/x-spring-data-compact+json`


<a name="findallruleactionusingget"></a>
#### Retrieves all rule action entities for which the user is authorized and which fit onto a given page
```
GET /api/rule-actions/search/findAll
```


##### Parameters

|Type|Name|Schema|
|---|---|---|
|**Query**|**page**  <br>*optional*|integer (int32)|
|**Query**|**size**  <br>*optional*|integer (int32)|
|**Query**|**sort**  <br>*optional*|string|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Success|[Resource«Page«RuleAction»»](#0074113370257a6fbd6a50ed19ccae6a)|


##### Produces

* `\*/*`
* `application/hal+json`


<a name="findoneruleactionusingget"></a>
#### Retrieves an entity by its ID
```
GET /api/rule-actions/{id}
```


##### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Path**|**id**  <br>*required*|id|string|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Success|[Resource«RuleAction»](#9b70f1573533fce5ae5bf500ac3162e5)|
|**403**|Not authorized to access the entity|No Content|
|**404**|Entity not found|No Content|


##### Produces

* `\*/*`
* `application/hal+json`


<a name="saveruleactionusingput"></a>
#### Saves a new or modified entity
```
PUT /api/rule-actions/{id}
```


##### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Path**|**id**  <br>*required*|id|string|
|**Body**|**body**  <br>*required*|body|[RuleAction](#ruleaction)|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Successfully saved|[Resource«object»](#2bb3157edb6820ab3516cd1b16c99b50)|
|**201**|Successfully created|[Resource«object»](#2bb3157edb6820ab3516cd1b16c99b50)|
|**403**|Not authorized to save the entity|No Content|


##### Consumes

* `application/json`


##### Produces

* `\*/*`
* `application/hal+json`


<a name="deleteruleactionusingdelete"></a>
#### Deletes a rule action entity
```
DELETE /api/rule-actions/{id}
```


##### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Path**|**id**  <br>*required*|id|string|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|OK|No Content|
|**204**|Success|No Content|
|**403**|Not authorized to delete the rule action entity|No Content|
|**404**|Rule action entity not found|No Content|


##### Produces

* `\*/*`
* `application/hal+json`


<a name="saveruleactionusingpatch"></a>
#### Saves a new or modified entity
```
PATCH /api/rule-actions/{id}
```


##### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Path**|**id**  <br>*required*|id|string|
|**Body**|**body**  <br>*required*|body|[RuleAction](#ruleaction)|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Successfully saved|[Resource«object»](#2bb3157edb6820ab3516cd1b16c99b50)|
|**201**|Successfully created|[Resource«object»](#2bb3157edb6820ab3516cd1b16c99b50)|
|**403**|Not authorized to save the entity|No Content|


##### Consumes

* `application/json`


##### Produces

* `\*/*`
* `application/hal+json`


<a name="rule-entities_resource"></a>
### Rule Entities
CRUD for rule entities


<a name="saveruleusingpost"></a>
#### Saves a new or modified entity
```
POST /api/rules
```


##### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Body**|**body**  <br>*required*|body|[Rule](#rule)|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Successfully saved|[Resource«object»](#2bb3157edb6820ab3516cd1b16c99b50)|
|**201**|Successfully created|[Resource«object»](#2bb3157edb6820ab3516cd1b16c99b50)|
|**403**|Not authorized to save the entity|No Content|


##### Consumes

* `application/json`


##### Produces

* `\*/*`
* `application/hal+json`


<a name="findallruleusingget_1"></a>
#### Retrieves all rule entities for which the user is authorized and which fit onto a given page
```
GET /api/rules
```


##### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Query**|**page**  <br>*optional*|page|string|
|**Query**|**size**  <br>*optional*|size|string|
|**Query**|**sort**  <br>*optional*|sort|string|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Success|[Resources«Rule»](#701c7fd2af027dc52addedde177bbb11)|


##### Produces

* `application/json`
* `application/hal+json`
* `text/uri-list`
* `application/x-spring-data-compact+json`


<a name="findallruleusingget"></a>
#### Retrieves all rule entities for which the user is authorized and which fit onto a given page
```
GET /api/rules/search/findAll
```


##### Parameters

|Type|Name|Schema|
|---|---|---|
|**Query**|**page**  <br>*optional*|integer (int32)|
|**Query**|**size**  <br>*optional*|integer (int32)|
|**Query**|**sort**  <br>*optional*|string|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Success|[Resource«Page«Rule»»](#73c33e96a260c0d57d0209f6468e4aa7)|


##### Produces

* `\*/*`
* `application/hal+json`


<a name="findoneruleusingget"></a>
#### Retrieves an entity by its ID
```
GET /api/rules/{id}
```


##### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Path**|**id**  <br>*required*|id|string|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Success|[Resource«Rule»](#174fbf06e2ebe8a76a847b5dce9b0165)|
|**403**|Not authorized to access the entity|No Content|
|**404**|Entity not found|No Content|


##### Produces

* `\*/*`
* `application/hal+json`


<a name="saveruleusingput"></a>
#### Saves a new or modified entity
```
PUT /api/rules/{id}
```


##### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Path**|**id**  <br>*required*|id|string|
|**Body**|**body**  <br>*required*|body|[Rule](#rule)|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Successfully saved|[Resource«object»](#2bb3157edb6820ab3516cd1b16c99b50)|
|**201**|Successfully created|[Resource«object»](#2bb3157edb6820ab3516cd1b16c99b50)|
|**403**|Not authorized to save the entity|No Content|


##### Consumes

* `application/json`


##### Produces

* `\*/*`
* `application/hal+json`


<a name="deleteruleusingdelete"></a>
#### Deletes a rule entity
```
DELETE /api/rules/{id}
```


##### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Path**|**id**  <br>*required*|id|string|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|OK|No Content|
|**204**|Success|No Content|
|**403**|Not authorized to delete the rule entity|No Content|
|**404**|Rule entity not found|No Content|


##### Produces

* `\*/*`
* `application/hal+json`


<a name="saveruleusingpatch"></a>
#### Saves a new or modified entity
```
PATCH /api/rules/{id}
```


##### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Path**|**id**  <br>*required*|id|string|
|**Body**|**body**  <br>*required*|body|[Rule](#rule)|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Successfully saved|[Resource«object»](#2bb3157edb6820ab3516cd1b16c99b50)|
|**201**|Successfully created|[Resource«object»](#2bb3157edb6820ab3516cd1b16c99b50)|
|**403**|Not authorized to save the entity|No Content|


##### Consumes

* `application/json`


##### Produces

* `\*/*`
* `application/hal+json`


<a name="rule-trigger-entities_resource"></a>
### Rule Trigger Entities
CRUD for rule trigger entities


<a name="saveruletriggerusingpost"></a>
#### Saves a new or modified entity
```
POST /api/rule-triggers
```


##### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Body**|**body**  <br>*required*|body|[RuleTrigger](#ruletrigger)|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Successfully saved|[Resource«object»](#2bb3157edb6820ab3516cd1b16c99b50)|
|**201**|Successfully created|[Resource«object»](#2bb3157edb6820ab3516cd1b16c99b50)|
|**403**|Not authorized to save the entity|No Content|


##### Consumes

* `application/json`


##### Produces

* `\*/*`
* `application/hal+json`


<a name="findallruletriggerusingget_1"></a>
#### Retrieves all rule trigger entities for which the user is authorized and which fit onto a given page
```
GET /api/rule-triggers
```


##### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Query**|**page**  <br>*optional*|page|string|
|**Query**|**size**  <br>*optional*|size|string|
|**Query**|**sort**  <br>*optional*|sort|string|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Success|[Resources«RuleTrigger»](#47aedc0f6eb58cb029c47e4164c59bd2)|


##### Produces

* `application/json`
* `application/hal+json`
* `text/uri-list`
* `application/x-spring-data-compact+json`


<a name="findallruletriggerusingget"></a>
#### Retrieves all rule trigger entities for which the user is authorized and which fit onto a given page
```
GET /api/rule-triggers/search/findAll
```


##### Parameters

|Type|Name|Schema|
|---|---|---|
|**Query**|**page**  <br>*optional*|integer (int32)|
|**Query**|**size**  <br>*optional*|integer (int32)|
|**Query**|**sort**  <br>*optional*|string|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Success|[Resource«Page«RuleTrigger»»](#7c76de588fc375dabb52eeceab6a8667)|


##### Produces

* `\*/*`
* `application/hal+json`


<a name="findoneruletriggerusingget"></a>
#### Retrieves an entity by its ID
```
GET /api/rule-triggers/{id}
```


##### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Path**|**id**  <br>*required*|id|string|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Success|[Resource«RuleTrigger»](#967eff9323f941ee1b6f44fbe0137f9d)|
|**403**|Not authorized to access the entity|No Content|
|**404**|Entity not found|No Content|


##### Produces

* `\*/*`
* `application/hal+json`


<a name="saveruletriggerusingput"></a>
#### Saves a new or modified entity
```
PUT /api/rule-triggers/{id}
```


##### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Path**|**id**  <br>*required*|id|string|
|**Body**|**body**  <br>*required*|body|[RuleTrigger](#ruletrigger)|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Successfully saved|[Resource«object»](#2bb3157edb6820ab3516cd1b16c99b50)|
|**201**|Successfully created|[Resource«object»](#2bb3157edb6820ab3516cd1b16c99b50)|
|**403**|Not authorized to save the entity|No Content|


##### Consumes

* `application/json`


##### Produces

* `\*/*`
* `application/hal+json`


<a name="deleteruletriggerusingdelete"></a>
#### Deletes a rule trigger entity
```
DELETE /api/rule-triggers/{id}
```


##### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Path**|**id**  <br>*required*|id|string|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|OK|No Content|
|**204**|Success|No Content|
|**403**|Not authorized to delete the rule trigger entity|No Content|
|**404**|Rule trigger entity not found|No Content|


##### Produces

* `\*/*`
* `application/hal+json`


<a name="saveruletriggerusingpatch"></a>
#### Saves a new or modified entity
```
PATCH /api/rule-triggers/{id}
```


##### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Path**|**id**  <br>*required*|id|string|
|**Body**|**body**  <br>*required*|body|[RuleTrigger](#ruletrigger)|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Successfully saved|[Resource«object»](#2bb3157edb6820ab3516cd1b16c99b50)|
|**201**|Successfully created|[Resource«object»](#2bb3157edb6820ab3516cd1b16c99b50)|
|**403**|Not authorized to save the entity|No Content|


##### Consumes

* `application/json`


##### Produces

* `\*/*`
* `application/hal+json`


<a name="sensor-entities_resource"></a>
### Sensor Entities
CRUD for sensor entities


<a name="savesensorusingpost"></a>
#### Saves a new or modified entity
```
POST /api/sensors
```


##### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Body**|**body**  <br>*required*|body|[Sensor](#sensor)|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Successfully saved|[Resource«object»](#2bb3157edb6820ab3516cd1b16c99b50)|
|**201**|Successfully created|[Resource«object»](#2bb3157edb6820ab3516cd1b16c99b50)|
|**403**|Not authorized to save the entity|No Content|


##### Consumes

* `application/json`


##### Produces

* `\*/*`
* `application/hal+json`


<a name="findallsensorusingget_1"></a>
#### Retrieves all sensor entities for which the user is authorized and which fit onto a given page
```
GET /api/sensors
```


##### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Query**|**page**  <br>*optional*|page|string|
|**Query**|**size**  <br>*optional*|size|string|
|**Query**|**sort**  <br>*optional*|sort|string|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Success|[Resources«Sensor»](#5ab641ac38646e8930d489237ce34d6c)|


##### Produces

* `application/json`
* `application/hal+json`
* `text/uri-list`
* `application/x-spring-data-compact+json`


<a name="findallsensorusingget"></a>
#### Retrieves all sensor entities for which the user is authorized and which fit onto a given page
```
GET /api/sensors/search/findAll
```


##### Parameters

|Type|Name|Schema|
|---|---|---|
|**Query**|**page**  <br>*optional*|integer (int32)|
|**Query**|**size**  <br>*optional*|integer (int32)|
|**Query**|**sort**  <br>*optional*|string|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Success|[Resource«Page«Sensor»»](#9655387536f807428f0cd18a9b494cb7)|


##### Produces

* `\*/*`
* `application/hal+json`


<a name="findonesensorusingget"></a>
#### Retrieves an entity by its ID
```
GET /api/sensors/{id}
```


##### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Path**|**id**  <br>*required*|id|string|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Success|[Resource«Sensor»](#fb16aa160e238a13051eb07daa8854d9)|
|**403**|Not authorized to access the entity|No Content|
|**404**|Entity not found|No Content|


##### Produces

* `\*/*`
* `application/hal+json`


<a name="savesensorusingput"></a>
#### Saves a new or modified entity
```
PUT /api/sensors/{id}
```


##### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Path**|**id**  <br>*required*|id|string|
|**Body**|**body**  <br>*required*|body|[Sensor](#sensor)|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Successfully saved|[Resource«object»](#2bb3157edb6820ab3516cd1b16c99b50)|
|**201**|Successfully created|[Resource«object»](#2bb3157edb6820ab3516cd1b16c99b50)|
|**403**|Not authorized to save the entity|No Content|


##### Consumes

* `application/json`


##### Produces

* `\*/*`
* `application/hal+json`


<a name="deletesensorusingdelete"></a>
#### Deletes a sensor entity
```
DELETE /api/sensors/{id}
```


##### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Path**|**id**  <br>*required*|id|string|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|OK|No Content|
|**204**|Success|No Content|
|**403**|Not authorized to delete the sensor entity|No Content|
|**404**|Sensor entity not found|No Content|


##### Produces

* `\*/*`
* `application/hal+json`


<a name="savesensorusingpatch"></a>
#### Saves a new or modified entity
```
PATCH /api/sensors/{id}
```


##### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Path**|**id**  <br>*required*|id|string|
|**Body**|**body**  <br>*required*|body|[Sensor](#sensor)|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Successfully saved|[Resource«object»](#2bb3157edb6820ab3516cd1b16c99b50)|
|**201**|Successfully created|[Resource«object»](#2bb3157edb6820ab3516cd1b16c99b50)|
|**403**|Not authorized to save the entity|No Content|


##### Consumes

* `application/json`


##### Produces

* `\*/*`
* `application/hal+json`


<a name="settings_resource"></a>
### Settings
Retrieval and modification of platform-wide settings


<a name="savesettingsusingpost"></a>
#### Modifies the current settings of the platform
```
POST /api/settings
```


##### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Body**|**settings**  <br>*required*|settings|[Settings](#settings)|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Success|[ResponseEntity](#responseentity)|
|**403**|Not authorized to modify the settings|No Content|


##### Consumes

* `application/json`


##### Produces

* `\*/*`
* `application/hal+json`


<a name="getsettingsusingget"></a>
#### Retrieves the current settings of the platform
```
GET /api/settings
```


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Success|[Settings](#settings)|
|**403**|Not authorized to access the settings|No Content|


##### Produces

* `\*/*`
* `application/hal+json`


<a name="units_resource"></a>
### Units
Provides means for working with physical units


<a name="getsupportedquantitiesusingget"></a>
#### Returns a list of supported quantities and the associated units
```
GET /api/units
```


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Success|< [PredefinedQuantity](#predefinedquantity) > array|


##### Produces

* `\*/*`
* `application/hal+json`


<a name="checkunitsforcompatibilityusingget"></a>
#### Checks if two given units are compatible to each other
```
GET /api/units/check
```


##### Description
If both units are compatible, conversion between these is possible.


##### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Query**|**first**  <br>*required*|Specifies the first unit to compare|string|
|**Query**|**second**  <br>*required*|Specifies the second unit to compare|string|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Success|boolean|
|**400**|The provided units could not be parsed|No Content|


##### Produces

* `\*/*`
* `application/hal+json`


<a name="getsupportedcompatiblequantitiesusingget"></a>
#### Returns all predefined units that are compatible with a given unit
```
GET /api/units/compatible
```


##### Description
The returned compatible units are wrapped into objects of the quantities to which they belong.


##### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Query**|**compatible**  <br>*required*|Specifies the unit to search compatible units for|string|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Success|< [PredefinedQuantity](#predefinedquantity) > array|
|**400**|Provided unit could not be parsed|No Content|


##### Produces

* `\*/*`
* `application/hal+json`


<a name="user-entities_resource"></a>
### User Entities
User management and CRUD for user entities


<a name="authenticateusingpost"></a>
#### Authenticates a user
```
POST /api/authenticate
```


##### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Body**|**authData**  <br>*required*|Authentication data|[UserAuthData](#userauthdata)|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Success|[User](#user)|
|**400**|User not found or password incorrect|No Content|


##### Consumes

* `application/json`


##### Produces

* `\*/*`
* `application/hal+json`


<a name="createuserusingpost"></a>
#### Creates a new user entity
```
POST /api/users
```


##### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Body**|**user**  <br>*required*|The user to create|[User](#user)|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Success|object|
|**400**|Username is already in use|No Content|


##### Consumes

* `application/json`


##### Produces

* `\*/*`
* `application/hal+json`


<a name="getallusersusingget"></a>
#### Returns all existing user entities
```
GET /api/users
```


##### Description
Requires admin privileges.


##### Parameters

|Type|Name|Schema|
|---|---|---|
|**Query**|**page**  <br>*optional*|integer (int32)|
|**Query**|**size**  <br>*optional*|integer (int32)|
|**Query**|**sort**  <br>*optional*|string|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Success|< [User](#user) > array|


##### Produces

* `\*/*`
* `application/hal+json`


<a name="updateuserusingput"></a>
#### Updates an existing user entity
```
PUT /api/users
```


##### Description
Requires admin privileges.


##### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Body**|**user**  <br>*required*|The user to update|[User](#user)|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Success|[User](#user)|
|**400**|Username is already in use|No Content|
|**500**|User could not be updated|No Content|


##### Consumes

* `application/json`


##### Produces

* `\*/*`
* `application/hal+json`


<a name="searchuserscontainingusingget"></a>
#### Searches and returns all users whose username contain a given query string 
```
GET /api/users/contain
```


##### Description
Returns an empty list in case the query string is too short


##### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Query**|**query**  <br>*required*|Query string for searching users|string|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Query result|< [UserExcerpt](#userexcerpt) > array|


##### Produces

* `\*/*`
* `application/json`


<a name="getuserusingget"></a>
#### Returns an user entity by its username
```
GET /api/users/{username}
```


##### Description
Requires admin privileges.


##### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Path**|**username**  <br>*required*|Username of the user|string|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Success|[User](#user)|
|**404**|User not found|No Content|


##### Produces

* `\*/*`
* `application/hal+json`


<a name="deleteuserusingdelete"></a>
#### Deletes an user entity by its username
```
DELETE /api/users/{username}
```


##### Description
Requires admin privileges.


##### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Path**|**username**  <br>*required*|Username of the user to delete|string|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Success or user not found|No Content|


##### Produces

* `\*/*`
* `application/hal+json`


<a name="user-entity-approval_resource"></a>
### User Entity Approval
Approval and disapproval of users for entities


<a name="approveforactuatorusingpost"></a>
#### Approves an user for an actuator entity
```
POST /api/actuators/{actuatorId}/approve
```


##### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Path**|**actuatorId**  <br>*required*|ID of the actuator to approve an user for|string|
|**Body**|**username**  <br>*required*|Name of the user to approve|string|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Success|No Content|
|**400**|User is already approved for this actuator|No Content|
|**403**|Not authorized to approve an user for this actuator|No Content|
|**404**|Actuator or user not found|No Content|


##### Consumes

* `application/json`


##### Produces

* `\*/*`
* `application/hal+json`


<a name="disapproveforactuatorusingpost"></a>
#### Disapproves an user for an actuator entity
```
POST /api/actuators/{actuatorId}/disapprove
```


##### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Path**|**actuatorId**  <br>*required*|ID of the actuator to disapprove an user for|string|
|**Body**|**username**  <br>*required*|Name of the user to disapprove|string|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Success|No Content|
|**400**|User cannot be disapproved for this actuator|No Content|
|**403**|Not authorized to disapprove an user for this actuator|No Content|
|**404**|Actuator or user not found|No Content|


##### Consumes

* `application/json`


##### Produces

* `\*/*`
* `application/hal+json`


<a name="approveforadapterusingpost"></a>
#### Approves an user for an adapter entity
```
POST /api/adapters/{adapterId}/approve
```


##### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Path**|**adapterId**  <br>*required*|ID of the adapter to approve an user for|string|
|**Body**|**username**  <br>*required*|Name of the user to approve|string|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Success|No Content|
|**400**|User is already approved for this adapter|No Content|
|**403**|Not authorized to approve an user for this adapter|No Content|
|**404**|Adapter or user not found|No Content|


##### Consumes

* `application/json`


##### Produces

* `\*/*`
* `application/hal+json`


<a name="disapproveforadapterusingpost"></a>
#### Disapproves an user for an adapter entity
```
POST /api/adapters/{adapterId}/disapprove
```


##### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Path**|**adapterId**  <br>*required*|ID of the adapter to disapprove an user for|string|
|**Body**|**username**  <br>*required*|Name of the user to disapprove|string|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Success|No Content|
|**400**|User cannot be disapproved for this adapter|No Content|
|**403**|Not authorized to disapprove an user for this adapter|No Content|
|**404**|Adapter or user not found|No Content|


##### Consumes

* `application/json`


##### Produces

* `\*/*`
* `application/hal+json`


<a name="approvefordeviceusingpost"></a>
#### Approves an user for a device entity
```
POST /api/devices/{deviceId}/approve
```


##### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Path**|**deviceId**  <br>*required*|ID of the device to approve an user for|string|
|**Body**|**username**  <br>*required*|Name of the user to approve|string|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Success|No Content|
|**400**|User is already approved for this device|No Content|
|**403**|Not authorized to approve an user for this device|No Content|
|**404**|Device or user not found|No Content|


##### Consumes

* `application/json`


##### Produces

* `\*/*`
* `application/hal+json`


<a name="disapprovefordeviceusingpost"></a>
#### Disapproves an user for a device entity
```
POST /api/devices/{deviceId}/disapprove
```


##### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Path**|**deviceId**  <br>*required*|ID of the device to disapprove an user for|string|
|**Body**|**username**  <br>*required*|Name of the user to disapprove|string|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Success|No Content|
|**400**|User cannot be disapproved for this device|No Content|
|**403**|Not authorized to disapprove an user for this device|No Content|
|**404**|Device or user not found|No Content|


##### Consumes

* `application/json`


##### Produces

* `\*/*`
* `application/hal+json`


<a name="approveformonitoringadapterusingpost"></a>
#### Approves an user for a monitoring adapter entity
```
POST /api/monitoring-adapters/{adapterId}/approve
```


##### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Path**|**adapterId**  <br>*required*|ID of the monitoring adapter to approve an user for|string|
|**Body**|**username**  <br>*required*|Name of the user to approve|string|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Success|No Content|
|**400**|User is already approved for this monitoring adapter|No Content|
|**403**|Not authorized to approve an user for this monitoring adapter|No Content|
|**404**|Monitoring adapter or user not found|No Content|


##### Consumes

* `application/json`


##### Produces

* `\*/*`
* `application/hal+json`


<a name="disapproveformonitoringadapterusingpost"></a>
#### Disapproves an user for a monitoring adapter entity
```
POST /api/monitoring-adapters/{adapterId}/disapprove
```


##### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Path**|**adapterId**  <br>*required*|ID of the monitoring adapter to disapprove an user for|string|
|**Body**|**username**  <br>*required*|Name of the user to disapprove|string|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Success|No Content|
|**400**|User cannot be disapproved for this monitoring adapter|No Content|
|**403**|Not authorized to disapprove an user for this monitoring adapter|No Content|
|**404**|Monitoring adapter or user not found|No Content|


##### Consumes

* `application/json`


##### Produces

* `\*/*`
* `application/hal+json`


<a name="approveforruleactionusingpost"></a>
#### Approves an user for a rule action entity
```
POST /api/rule-actions/{actionId}/approve
```


##### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Path**|**actionId**  <br>*required*|ID of the rule action to approve an user for|string|
|**Body**|**username**  <br>*required*|Name of the user to approve|string|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Success|No Content|
|**400**|User is already approved for this rule action|No Content|
|**403**|Not authorized to approve an user for this rule action|No Content|
|**404**|Rule action or user not found|No Content|


##### Consumes

* `application/json`


##### Produces

* `\*/*`
* `application/hal+json`


<a name="disapproveforruleactionusingpost"></a>
#### Disapproves an user for a rule action entity
```
POST /api/rule-actions/{actionId}/disapprove
```


##### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Path**|**actionId**  <br>*required*|ID of the rule action to disapprove an user for|string|
|**Body**|**username**  <br>*required*|Name of the user to disapprove|string|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Success|No Content|
|**400**|User cannot be disapproved for this rule action|No Content|
|**403**|Not authorized to disapprove an user for this rule action|No Content|
|**404**|Rule action or user not found|No Content|


##### Consumes

* `application/json`


##### Produces

* `\*/*`
* `application/hal+json`


<a name="approveforruletriggerusingpost"></a>
#### Approves an user for a rule trigger entity
```
POST /api/rule-triggers/{triggerId}/approve
```


##### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Path**|**triggerId**  <br>*required*|ID of the rule trigger to approve an user for|string|
|**Body**|**username**  <br>*required*|Name of the user to approve|string|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Success|No Content|
|**400**|User is already approved for this rule trigger|No Content|
|**403**|Not authorized to approve an user for this rule trigger|No Content|
|**404**|Rule trigger or user not found|No Content|


##### Consumes

* `application/json`


##### Produces

* `\*/*`
* `application/hal+json`


<a name="disapproveforruletriggerusingpost"></a>
#### Disapproves an user for a rule trigger entity
```
POST /api/rule-triggers/{triggerId}/disapprove
```


##### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Path**|**triggerId**  <br>*required*|ID of the rule trigger to disapprove an user for|string|
|**Body**|**username**  <br>*required*|Name of the user to disapprove|string|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Success|No Content|
|**400**|User cannot be disapproved for this rule trigger|No Content|
|**403**|Not authorized to disapprove an user for this rule trigger|No Content|
|**404**|Rule trigger or user not found|No Content|


##### Consumes

* `application/json`


##### Produces

* `\*/*`
* `application/hal+json`


<a name="approveforruleusingpost"></a>
#### Approves an user for a rule entity
```
POST /api/rules/{ruleId}/approve
```


##### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Path**|**ruleId**  <br>*required*|ID of the rule to approve an user for|string|
|**Body**|**username**  <br>*required*|Name of the user to approve|string|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Success|No Content|
|**400**|User is already approved for this rule|No Content|
|**403**|Not authorized to approve an user for this rule|No Content|
|**404**|Rule or user not found|No Content|


##### Consumes

* `application/json`


##### Produces

* `\*/*`
* `application/hal+json`


<a name="disapproveforruleusingpost"></a>
#### Disapproves an user for a rule entity
```
POST /api/rules/{ruleId}/disapprove
```


##### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Path**|**ruleId**  <br>*required*|ID of the rule to disapprove an user for|string|
|**Body**|**username**  <br>*required*|Name of the user to disapprove|string|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Success|No Content|
|**400**|User cannot be disapproved for this rule|No Content|
|**403**|Not authorized to disapprove an user for this rule|No Content|
|**404**|Rule or user not found|No Content|


##### Consumes

* `application/json`


##### Produces

* `\*/*`
* `application/hal+json`


<a name="approveforsensorusingpost"></a>
#### Approves an user for a sensor entity
```
POST /api/sensors/{sensorId}/approve
```


##### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Path**|**sensorId**  <br>*required*|ID of the sensor to approve an user for|string|
|**Body**|**username**  <br>*required*|Name of the user to approve|string|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Success|No Content|
|**400**|User is already approved for this sensor|No Content|
|**403**|Not authorized to approve an user for this sensor|No Content|
|**404**|Sensor or user not found|No Content|


##### Consumes

* `application/json`


##### Produces

* `\*/*`
* `application/hal+json`


<a name="disapproveforsensorusingpost"></a>
#### Disapproves an user for a sensor entity
```
POST /api/sensors/{sensorId}/disapprove
```


##### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Path**|**sensorId**  <br>*required*|ID of the sensor to disapprove an user for|string|
|**Body**|**username**  <br>*required*|Name of the user to disapprove|string|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Success|No Content|
|**400**|User cannot be disapproved for this sensor|No Content|
|**403**|Not authorized to disapprove an user for this sensor|No Content|
|**404**|Sensor or user not found|No Content|


##### Consumes

* `application/json`


##### Produces

* `\*/*`
* `application/hal+json`


<a name="value-logs_resource"></a>
### Value Logs
Retrieval of recorded value logs


<a name="getactuatorvaluelogsusingget"></a>
#### Retrieves a list of recorded actuator value logs in a certain unit which fit onto a given page
```
GET /api/actuators/{id}/valueLogs
```


##### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Path**|**id**  <br>*required*|ID of the actuator to retrieve value logs for|string|
|**Query**|**page**  <br>*optional*||integer (int32)|
|**Query**|**size**  <br>*optional*||integer (int32)|
|**Query**|**sort**  <br>*optional*||string|
|**Query**|**unit**  <br>*optional*|The desired unit of the actuator values|string|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Success|[Page«ValueLog»](#762ae0bb3e735548b834b29a767b63f0)|
|**403**|Not authorized to access value logs of this actuator|No Content|
|**404**|Actuator not found or not authorized to access the actuator|No Content|


##### Produces

* `\*/*`
* `application/hal+json`


<a name="getmonitoringvaluelogsusingget"></a>
#### Retrieves a list of recorded monitoring value logs in a certain unit which fit onto a given page
```
GET /api/monitoring/{deviceId}/valueLogs
```


##### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Path**|**deviceId**  <br>*required*|ID of the device to retrieve value logs for|string|
|**Query**|**adapter**  <br>*required*|ID of the monitoring adapter to retrieve value logs for|string|
|**Query**|**page**  <br>*optional*||integer (int32)|
|**Query**|**size**  <br>*optional*||integer (int32)|
|**Query**|**sort**  <br>*optional*||string|
|**Query**|**unit**  <br>*optional*|The desired unit of the monitoring value logs|string|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Success|[Page«ValueLog»](#762ae0bb3e735548b834b29a767b63f0)|
|**403**|Not authorized to access value logs of this monitoring|No Content|
|**404**|Device or monitoring adapter not found or not authorized to access them|No Content|


##### Produces

* `\*/*`
* `application/hal+json`


<a name="getsensorvaluelogsusingget"></a>
#### Retrieves a list of recorded sensor value log in a certain unit which fit onto a given page
```
GET /api/sensors/{id}/valueLogs
```


##### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Path**|**id**  <br>*required*|ID of the sensor to retrieve value logs for|string|
|**Query**|**page**  <br>*optional*||integer (int32)|
|**Query**|**size**  <br>*optional*||integer (int32)|
|**Query**|**sort**  <br>*optional*||string|
|**Query**|**unit**  <br>*optional*|The desired unit of the sensor values|string|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Success|[Page«ValueLog»](#762ae0bb3e735548b834b29a767b63f0)|
|**403**|Not authorized to access value logs of this sensor|No Content|
|**404**|Sensor not found or not authorized to access the sensor|No Content|


##### Produces

* `\*/*`
* `application/hal+json`


<a name="value-logs-statistics_resource"></a>
### Value Logs Statistics
Retrieval of statistics for recorded value logs


<a name="getactuatorvaluelogstatsusingget"></a>
#### Retrieves a list of statistics for recorded actuator value logs in a certain unit
```
GET /api/actuators/{id}/stats
```


##### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Path**|**id**  <br>*required*|ID of the actuator to retrieve value log statistics for|string|
|**Query**|**unit**  <br>*optional*|unit|string|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Success|[ValueLogStats](#valuelogstats)|
|**403**|Not authorized to access statistics for value logs of this actuator|No Content|
|**404**|Actuator not found or not authorized to access the actuator|No Content|


##### Produces

* `\*/*`
* `application/hal+json`


<a name="getmonitoringvaluelogstatsusingget"></a>
#### Retrieves a list of statistics for recorded monitoring value logs in a certain unit
```
GET /api/monitoring/{deviceId}/stats
```


##### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Path**|**deviceId**  <br>*required*|ID of the device to retrieve value log statistics for|string|
|**Query**|**adapter**  <br>*required*|ID of the monitoring adapter to retrieve value log statistics for|string|
|**Query**|**unit**  <br>*optional*|The desired unit of the monitoring value log statistics|string|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Success|[ValueLogStats](#valuelogstats)|
|**403**|Not authorized to access statistics for value logs of this monitoring|No Content|
|**404**|Device or monitoring adapter not found or not authorized to access them|No Content|


##### Produces

* `\*/*`
* `application/hal+json`


<a name="getsensorvaluelogstatsusingget"></a>
#### Retrieves a list of statistics for recorded sensor value logs in a certain unit
```
GET /api/sensors/{id}/stats
```


##### Parameters

|Type|Name|Description|Schema|
|---|---|---|---|
|**Path**|**id**  <br>*required*|ID of the sensor to retrieve value log statistics for|string|
|**Query**|**unit**  <br>*optional*|unit|string|


##### Responses

|HTTP Code|Description|Schema|
|---|---|---|
|**200**|Success|[ValueLogStats](#valuelogstats)|
|**403**|Not authorized to access statistics for value logs of this sensor|No Content|
|**404**|Sensor not found or not authorized to access the sensor|No Content|


##### Produces

* `\*/*`
* `application/hal+json`


<a name="definitions"></a>
## Definitions

<a name="actionresponse"></a>
### ActionResponse
Response to requests for executing a certain actiion


|Name|Description|Schema|
|---|---|---|
|**fieldErrors**  <br>*optional*|A mapping (component -> error message) containing specific information about individual involved components  <br>**Example** : `{<br>  "name" : "Illegal name provided",<br>  "password" : "Wrong password"<br>}`|< string, string > map|
|**globalMessage**  <br>*optional*|A message containing information about the whole request  <br>**Example** : `"Action successful"`|string|
|**success**  <br>*optional*|Indicates whether the requested action was executed successfully  <br>**Example** : `true`|boolean|


<a name="actuator"></a>
### Actuator

|Name|Description|Schema|
|---|---|---|
|**adapter**  <br>*optional*||[Adapter](#adapter)|
|**approvedUsers**  <br>*optional*  <br>*read-only*|List of users that are approved to work with this entity, only visible for the entity owner and admins|< [UserExcerpt](#userexcerpt) > array|
|**componentType**  <br>*optional*||string|
|**componentTypeName**  <br>*optional*||string|
|**device**  <br>*optional*||[Device](#device)|
|**id**  <br>*optional*||string|
|**isApprovable**  <br>*optional*  <br>*read-only*|Whether the current user is allowed to approve other users|boolean|
|**isDeletable**  <br>*optional*  <br>*read-only*|Whether the current user is allowed to delete the entity|boolean|
|**isDisapprovable**  <br>*optional*  <br>*read-only*|Whether the current user is allowed to disapprove other users|boolean|
|**isOwning**  <br>*optional*  <br>*read-only*|Whether the current user is owner of the entity|boolean|
|**name**  <br>*optional*||string|
|**ownerName**  <br>*optional*  <br>*read-only*|Name of the entity owner  <br>**Example** : `"JohnDoe"`|string|
|**readable**  <br>*optional*||boolean|
|**topicName**  <br>*optional*||string|


<a name="adapter"></a>
### Adapter

|Name|Description|Schema|
|---|---|---|
|**approvedUsers**  <br>*optional*  <br>*read-only*|List of users that are approved to work with this entity, only visible for the entity owner and admins|< [UserExcerpt](#userexcerpt) > array|
|**description**  <br>*optional*||string|
|**id**  <br>*optional*||string|
|**isApprovable**  <br>*optional*  <br>*read-only*|Whether the current user is allowed to approve other users|boolean|
|**isDeletable**  <br>*optional*  <br>*read-only*|Whether the current user is allowed to delete the entity|boolean|
|**isDisapprovable**  <br>*optional*  <br>*read-only*|Whether the current user is allowed to disapprove other users|boolean|
|**isOwning**  <br>*optional*  <br>*read-only*|Whether the current user is owner of the entity|boolean|
|**name**  <br>*optional*||string|
|**ownerName**  <br>*optional*  <br>*read-only*|Name of the entity owner  <br>**Example** : `"JohnDoe"`|string|
|**parameters**  <br>*optional*||< [Parameter](#parameter) > array|
|**readable**  <br>*optional*||boolean|
|**routines**  <br>*optional*||< [Code](#code) > array|
|**service**  <br>*optional*||[Code](#code)|
|**unit**  <br>*optional*||string|


<a name="code"></a>
### Code

|Name|Schema|
|---|---|
|**content**  <br>*optional*|string|
|**name**  <br>*optional*|string|


<a name="componentexcerpt"></a>
### ComponentExcerpt

|Name|Schema|
|---|---|
|**approvedUsers**  <br>*optional*|< [UserExcerpt](#userexcerpt) > array|
|**component**  <br>*optional*|string|
|**componentType**  <br>*optional*|string|
|**id**  <br>*optional*|string|
|**isApprovable**  <br>*optional*|boolean|
|**isDeletable**  <br>*optional*|boolean|
|**isOwning**  <br>*optional*|boolean|
|**name**  <br>*optional*|string|
|**ownerName**  <br>*optional*|string|


<a name="componenttype"></a>
### ComponentType

|Name|Schema|
|---|---|
|**component**  <br>*optional*|string|
|**id**  <br>*optional*|string|
|**name**  <br>*optional*|string|


<a name="device"></a>
### Device
Model for device entities


|Name|Description|Schema|
|---|---|---|
|**approvedUsers**  <br>*optional*  <br>*read-only*|List of users that are approved to work with this entity, only visible for the entity owner and admins|< [UserExcerpt](#userexcerpt) > array|
|**componentType**  <br>*required*|Device type  <br>**Example** : `"Raspberry Pi"`|string|
|**date**  <br>*optional*  <br>*read-only*|Creation date  <br>**Example** : `"yyyy-MM-dd HH:mm:ss"`|string|
|**id**  <br>*optional*  <br>*read-only*|Device ID  <br>**Example** : `"5c8f7ad66f9e3c1bacb0fa99"`|string|
|**ipAddress**  <br>*required*|Network IP address  <br>**Example** : `"192.168.209.174"`|string|
|**isApprovable**  <br>*optional*  <br>*read-only*|Whether the current user is allowed to approve other users|boolean|
|**isDeletable**  <br>*optional*  <br>*read-only*|Whether the current user is allowed to delete the entity|boolean|
|**isDisapprovable**  <br>*optional*  <br>*read-only*|Whether the current user is allowed to disapprove other users|boolean|
|**isOwning**  <br>*optional*  <br>*read-only*|Whether the current user is owner of the entity|boolean|
|**macAddress**  <br>*optional*|MAC address  <br>**Example** : `"ABCABCABCABC"`|string|
|**name**  <br>*required*|Device name  <br>**Example** : `"My Device"`|string|
|**ownerName**  <br>*optional*  <br>*read-only*|Name of the entity owner  <br>**Example** : `"JohnDoe"`|string|
|**password**  <br>*optional*|OS user password to use on the device  <br>**Example** : `"secret"`|string|
|**readable**  <br>*optional*||boolean|
|**rsaKey**  <br>*required*|RSA key for SSH connections to the device  <br>**Example** : `"-----BEGIN RSA PRIVATE KEY-----\\nMIIEowIBAAKCAQEA0enPVikCPvsyhKd317r08RPtbkMG0zRhIqJ/ZHIDV8TpRhoR\\n...\\n-----END RSA PRIVATE KEY-----"`|string|
|**username**  <br>*required*|OS username to use on the device  <br>**Example** : `"ubuntu"`|string|
|**usesPassword**  <br>*optional*  <br>*read-only*|Whether the device uses an user password|boolean|
|**usesRSAKey**  <br>*optional*  <br>*read-only*|Whether the device uses a RSA key|boolean|


<a name="documentationmetadata"></a>
### DocumentationMetaData

|Name|Schema|
|---|---|
|**contextPath**  <br>*optional*|string|
|**exportURLs**  <br>*optional*|< [DocumentationURL](#documentationurl) > array|
|**swaggerURLs**  <br>*optional*|< [DocumentationURL](#documentationurl) > array|


<a name="documentationurl"></a>
### DocumentationURL

|Name|Schema|
|---|---|
|**description**  <br>*optional*|string|
|**url**  <br>*optional*|string|


<a name="5ec01fc78985dd7388ce8b526d236037"></a>
### EmbeddedCollection«Actuator»
Embedded collection of Actuator


|Name|Description|Schema|
|---|---|---|
|**actuators**  <br>*required*|Resource collection|< [Actuator](#actuator) > array|


<a name="dbc00f2a1db6e6c945e5ead50016a2f5"></a>
### EmbeddedCollection«Adapter»
Embedded collection of Adapter


|Name|Description|Schema|
|---|---|---|
|**adapters**  <br>*required*|Resource collection|< [Adapter](#adapter) > array|


<a name="bc1e4c0edf0300b54995ce1134b84069"></a>
### EmbeddedCollection«Device»
Embedded collection of Device


|Name|Description|Schema|
|---|---|---|
|**devices**  <br>*required*|Resource collection|< [Device](#device) > array|


<a name="19d1b2e40c3433036863d6a89a4f5b65"></a>
### EmbeddedCollection«MonitoringAdapter»
Embedded collection of MonitoringAdapter


|Name|Description|Schema|
|---|---|---|
|**monitoring-adapters**  <br>*required*|Resource collection|< [MonitoringAdapter](#monitoringadapter) > array|


<a name="9f6405d22b30d914ebb296466e8125ed"></a>
### EmbeddedCollection«RuleAction»
Embedded collection of RuleAction


|Name|Description|Schema|
|---|---|---|
|**rule-actions**  <br>*required*|Resource collection|< [RuleAction](#ruleaction) > array|


<a name="0ed6de532e7e9d48aab12bf3634743ef"></a>
### EmbeddedCollection«RuleTrigger»
Embedded collection of RuleTrigger


|Name|Description|Schema|
|---|---|---|
|**rule-triggers**  <br>*required*|Resource collection|< [RuleTrigger](#ruletrigger) > array|


<a name="3def1c4d57e58ddff3691a5447a327ef"></a>
### EmbeddedCollection«Rule»
Embedded collection of Rule


|Name|Description|Schema|
|---|---|---|
|**rules**  <br>*required*|Resource collection|< [Rule](#rule) > array|


<a name="033a9cd07db70d7ea938056cf7df9441"></a>
### EmbeddedCollection«Sensor»
Embedded collection of Sensor


|Name|Description|Schema|
|---|---|---|
|**sensors**  <br>*required*|Resource collection|< [Sensor](#sensor) > array|


<a name="link"></a>
### Link

|Name|Schema|
|---|---|
|**href**  <br>*optional*|string|
|**rel**  <br>*optional*|string|
|**templated**  <br>*optional*|boolean|


<a name="monitoringadapter"></a>
### MonitoringAdapter

|Name|Description|Schema|
|---|---|---|
|**approvedUsers**  <br>*optional*  <br>*read-only*|List of users that are approved to work with this entity, only visible for the entity owner and admins|< [UserExcerpt](#userexcerpt) > array|
|**description**  <br>*optional*||string|
|**deviceTypes**  <br>*optional*||< [ComponentType](#componenttype) > array|
|**deviceTypesNumber**  <br>*optional*||integer (int32)|
|**id**  <br>*optional*||string|
|**isApprovable**  <br>*optional*  <br>*read-only*|Whether the current user is allowed to approve other users|boolean|
|**isDeletable**  <br>*optional*  <br>*read-only*|Whether the current user is allowed to delete the entity|boolean|
|**isDisapprovable**  <br>*optional*  <br>*read-only*|Whether the current user is allowed to disapprove other users|boolean|
|**isOwning**  <br>*optional*  <br>*read-only*|Whether the current user is owner of the entity|boolean|
|**name**  <br>*optional*||string|
|**ownerName**  <br>*optional*  <br>*read-only*|Name of the entity owner  <br>**Example** : `"JohnDoe"`|string|
|**parameters**  <br>*optional*||< [Parameter](#parameter) > array|
|**readable**  <br>*optional*||boolean|
|**routines**  <br>*optional*||< [Code](#code) > array|
|**service**  <br>*optional*||[Code](#code)|
|**unit**  <br>*optional*||string|


<a name="monitoringadapterexcerpt"></a>
### MonitoringAdapterExcerpt

|Name|Schema|
|---|---|
|**approvedUsers**  <br>*optional*|< [UserExcerpt](#userexcerpt) > array|
|**description**  <br>*optional*|string|
|**deviceTypes**  <br>*optional*|< [ComponentType](#componenttype) > array|
|**id**  <br>*optional*|string|
|**isApprovable**  <br>*optional*|boolean|
|**isDeletable**  <br>*optional*|boolean|
|**isOwning**  <br>*optional*|boolean|
|**name**  <br>*optional*|string|
|**ownerName**  <br>*optional*|string|
|**parameters**  <br>*optional*|< object > array|
|**unit**  <br>*optional*|string|


<a name="monitoringcomponentdto"></a>
### MonitoringComponentDTO

|Name|Schema|
|---|---|
|**deviceId**  <br>*optional*|string|
|**id**  <br>*optional*|string|
|**monitoringAdapterId**  <br>*optional*|string|
|**name**  <br>*optional*|string|


<a name="ea363218825a805e84b7225fa0bfdcfc"></a>
### Page«Actuator»

|Name|Schema|
|---|---|
|**content**  <br>*optional*|< [Actuator](#actuator) > array|
|**first**  <br>*optional*|boolean|
|**last**  <br>*optional*|boolean|
|**number**  <br>*optional*|integer (int32)|
|**numberOfElements**  <br>*optional*|integer (int32)|
|**size**  <br>*optional*|integer (int32)|
|**sort**  <br>*optional*|[Sort](#sort)|
|**totalElements**  <br>*optional*|integer (int64)|
|**totalPages**  <br>*optional*|integer (int32)|


<a name="3b1ea2dcc8db39cf89bb286f0e46b997"></a>
### Page«Adapter»

|Name|Schema|
|---|---|
|**content**  <br>*optional*|< [Adapter](#adapter) > array|
|**first**  <br>*optional*|boolean|
|**last**  <br>*optional*|boolean|
|**number**  <br>*optional*|integer (int32)|
|**numberOfElements**  <br>*optional*|integer (int32)|
|**size**  <br>*optional*|integer (int32)|
|**sort**  <br>*optional*|[Sort](#sort)|
|**totalElements**  <br>*optional*|integer (int64)|
|**totalPages**  <br>*optional*|integer (int32)|


<a name="5632137e16a570babbe3133ae59c2c70"></a>
### Page«Device»

|Name|Schema|
|---|---|
|**content**  <br>*optional*|< [Device](#device) > array|
|**first**  <br>*optional*|boolean|
|**last**  <br>*optional*|boolean|
|**number**  <br>*optional*|integer (int32)|
|**numberOfElements**  <br>*optional*|integer (int32)|
|**size**  <br>*optional*|integer (int32)|
|**sort**  <br>*optional*|[Sort](#sort)|
|**totalElements**  <br>*optional*|integer (int64)|
|**totalPages**  <br>*optional*|integer (int32)|


<a name="843bed02c1e3164cdf5ae20a82f9e183"></a>
### Page«MonitoringAdapter»

|Name|Schema|
|---|---|
|**content**  <br>*optional*|< [MonitoringAdapter](#monitoringadapter) > array|
|**first**  <br>*optional*|boolean|
|**last**  <br>*optional*|boolean|
|**number**  <br>*optional*|integer (int32)|
|**numberOfElements**  <br>*optional*|integer (int32)|
|**size**  <br>*optional*|integer (int32)|
|**sort**  <br>*optional*|[Sort](#sort)|
|**totalElements**  <br>*optional*|integer (int64)|
|**totalPages**  <br>*optional*|integer (int32)|


<a name="595def226ea4d79f7def331d6210b35f"></a>
### Page«RuleAction»

|Name|Schema|
|---|---|
|**content**  <br>*optional*|< [RuleAction](#ruleaction) > array|
|**first**  <br>*optional*|boolean|
|**last**  <br>*optional*|boolean|
|**number**  <br>*optional*|integer (int32)|
|**numberOfElements**  <br>*optional*|integer (int32)|
|**size**  <br>*optional*|integer (int32)|
|**sort**  <br>*optional*|[Sort](#sort)|
|**totalElements**  <br>*optional*|integer (int64)|
|**totalPages**  <br>*optional*|integer (int32)|


<a name="ba470ca3885b2924c6810148e672735a"></a>
### Page«RuleTrigger»

|Name|Schema|
|---|---|
|**content**  <br>*optional*|< [RuleTrigger](#ruletrigger) > array|
|**first**  <br>*optional*|boolean|
|**last**  <br>*optional*|boolean|
|**number**  <br>*optional*|integer (int32)|
|**numberOfElements**  <br>*optional*|integer (int32)|
|**size**  <br>*optional*|integer (int32)|
|**sort**  <br>*optional*|[Sort](#sort)|
|**totalElements**  <br>*optional*|integer (int64)|
|**totalPages**  <br>*optional*|integer (int32)|


<a name="e662a927763744c4d58e7e708fb02c18"></a>
### Page«Rule»

|Name|Schema|
|---|---|
|**content**  <br>*optional*|< [Rule](#rule) > array|
|**first**  <br>*optional*|boolean|
|**last**  <br>*optional*|boolean|
|**number**  <br>*optional*|integer (int32)|
|**numberOfElements**  <br>*optional*|integer (int32)|
|**size**  <br>*optional*|integer (int32)|
|**sort**  <br>*optional*|[Sort](#sort)|
|**totalElements**  <br>*optional*|integer (int64)|
|**totalPages**  <br>*optional*|integer (int32)|


<a name="8b7c6fe3f6aa2ee32004b8c2f6a1deb9"></a>
### Page«Sensor»

|Name|Schema|
|---|---|
|**content**  <br>*optional*|< [Sensor](#sensor) > array|
|**first**  <br>*optional*|boolean|
|**last**  <br>*optional*|boolean|
|**number**  <br>*optional*|integer (int32)|
|**numberOfElements**  <br>*optional*|integer (int32)|
|**size**  <br>*optional*|integer (int32)|
|**sort**  <br>*optional*|[Sort](#sort)|
|**totalElements**  <br>*optional*|integer (int64)|
|**totalPages**  <br>*optional*|integer (int32)|


<a name="762ae0bb3e735548b834b29a767b63f0"></a>
### Page«ValueLog»

|Name|Schema|
|---|---|
|**content**  <br>*optional*|< [ValueLog](#valuelog) > array|
|**first**  <br>*optional*|boolean|
|**last**  <br>*optional*|boolean|
|**number**  <br>*optional*|integer (int32)|
|**numberOfElements**  <br>*optional*|integer (int32)|
|**size**  <br>*optional*|integer (int32)|
|**sort**  <br>*optional*|[Sort](#sort)|
|**totalElements**  <br>*optional*|integer (int64)|
|**totalPages**  <br>*optional*|integer (int32)|


<a name="parameter"></a>
### Parameter

|Name|Schema|
|---|---|
|**mandatory**  <br>*optional*|boolean|
|**name**  <br>*optional*|string|
|**type**  <br>*optional*|enum (Text, Number, Switch)|
|**unit**  <br>*optional*|string|


<a name="parameterinstance"></a>
### ParameterInstance
Deployment parameter instances with assigned values


|Name|Description|Schema|
|---|---|---|
|**name**  <br>*required*|The name of the deployment parameter  <br>**Example** : `"interval"`|string|
|**value**  <br>*required*|The value that was assigned to the deployment parameter  <br>**Example** : `500`|object|


<a name="predefinedquantity"></a>
### PredefinedQuantity
A physical quantity predefined by the application


|Name|Description|Schema|
|---|---|---|
|**name**  <br>*optional*|The name of the quantity  <br>**Example** : `"Acceleration"`|string|
|**units**  <br>*optional*|List of units that are available for the quantity|< [PredefinedUnit](#predefinedunit) > array|


<a name="predefinedunit"></a>
### PredefinedUnit
A unit of a certain quantity defined by the application


|Name|Description|Schema|
|---|---|---|
|**format**  <br>*optional*|Symbol string describing the unit mathematically|string|
|**name**  <br>*optional*|The name of the unit  <br>**Example** : `"Meters per square second"`|string|
|**standardUnit**  <br>*optional*|Whether the unit is a standard unit for its quantity|boolean|


<a name="bb404b3350bd7304ce7f6e13bad2e469"></a>
### Resources«Actuator»
Resources of Actuator


|Name|Description|Schema|
|---|---|---|
|**_embedded**  <br>*required*||[EmbeddedCollection«Actuator»](#5ec01fc78985dd7388ce8b526d236037)|
|**_links**  <br>*required*|Link collection|< string, [Link](#link) > map|


<a name="fb666f66bddaa8172abe0b9d822febb3"></a>
### Resources«Adapter»
Resources of Adapter


|Name|Description|Schema|
|---|---|---|
|**_embedded**  <br>*required*||[EmbeddedCollection«Adapter»](#dbc00f2a1db6e6c945e5ead50016a2f5)|
|**_links**  <br>*required*|Link collection|< string, [Link](#link) > map|


<a name="ec72ca96172690c987ce2b6d7c95d72f"></a>
### Resources«Device»
Resources of Device


|Name|Description|Schema|
|---|---|---|
|**_embedded**  <br>*required*||[EmbeddedCollection«Device»](#bc1e4c0edf0300b54995ce1134b84069)|
|**_links**  <br>*required*|Link collection|< string, [Link](#link) > map|


<a name="d20665e2e94b19a28bec314a16a34d11"></a>
### Resources«MonitoringAdapter»
Resources of MonitoringAdapter


|Name|Description|Schema|
|---|---|---|
|**_embedded**  <br>*required*||[EmbeddedCollection«MonitoringAdapter»](#19d1b2e40c3433036863d6a89a4f5b65)|
|**_links**  <br>*required*|Link collection|< string, [Link](#link) > map|


<a name="b6564eca2334b0a59315ec62da360cf0"></a>
### Resources«RuleAction»
Resources of RuleAction


|Name|Description|Schema|
|---|---|---|
|**_embedded**  <br>*required*||[EmbeddedCollection«RuleAction»](#9f6405d22b30d914ebb296466e8125ed)|
|**_links**  <br>*required*|Link collection|< string, [Link](#link) > map|


<a name="47aedc0f6eb58cb029c47e4164c59bd2"></a>
### Resources«RuleTrigger»
Resources of RuleTrigger


|Name|Description|Schema|
|---|---|---|
|**_embedded**  <br>*required*||[EmbeddedCollection«RuleTrigger»](#0ed6de532e7e9d48aab12bf3634743ef)|
|**_links**  <br>*required*|Link collection|< string, [Link](#link) > map|


<a name="701c7fd2af027dc52addedde177bbb11"></a>
### Resources«Rule»
Resources of Rule


|Name|Description|Schema|
|---|---|---|
|**_embedded**  <br>*required*||[EmbeddedCollection«Rule»](#3def1c4d57e58ddff3691a5447a327ef)|
|**_links**  <br>*required*|Link collection|< string, [Link](#link) > map|


<a name="5ab641ac38646e8930d489237ce34d6c"></a>
### Resources«Sensor»
Resources of Sensor


|Name|Description|Schema|
|---|---|---|
|**_embedded**  <br>*required*||[EmbeddedCollection«Sensor»](#033a9cd07db70d7ea938056cf7df9441)|
|**_links**  <br>*required*|Link collection|< string, [Link](#link) > map|


<a name="e25c5acb7484ec8b52818fe3d2257555"></a>
### Resource«Actuator»

|Name|Description|Schema|
|---|---|---|
|**_links**  <br>*optional*||< [Link](#link) > array|
|**adapter**  <br>*optional*||[Adapter](#adapter)|
|**approvedUsers**  <br>*optional*  <br>*read-only*|List of users that are approved to work with this entity, only visible for the entity owner and admins|< [UserExcerpt](#userexcerpt) > array|
|**componentType**  <br>*optional*||string|
|**componentTypeName**  <br>*optional*||string|
|**device**  <br>*optional*||[Device](#device)|
|**id**  <br>*optional*||string|
|**isApprovable**  <br>*optional*  <br>*read-only*|Whether the current user is allowed to approve other users|boolean|
|**isDeletable**  <br>*optional*  <br>*read-only*|Whether the current user is allowed to delete the entity|boolean|
|**isDisapprovable**  <br>*optional*  <br>*read-only*|Whether the current user is allowed to disapprove other users|boolean|
|**isOwning**  <br>*optional*  <br>*read-only*|Whether the current user is owner of the entity|boolean|
|**name**  <br>*optional*||string|
|**ownerName**  <br>*optional*  <br>*read-only*|Name of the entity owner  <br>**Example** : `"JohnDoe"`|string|
|**readable**  <br>*optional*||boolean|
|**topicName**  <br>*optional*||string|


<a name="f12ad6afad6b6743414602791e874924"></a>
### Resource«Adapter»

|Name|Description|Schema|
|---|---|---|
|**_links**  <br>*optional*||< [Link](#link) > array|
|**approvedUsers**  <br>*optional*  <br>*read-only*|List of users that are approved to work with this entity, only visible for the entity owner and admins|< [UserExcerpt](#userexcerpt) > array|
|**description**  <br>*optional*||string|
|**id**  <br>*optional*||string|
|**isApprovable**  <br>*optional*  <br>*read-only*|Whether the current user is allowed to approve other users|boolean|
|**isDeletable**  <br>*optional*  <br>*read-only*|Whether the current user is allowed to delete the entity|boolean|
|**isDisapprovable**  <br>*optional*  <br>*read-only*|Whether the current user is allowed to disapprove other users|boolean|
|**isOwning**  <br>*optional*  <br>*read-only*|Whether the current user is owner of the entity|boolean|
|**name**  <br>*optional*||string|
|**ownerName**  <br>*optional*  <br>*read-only*|Name of the entity owner  <br>**Example** : `"JohnDoe"`|string|
|**parameters**  <br>*optional*||< [Parameter](#parameter) > array|
|**readable**  <br>*optional*||boolean|
|**routines**  <br>*optional*||< [Code](#code) > array|
|**service**  <br>*optional*||[Code](#code)|
|**unit**  <br>*optional*||string|


<a name="c65d7032dc0db99db9a183d717dba8c5"></a>
### Resource«Device»

|Name|Description|Schema|
|---|---|---|
|**_links**  <br>*optional*||< [Link](#link) > array|
|**approvedUsers**  <br>*optional*  <br>*read-only*|List of users that are approved to work with this entity, only visible for the entity owner and admins|< [UserExcerpt](#userexcerpt) > array|
|**componentType**  <br>*required*|Device type  <br>**Example** : `"Raspberry Pi"`|string|
|**date**  <br>*optional*  <br>*read-only*|Creation date  <br>**Example** : `"yyyy-MM-dd HH:mm:ss"`|string|
|**id**  <br>*optional*  <br>*read-only*|Device ID  <br>**Example** : `"5c8f7ad66f9e3c1bacb0fa99"`|string|
|**ipAddress**  <br>*required*|Network IP address  <br>**Example** : `"192.168.209.174"`|string|
|**isApprovable**  <br>*optional*  <br>*read-only*|Whether the current user is allowed to approve other users|boolean|
|**isDeletable**  <br>*optional*  <br>*read-only*|Whether the current user is allowed to delete the entity|boolean|
|**isDisapprovable**  <br>*optional*  <br>*read-only*|Whether the current user is allowed to disapprove other users|boolean|
|**isOwning**  <br>*optional*  <br>*read-only*|Whether the current user is owner of the entity|boolean|
|**macAddress**  <br>*optional*|MAC address  <br>**Example** : `"ABCABCABCABC"`|string|
|**name**  <br>*required*|Device name  <br>**Example** : `"My Device"`|string|
|**ownerName**  <br>*optional*  <br>*read-only*|Name of the entity owner  <br>**Example** : `"JohnDoe"`|string|
|**readable**  <br>*optional*||boolean|
|**username**  <br>*required*|OS username to use on the device  <br>**Example** : `"ubuntu"`|string|
|**usesPassword**  <br>*optional*  <br>*read-only*|Whether the device uses an user password|boolean|
|**usesRSAKey**  <br>*optional*  <br>*read-only*|Whether the device uses a RSA key|boolean|


<a name="19a264a7f671d85abbbdc82186f5d32c"></a>
### Resource«MonitoringAdapter»

|Name|Description|Schema|
|---|---|---|
|**_links**  <br>*optional*||< [Link](#link) > array|
|**approvedUsers**  <br>*optional*  <br>*read-only*|List of users that are approved to work with this entity, only visible for the entity owner and admins|< [UserExcerpt](#userexcerpt) > array|
|**description**  <br>*optional*||string|
|**deviceTypes**  <br>*optional*||< [ComponentType](#componenttype) > array|
|**deviceTypesNumber**  <br>*optional*||integer (int32)|
|**id**  <br>*optional*||string|
|**isApprovable**  <br>*optional*  <br>*read-only*|Whether the current user is allowed to approve other users|boolean|
|**isDeletable**  <br>*optional*  <br>*read-only*|Whether the current user is allowed to delete the entity|boolean|
|**isDisapprovable**  <br>*optional*  <br>*read-only*|Whether the current user is allowed to disapprove other users|boolean|
|**isOwning**  <br>*optional*  <br>*read-only*|Whether the current user is owner of the entity|boolean|
|**name**  <br>*optional*||string|
|**ownerName**  <br>*optional*  <br>*read-only*|Name of the entity owner  <br>**Example** : `"JohnDoe"`|string|
|**parameters**  <br>*optional*||< [Parameter](#parameter) > array|
|**readable**  <br>*optional*||boolean|
|**routines**  <br>*optional*||< [Code](#code) > array|
|**service**  <br>*optional*||[Code](#code)|
|**unit**  <br>*optional*||string|


<a name="1d560526a4bd43630d3768c2ea7a49f2"></a>
### Resource«Page«Actuator»»

|Name|Schema|
|---|---|
|**_links**  <br>*optional*|< [Link](#link) > array|
|**content**  <br>*optional*|< [Actuator](#actuator) > array|
|**first**  <br>*optional*|boolean|
|**last**  <br>*optional*|boolean|
|**number**  <br>*optional*|integer (int32)|
|**numberOfElements**  <br>*optional*|integer (int32)|
|**size**  <br>*optional*|integer (int32)|
|**sort**  <br>*optional*|[Sort](#sort)|
|**totalElements**  <br>*optional*|integer (int64)|
|**totalPages**  <br>*optional*|integer (int32)|


<a name="c70377dbcd372ca29ccb8d0f24fcfbc1"></a>
### Resource«Page«Adapter»»

|Name|Schema|
|---|---|
|**_links**  <br>*optional*|< [Link](#link) > array|
|**content**  <br>*optional*|< [Adapter](#adapter) > array|
|**first**  <br>*optional*|boolean|
|**last**  <br>*optional*|boolean|
|**number**  <br>*optional*|integer (int32)|
|**numberOfElements**  <br>*optional*|integer (int32)|
|**size**  <br>*optional*|integer (int32)|
|**sort**  <br>*optional*|[Sort](#sort)|
|**totalElements**  <br>*optional*|integer (int64)|
|**totalPages**  <br>*optional*|integer (int32)|


<a name="d56b61c9cda0d1843a3929b04f8ed84f"></a>
### Resource«Page«Device»»

|Name|Schema|
|---|---|
|**_links**  <br>*optional*|< [Link](#link) > array|
|**content**  <br>*optional*|< [Device](#device) > array|
|**first**  <br>*optional*|boolean|
|**last**  <br>*optional*|boolean|
|**number**  <br>*optional*|integer (int32)|
|**numberOfElements**  <br>*optional*|integer (int32)|
|**size**  <br>*optional*|integer (int32)|
|**sort**  <br>*optional*|[Sort](#sort)|
|**totalElements**  <br>*optional*|integer (int64)|
|**totalPages**  <br>*optional*|integer (int32)|


<a name="b93e501f4b7f31b00d180d2d6f534533"></a>
### Resource«Page«MonitoringAdapter»»

|Name|Schema|
|---|---|
|**_links**  <br>*optional*|< [Link](#link) > array|
|**content**  <br>*optional*|< [MonitoringAdapter](#monitoringadapter) > array|
|**first**  <br>*optional*|boolean|
|**last**  <br>*optional*|boolean|
|**number**  <br>*optional*|integer (int32)|
|**numberOfElements**  <br>*optional*|integer (int32)|
|**size**  <br>*optional*|integer (int32)|
|**sort**  <br>*optional*|[Sort](#sort)|
|**totalElements**  <br>*optional*|integer (int64)|
|**totalPages**  <br>*optional*|integer (int32)|


<a name="0074113370257a6fbd6a50ed19ccae6a"></a>
### Resource«Page«RuleAction»»

|Name|Schema|
|---|---|
|**_links**  <br>*optional*|< [Link](#link) > array|
|**content**  <br>*optional*|< [RuleAction](#ruleaction) > array|
|**first**  <br>*optional*|boolean|
|**last**  <br>*optional*|boolean|
|**number**  <br>*optional*|integer (int32)|
|**numberOfElements**  <br>*optional*|integer (int32)|
|**size**  <br>*optional*|integer (int32)|
|**sort**  <br>*optional*|[Sort](#sort)|
|**totalElements**  <br>*optional*|integer (int64)|
|**totalPages**  <br>*optional*|integer (int32)|


<a name="7c76de588fc375dabb52eeceab6a8667"></a>
### Resource«Page«RuleTrigger»»

|Name|Schema|
|---|---|
|**_links**  <br>*optional*|< [Link](#link) > array|
|**content**  <br>*optional*|< [RuleTrigger](#ruletrigger) > array|
|**first**  <br>*optional*|boolean|
|**last**  <br>*optional*|boolean|
|**number**  <br>*optional*|integer (int32)|
|**numberOfElements**  <br>*optional*|integer (int32)|
|**size**  <br>*optional*|integer (int32)|
|**sort**  <br>*optional*|[Sort](#sort)|
|**totalElements**  <br>*optional*|integer (int64)|
|**totalPages**  <br>*optional*|integer (int32)|


<a name="73c33e96a260c0d57d0209f6468e4aa7"></a>
### Resource«Page«Rule»»

|Name|Schema|
|---|---|
|**_links**  <br>*optional*|< [Link](#link) > array|
|**content**  <br>*optional*|< [Rule](#rule) > array|
|**first**  <br>*optional*|boolean|
|**last**  <br>*optional*|boolean|
|**number**  <br>*optional*|integer (int32)|
|**numberOfElements**  <br>*optional*|integer (int32)|
|**size**  <br>*optional*|integer (int32)|
|**sort**  <br>*optional*|[Sort](#sort)|
|**totalElements**  <br>*optional*|integer (int64)|
|**totalPages**  <br>*optional*|integer (int32)|


<a name="9655387536f807428f0cd18a9b494cb7"></a>
### Resource«Page«Sensor»»

|Name|Schema|
|---|---|
|**_links**  <br>*optional*|< [Link](#link) > array|
|**content**  <br>*optional*|< [Sensor](#sensor) > array|
|**first**  <br>*optional*|boolean|
|**last**  <br>*optional*|boolean|
|**number**  <br>*optional*|integer (int32)|
|**numberOfElements**  <br>*optional*|integer (int32)|
|**size**  <br>*optional*|integer (int32)|
|**sort**  <br>*optional*|[Sort](#sort)|
|**totalElements**  <br>*optional*|integer (int64)|
|**totalPages**  <br>*optional*|integer (int32)|


<a name="9b70f1573533fce5ae5bf500ac3162e5"></a>
### Resource«RuleAction»

|Name|Description|Schema|
|---|---|---|
|**_links**  <br>*optional*||< [Link](#link) > array|
|**approvedUsers**  <br>*optional*  <br>*read-only*|List of users that are approved to work with this entity, only visible for the entity owner and admins|< [UserExcerpt](#userexcerpt) > array|
|**id**  <br>*optional*||string|
|**isApprovable**  <br>*optional*  <br>*read-only*|Whether the current user is allowed to approve other users|boolean|
|**isDeletable**  <br>*optional*  <br>*read-only*|Whether the current user is allowed to delete the entity|boolean|
|**isDisapprovable**  <br>*optional*  <br>*read-only*|Whether the current user is allowed to disapprove other users|boolean|
|**isOwning**  <br>*optional*  <br>*read-only*|Whether the current user is owner of the entity|boolean|
|**name**  <br>*optional*||string|
|**ownerName**  <br>*optional*  <br>*read-only*|Name of the entity owner  <br>**Example** : `"JohnDoe"`|string|
|**parameters**  <br>*optional*||< string, string > map|
|**readable**  <br>*optional*||boolean|
|**type**  <br>*optional*||[RuleActionType](#ruleactiontype)|


<a name="967eff9323f941ee1b6f44fbe0137f9d"></a>
### Resource«RuleTrigger»

|Name|Description|Schema|
|---|---|---|
|**_links**  <br>*optional*||< [Link](#link) > array|
|**approvedUsers**  <br>*optional*  <br>*read-only*|List of users that are approved to work with this entity, only visible for the entity owner and admins|< [UserExcerpt](#userexcerpt) > array|
|**description**  <br>*optional*||string|
|**id**  <br>*optional*||string|
|**isApprovable**  <br>*optional*  <br>*read-only*|Whether the current user is allowed to approve other users|boolean|
|**isDeletable**  <br>*optional*  <br>*read-only*|Whether the current user is allowed to delete the entity|boolean|
|**isDisapprovable**  <br>*optional*  <br>*read-only*|Whether the current user is allowed to disapprove other users|boolean|
|**isOwning**  <br>*optional*  <br>*read-only*|Whether the current user is owner of the entity|boolean|
|**name**  <br>*optional*||string|
|**ownerName**  <br>*optional*  <br>*read-only*|Name of the entity owner  <br>**Example** : `"JohnDoe"`|string|
|**query**  <br>*optional*||string|
|**readable**  <br>*optional*||boolean|


<a name="174fbf06e2ebe8a76a847b5dce9b0165"></a>
### Resource«Rule»

|Name|Description|Schema|
|---|---|---|
|**_links**  <br>*optional*||< [Link](#link) > array|
|**actionNames**  <br>*optional*||< string > array|
|**actions**  <br>*optional*||< [RuleAction](#ruleaction) > array|
|**approvedUsers**  <br>*optional*  <br>*read-only*|List of users that are approved to work with this entity, only visible for the entity owner and admins|< [UserExcerpt](#userexcerpt) > array|
|**enabled**  <br>*optional*||boolean|
|**executions**  <br>*optional*||integer (int32)|
|**id**  <br>*optional*||string|
|**isApprovable**  <br>*optional*  <br>*read-only*|Whether the current user is allowed to approve other users|boolean|
|**isDeletable**  <br>*optional*  <br>*read-only*|Whether the current user is allowed to delete the entity|boolean|
|**isDisapprovable**  <br>*optional*  <br>*read-only*|Whether the current user is allowed to disapprove other users|boolean|
|**isOwning**  <br>*optional*  <br>*read-only*|Whether the current user is owner of the entity|boolean|
|**lastExecution**  <br>*optional*||string (date-time)|
|**lastExecutionResult**  <br>*optional*||enum (NONE, FAILURE, SUCCESS)|
|**name**  <br>*optional*||string|
|**ownerName**  <br>*optional*  <br>*read-only*|Name of the entity owner  <br>**Example** : `"JohnDoe"`|string|
|**readable**  <br>*optional*||boolean|
|**trigger**  <br>*optional*||[RuleTrigger](#ruletrigger)|
|**triggerName**  <br>*optional*||string|


<a name="fb16aa160e238a13051eb07daa8854d9"></a>
### Resource«Sensor»

|Name|Description|Schema|
|---|---|---|
|**_links**  <br>*optional*||< [Link](#link) > array|
|**adapter**  <br>*optional*||[Adapter](#adapter)|
|**approvedUsers**  <br>*optional*  <br>*read-only*|List of users that are approved to work with this entity, only visible for the entity owner and admins|< [UserExcerpt](#userexcerpt) > array|
|**componentType**  <br>*optional*||string|
|**componentTypeName**  <br>*optional*||string|
|**device**  <br>*optional*||[Device](#device)|
|**id**  <br>*optional*||string|
|**isApprovable**  <br>*optional*  <br>*read-only*|Whether the current user is allowed to approve other users|boolean|
|**isDeletable**  <br>*optional*  <br>*read-only*|Whether the current user is allowed to delete the entity|boolean|
|**isDisapprovable**  <br>*optional*  <br>*read-only*|Whether the current user is allowed to disapprove other users|boolean|
|**isOwning**  <br>*optional*  <br>*read-only*|Whether the current user is owner of the entity|boolean|
|**name**  <br>*optional*||string|
|**ownerName**  <br>*optional*  <br>*read-only*|Name of the entity owner  <br>**Example** : `"JohnDoe"`|string|
|**readable**  <br>*optional*||boolean|
|**topicName**  <br>*optional*||string|


<a name="2bb3157edb6820ab3516cd1b16c99b50"></a>
### Resource«object»

|Name|Schema|
|---|---|
|**_links**  <br>*optional*|< [Link](#link) > array|


<a name="9385e6230dc3cc4126e975ea3cfe6712"></a>
### Resource«string»

|Name|Schema|
|---|---|
|**_links**  <br>*optional*|< [Link](#link) > array|


<a name="responseentity"></a>
### ResponseEntity

|Name|Schema|
|---|---|
|**body**  <br>*optional*|object|
|**statusCode**  <br>*optional*|enum (100, 101, 102, 103, 200, 201, 202, 203, 204, 205, 206, 207, 208, 226, 300, 301, 302, 303, 304, 305, 307, 308, 400, 401, 402, 403, 404, 405, 406, 407, 408, 409, 410, 411, 412, 413, 414, 415, 416, 417, 418, 419, 420, 421, 422, 423, 424, 426, 428, 429, 431, 451, 500, 501, 502, 503, 504, 505, 506, 507, 508, 509, 510, 511)|
|**statusCodeValue**  <br>*optional*|integer (int32)|


<a name="rule"></a>
### Rule

|Name|Description|Schema|
|---|---|---|
|**actionNames**  <br>*optional*||< string > array|
|**actions**  <br>*optional*||< [RuleAction](#ruleaction) > array|
|**approvedUsers**  <br>*optional*  <br>*read-only*|List of users that are approved to work with this entity, only visible for the entity owner and admins|< [UserExcerpt](#userexcerpt) > array|
|**enabled**  <br>*optional*||boolean|
|**executions**  <br>*optional*||integer (int32)|
|**id**  <br>*optional*||string|
|**isApprovable**  <br>*optional*  <br>*read-only*|Whether the current user is allowed to approve other users|boolean|
|**isDeletable**  <br>*optional*  <br>*read-only*|Whether the current user is allowed to delete the entity|boolean|
|**isDisapprovable**  <br>*optional*  <br>*read-only*|Whether the current user is allowed to disapprove other users|boolean|
|**isOwning**  <br>*optional*  <br>*read-only*|Whether the current user is owner of the entity|boolean|
|**lastExecution**  <br>*optional*||string (date-time)|
|**lastExecutionResult**  <br>*optional*||enum (NONE, FAILURE, SUCCESS)|
|**name**  <br>*optional*||string|
|**ownerName**  <br>*optional*  <br>*read-only*|Name of the entity owner  <br>**Example** : `"JohnDoe"`|string|
|**readable**  <br>*optional*||boolean|
|**trigger**  <br>*optional*||[RuleTrigger](#ruletrigger)|
|**triggerName**  <br>*optional*||string|


<a name="ruleaction"></a>
### RuleAction

|Name|Description|Schema|
|---|---|---|
|**approvedUsers**  <br>*optional*  <br>*read-only*|List of users that are approved to work with this entity, only visible for the entity owner and admins|< [UserExcerpt](#userexcerpt) > array|
|**id**  <br>*optional*||string|
|**isApprovable**  <br>*optional*  <br>*read-only*|Whether the current user is allowed to approve other users|boolean|
|**isDeletable**  <br>*optional*  <br>*read-only*|Whether the current user is allowed to delete the entity|boolean|
|**isDisapprovable**  <br>*optional*  <br>*read-only*|Whether the current user is allowed to disapprove other users|boolean|
|**isOwning**  <br>*optional*  <br>*read-only*|Whether the current user is owner of the entity|boolean|
|**name**  <br>*optional*||string|
|**ownerName**  <br>*optional*  <br>*read-only*|Name of the entity owner  <br>**Example** : `"JohnDoe"`|string|
|**parameters**  <br>*optional*||< string, string > map|
|**readable**  <br>*optional*||boolean|
|**type**  <br>*optional*||[RuleActionType](#ruleactiontype)|


<a name="ruleactionexecutor"></a>
### RuleActionExecutor
*Type* : object


<a name="ruleactiontype"></a>
### RuleActionType

|Name|Schema|
|---|---|
|**executor**  <br>*optional*|[RuleActionExecutor](#ruleactionexecutor)|
|**id**  <br>*optional*|string|
|**name**  <br>*optional*|string|


<a name="ruletrigger"></a>
### RuleTrigger

|Name|Description|Schema|
|---|---|---|
|**approvedUsers**  <br>*optional*  <br>*read-only*|List of users that are approved to work with this entity, only visible for the entity owner and admins|< [UserExcerpt](#userexcerpt) > array|
|**description**  <br>*optional*||string|
|**id**  <br>*optional*||string|
|**isApprovable**  <br>*optional*  <br>*read-only*|Whether the current user is allowed to approve other users|boolean|
|**isDeletable**  <br>*optional*  <br>*read-only*|Whether the current user is allowed to delete the entity|boolean|
|**isDisapprovable**  <br>*optional*  <br>*read-only*|Whether the current user is allowed to disapprove other users|boolean|
|**isOwning**  <br>*optional*  <br>*read-only*|Whether the current user is owner of the entity|boolean|
|**name**  <br>*optional*||string|
|**ownerName**  <br>*optional*  <br>*read-only*|Name of the entity owner  <br>**Example** : `"JohnDoe"`|string|
|**query**  <br>*optional*||string|
|**readable**  <br>*optional*||boolean|


<a name="sensor"></a>
### Sensor

|Name|Description|Schema|
|---|---|---|
|**adapter**  <br>*optional*||[Adapter](#adapter)|
|**approvedUsers**  <br>*optional*  <br>*read-only*|List of users that are approved to work with this entity, only visible for the entity owner and admins|< [UserExcerpt](#userexcerpt) > array|
|**componentType**  <br>*optional*||string|
|**componentTypeName**  <br>*optional*||string|
|**device**  <br>*optional*||[Device](#device)|
|**id**  <br>*optional*||string|
|**isApprovable**  <br>*optional*  <br>*read-only*|Whether the current user is allowed to approve other users|boolean|
|**isDeletable**  <br>*optional*  <br>*read-only*|Whether the current user is allowed to delete the entity|boolean|
|**isDisapprovable**  <br>*optional*  <br>*read-only*|Whether the current user is allowed to disapprove other users|boolean|
|**isOwning**  <br>*optional*  <br>*read-only*|Whether the current user is owner of the entity|boolean|
|**name**  <br>*optional*||string|
|**ownerName**  <br>*optional*  <br>*read-only*|Name of the entity owner  <br>**Example** : `"JohnDoe"`|string|
|**readable**  <br>*optional*||boolean|
|**topicName**  <br>*optional*||string|


<a name="settings"></a>
### Settings

|Name|Schema|
|---|---|
|**brokerIPAddress**  <br>*optional*|string|
|**brokerLocation**  <br>*optional*|enum (LOCAL, REMOTE)|


<a name="sort"></a>
### Sort
*Type* : object


<a name="user"></a>
### User
Model for user entities


|Name|Description|Schema|
|---|---|---|
|**firstName**  <br>*optional*|First name of the user  <br>**Example** : `"John"`|string|
|**id**  <br>*optional*  <br>*read-only*|User ID  <br>**Example** : `"5c8f7ad66f9e3c1bacb0fa99"`|string|
|**isAdmin**  <br>*optional*  <br>*read-only*|Whether the user is an admin|boolean|
|**lastName**  <br>*optional*|Last name of the user  <br>**Example** : `"Doe"`|string|
|**password**  <br>*required*|User password  <br>**Example** : `"secret"`|string|
|**username**  <br>*required*|User name  <br>**Example** : `"MyUser"`|string|


<a name="userauthdata"></a>
### UserAuthData
Login data for user authentication requests


|Name|Description|Schema|
|---|---|---|
|**password**  <br>*required*|Password of the user to authenticate  <br>**Example** : `"secret"`|string|
|**username**  <br>*required*|Username of the user to authenticate  <br>**Example** : `"MyUser"`|string|


<a name="userexcerpt"></a>
### UserExcerpt
Excerpt for user data accessible by other users


|Name|Description|Schema|
|---|---|---|
|**id**  <br>*optional*|User ID  <br>**Example** : `"5c8bdd11cc4ac21d30f80a7f"`|string|
|**username**  <br>*optional*|User name  <br>**Example** : `"admin"`|string|


<a name="validationerror"></a>
### ValidationError
Validation error describing the invalidity of an entity property


|Name|Description|Schema|
|---|---|---|
|**entity**  <br>*optional*|Name of the affected entity  <br>**Example** : `"Device"`|string|
|**message**  <br>*optional*|Message describing why the entity property is invalid  <br>**Example** : `"An entity with this name already exists"`|string|
|**property**  <br>*optional*|Name of the affected property of the entity  <br>**Example** : `"name"`|string|


<a name="validationerrorcollection"></a>
### ValidationErrorCollection
Collection of validation errors


|Name|Description|Schema|
|---|---|---|
|**errors**  <br>*optional*|List of validation errors|< [ValidationError](#validationerror) > array|


<a name="valuelog"></a>
### ValueLog
Model for value logs of components


|Name|Description|Schema|
|---|---|---|
|**component**  <br>*optional*  <br>*read-only*|Type of the pertaining component  <br>**Example** : `"SENSOR"`|string|
|**idref**  <br>*optional*  <br>*read-only*|ID of the pertaining component  <br>**Example** : `"5c97dc2583aeb6078c5ab672"`|string|
|**message**  <br>*optional*  <br>*read-only*|Full received MQTT message  <br>**Example** : `""`|string|
|**qos**  <br>*optional*  <br>*read-only*|MQTT Quality of Service  <br>**Example** : `0`|integer (int32)|
|**time**  <br>*optional*  <br>*read-only*|Receive time  <br>**Example** : `""`|string (date-time)|
|**topic**  <br>*optional*  <br>*read-only*|MQTT topic  <br>**Example** : `"sensor/5c97dc2583aeb6078c5ab672"`|string|
|**value**  <br>*optional*  <br>*read-only*|Received value  <br>**Example** : `27.5`|number (double)|


<a name="valuelogstats"></a>
### ValueLogStats

|Name|Schema|
|---|---|
|**average**  <br>*optional*|number (double)|
|**firstLog**  <br>*optional*|[ValueLog](#valuelog)|
|**lastLog**  <br>*optional*|[ValueLog](#valuelog)|
|**maximumLog**  <br>*optional*|[ValueLog](#valuelog)|
|**minimumLog**  <br>*optional*|[ValueLog](#valuelog)|
|**numberLogs**  <br>*optional*|integer (int32)|
|**standardDeviation**  <br>*optional*|number (double)|
|**variance**  <br>*optional*|number (double)|

