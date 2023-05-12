> This page contains descriptions of general components which are used in several pages as well as other general settings and configurations

## Default configuration aka defaultConfig.ts
Default configuration is included in the app, but each setting can be overrided by dynamic configuration file somewhere in internet.

| Parameter | Value type | Description |
| --- | --- | --- |
| dynamicConfig | Object (see below) | Dynamic config settings. |
| location | Object (see below) | Default location settings. |
| map | Object (see below) | Map -view settings. |
| weather | Object (see below) | Weather -view settings. |
| observation | Object (see below) | Observations -view settings. |
| warnings | Object (see below) | Warnings -view settings. |
| settings | Object (see below) | Settings -view settings. |
| announcements | Object (see below) | Application announcements -settings. |
| socialMediaLinks | Object (see below) | Social media -settings. |

### dynamicConfig
| Parameter | Value type | Description |
| --- | --- | --- |
| enabled | Boolean | Is dynamic configuration in use? It will override every defined setting in default config. |
| apiUrl | String (url) | Location of the dynamic configuration |
| interval | Integer | How often (in minutes) dynamic config url is being checked. |

### location
| Parameter | Value type | Description |
| --- | --- | --- |
| default | Object (see below) | Settings for the default location where user is located to when opening application. |
| apiUrl | String (url) | Location where search queries are made to. Autocomplete or similar. |
| keyword | String | Keyword which is used in FMI's Smartmet Server queries. |
| maxRecent | Integer | How many recent locations are shown in app's search history. |
| maxFavorite | Integer | How many favorite locations user can save. |

#### default
| Parameter | Value type | Description |
| --- | --- | --- |
| name | String | Location name. For example in "Stockholm, Sweden" Stockholm is location name. |
| area | String | Area name. For example in "Stockholm, Sweden" Sweden is area name. |
| lat | Double | Latitude of the location. Used in centering of the map. |
| lon | Double | Longitude of the location. Used in centering of the map. |
| id | Integer | ID of the location. Used in TODO: |
| country | String | Country code for the location. Used in TODO: |
| timezone | String | Timezone for the location. Used in TODO: |

### map
These settings are used in Map -view.
| Parameter | Value type | Description |
| --- | --- | --- |
| updateInterval | Integer | How often (in minutes) map data is being refetched. |
| sources | Object (see below) | Data layer data source settings. |
| layers | Array (see below) | Settings for each data layer. |

#### sources
| Parameter | Value type | Description |
| --- | --- | --- |
| XXX | String | XXX is name of the data source and value is url to this datasource. |

#### layers
Layers is an array which contain Objects for each layer. This layer-object is described below.
| Parameter | Value type | Description |
| --- | --- | --- |
| id | Integer (unique) | ID of the layer. For example 1. |
| type | String | Type of layer. Possible values: WMS or Timeseries. Used in how datalayer is handled. |
| name | Object | Name of the layer for each language. Language as key and localized value as value. For example "en: 'Observed and forecasted precipitation, Finland'". |
| sources | Array (see below) | Datasource settings for observations and forecasts. |
| times | Object (see below) | Layer's time settings. |
| tileSize | Integer | Tilesize in pixels. Prefer 1024. |

##### sources
| Parameter | Value type | Description |
| --- | --- | --- |
| source | String | Which datasource setting is used. Defined in map.datasources.XXX. Use XXX as value. |
| type | String | Either 'observation' or 'forecast'. |
| layer | String | Layer's id in dataquery to datasource. Only for WMS-type. |
| customParameters | Object | Possible custom parameters to Geoserver etc. Only for WMS-type. |
| parameters | Array | Array of parameters as Strings. Only for Timeseries-type. |
| keyword | Array of keywords as Strings. Only for Timeseries-type. |

##### times
| Parameter | Value type | Description |
| --- | --- | --- |
| timeStep | Integer | Timestep of the layer in minutes. |
| observation | Integer | Number of timesteps for observations. |
| forecast | Integer | Number of timesteps for forecasts. |

### weather
These settings are used in Weather -view.
Todo:

## User interface

### Location panel
Location panel is used to choose which location is used to fetch weather data. Location panel has Locate-button for using device's own location ability and 
a section for manual location selection from a list of saved or previously searched locations or user can search location with a search string.

TODO: image

#### Locate -button
Pressing Locate-button will ask device to locate it. Location accuracy is totally device dependant. After locating device will deliver coordinates which are 
used to find a name for the location. This name is shown in the location selection -section. If user is located to a location via Locate-button, a small 
pin -icon is shown next to the location name.

#### Location selection -section
This section has the name of location which is selected or where user is located to as well as a Search -button. If user is located to a location via Locate-button, a small
pin -icon is shown next to the location name. Selecting either of those will open the Location selection -view.

##### Location selection -view
This view has elements for showing info panel about view's functions, searching a location with a string, locating user to a location, selecting and editing 
saved locations and a list of previously searched locations.

**Info-button** will open a bottom slider panel bottom which contains help about how different UI elements work.

TODO: image

**Search for a location -input field** uses autocomplete interface to find location names which match search string. Search results are listed 
below the input 
field. User can select a location and/or user can save that location to saved locations -list by selecting star shaped Remember -button on the same row as 
location. Remember -button can also be used to "forget" the saved location so it's not listed in Saved locations -list.

TODO: image

**Find my location -button** works similar as Locate-button. Selecting this will also close Location selection -view.

TODO: image

**My places -section** lists all saved locations. User can select a location from the list and app will close the Location selection -view and set selected 
location as selected location (center map or show weather data for that location for example). User can save that location to saved locations -list by 
selecting star shaped Remember -button on the same row as location. This section is only visible if there is saved locations. There is also a button for 
forgetting all saved locations: Clear all my places.

TODO: image

**Previous searches -section** show a number of previously searched locations. User can select a location from the list and app will close the Location 
selection -view and set selected location as selected location (center map or show weather data for that location for example). User can save that location 
to saved locations -list by selecting star shaped Remember -button on the same row as location. There is also a button for
forgetting all searched locations: Clear all previous searches.

TODO: image

## Configuration
TODO:
