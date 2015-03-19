The `Action` is the context in the state pattern used to implement the State Machine. It contains a state which can be changed. Besides that, `Action` maintains information such as if there is currently a network operation running on this file, if the State Machine observed a change during the last execution, how any attempts to execute an operation have been used, when the last event occured, and son on.

##Useful methods
`setFile() /getFile()`: To set and get the `FileComponent` associated with this object. `Action` maintains the state for this `FileComponent`

`getExecutionAttempts()`: To maintain the number of attempts to execute the pending operation.

`isExecuting()`: Returns true if currently an operation is running.

`onSucceeded()`: To execute code after an operation was successful. The `isExecuting` flag is set to false, and the `currentState` is set to the `nextState`. Besides that, the execution attempts are set back to 0. 

`onFailed()`: Sets the `isExecuting` flag to false, but does not change the `currentState`.
updateTimeAndQueue(): Updates the timestamp of this object and updates the `FileEventManager.fileComponentQueue` accordingly.

`getChangedWhileExecuted()`: Indicates whether the file changed during the last execution because of another event.


##Maintain two states
`Action` maintains two states concurrently, namely the `AbstractActionState currentState` and the `AbstractActionState nextState`. Once the file event eggregation is finished and the execution is started, the `currentState` cannot be changed until the execution concludes. For the reasoning behind, click [[here|current-state-and-next-state]].

## Event Handling in `Action`
`Action` has a handler for each file event handled using the State Machine. In general, `Action` handles the events in the following manner.

1. It acquires a lock on it's own `lock` instance variable, such that new events cannot interfere with the current handling.
2. a) If the `Action` is currently executing (i.e. a Hive2Hive operation is started and did not conclude yet), the `nextState` is adjusted depending on the current value of `nextState` and the handled event. If necessary, the `changedWhileExecuted` flag is set to true.
2. b) If the action is currently NOT executing, which can be considered as the default case, the event is completely handled on the `currentState`. For this purpose, `currentState.handle_WhateverEvent_()` is called.
3. Finally, the lock is released.

For a list of all event handlers in `Action`, click [[here|Action:-Event-Handler-Overview]]

