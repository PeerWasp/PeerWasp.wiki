# Activity Log
The activity log is a user-friendly representation of the application's log file on a very high
level. It collects and shows events that are of interest for the user, as well as operations initiated by
the application components. Thus, it is a very important feedback channel of all kinds of events that occur in the components of the application.

This page discusses the architecture and its components of the activity log. 

## Architecture
The following figure shows the overall architecture of the activity log. There are two components: a core component which is responsible for collecting and aggregating events and a GUI component which displays the ongoing activity to the user.

In summary, events produced by application components and distributed over the message bus are received by collectors. Collectors transform events into messages called activity items, which target the end-user.
The activity items are collected over time in the activity logger and shown to the user in the activity view (GUI).

![Activity Log Architecture Overview](https://github.com/Hive2Hive/PeerBox/blob/master/documentation/activity_logger.png)

### Core
#### Collectors
Collectors subscribe to the message bus respectively events distributed over the message bus. Thus, there are multiple collectors for the various events published by components (e.g. `UserManagerCollector` and `FileManagerCollector`). There is also a general purpose collector for general messages that are not directly related to any specific kind of component or event (`GeneralMessageCollector`).

Each collector transforms the event information into an `ActivityItem` and specifies the type (information or warning). The items are then added to the list of items in the `ActivityLogger`.

The set of collectors form the `ActivityConfiguration`. This configuration object holds references to each collector instance. It is mainly a helper class which allows creating all collectors at once using dependency injection.

#### Activity Logger
The`ÀctivityLogger` stores `ActivityItem`s during the application lifetime. Thus, it can be considered as the sink in which all events of interest are collected eventually. In order to limit memory consumption, the number of items which are stored in the logger is limited to the last 100 items (`MAX_ITEMS` constant). If more items are added, the oldest items are discarded (FIFO concept).

The log file provides more information in case the user needs information that is already discarded due to too many items or if more detailed information is desired.

### GUI (Activity View)
The activity window (stage) is initialized and loaded by the `ActivityStage` class in response to the user who opens the window using the tray menu. 

The `ActivityController` and the JavaFX code in `/resources/view/activity/Main.fxml` are responsible for presenting the list of `ActivityItem`s to the user. The former is responsible for filtering and sorting items and the latter is responsible for the layout and displaying the list of items. Furthermore, the controller interconnects to the core by binding to the list of items provided by the `ActivityLogger`.

The layout of individual activity items is determined by the `ActivityItemCell`.
