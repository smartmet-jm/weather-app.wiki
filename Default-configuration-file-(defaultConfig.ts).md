This page describes default configuration file's Jamaica related content

# warnings
| Parameter | Value type |  Mandatory | Description |
| --- | --- | --- | --- |
| number_of_days | integer | false | How many days are taken into account when visualizing warnings. Default: 5. |
| map_height | integer | true | Defines the height of the map view in pixels. |
| datasources | Array (see below) | true | Define all used datasources. |
| default_datasource_index | integer | false | Which datasource is selected as default. Default value 0. |
| show_selectors | boolean | false | Is datasource selectors shown? Can't change datasource from UI if false. Default: true. |
| selectors | Array (see below) | false | Selector configurations. Default: empty list. |

This table describes configuration's first level.

## datasources
| Parameter | Value type | Default value | Mandatory | Description                                                                            |
| --- | --- | -- | --- |----------------------------------------------------------------------------------------|
| id | integer | 0 | true | Define datasource ID which can be used when referring to a datasource. Must be unique. |
| url | String | TODO | true | CAP datasource url with parameters. Description of url options below.                  |
| url_icons | String | fmi | true | ID for which icon set to use. Icons are included in the project.                          |

This table describes datasources -parameter in base configuration.

CAP datasource url options: TODO

## Selectors
| Parameter | Value type | Mandatory | Description |
| --- | --- | --- | --- |
| show_selector | boolean | false | Show selector for own location. Default: false. |
| use_datasources | Array | true | Which datasources are shown when own location selector is selected. |
| is_own_location | boolean | false | Is this selector showing located location - uses located location name. Default: false. |
| name | Array (see below) | true | Localized button name. Own location is an exception. |
| zoom_settings | Array (see below) | true | Define zoom-settings when this button is pressed. |

This table describes selectors -parameter in base configuration.

### Name
| Parameter | Value type | Mandatory | Description |
| --- | --- | --- | --- |
| lang | String | true | Language ISO code |
| value | String | true | Severity description in given ISO code |

This table describes name-parameter used in Selectors.

### Zoom settings
TODO

## Legend panel
| Parameter | Value type | Mandatory | Description |
| --- | --- | --- | --- |
| warning_severities | Array (see below) | true | Lists all possible severities in localized format |
| warning_severities_example | Array (see below) | false | Show examples of different warning severities. Default: empty list. |
| warning_icon_legends | Array (see below) | true | Lists all possible warning icon legends |

This table describes Legend panel config's first level.

### Warning severities
| Parameter | Value type | Mandatory | Unique | Description |
| --- | --- | --- | --- | --- |
| severity_level | integer | true | true | Severity level index for example. Not visible in UI. |
| name | Array (see below) | true | true | Localized name of the severity level. Is shown in UI. |
| color | String | true | true | Color code in hex for this severity. Use accessible codes! |

This table describes warning_severities -parameter used in Legend panel.

#### Name
| Parameter | Value type | Mandatory | Description |
| --- | --- | --- | --- |
| lang | String | true | Language ISO code |
| value | String | true | Severity description in given ISO code |

This table describes name-parameter used in warning severities.

### Warning severities example
| Parameter | Value type | Mandatory | Description |
| --- | --- | --- | --- |
| example_index | integer | true | Index of example |
| example_description | Array (see below) | true | Example config |

This table describes warning_severities_example -parameter used in Legend panel.

#### Example description
| Parameter | Value type | Mandatory | Description |
| --- | --- | --- | --- |
| severities | Array (length 4, see below) | true | List of severity levels for each 6 hour period. |
| description | String | true | Text which describes example's severity levels. |

This table describes example description -parameter used in Warning severities example

##### Severities
| Parameter | Value type | Mandatory | Description |
| --- | --- | --- | --- |
| level | Integer | true | One of the severity levels described in Warning severities. |

This table describes severities -parameter used in Example.

### Warning icon legends
Each warning icon needs to be listed so warning icon is shown with first warning level color above no warnings -level. There also  needs to be a short 
description of the warning. "No active warnings" -text is shown if there are no warnings listed. If datasources use different icons, define icon listing for 
each datasource with different icons.

| Parameter | Value type | Mandatory | Description |
| --- | --- | --- | --- |
| title | Array | true | Heading of the legend list |
| datasource_id | integer | true | Id to the datasource in datasource selector configuration. |

This table describes warning icon legends -configuration.

#### Title
| Parameter | Value type | Mandatory | Description |
| --- | --- | --- | --- |
| lang | String | true | Language ISO code |
| value | String | true | Severity description in given ISO code |

This table describes title-parameter used in Datasource warnings icon legends.
