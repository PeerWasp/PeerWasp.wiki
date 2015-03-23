## Event Handler Overview
For the sake of completeness we provide an exhaustive list on all event handlers in `Action`. It should be clear on a first glance to which events the handlers belong. Further information about the various kinds of events can be found [[here|List-of-file-events]].

* Local event handlers: Handle events produced by the file system and observed by the `FolderWatchService`:
 * `handleLocalCreateEvent()`
 * `handleLocalUpdateEvent()`
 * `handleLocalDeleteEvent()`
* Remote event handlers: Handle events obtained from Hive2Hive.
 * `handleRemoteCreateEvent()`
 * `handleRemoteUpdateEvent()`
 * `handleRemoteDeleteEvent()`
 * `handleRemoteMoveEvent(Path moveTarget)`
* Handlers of special events:
 * `handleLocalHardDeleteEvent()`: Triggered by the user if a file has to be removed from the network. This happens using the PeerWasp context menu options in the Windows Explorer or in the Synchronization View.

 * `handleLocalMoveEvent(Path moveTarget)`: Triggered by the State Machine if a delete and a create event on two different files are recognized as a single rename or move operation on the local hard disk.