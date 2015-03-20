Remotely changed files are in this state. The final operation in this state consists of downloading the file from the network.

This state has an instance variable `boolean localUpdateHappened` which is set to true in `Action.handleLocalUpdate()` for this file as soon as a local update event happens in this state. This is important to distinguish local updates introduced by the successfull download of the new file version from local modifications, which introduce a conflict. The `handleLocalUpdate()` in this state is only used in case a previous local update was already handled on this file in this state and therefore, starts to resolve the conflict.

### Overridden event handler
#### handleLocalUpdate()
This is a conflict due to simultaneous local and remote updates.

1. Update the content hash of the file.
2. Use the `ConflictHandler` to resolve the conflict as described [[here|TODO]]
3. Perform the task [[updateTimeAndQueue|TODO]]
4. Don't change the state, stay in the `RemoteUpdateState` since the local update is handled on a new file.

#### handleRemoteMove(Path target)
When a file is moved remotely after it has been remotely updated (likely on two different remote machines), the way to go is to delete the local file and download the most-recent version at the destination of the move operation.

1. Perform the task [[updateTimeAndQueue|TODO]].
2. Delete the `FileComponent` from the `FileTree`.
3. Remove the `FileComponent` from the `FileEventManager.fileComponentQueue`.
4. Create a new `FileComponent` and add it to the `FileTree` at the target of the move operation.
5. Start the `handleRemoteUpdate()` on the new `FileComponent`.

####