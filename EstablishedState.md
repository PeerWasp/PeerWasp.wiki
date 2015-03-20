The `EstablishedState` is the default state used for a file with no intended future network operations. Thus, there is no final execution to do and the state is mostly used as a transition target after successfully concluding network operations.

## Overridden event handlers

This state does not override any event handlers, but two state transitions:

* `changeStateOnRemoteCreate`: Since the `EstablishedState` suggests that the remotely created file already exists, this is probably an error. Therefore, go to `RemoteUpdateState` to download the announced file as a new version for the locally existing.

* `changeStateOnLocalCreate`: This transition is meaningless, as a file cannot be in the `EstablishedState` if it was really created just now - stay in `EstablishedState`.

## Operation to execute
Since the `EstablishedState` is per definition the state in which no unhandled events are pending, there is no network operation to execute.

