This state is for files that are new to the PeerWasp domain and have been created on the local machine.

### Overridden event handlers

#### handleRemoteCreate():
This is a conflict since a new file with the same name is announced by the network before this one was uploaded. We cannot just upload this new file, but have to resolve the conflict.

1. Use the `ConflictHandler` to resolve the conflict.
2. Perform the task [[updateTimeAndQueue|Aggregation-Queue#update-an-actions-timestamp-and-restore-the-queue-order]].
3. This is now considered as the file announced by the network, as the `ConflictHandler` renamed the local version to produce another file. Therefore change into the `RemoteCreateState` to download the file.

#### handleLocalHardDelete():
This means that a user hard-deletes a new file that has not been uploaded to the network yet. Thus, the file doesn't need to be deleted in the network.

1. Perform the task [[updateTimeAndQueue|Aggregation-Queue#update-an-actions-timestamp-and-restore-the-queue-order]].
2. Change into the `InitialState`.
