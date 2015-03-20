This state is defined for files that were create on another machine, announced by Hive2Hive and now about to be downloaded to this machine. The final operation in this state consists of downloading the file from the network. Once the download is complete and the file is moved from the temporary folder to the target directory, the execution completes.


If a remotely created file is downloaded to this machine, a `FileComponent` is created and put into the `RemoteCreateState`. The download of the file generates an expected local create event.

### Leaving the RemoteCreateState
The purpose of the `RemoteCreateState` is to download a new file. When the download finishes, a local create event is expected on this file. Besides that, the `ActionExecutor` reports a successful execution at some point. These two events don't occur always in the same order, but are both used to conclude the running operation and switch into the `EstablishedState`. This means, that the local create event can occur when the file is already in the `EstablishedState`, where it clearly should have no effect. Therefore, the `EstablishedState` overrides the  `AbstractActionState.changeStateOnLocalCreate()` to prevent a transition into the `LocalCreateState`.

#### Additional analysis

One could argue that the local create event occurs always and thus, should be considered as the only way to switch from `RemoteCreateState` into the `EstablishedState`. As a consequence, the file should stay in the `RemoteCreateState` even if the `ActionExecutor` reports the end of a successful execution, as eventually a local create event will be reported. 

This implies that the default `nextState` of `RemoteCreateState` would still be `RemoteCreateState`, as only this prevents the transition into the `EstablishedState`. This is a problem, as events occuring during the execution are therefore applied to the `RemoteCreateState` and not to the `EstablishedState` as intended.