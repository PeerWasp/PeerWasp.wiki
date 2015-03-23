This state is for known files which changed locally and have to be uploaded to the network again.

### Overridden event handlers

#### handleRemoteDelete()
The file was hard-deleted on another machine, but locally modified. As the file is still used, we recreate it again.

1. Perform the task [[updateTimeAndQueue|Aggregation-Queue#update-an-actions-timestamp-and-restore-the-queue-order]].
2. Change to `LocalCreateState`

#### handleRemoteUpdate()
Files which are concurrently updated on different machines produce conflicts.

1. Use the `ConflictHandler` to resolve the conflict.
2. Perform the task [[updateTimeAndQueue|Aggregation-Queue#update-an-actions-timestamp-and-restore-the-queue-order]].
3. Go to the `RemoteUpdateState` as this file now represents only the network version, since the conflict handling produced a new file for the local version.

#### handleRemoteMove(Path target)
A file to be updated in the network was moved there. The best thing to do is to locally move the file as well and then initiate the update in the network.

1. Remove the `FileComponent` of this file from the `FileTree`
2. Put it back to the `FileTree` under the new `target` path.
3. Perform the task [[updateTimeAndQueue|Aggregation-Queue#update-an-actions-timestamp-and-restore-the-queue-order]].
4. Stay in the `LocalUpdateState`.