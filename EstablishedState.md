The `EstablishedState` is the default state used for a file with no intended future network operations. Thus, there is no final execution to do and the state is mostly used as a transition target after successfully concluding network operations.

## Overridden event handlers
### Remote create
Generally, this case should not occur as a file can only be in the `EstablishedState` if it is synchronized with the network. A remote create event in this case means that this very file has been created on another machine, which is a contradiction. However, in case this combination occurs due to an error, it is handled with a transition into the `RemoteUpdateState` to download the newest version of the file.

## Operation to execute
Since the `EstablishedState` is per definition the state in which no unhandled events are pending, there is no network operation to perform.

