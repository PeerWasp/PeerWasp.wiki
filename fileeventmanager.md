The `FileEventManager` is the connection between event sources like the `FolderWatchService` or the  `MessageBus`, and the PeerWasp core, which aggregates and handles these events.

The following section provides bullet points summarizing the handling from the `FileEventManager^'s perspective.

###Handlers

**public void onLocalFileCreated(final Path path)**

Handles incoming create events. For folders, this handler checks by analyzing its structure, if it is the destination of a folder move operation. This unnecessary hashing over the whole folder content.

1. Get the `FileComponent` from the `FileTree
2. Mark it as synchronized (`fileComponent.setSynchronized(true)`)
1.First of all, it gets the corresponding `FileLeaf` or `FolderComposite` from the `FileTree` where it is created if it does not yet exist. Additionally, the `FileComponent` is now marked as synchronized as the file exists (`fileComponent.setSynchronized(true)`). 

If the created component is a folder, a `FileWalker` is used to discover the folder's structure and check if the operation is part of a move operation ([[Folder move|folder-move]]). If there was no folder move, traverse the whole folder recursively and invoke this handler such that all the files and sub folders are known to the system. 

Otherwise, forward the event to the State Machine `Action.handleLocalCreateEvent()`


***

**public void onLocalFileModified(final Path path)**

Used to handle update events from the file system. 

1. Get the `FileComponent` from the `FileTree`
2. If at least one of the following requirements is met, discard the update:
  * the object does not exist on disk
  * the object is a folde
  * the objects content hash did not change
3. Otherwise, forward the event to its State Machine `Action.handleLocalUpdateEvent()`

***

**public void onLocalFileDeleted(final Path path)**

1. Get the `FileComponent` from the `FileTree`
2. Publish a message about the event to inform the GUI using the `MessageBus` (`LocalFileSoftDeleteMessage`)
3. Forward the event to its State Machine `Action.handleLocalSoftDeleteEvent()`


***

**public void onLocalFileHardDelete(final Path path)**

1. Get the `FileComponent` from the `FileTree`
2. Forward the event to its State Machine (`Action.handleLocalHardDeleteEvent()`