The State Machine is an important component of the PeerWasp core. It is used to provide a state for each file in the user's PeerWasp folder to decide how upcoming file events have to be handled.

The State Machine is implemented using the [state pattern](http://en.wikipedia.org/wiki/State_pattern). The roles of the state pattern are hold by the following classes:
* Context: Action.java
* State: AbstractActionState.java
* Concrete State: All other states, like LocalCreateState.java

## The State Machine in the bigger picture
There is a State Machine for each file, and the state of the file is defined in `AbstractActionState Action.currentState`. Files and folders are represented in PeerWasp using the interface `FileComponent`, and its implementations `FileLeaf` (files) and `FolderComposite` (folders). Where as `FileComponents` represent the file in the `FileTree` with a path, a content hash, children in case of a folder, and so on, `Action` is only used to make the `FileComponent` compatible with the State Machine and seperate the state transitions and event handling from the main `FileComponent` object. Hence, a state transition actually happens on the `currentState` in the `Action` of a particulat `FileComponent`. To prevent tedious formulations, we just talk about the "state of a file" through out this section.
## States
The State Machine defines the following 8 states for files:
* `InitialState`: Used for new, locally created files, and for soft-deleted files.
* `EstablishedState`: Used as a default if no unhandled events exist for a file.
* `LocalCreateState`: Used for new, locally created files, after the local create event was handled in the `InitialState` but before the upload to Hive2Hive completes.
* `LocalUpdateState`: Used for previously uploaded files, whose content changed locally.
* `LocalMoveState`: Used for locally moved or renamed files.
* `RemoteCreateState`: Used for files which have been remotely created but do not exist yet locally.
* `RemoteUpdateState`: Used for uploaded files which changed remotely.
* `LocalHardDeleteState`: Used for files that have been hard-deleted by the user, i.e. deleted with the intention to remove them completely from the Hive2Hive network.

## State changing policy
The table below summarizes all transitions defined in the State Machine depending on the current state (on the left hand side) and the event (on the top). The table can be read the following way: Where the row of a state and the column of an event intersect, the end state of the transition is defined. The abbreviations are explained on the left side as well.

There is a default handling for most events defined in the `AbstractActionState`. Some states override this handling, shown with an emphasized black font. The others (grey italic font) use the default handling. The small numbers indicate special cases and are explained below.

![all transitions](https://github.com/Hive2Hive/PeerBox/blob/master/documentation/state_machine.PNG)

1. In the `RemoteCreateState`, a local create event is expected since a file is downloaded and locally "created".
2. This is a conflict. The file from the network has a higher priority, hence we stay in the `RemoteCreateState`. The local version of the file is renamed and automatically put into `LocalCreateState` due to the local create event produced by the rename operation
3. The file was remotely moved after it has been remotely created. Handle it as a remote create event at the destination of move operation to download the file. This file is not relevant anymore, hence the transition into the `InitialState`.
4. This is a classic case of a conflict, as the same file was modified locally and remotely concurrently from the systems perspective. We stay in `RemoteUpdateState`, as the remote file has the higher priority. The local version is moved, leading to a local create event.
5. Similar to case 3), the file was remotely moved after it was remotely updated. Handle it as a remote update at the destination of the move operation to download the file. This file is not relevant anymore
**6. To be removed.**
7. If a remote hard-delete event happens on a file in the `LocalMoveState`, a local create event is issued instead at the destination of the move. This can be done since the file is not known in the network anymore due to the delete operation.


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

## Common operations
This section illustrates the default handling of the most common events and state transitions in a simple way. For this reason, the events are considered to occur in isolation, without other events interfering with the current handling. Thus, all state transitions are applied to the `currentState` and not to the `nextState`. Once an operation is successful, the final transition happens. In this case, the `Action.currentState`  is set to the value of `Action.nextState`. This means, that the default value of `nextState` is always set to what is expected in case of a clean execution without any distracting events. To prevent tedious formulations in the following paragraphs, we speak of state transitions on `Action`, even though the actual transition occurs on the instance variable `AbstractActionState Action.currentState`

### Locally add a file
An `Action` is created for this file and is in the `InitialState` (INIT) by default. The local create event (lc) leads to a transition into the `LocalCreateState` (LC). When the file is successfully added to Hive2Hive, i.e. no `ExecutionException` is thrown, the `Action.currentState`  is set to the value of `Action.nextState`. In our case, this is the `EstablishedState`.

![transitions when adding a file locally](https://github.com/Hive2Hive/PeerBox/blob/master/documentation/localcreate.PNG)

### Locally soft-delete a file (remove from selective synchronization)
The `Action` is assumed to be in the `EstablishedState` (EST). The event leads to a transition into the `InitialState` (INIT). No network-sensitive operation has to be done.

![local soft-delete illustration](https://github.com/Hive2Hive/PeerBox/blob/master/documentation/softdelete.PNG)

### Locally update a file
The `Action` is in the `EstablishedState` (EST), receives a local update event (lu), and transitions to the `LocalUpdateState` (LU). When the upload of the new file version is successful, the action transitions back to the `EstablishedState`.

![local update illustration](https://github.com/Hive2Hive/PeerBox/blob/master/documentation/localupdate.PNG)

### Locally hard-delete a file (remove it completely from the network)
The `Action` is in the `EstablishedState` (EST), receives a local hard delete event (ldh) and transitions into the `LocalHardDelete` (LHD) state. Since this event is not triggered by the file removal, the corresponding file has be removed now. This triggers another local delete event (ld), which does not lead to a transition. After deleting the file from the Hive2Hive network, the `Action`'s state changes theoretically to the `InitialState` (INIT). Since the object is not in the `FileTree` anymore and no further references to this action are expected, the change should have no relevance.

![local hard-delete illustration](https://github.com/Hive2Hive/PeerBox/blob/master/documentation/localharddelete.PNG)

### Locally move a file
The `Action` of the source file of the move operation is in the `EstablishedState` (EST) and experiences a local delete event (ld), the deleted file is memorized in `SetMultimap<String, FileComponent> FileTree.deletedByContentHash` mapping `FileComponent`s to content hashes as a possible candidate for a move operation. The `Action` itself is in the `InitialState` (INIT) as if a simple soft-delete occured. 

The destination file of the move operation is created and hence, its `Action` is in the `InitialState` (INIT), where the local create event (lc) is handled. The State Machine distinguishes between ordinary create and more complex move operations at this point. Since there is a matching move candidate in the previously mentioned `SetMultimap` (matching means the content hashs are equal and the differences of the two `AtomicLong Action.timestamp`s are minimal), a move operation is detected. In PeerWasp, move operations are generally performed on the source file. Hence, the handler calls the `handleLocalMoveEvent(Path target)` method on the source file's `Action` to signal a local move event (lm). The source file then transitions from the `InitialState` (INIT) to the `LocalMoveState` (LM) and invokes the corresponding Hive2Hive operation to transmit the move to the network. The destination file of the move operation (the one, on which the local create event was observed) is not relevant anymore, since the source was moved accordingly in the `FileTree`. Hence, the local create event (lc) can be ignored.

![local move illustration](https://github.com/Hive2Hive/PeerBox/blob/master/documentation/localmove.PNG)

### File is added remotely
A remote create event (rc) occurs and the `Action` for this file is created. Thus, the event is handled in the `InitialState` (INIT), leading to a transition into the `RemoteCreateState`. The file is downloaded from the network. Once the download is complete, the action changes into the `EstablishedState` (EST). This operation always leads to a local create event (lc) since a new file appears in the file system. The local create event can occur either before or after the operation is considered as concluded, as the timing of this events is non-deterministic. As it does not change either of `RemoteCreateState` (RC) or `EstablishedState` (EST), the timing does not matter in this case at all.

![remote add illustration](https://github.com/Hive2Hive/PeerBox/blob/master/documentation/remotecreate.PNG)

### File is updated remotely
This event is handled equally as the remote create. The only difference is that the `Action` is assumed to be in the `EstablishedState` (EST) already, and then transitions into the `RemoteUpdateState` (RU) if a remote update event (ru) occurs. When the download of the new version conclues, the `EstablishedState` (EST) is restored. Again, there might occur a local update event (lu) in both states, depending on the sequence of the events. In the worst case, this triggers a local update operation. Since Hive2Hive compares the file contents in this case and aborts if nothing has changed, this is not a severe issue.
![remote update illustration](https://github.com/Hive2Hive/PeerBox/blob/master/documentation/remoteupdate.PNG)

### File is moved remotely
A remote move does not require any kind of network interactive operation, but only a local move. As this handling is straight forward, no particular state is required. Before the file is moved on the harddisk, the `FileComponent` of the file is moved in the `FileTree`. This has the convenient side effect that the delete and create event (ld/lc) introduced by the move operation on the file system are not mistaken as a local move operation. This is because the `Action` on which the local create event (lc) occurs is not in the `InitialState` (but e.g. in the `EstablishedState`, in which the handling of the local create event has no effect), and the source file is already removed from the `FileTree`.

![remote update illustration](https://github.com/Hive2Hive/PeerBox/blob/master/documentation/remoteupdate.PNG)

### File is hard-deleted remotely
This event (rd) corresponds to a hard-delete on another device. Thus, the file has to be removed from the network and all devices. Since there results no network interaction from the handling of this event, there is no "RemoteDeleteState". Instead, the file is just removed from the file tree and the hard disk. The end state is set to `InitialState`.

![remote delete illustration](https://github.com/Hive2Hive/PeerBox/blob/master/documentation/remotedelete.PNG)
