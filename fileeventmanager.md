The `FileEventManager` is the connection between event sources like the `FolderWatchService` or the  `MessageBus`, and the PeerWasp core, which aggregates and handles these events.

The following section provides bullet points summarizing the handling from the `FileEventManager^'s perspective.

###Handlers

**public void onLocalFileCreated(final Path path)**

Handles incoming create events. For folders, this handler checks by analyzing its structure, if it is the destination of a folder move operation. This unnecessary hashing over the whole folder content.

1. Get the `FileComponent` from the `FileTree
2. Mark it as synchronized (`fileComponent.setSynchronized(true)`)
3. If it is a folder, use the `FileWalker` to discover the folder's structure (to detect a [folder move|folder-move]].
4. Forward the event to the `FileComponent`'s State Machine (`Action.handleLocalCreateEvent()`).
5. If step 4 suggests that this folder is new and not a moved one, use the `FileWalker` to recursively discover all it's content.

***

**public void onLocalFileModified(final Path path)**

Used to handle update events from the file system. 

1. Get the `FileComponent` from the `FileTree`
2. If at least one of the following requirements is met, discard the update:
  * the object does not exist on disk
  * the object is a folde
  * the objects content hash did not change
3. Otherwise, forward the event to its State Machine (`Action.handleLocalUpdateEvent()`)

***

**public void onLocalFileDeleted(final Path path)**

1. Get the `FileComponent` from the `FileTree`
2. Publish a message about the event to inform the GUI using the `MessageBus` (`LocalFileSoftDeleteMessage`)
3. Forward the event to its State Machine (`Action.handleLocalSoftDeleteEvent()`)


***

**public void onLocalFileHardDelete(final Path path)**

1. Get the `FileComponent` from the `FileTree`
2. Forward the event to its State Machine (`Action.handleLocalHardDeleteEvent()`