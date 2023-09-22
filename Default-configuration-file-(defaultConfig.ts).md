This page describes default configuration file's Jamaica related content

# warnings.capViewSettings
warnings.useCapView is set to true and capViewSettings has the following options.

| Parameter | Value type | Description |
| --- | --- | --- |
| number_of_days | Integer | How many days are taken into account when visualising warnings. |
| map_height | Integer | Defines the height of the map view in pixels. |
| datasources | Array (see below) | Define all used datasources. |
| initialRegion | Object (see below) | Set initial map settings. |
| mapZoomEnabled | Boolean | Is map zoom enabled |
| mapScrollEnabled | Boolean | Is map pannable |
| includeAreaInTitle | Boolean | Is location name included in the page title |

## datasources
| Parameter | Value type | Description                                                                       |
| --- | --- |----------------------------------------------------------------------------------------|
| id | integer | Define datasource ID which can be used when referring to a datasource. Must be unique. |
| url | String | CAP datasource url with parameters.                  |
| url_icons | String | not implemented... |

## initialRegion
| Parameter | Value type | Description |
| --- | --- | --- |
| latitude | Float | Latitude of the initial center point |
| longitude | Float | Longitude of the initial center point |
| latitudeDelta | Float | Something... |
| longitudeDelta | Float | Something... |