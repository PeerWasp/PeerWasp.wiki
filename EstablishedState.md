The `EstablishedState` is the default state used for a file with no intended future network operations. Thus, there is no final execution to do and the state is mostly used as a transition target after successfully concluding network operations.

## Overridden event handlers

This state does not override any event handlers, but two state transitions:

* `changeStateOnRemoteCreate`: Since the `EstablishedState` suggests that the remotely created file already exists, this is probably an error. Therefore, go to `RemoteUpdateState` to download the announced file as a new version for the locally existing.

* `changeStateOnLocalCreate`: If you consider only local events, this transition is meaningless. This is because a file cannot be in the `EstablishedState`, but only in the `InitialState` if it was created just now. However, when considering remote create event, this override makes sense. More information on the page about the [[RemoteCreateState|TODO]]

## Operation to execute
Since the `EstablishedState` is per definition the state in which no unhandled events are pending, there is no network operation to execute.

