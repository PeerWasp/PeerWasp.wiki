The _state machine_ for each file is an umbrella term covering an instance of a class extending AbstractActionState, which defines the current state of the file, and an instance of Action to maintain this state. The state machine is an important component of the PeerWasp core. It is used to provide a state for each file in the user's PeerWasp folder to decide how upcoming file events have to be handled.

***

* [[Important introductive remark|state-machine#important-introductive-remark]]
* [[The bigger picture|state-machine#the-bigger-picture]]
* [[General information|state-machine#general-information]]
* [[States|state-machine#states]]
* [[State changing policy|state-machine#state-changing-policy]]
* [[State transitions in common operations|state-machine#state-transitions-in-common-operations]]
  * [[Locally add a file|state-machine#common-operations]]
  * [[Locally soft-delete a file|state-machine#locally-soft-delete-a-file]]
  * [[Locally update a file|state-machine#locally-update-a-file]]
  * [[Locally hard-delete a file|state-machine#locally-hard-delete-a-file]]
  * [[Locally move a file|state-machine#locally-move-a-file]]
  * [[File is added remotely|state-machine#file-is-added-remotely]]
  * [[File is updated remotely|state-machine#file-is-updated-remotely]]
  * [[File is hard-deleted remotely|state-machine#file-is-hard-deleted-remotely]]
  * [[File is moved remotely|state-machine#file-is-moved-remotely]]

***

## Important introductive remark
There is written quite a lot about "state transitions" throughout this page. Such a state transition actually happens generally on the `currentState` in the `Action` of a particular `FileComponent`. To prevent tedious formulations with a lot of in-code expressions, we just talk about transitions of the "state of a file" in the following sections.

## The bigger picture
The State Machine is implemented using the [state pattern](http://en.wikipedia.org/wiki/State_pattern). The roles of the state pattern are hold by the following classes:
* Context: `Action`
* State: `AbstractActionState`
* Concrete State: All other states, like `LocalCreateState`

There is actually a State Machine for each file, and the state of the file is defined by `AbstractActionState currentState` in `Action`. Files and folders are represented in PeerWasp using the interface `FileComponent` as discussed here. The `FileComponent` is a complete representation of a the file in the `FileTree` with a path, a content hash, children in case of a folder, and so on. The `Action` is only used to separate and encapsulate the file's state from the `FileComponent`. Hence, there is a `FileComponent` and an `Action` for each file. There is a one-to-one mapping between these instances expressed by mutual references. 

## General information
The state machine is complex due to the large number of possible states and events. The states and events are named by the source of the event (local / remote) and the operation (create / delete / update / move). Since most file system events result in a different operation to be performed, there is one state for almost every possible operation happening on the local file system or reported from the network. Exceptions are the remote delete and remote move operations. Since they don’t imply a network operation but only a change in the local file system, they can be handled instantly and don’t need their own states. States are only defined for events that eventually lead to some kind of network operation. The whole purpose of aggregating events in an evolving state is to figure out which network operation has to be performed to achieve the desired goal of the user while keeping both the network and the local filesystem in a well defined state.

## States
The State Machine defines the following 8 states for files:
* [[InitialState|initialstate]]: Used for new, locally created files, and for soft-deleted files.
* [[EstablishedState|establishedstate]]: Used as a default if no unhandled events exist for a file.
* [[LocalCreateState|localcreatestate]]: Used for new, locally created files, after the local create event was handled in the `InitialState` but before the upload to Hive2Hive completes.
* [[LocalUpdateState|localupdatestate]]: Used for previously uploaded files, whose content changed locally.
* [[LocalMoveState|localmovestate]]: Used for locally moved or renamed files.
* [[RemoteCreateState|remotecreatestate]]: Used for files which have been remotely created but do not exist yet locally.
* [[RemoteUpdateState|remoteupdatestate]]: Used for uploaded files which changed remotely.
* [[LocalHardDeleteState|localharddeletestate]]: Used for files that have been hard-deleted by the user, i.e. deleted with the intention to remove them completely from the Hive2Hive network.

## State changing policy
The table below summarizes all transitions defined in the State Machine depending on the current state (on the left hand side) and the event (on the top). The table can be read the following way: Where the row of a state and the column of an event intersect, the end state of the transition is defined. The abbreviations are explained on the left side as well.

There is a default handling for most events defined in the `AbstractActionState`. Some states override this handling, shown with an emphasized black font. The others (grey italic font) use the default handling. The small numbers indicate special cases and are explained below.

![all transitions](https://github.com/Hive2Hive/PeerBox/blob/master/documentation/state_machine.PNG)

1. In the `RemoteCreateState`, a local create event is expected since a file is downloaded and locally "created". We switch to the `EstablishedState` since the download was obviously successfull and complete.
2. This is a conflict. The file from the network has a higher priority, hence we stay in the `RemoteCreateState`. The local version of the file is renamed and automatically put into `LocalCreateState` due to the local create event produced by the rename operation
3. The file was remotely moved after it has been remotely created. Handle it as a remote create event at the 
destination of move operation to download the file. This file is not relevant anymore, hence the transition into the `InitialState`.
4. This is a classic case of a conflict, as the same file was modified locally and remotely concurrently from the systems perspective. We stay in `RemoteUpdateState`, as the remote file has the higher priority. The local version is moved, leading to a local create event.
5. Similar to case 3), the file was remotely moved after it was remotely updated. Handle it as a remote update at the destination of the move operation to download the file. This file is not relevant anymore
6. This case should not happen, since the local create event as part of the move operation already happened before switching into the `LocalMoveState`. However, if another local create event happens on this file, it should not have any effect.
7. The `LocalMoveState` has to be preserved, as we cannot update a file that does not exist at this location in the network. Hence, the `nextState` is set to `LocalUpdateState` such that the update can be performed once the file is successfully moved in the network.
8. **Force sync** denotes combinations of states and events which should not occur and indicate some kind of error. Hence, we use the force synchronization as a backup  solution to restore consistency between the local file system and the network

## State transitions in common operations
In general, events influence the `currentState` of a file and define future operations this way. The `nextState` defines the state of the file after successfully concluding the operation corresponding to the `currentState`. Thus, the `nextState` is mostly of type `EstablishedState`. For the reasoning behind the `nextState`, check [[this|Current-State---Next-State]]. 
This section illustrates the default handling of the most common events and state transitions in a simple way. For this reason, the events are considered to occur in isolation, without other events interfering with the current handling. Once an operation is successful, the final transition to the `nextState` happens.

### Locally add a file
An `Action` is created for this file and is in the `InitialState` (INIT) by default. The local create event (lc) leads to a transition into the `LocalCreateState` (LC). When the file is successfully added to Hive2Hive, i.e. no `ExecutionException` is thrown, the `currentState` of the file is set to the value of `nextState` (NEXT). In our case, this is the `EstablishedState` (EST).

![transitions when adding a file locally](https://github.com/Hive2Hive/PeerBox/blob/master/documentation/localcreate.PNG)

### Locally soft-delete a file (remove from selective synchronization)
The file is assumed to be in the `EstablishedState` (EST). The event leads to a transition into the `InitialState` (INIT). No network-sensitive operation has to be done.

![local soft-delete illustration](https://github.com/Hive2Hive/PeerBox/blob/master/documentation/softdelete.PNG)

### Locally update a file
The file is in the `EstablishedState` (EST), receives a local update event (lu), and transitions to the `LocalUpdateState` (LU). When the upload of the new file version is successful, the file transitions back to the `EstablishedState`.

![local update illustration](https://github.com/Hive2Hive/PeerBox/blob/master/documentation/localupdate.PNG)

### Locally hard-delete a file (remove it completely from the network)
The file is in the `EstablishedState` (EST), receives a local hard delete event (ldh) and transitions into the `LocalHardDelete` (LHD) state. Since this event is not triggered by the file removal, the corresponding file has be removed now. This triggers another local delete event (ld), which does not lead to a transition. After deleting the file from the Hive2Hive network, the file's state changes theoretically to the `InitialState` (INIT). Since the object is not in the `FileTree` anymore and no further references to this action are expected, the change should have no relevance.

![local hard-delete illustration](https://github.com/Hive2Hive/PeerBox/blob/master/documentation/localharddelete.PNG)

### Locally move a file
The source file of the move operation is in the `EstablishedState` (EST) and experiences a local delete event (ld), the deleted file is memorized in `SetMultimap<String, FileComponent> FileTree.deletedByContentHash` mapping `FileComponent`s to their content hash (`String`) as possible candidate for a move operation. The file itself is in the `InitialState` (INIT) as if a simple soft-delete occured. 

The destination file of the move operation is created and hence, it's in the `InitialState` (INIT), where the local create event (lc) is handled. The State Machine distinguishes between ordinary create and more complex move operations at this point. Since there is a matching move candidate in the previously mentioned `SetMultimap` (matching means the content hashs of the files are equal and the differences of the two `AtomicLong Action.timestamp`s are minimal), a move operation is detected. In PeerWasp, move operations are generally performed on the source file. Hence, the handler calls the `handleLocalMoveEvent(Path target)` method on the source file's `Action` to signal a local move event (lm). The source file then transitions from the `InitialState` (INIT) to the `LocalMoveState` (LM) and invokes the corresponding Hive2Hive operation to transmit the move to the network. The `FileComponent` created due to the local create event of the move operation is not relevant anymore, since the source is moved accordingly in the `FileTree` to that location anyways. Hence, the local create event (lc) can be ignored.

![local move illustration](https://github.com/Hive2Hive/PeerBox/blob/master/documentation/localmove.PNG)

### File is added remotely
A remote create event (rc) occurs and the `Action` for this file is created. Thus, the event is handled in the `InitialState` (INIT), leading to a transition into the `RemoteCreateState`. The file is downloaded from the network. Once the download is complete, the file changes into the `EstablishedState` (EST). This operation always leads to a local create event (lc) since a new file appears in the file system. The local create event can occur either before or after the operation is considered as concluded, as the timing of this events is non-deterministic. As it does not change either of `RemoteCreateState` (RC) or `EstablishedState` (EST), the timing does not matter in this case at all.

![remote add illustration](https://github.com/Hive2Hive/PeerBox/blob/master/documentation/remotecreate.PNG)

### File is updated remotely
This event is handled equally as the remote create. The only difference is that the file is assumed to be in the `EstablishedState` (EST) already, and then transitions into the `RemoteUpdateState` (RU) if a remote update event (ru) occurs. When the download of the new version conclues, the `EstablishedState` (EST) is restored. Again, there might occur a local update event (lu) in both states, depending on the sequence of the events. In the worst case, this triggers a local update operation. Since Hive2Hive compares the file contents in this case and aborts if nothing has changed, this is not a severe issue.

![remote update illustration](https://github.com/Hive2Hive/PeerBox/blob/master/documentation/remoteupdate.PNG)

### File is hard-deleted remotely
This event (rd) corresponds to a hard-delete on another device. Thus, the file has to be removed from the network and all devices. Since there results no network interaction from the handling of this event, there is no "RemoteDeleteState". Instead, the file is just removed from the file tree and the hard disk. The end state is set to `InitialState`.

![remote delete illustration](https://github.com/Hive2Hive/PeerBox/blob/master/documentation/remotedelete.PNG)

### File is moved remotely
A remote move does not require any kind of network interactive operation, but only a local move. As this handling is straight forward, no particular state is required. Before the file is moved on the harddisk, the `FileComponent` of the file is moved in the `FileTree`. This has the convenient side effect that the delete and create event (ld/lc) introduced by the move operation on the file system are not mistaken as a local move operation. This is because the file on which the local create event (lc) occurs is not in the `InitialState` (but e.g. in the `EstablishedState`, in which the handling of the local create event has no effect), and the source file is already removed from the `FileTree`.

![remote update illustration](https://github.com/Hive2Hive/PeerBox/blob/master/documentation/remoteupdate.PNG)

***

Next page: [[Action|Action]]
