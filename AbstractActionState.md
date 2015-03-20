The `AbstractActionState` forms the base of all states and provides default handlers for most file events. The derivatives of `AbstractActionState` are documented as well with a focus on the event handlers they override, to emphasize the differences in how the same events are handled differently depending on the state of the file.

The most general event handling consists of two things, which are mostly performed independently of the event or state type.

* **Update the timestamp** of the `Action` and the order of the `FileEventManager.fileComponentQueue`
* **Perform a state transition**  by returning a new object of a subtype of `AbstractActionState`, e.g. `LocalCreateState` if a new file should be uploaded to the network.

##Event handlers

handleLocalCreate()
handleLocalDelete()
handleLocalHardDelete()
handleLocalUpdate()
handleLocalMove()
handleRemoteCreate()
handleRemoteDelete()
handleRemoteUpdate()
handleRemoteMove



