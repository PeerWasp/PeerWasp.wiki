This state is for locally hard-deleted files (deleted with the intention to remove it completely from the network). This state initiates a Hive2Hive delete operation when it is executed.

### Overridden event handlers

#### handleLocalDelete()
The local delete event is expected in this state, as the user hard-deleted the file using the context menu in either the Windows Explorer or the Synchronization view. As a reaction, the file was removed from the local file system and produced this event.

1. Delete the file from the `FileTree`.
2. Perform the task [[updateTimeAndQueue|Aggregation-Queue#update-an-actions-timestamp-and-restore-the-queue-order]].
3. Stay in the `LocalHardDeleteState`.

#### handleRemoteDelete()
The same file was hard-deleted in the meantime on another device. Hence, the Hive2Hive delete operation is lapsed and ommitted.

1. Remove the file from the `FileEventManager.fileComponentQueue` as no operation has to be performed anymore.
2. Go to the `InitialState`

#### handleRemoteMove(Path target)
The file was moved in the meantime. Since it seems still to be used, we ommit the hard-delete in this case and initiate a download of the file to the target path of the move operation.

1. Perform the task [[updateTimeAndQueue|Aggregation-Queue#update-an-actions-timestamp-and-restore-the-queue-order]].
2. Create and put a new `FileComponent to the `FileTree` under the `target` path.
3. Handle the remote create event on this new file.
4. Stay in the `LocalHardDeleteState

TODO: not initialState??

