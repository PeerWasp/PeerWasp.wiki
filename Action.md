## Event Handling in `Action`
`Action` has a handler for each file event handled using the State Machine. In general, `Action` handles the events in the following manner.

1. It acquires a lock on it's own `lock` instance variable, such that new events cannot interfere with the current handling.
2. a) If the `Action` is currently executing (i.e. a Hive2Hive operation is started and did not conclude yet), the `nextState` is adjusted depending on the current value of `nextState` and the handled event. If necessary, the `changedWhileExecuted` flag is set to true.
2. b) If the action is currently NOT executing, which can be considered as the default case, the event is completely handled on the `currentState`. For this purpose, `currentState.handle_WhateverEvent_()` is called.
3. Finally, the lock is released.

## Event Handler Overview
For the sake of completeness we provide an exhaustive list on all event handlers in Action.java.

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


Imagine a file which is locally created and uploaded to the network. While the upload is still ongoing, the file is modified. The reasonable handling of this case it to wait until the initial upload is successfull, and then trigger the update operation. This means, we need a way to modify the next state a file transitions to such that it is aware of the modification and initiates a new upload operation.  As discussed in TODO, `Action` maintains two states, the `AbstractActionState currentState` and the `AbstractActionState nextState`. This is because the state of a file is finally changed when a network operation corresponding to the current state of a file finished successfully. As soon as other events occur during the execution of the aforesaid operation, they have to be handled as if the operation is already finished. 
 * `handleLocalMoveEvent(Path moveTarget)`: Triggered by the State Machine if a delete and a create event on two different files are recognized as a single rename or move operation on the local hard disk.