The State Machine is an important component of the PeerWasp core. It is used to provide a state for each file in the user's PeerWasp folder to decide how upcoming file events have to be handled.

The State Machine is implemented using the [state pattern](http://en.wikipedia.org/wiki/State_pattern). The roles of the state pattern are hold by the following classes:
* Context: Action.java
* State: AbstractActionState.java
* Concrete State: All other states, like LocalCreateState.java

## States
The State Machine defines the following 8 states for files:
* InitialState: This state is for two categories of files. The first category is files which are new to the local PeerWasp instance. The first event on a file (evidently a LocalCreateEvent in most cases). is handled in this state. The second category is files which have been soft-deleted, i.e. don't exist on the hard disk anymore, but are still stored in the Hive2Hive network and ready to be downloaded again. Generally, files are not in this state after a event affecting the network has been handled and, therefore, no final operation is defined in this state.
* EstablishedState: Files without pending operations are in the EstablishedState. Thus, there is no final operation to do.
* LocalCreateState: New files not yet uploaded to Hive2Hive are in this state. The final operation consists of starting the corresponding Hive2Hive process to add the file to the network.
* LocalUpdateState: Files which have been uploaded previously, but whose content changed locally. The final operation is to start a Hive2Hive update process for this file.
* LocalMoveState: Locally moved or renamed files are handled equally and use this state. The final operation is to start a move process in Hive2Hive.
* RemoteCreateState: Files which have been remotely created but do not exist yet locally are in this state. The final operation in this state consists of downloading the file from the network. Once the download is complete and the file is moved from the temporary folder to the target directory, the execution completes.
* RemoteUpdateState: Files which have been remotely changed are in this state. The final operation in this state consists of downloading the file from the network. Once the download is complete and the file is moved from the temporary folder to the target directory, the execution completes.
* LocalHardDeleteState: Files in this state have been hard-deleted by the user, i.e. deleted with the intention to remove them completely from the Hive2Hive network.

## State changing policy
The table below summarizes all transitions defined in the State Machine depending on the current state (on the left hand side) and the event (on the top). The table can be read the following way: Where the row of a state and the column of an event intersect, the end state of the transition is defined. The abbreviations are explained on the left side as well.

There is a default handling for most events defined in the `AbstractActionState`. Some states override this handling, shown with and emphasized black font. The others (grey italic font) use the default handling. The small numbers indicate special cases and are explained below.

![all transitions](https://github.com/Hive2Hive/PeerBox/blob/master/documentation/state_machine.PNG)

1. In the `RemoteCreateState`, a local create event is expected since a file is downloaded and locally "created".
2. This is a conflict. The file from the network has a higher priority, hence we stay in the `RemoteCreateState`. The local version of the file is renamed and automatically put into `LocalCreateState` due to the local create event produced by the rename operation
3. The file was remotely moved after it has been remotely created. Handle it as a remote create event at the destination of move operation to download the file. This file is not relevant anymore, hence the transition into the `InitialState`.
4. This is a classic case of a conflict, as the same file was modified locally and remotely concurrently from the systems perspective. We stay in `RemoteUpdateState`, as the remote file has the higher priority. The local version is moved, leading to a local create event.
5. Similar to case 3), the file was remotely moved after it was remotely updated. Handle it as a remote update at the destination of the move operation to download the file. This file is not relevant anymore
**6. To be removed.**
7. If a remote hard-delete event happens on a file in the `LocalMoveState`, a local create event is issued instead at the destination of the move. This can be done since the file is not known in the network anymore due to the delete operation.


## Event Handling in Action.java
Action.java has a handler for each file event handled using the State Machine. In general, Action.java handles the events in the following manner.

1. It acquires a lock on it's own lock instance variable, such that new events cannot interfere with the current handling.
2. a) If the action is currently executing (i.e. a Hive2Hive operation is started and did not conclude yet), the nextState changed depending on the previous nextState and the handled event. If necessary, the changedWhileExecuted flag is set to true.
2. b) If the action is currently NOT executing, which can be considered as the default case, the event is completely handled on the currentState. For this purpose, currentState.handle_WhateverEvent_() is called.
3. Finally, the lock is released.

## Event Handler Overview
For the sake of completeness we provide an exhaustive list on all event handlers in Action.java.

* Local event handlers: Handle events produced by the file system and observed by the Java WatchService:
 * handleLocalCreateEvent()
 * handleLocalUpdateEvent()
 * handleLocalDeleteEvent()
* Remote event handlers: Handle events obtained from Hive2Hive.
 * handleRemoteCreateEvent()
 * handleRemoteUpdateEvent()
 * handleRemoteDeleteEvent()
 * handleRemoteMoveEvent(Path moveTarget)
* Handlers of special events:
 * handleLocalHardDeleteEvent(): Triggered by the user if a file has to be removed from the network. This happens using the PeerWasp context menu options in the Windows Explorer or in the Synchronization View.
 * handleLocalMoveEvent(Path moveTarget): Triggered by the State Machine if a delete and a create event on two different files are recognized as a single rename or move operation on the local hard disk.

## Common operations
This section illustrates the default handling of the most common events and state transitions in a simpleway. For this reason, the events are considered to occur in isolation, without other events interfering with the handling. Thus, all state transitions are applied to the currentState.

### Locally add a file
An action is created for this file and is in the InitialState by default. The local create event leads to a transition into the local create state. When the file is successfully added to Hive2Hive, no ExecutionException is thrown, and the Action transitions into the EstablishedState.

![transitions when adding a file locally](https://github.com/Hive2Hive/PeerBox/blob/master/documentation/localcreate.PNG)

### Locally soft-delete a file (remove from selective synchronization)
The action is assumed to be in the EstablishedState. The event leads to a transition into the InitialState. No network-sensitive operation has to be done.

![local soft-delete illustration](https://github.com/Hive2Hive/PeerBox/blob/master/documentation/softdelete.PNG)

### Locally update a file
The action is in the EstablishedState, receives a local update event, and transitions to the LocalUpdateState. When the upload of the new file version is successful, the action transitions back to the EstablishedState.

![local update illustration](https://github.com/Hive2Hive/PeerBox/blob/master/documentation/localupdate.PNG)

### Locally hard-delete a file (remove it completely from the network)
The action is in the EstablishedState, receives a local hard delete event and transitions into the LocalHardDelete state. Since this event is not triggered by the file removal, the corresponding file has be removed now. This triggers another local delete event, which does not lead to a transition. After deleting the file from the Hive2Hive network, the action's state changes theoretically to the InitialState. Since the object is not in the File Tree anymore and no further references to this action are expected, the change should have no relevance.

![local hard-delete illustration](https://github.com/Hive2Hive/PeerBox/blob/master/documentation/localharddelete.PNG)

### Locally move a file
The source file of the move operation is in the EstablishedState and experiences a local delete event, the deleted file is memorized in a SetMultimap mapping FileComponents to content hashes in FileTree as a possible candidate for a move operation. The action itself is in the InitialState as if a simple soft-delete occured. 

The destination file of the move operation is created and hence, in the InitialState, where the local create event is handled. The State Machine distinguishes between ordinary create and move operations at this point. Since there is a matching move candidate in the previously mentioned SetMultimap (matching means the content hashs are equal and the time stamps of the two Action objects are minimal), a move operation is detected. In PeerWasp, move operations are generally performed on the source file. Hence, the handler calls the handleLocalMove() method on the source to signal a local move event. The source file then transitions from the InitialState to the LocalMoveState and invokes the corresponding Hive2Hive operation to transmit the move to the network. The destination file of the move operation (the one, on which the local create event was observed) is not relevant anymore, since the source was moved accordingly in the FileTree.

![local move illustration](https://github.com/Hive2Hive/PeerBox/blob/master/documentation/localmove.PNG)

### File is added remotely
A remote create event occurs and the action for this file is created. The event is handled in the InitialState. The file is downloaded from the network. Once the download is complete, the action changes into the EstablishedState

![remote add illustration](https://github.com/Hive2Hive/PeerBox/blob/master/documentation/remotecreate.PNG)

### File is updated remotely
This event is handled equally as the remote create. The only difference is that the action is assumed to be in the EstablishedState already, and then transistions into the Remote update state. When the download of the new version conclues, the EstablishedState is restored.

![remote update illustration](https://github.com/Hive2Hive/PeerBox/blob/master/documentation/remoteupdate.PNG)

### File is moved remotely
A remote move does not require any kind of network interactive operation, but only a local move. As this handling is straight forward, no particular state is required. Before the file is moved on the harddisk, the file component is moved in the file tree. This has the convenient side effect that the delete and create event introduced by the move operation on the file system are not mistaken as a local move operation. This is because the action on which the local create event occurs is not in the InitialState (but e.g. in the EstablishedState, in which the handling of the local create event has no effect), and the source file is already removed from the file tree.

![remote update illustration](https://github.com/Hive2Hive/PeerBox/blob/master/documentation/remoteupdate.PNG)

### File is hard-deleted remotely
This event corresponds to a hard-delete on another device. Thus, the file has to be removed from the network and all devices. Since there results no network interaction from the handling of this event, there is no RemoteDeleteState. Instead, the file is just removed from the file tree and the hard disk

![remote delete illustration](https://github.com/Hive2Hive/PeerBox/blob/master/documentation/remotedelete.PNG)
