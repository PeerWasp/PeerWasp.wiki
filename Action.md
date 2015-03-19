##Why we need to maintain two states.
`Action` maintains two states concurrently, namely the `AbstractActionState currentState` and the `AbstractActionState nextState`. Once the file event eggregation is finished and the execution is started, the `currentState` cannot be changed until the execution concludes. The reason behind is that the currently running execution has an influence on how future events have to handled. For illustration, consider the following example. Imagine a file which is locally created and uploaded to the network. While the upload is still ongoing, the file is deleted again, because the user accidentially created it. In this case, the `currentState` is of type `LocalCreateState` which is reserved for files which have not been successfully uploaded to the network yet. Handlind a local hard-delete event in this state is straight-forward, as nothing has to be done in the network since the file does not exist there yet per definition. In this case, this is the wrong handling since the upload maybe was already successful and we just didn't receive the confirmation yet. To prevent this inconsistent view between network and local machine, the event has to be memorized and handled after the current operation succeeded. That's what we need the `nextState` for. When an operation succeeds, the `currentState` is always set to the `nextState`. For that matter, the `nextState` is usually of type `EstablishedState`. Returning to our example, the local hard-delete event during execution is applied to the `EstablishedState`, which changes the type of the `nextState` into `LocalHardDeleteState`. Hence, as soon as the upload succeeds, the `Action` realizes the change of the `nextState` and puts it immediately back to the `FileEventManager.fileComponentQueue` to perform the hard-delete.

The reasonable handling of this case it to wait until the initial upload is successfull, and then trigger the update operation. This means, we need a way to modify the next state a file transitions to such that it is aware of the modification and initiates a new upload operation.  As discussed in TODO, `Action` maintains two states, the `AbstractActionState currentState` and the `AbstractActionState nextState`. This is because the state of a file is finally changed when a network operation corresponding to the current state of a file finished successfully. As soon as other events occur during the execution of the aforesaid operation, they have to be handled as if the operation is already finished. 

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

 * `handleLocalMoveEvent(Path moveTarget)`: Triggered by the State Machine if a delete and a create event on two different files are recognized as a single rename or move operation on the local hard disk.