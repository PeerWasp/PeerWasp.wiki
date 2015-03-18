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


