File event aggregation is a core concept in PeerWasp. The idea behind file event aggregation is to consider a sequence of timely close events as a single event and, therefore, trigger a single operation when the aggregation concludes.

***

* [[Why we aggregate events|file-event-aggregation#why-we-aggregate-events]]
* [[How it works in a nutshell|file-event-aggregation#how-it-works-in-a-nutshell]]
* [[Implementation|file-event-aggregation#implementation]]
  * [[Event sources|file-event-aggregation#event-sources]]
  * [[FileEventManager|file-event-aggregation#fileeventmanager]]
  * [[State Machine|file-event-aggregation#state-machine]]
  * [[ActionExecutor|file-event-aggregation#actionexecutor]]

***

#Why we aggregate events

**There are many events**
because the user has complete control over the files synchronized with PeerWasp. It is therefore possible that a user continuously manipulates files. Imagine cases where a user for example downloads a file directly into the PeerWasp folder, or creates a continuously growing log file. In such cases, the file system tends to produce a vast amount of modify events. Without event aggregation, each of these events is eventually forwarded to Hive2Hive. Hive2Hive creates a new version of the file for each update event. Since Hive2Hive stores the complete file and not just the changes to the previous one, the network experiences a huge load for growing files. Patently, the replication of the data onto other nodes aggravates the issue additionally.

**Related events**
that form a single operation are not rare. The file system only supports the very basic events create, delete, and modify. If a user moves a file, a delete and a create are reported instead. The file event aggregation makes it possible to find such event pairs, detect a move and initiate a move in Hive2Hive. Without the file event aggregation, the delete and create events would be directly forwarded to Hive2Hive. This leads to an unnecessary file upload and, since the file is considered to be new, no previous versions are preserved.

**Real-time user experience**
is a design goal of PeerWasp to handle file events as fast as possible and prevent long delays between a user interation and the desired operation. That's the reason why we preferred to aggregate events over doing periodic recursive folder comparisons between the local file system and the network.

#How it works in a nutshell
File event aggregation is done in a very intuitive manner. The `long PeerWaspConfig` defines an aggregation time span in milliseconds. Each `Action` has a timestamp which is updated every time an event occurs. If the difference between the current time and this timestamp is longer than the aggregation time span (i.e. no event occured for at least this time), the operation is considered as ready to be executed.

These outstanding file operations are maintained using an `FileComponentQueue`, which orders the corresponding `FileComponents` by their timestamp (or "age" for that matter). It always considers the first (or oldest) element in the queue to determine if a new operation is ready to be executed. Otherwise, it just waits until the missing time for the oldest element to get ready expires and checks again if it is allowed to start an execution.

#Implementation
This section shows the different stages of the file event aggregation.

![event aggregation](https://github.com/Hive2Hive/PeerBox/blob/master/documentation/event_aggregation.png)

##Event sources
The `FolderWatchService` reports file events from the file system. The `MessageBus` is used by Hive2Hive and GUI components to publish events. A list of events is accessible [[here|List-of-file-events]].

##FileEventManager
The `FileEventManager` has a reference to the `FileTree` which represents the hierarchy of folders and files in the user's PeerWasp domain as `FileComponents`. The `FileTree` is used to receive the file's `FileComponent` and forward the event to it's State Machine. Detailed information about the `FileEventManager` is provided [[here| fileeventmanager]].

##State Machine
The "State machine" for each file is an umbrella term covering  an instance of a class extending `AbstractActionState`, which defines the current state of the file, and an instance of `Action` to maintain the state. More detailed, the `Action` instance forwards the event to it's `AbstractActionState currentState` instance variable to perform state-specific event handling. This includes updating hashes, attaching or detaching `FileComponents` from the `FileTree`, putting the `FileComponent` into the `fileComponentQueue` of the `FileEventManager`, and so on. Finally, the `currentState` is changed to a new state, defined by the event and the previous `currentState. The state machine is documented [[here| State-Machine]].

##ActionExecutor
The `ActionExecutor` checks periodically the `fileComponentQueue`, is outstanding operations are ready to be executed. Ready means in this context that the timestamp indicating the last file event has a minimal age. More information about the `ActionExecutor` is provided [[here|ActionExecutor]].

***

Next page: [[List of file events|List-of-file-events]]
