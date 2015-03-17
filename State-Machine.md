The State Machine is an important component of the PeerWasp core. It is used to provide a state for each file in the user's PeerWasp folder to decide how upcoming file events have to be handled.

The State Machine is implemented using the [state pattern](http://en.wikipedia.org/wiki/State_pattern). The roles of the state pattern are hold by the following classes:
* Context: Action.java
* State: AbstractActionState.java
* Concrete State: All other states, like LocalCreateState.java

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

