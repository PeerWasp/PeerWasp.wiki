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
## General Event Handling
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

