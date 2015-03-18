The `EstablishedState` is the default state if a file if no unhandled events are pending. Thus, there is no final operation to do.

## Overridden event handlers
### Remote create
Generally, this case should not occur as a file can only be in the `EstablishedState` if it is synchronized with the network. A remote create event in this case means that this very file has been created on another machine, which is a contradiction. However, in case this combination occurs due to an error, it is handled with a transition into the `RemoteUpdateState` to download the newest version of the file.

## Operation to execute
Since the `EstablishedState` is per definition the state in which no unhandled events are pending, there is no network operation to perform.

