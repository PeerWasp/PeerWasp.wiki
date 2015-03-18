# Activity Log
The activity log is a user-friendly representation of the application's log file on a very high
level. It collects and shows events that are of interest for the user, as well as operations initiated by
the application components. Thus, it is a very important feedback channel of all kinds of events that occur in the components of the application.
This page discusses the architecture and its components of the activity log. 

## Architecture

### Core
![Activity Log Architecture Overview](https://github.com/Hive2Hive/PeerBox/blob/master/documentation/activity_logger.png)

#### Activity Logger
The`ÀctivityLogger` stores all `ActivityItem`s during the application lifetime. Thus, it can be considered as the sink in which all events of interest are collected eventually. In order to limit memory consumption, the number of items which are stored is limited to the last 100 items (`MAX_ITEMS` constant). If more items are added, the oldest items are discarded (FIFO concept).
 
#### Collectors
### GUI
The activity window (stage) is initialized and loaded by the `ActivityStage` class in response to the user who opens the window using the tray menu. 
The `ActivityController` and the JavaFX code in `/resources/view/activity/Main.fxml` are responsible for presenting the list of `ActivityItem`s to the user. The former is responsible for filtering and sorting items and the latter is responsible for the layout and displaying the list of items. 
Furthermore, the controller interconnects to the core by binding to the list of items provided by the `ActivityLogger`.
The layout of individual activity items is determined by the `ActivityItemCell`.


