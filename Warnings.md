Warnings -view visualizes warnings on a map. Warnings are parsed from CAP-format aka Common Alerting Protocol.

UI shows warnings in two sections: map view and text listing.

## General components
### Warning datasource selectors
On the top of the map view there are controls for selecting which warning datasources are shown on map and text list. Datasources are defined in configuration 
file. Each selector can have multiple datasources. First on the left is for selected location and it's mandatory. Rest of the selectors are in custom order.

### Last updated
The date when warnings were last updated is shown.

### Show legend
Information button opens legend panel.

## Map view
Map view shows parsed warning objects on map. Background map is using native map libraries. If user is located to a certain 
location by locate -function or by searching a location, that location is shown on the map.

![IMG_0058](https://github.com/user-attachments/assets/4df3e37c-bc17-44b1-8bf5-b7098a154527)

### Date selectors
User can select which date's warnings are shown from the day selector. Each day selector show date of week in short format, date in localized format
which is selected in app settings. There is also a bar in the day selector which shows worst case warning coloring for each 6 hour timestep during that day.
Changing date will show selected date's warnings in map view. Number of dates is can be 1-n. Date selector panel is scrollable if there is more dates that 
can fit on the screen.

### Own location
Own location marker is positioned in two different ways. If user presses locate -button from top left corner - position marker to where user is located to. 
If user searches or selects a location from list - position marker to that location. So marker positioning works the same as in main Map -view.

### Warning type filters
There are selectors for each warning type so user can select which type of warnings are shown on the map. Warning selectors are shown in single left aligned 
line which is scrollable in case all selectors don't fit on screen. Selectors are ordered primarily in severity order (highest severity on left) and alphabetical order as secondary order.

## Text list
Text list shows warnings for selected datasource for the next X days (number of days is defined in configuration). Warnings are show in categories where 
worst case warning is on the top. Otherwise warnings are in alphabetical order starting from A.

Each warning category is an accordion which can be opened of closed. While closed, category icon is shown with highest severity. Each day is visualized so 
it shows when warnings of that category are valid. Warning category name and validity is also in text format. When category accordion is open, it lists all 
warnings which are valid in visualized period (in the picture it's 5 days). Warnings are listed in chronological order starting from earliest warning. More 
information (description etc) is shown for each warning.

![IMG_0059](https://github.com/user-attachments/assets/fa54c994-bff4-4ac7-bb5d-891f68f4a77c)
![IMG_0060](https://github.com/user-attachments/assets/4e1ebea3-3f23-405e-99a4-9cf1a27a4092)

## Legend
Legend panel opens from info-button and slides open from bottom of the screen. Panel lists all possible warning colors with descriptions. Possible examples 
are configured in configuration. Only icons of warnings which are included in the CAP-message are listed. Warning icon description listings show icon and 
its localized description and these listings are configured in configuration file.

# Parsing CAP-data and viewing it on UI
## Parsing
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


## CAP -fields on UI
### Alert
| Parameter      | Description    |
|----------------|----------------|
| Message ID     | Not visualized |
| Sender ID      | Not visualized |
| Sent Date/Time | Not visualized |
| Message status | Not visualized |
| Message type   | Not visualized |
| Scope          | Not visualized |

TODO: image

### Info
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

### Resource
| Parameter   | Description     |
|-------------|-----------------|
| Description | Not visualized  |
| MimeType    | Not visualized  |

### Area
| Parameter        | Description       | Optional CAP field |
|------------------|-------------------|--------------------|
| Area description | Not visualized    | No                 |
| Area polygon     | Visualized on map | Yes                |
| Area circle      | Visualized on map | Yes                |

# Links
- CAP format definition: http://docs.oasis-open.org/emergency/cap/v1.2/CAP-v1.2-os.html
