> This page describes Warnings-view functionality and configuration.

Warnings -view visualizes warnings on a map. Warnings are parsed from CAP-format aka Common Alerting Protocol.

## User interface
UI shows warnings in two sections: map view and text listing.

### General components
#### Warning datasource selectors
On the top of the map view there are controls for selecting which warning datasources are shown on map and text list. Datasources are defined in configuration 
file. Each selector can have multiple datasources. First on the left is for selected location and it's mandatory. Rest of the selectors are in custom order.

#### Last updated
The date when warnings were last updated is shown.

#### Show legend
Information button opens legend panel.

### Map view
Map view shows parsed warning objects on map. Background map is using native map libraries. If user is located to a certain 
location by locate -function or by searching a location, that location is shown on the map.

#### Date selectors
User can select which date's warnings are shown from the day selector. Each day selector show date of week in short format, date in localized format
which is selected in app settings. There is also a bar in the day selector which shows worst case warning coloring for each 6 hour timestep during that day.
Changing date will show selected date's warnings in map view. Number of dates is can be 1-n. Date selector panel is scrollable if there is more dates that 
can fit on the screen.

#### Own location
Own location marker is positioned in two different ways. If user presses locate -button from top left corner - position marker to where user is located to. 
If user searches or selects a location from list - position marker to that location. So marker positioning works the same as in main Map -view.

#### Warning type filters
There are selectors for each warning type so user can select which type of warnings are shown on the map. Warning selectors are shown in single left aligned 
line which is scrollable in case all selectors don't fit on screen. Selectors are ordered primarily in severity order (highest severity on left) and alphabetical order as secondary order.

### Text list
Text list shows warnings for selected datasource for the next X days (number of days is defined in configuration). Warnings are show in categories where 
worst case warning is on the top. Otherwise warnings are in alphabetical order starting from A.

Each warning category is an accordion which can be opened of closed. While closed, category icon is shown with highest severity. Each day is visualized so 
it shows when warnings of that category are valid. Warning category name and validity is also in text format. When category accordion is open, it lists all 
warnings which are valid in visualized period (in the picture it's 5 days). Warnings are listed in chronological order starting from earliest warning. More 
information (description etc) is shown for each warning.

### Legend
Legend panel opens from info-button and slides open from bottom of the screen. Panel lists all possible warning colors with descriptions. Possible examples 
are configured in configuration. Only icons of warnings which are included in the CAP-message are listed. Warning icon description listings show icon and 
its localized description and these listings are configured in configuration file.

## Parsing CAP-data and viewing it on UI
### Parsing
Parse all mandatory and some optional fields from CAP-messages.

Other parsing rules:

| Parameter             | Action                                                                  |
|-----------------------|-------------------------------------------------------------------------|
| Alert.Status          | Parse messages with code value: Actual                                  |
| Alert.MsgType         | Ignore message with code value: Ack, Error                              |
| Alert.Score           | Parse messages with code value: Public                                  |
| Info.Category         | Parse messages with code value: Met                                     |
| Info.Event            | Type of warning, compare to fixed list of types to map correct icon etc. Event types defined in here: https://alerts.fmi.fi/cap/profile/current/#event |
| Info.Urgency          | Parse messages with code value: Immediate, Expected, Future             |
| Info.Severity         | Ignore message with code value: Unknown                                 |
| Resource.ResourceDesc | Accept only text. Possibly field can be ignored...                      |
| Resource.MimeType     | Accept only plain? Possibly field can be ignored...                     |
| Area.Polygon/Circle   | Ignore messages without polygon or circle.                              |

List of Info.Event texts:

| Text  | Value |
|-------|-------|
| TODO: | TODO: |


### CAP -fields on UI
#### Alert
| Parameter      | Description    |
|----------------|----------------|
| Message ID     | Not visualized |
| Sender ID      | Not visualized |
| Sent Date/Time | Not visualized |
| Message status | Not visualized |
| Message type   | Not visualized |
| Scope          | Not visualized |

TODO: image

#### Info
| Parameter      | Description     | Optional CAP field |
|----------------|-----------------|--------------------|
| Event Category | Not visualized  | No                 |
| Event Type     | Not visualized  | No                 |
| Urgency        | Not visualized  | No                 |
| Severity       | See image below | No                 |
| Certainty      | Not visualized  | No                 |
| Description    | See image below | Yes                |
| Effective      | See image below | Yes                |
| Expires        | See image below | Yes                |

TODO: image

#### Resource
| Parameter   | Description     |
|-------------|-----------------|
| Description | Not visualized  |
| MimeType    | Not visualized  |

#### Area
| Parameter        | Description       | Optional CAP field |
|------------------|-------------------|--------------------|
| Area description | Not visualized    | No                 |
| Area polygon     | Visualized on map | Yes                |
| Area circle      | Visualized on map | Yes                |

## Configuration options
| Parameter | Value type |  Mandatory | Description |
| --- | --- | --- | --- |
| number_of_days | integer | false | How many days are taken into account when visualizing warnings. Default: 5. |
| map_height | integer | true | Defines the height of the map view in pixels. |
| datasources | Array (see below) | true | Define all used datasources. |
| default_datasource_index | integer | false | Which datasource is selected as default. Default value 0. |
| show_selectors | boolean | false | Is datasource selectors shown? Can't change datasource from UI if false. Default: true. |
| selectors | Array (see below) | false | Selector configurations. Default: empty list. |

This table describes configuration's first level.

### Datasources
| Parameter | Value type | Default value | Mandatory | Description                                                                            |
| --- | --- | -- | --- |----------------------------------------------------------------------------------------|
| id | integer | 0 | true | Define datasource ID which can be used when referring to a datasource. Must be unique. |
| url | String | TODO | true | CAP datasource url with parameters. Description of url options below.                  |
| url_icons | String | fmi | true | ID for which icon set to use. Icons are included in the project.                          |

This table describes datasources -parameter in base configuration.

CAP datasource url options: TODO

### Selectors
| Parameter | Value type | Mandatory | Description |
| --- | --- | --- | --- |
| show_selector | boolean | false | Show selector for own location. Default: false. |
| use_datasources | Array | true | Which datasources are shown when own location selector is selected. |
| is_own_location | boolean | false | Is this selector showing located location - uses located location name. Default: false. |
| name | Array (see below) | true | Localized button name. Own location is an exception. |
| zoom_settings | Array (see below) | true | Define zoom-settings when this button is pressed. |

This table describes selectors -parameter in base configuration.

#### Name
| Parameter | Value type | Mandatory | Description |
| --- | --- | --- | --- |
| lang | String | true | Language ISO code |
| value | String | true | Severity description in given ISO code |

This table describes name-parameter used in Selectors.

#### Zoom settings
TODO

### Legend panel
| Parameter | Value type | Mandatory | Description |
| --- | --- | --- | --- |
| warning_severities | Array (see below) | true | Lists all possible severities in localized format |
| warning_severities_example | Array (see below) | false | Show examples of different warning severities. Default: empty list. |
| warning_icon_legends | Array (see below) | true | Lists all possible warning icon legends |

This table describes Legend panel config's first level.

#### Warning severities
| Parameter | Value type | Mandatory | Unique | Description |
| --- | --- | --- | --- | --- |
| severity_level | integer | true | true | Severity level index for example. Not visible in UI. |
| name | Array (see below) | true | true | Localized name of the severity level. Is shown in UI. |
| color | String | true | true | Color code in hex for this severity. Use accessible codes! |

This table describes warning_severities -parameter used in Legend panel.

##### Name
| Parameter | Value type | Mandatory | Description |
| --- | --- | --- | --- |
| lang | String | true | Language ISO code |
| value | String | true | Severity description in given ISO code |

This table describes name-parameter used in warning severities.

#### Warning severities example
| Parameter | Value type | Mandatory | Description |
| --- | --- | --- | --- |
| example_index | integer | true | Index of example |
| example_description | Array (see below) | true | Example config |

This table describes warning_severities_example -parameter used in Legend panel.

##### Example description
| Parameter | Value type | Mandatory | Description |
| --- | --- | --- | --- |
| severities | Array (length 4, see below) | true | List of severity levels for each 6 hour period. |
| description | String | true | Text which describes example's severity levels. |

This table describes example description -parameter used in Warning severities example

###### Severities
| Parameter | Value type | Mandatory | Description |
| --- | --- | --- | --- |
| level | Integer | true | One of the severity levels described in Warning severities. |

This table describes severities -parameter used in Example.

#### Warning icon legends
Each warning icon needs to be listed so warning icon is shown with first warning level color above no warnings -level. There also  needs to be a short 
description of the warning. "No active warnings" -text is shown if there are no warnings listed. If datasources use different icons, define icon listing for 
each datasource with different icons.

| Parameter | Value type | Mandatory | Description |
| --- | --- | --- | --- |
| title | Array | true | Heading of the legend list |
| datasource_id | integer | true | Id to the datasource in datasource selector configuration. |

This table describes warning icon legends -configuration.

##### Title
| Parameter | Value type | Mandatory | Description |
| --- | --- | --- | --- |
| lang | String | true | Language ISO code |
| value | String | true | Severity description in given ISO code |

This table describes title-parameter used in Datasource warnings icon legends.

## Links
- CAP format definition: http://docs.oasis-open.org/emergency/cap/v1.2/CAP-v1.2-os.html
