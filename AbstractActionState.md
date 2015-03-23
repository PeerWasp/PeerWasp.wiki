The `AbstractActionState` forms the base of all states and provides default handlers for most file events. It is an abstract class and therefore, not intended as a transition target during event handling. The derivatives of `AbstractActionState` are documented as well with a focus on the event handlers they override, to emphasize the differences in how the same events are handled differently depending on the state of the file.

The most general event handling consists of two things, which are mostly performed independently of the event or state type.

* **Update the timestamp** of the `Action` and the order of the `FileEventManager.fileComponentQueue`
* **Perform a state transition**  by returning a new object of a subtype of `AbstractActionState`, e.g. `LocalCreateState` if a new file should be uploaded to the network.

It's noteworthy that `AbstractActionState` defines two methods for each event. 

* `handleWhateverEvent()`: Defines the handling of the event itself, like changing the corresponding `FileComponen`, computing hashes over the file's content, or updating the `FileTree`,
* `changeStateOnWhateverEvent()`: Defines the state transition only.

The reason behind these two methods is that the states extending `AbstractActionState` are able to use the same event handling as the base class, but define a different state transition on top. Please inspect the code available in the repository to check the `changeStateOn...` methods. To preserve the understandability and small size of this page, they are not documented here on purpose.


##Event handlers

####handleLocalCreate()
1. Perform the task [[updateTimeAndQueue|filecomponentqueue#update-an-actions-timestamp-and-restore-the-queue-order]].
2. Change to `LocalCreateState`.

####handleLocalDelete()
1. Perform the task [[updateTimeAndQueue|filecomponentqueue#update-an-actions-timestamp-and-restore-the-queue-order]]
2. Set the `FileComponent` to soft-deleted (fileComponent.setIsSynchronized(false)).
3. If it is a file (`FileLeaf`):
  1. If the event on this file is part of a [[swapped move operation|Behind-moving-files#swapped-move]], initiate it.
  2. Else, put the `FileLeaf` to the [[deleted files|TODO]], in case this event is part of a regular [[move operation|Behind-moving-files#simple-move]].
4. Else it is a folder (`FolderComposite`):
  1. If the event on this folder is part of a [[swapped move operation|Behind-moving-files#swapped-move]], initiate it.
  2. Else, put the `FolderCompsite` to the [[deleted folders|TODO]], in case this event is part of a regular [[move operation|Behind-moving-files#simple-move]].
5. In any case, update the `contentHash` and `structureHash` of the parent, since this event indicates the remove of a file.
6. Change the state of this (and if it's a folder, of all its children) to the `InitialState`.
  

####handleLocalHardDelete()
1. Perform the task [[updateTimeAndQueue|filecomponentqueue#update-an-actions-timestamp-and-restore-the-queue-order]].
2. Change the state to `LocalHardDeleteState`.

####handleLocalUpdate()
1. Perform the task [[updateTimeAndQueue|filecomponentqueue#update-an-actions-timestamp-and-restore-the-queue-order]].
2. Change the state to `LocalUpdateState`.

####handleLocalMove(Path)
Local move operations are generally performed on the source of a move operation, thus on the file or folder which has been previously soft-deleted.

1. For that reason, set this `FileComponent` and all its descendants recursively to synchronized.
2. Put this `FileComponent` (which could be a big folder structure) to the `FileTree`.
3. Perform the task [[updateTimeAndQueue|filecomponentqueue#update-an-actions-timestamp-and-restore-the-queue-order]].
4. Change the state to `LocalMoveState`


####handleRemoteCreate()
1. Perform the task [[updateTimeAndQueue|filecomponentqueue#update-an-actions-timestamp-and-restore-the-queue-order]].
2. Change the state to `RemoteCreateState`

####handleRemoteDelete()
1. Delete the file `FileComponent` from the `FileTree`.
2. Because the file was removed from the network, discard any non-handled local events on this `FileComponent` by removing it from the `FileEventManager.fileComponentQueue`.
3. Delete the file on the hard disk.
4. Change the state to `InitialState`.

####handleRemoteUpdate()
1. Perform the task [[updateTimeAndQueue|filecomponentqueue#update-an-actions-timestamp-and-restore-the-queue-order]].
2. Change the state to `RemoteUpdateState`

####handleRemoteMove(Path target)
1. This file has been moved on another machine, thus it is removed from the `FileEventManager.fileComponentQueue`.
2. The `FileComponent` is removed from the `FileTree` and put back to the tree with path `target`.
3. Change the state to `EstablishedState`. This makes sense to be overwritten by sub classes, as the transition into this state can lead cancel intended operations. For example, if a file was in the `LocalUpdateState` before this operation, it should be set back into this state instead.


