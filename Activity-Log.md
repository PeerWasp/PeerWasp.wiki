# Activity Log
The activity log is a user-friendly representation of the application's log file on a very high
level. It collects and shows events that are of interest for the user, as well as operations initiated by
PeerWasp. Thus, it is a very important feedback channel of all kinds of events that occur in the components of the application.

This page discusses the architecture and the components of the activity log. 

## Architecture
The following figure shows the overall architecture of the activity log. There are two main components: a core component, which is responsible for collecting and aggregating events and a GUI component, which displays the ongoing activity to the user.

In summary, events produced by application components and distributed over the message bus are received by collectors. Collectors transform events into messages called activity items, which target the end-user.
The activity items are collected over time in the activity logger and shown to the user in the activity view (GUI).

![Activity Log Architecture Overview](https://github.com/PeerWasp/PeerWasp/blob/master/documentation/activity_logger.png)

### Core
#### Collectors
Collectors subscribe to the message bus respectively to events distributed over the message bus. There exist multiple collectors for the various events published by components, e.g. `UserManagerCollector` for events related to user management or `FileManagerCollector` for events related to file operations. There is also a general purpose collector for general messages that are not directly related to any specific kind of component or event (`GeneralMessageCollector`).

Each collector transforms the event information into an `ActivityItem`, i.e. title, description and type. The items are then added to the list of items in the `ActivityLogger`, which receives items from all collectors.

The set of collectors form the `ActivityConfiguration`. This configuration object holds references to each collector instance at run-time. It is mainly a helper class which stores context and allows creating all collectors at once and automatically using dependency injection.

#### Activity Logger
The`ÀctivityLogger` stores `ActivityItem`s during the application lifetime. Thus, it can be considered as the sink in which all events of interest are collected eventually. In order to limit memory consumption, the number of items which are stored in the logger is limited to the last 100 items (`MAX_ITEMS` constant). If more items are added, the oldest items are discarded (FIFO concept).

The log file provides more information in case the user needs information that is already discarded due to too many items or if more detailed information is desired.

### GUI (Activity View)
The activity window (stage) is initialized and loaded by the `ActivityStage` class in response to the user who opens the window using the tray menu. 

The `ActivityController` and the JavaFX code in `/resources/view/activity/Main.fxml` are responsible for presenting the list of `ActivityItem`s to the user. The former is responsible for filtering and sorting items and the latter is responsible for the layout and displaying the list of items. Furthermore, the controller interconnects to the core by binding to the list of items provided by the `ActivityLogger`.

The layout of individual activity items is determined by the `ActivityItemCell`.

## Extending the Activity Log
If additional events are desired, the following steps should be followed in order to extend the activity log:
1. create a message listener interface that specifies the events that are published by the component
2. create a collector implementing the message listener interface
3. the collector should transform received messages into `ActivityItem`s.
4. Add a reference to the `ActivityConfiguration` (getter and setter with `@Inject` annotation)
