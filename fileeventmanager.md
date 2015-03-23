The file event manager (implemented in the class `FileEventManager`) is connection between event sources like the `FolderWatchService` or the  `MessageBus`, and the PeerWasp core, which aggregates and handles these events.

The following section provides bullet points summarizing the handling of the various events from the `FileEventManager`'s perspective.

***

* [[Properties|fileeventmanager#properties]]
* [[Handlers|fileeventmanager#handlers]]
  * [[File system|fileeventmanager#file-system]]
    * [[public void onLocalFileCreated(final Path path)|fileeventmanager#public-void-onlocalfilecreatedfinal-path-path]]
    * [[public void onLocalFileModified(final Path path)|fileeventmanager#public-void-onlocalfilemodifiedfinal-path-path]]
    * [[public void onLocalFileDeleted(final Path path)|fileeventmanager#public-void-onlocalfiledeletedfinal-path-path]]
    * [[public void onLocalFileHardDeleted(final Path path)|fileeventmanager#public-void-onlocalfileharddeletedfinal-path-path]]
  * [[Message bus|fileeventmanager#message-bus]]
    * [[public synchronized void onFileAdd(final IFileAddEvent fileEvent)|fileeventmanager#public-synchronized-void-onfileaddfinal-ifileaddevent-fileevent]]
    * [[public void onFileDelete(final IFileDeleteEvent fileEvent)|fileeventmanager#public-void-onfiledeletefinal-ifiledeleteevent-fileevent]]
    * [[public void onFileUpdate(final IFileUpdateEvent fileEvent)|fileeventmanager#public-void-onfileupdatefinal-ifileupdateevent-fileevent]]
    * [[public void onFileMove(final IFileMoveEvent fileEvent)|fileeventmanager#public-void-onfilemovefinal-ifilemoveevent-fileevent]]
    * [[public void onFileShare(final IFileShareEvent fileEvent)|fileeventmanager#public-void-onfileshareifileshareevent-fileevent]]
    * [[public void onForceSync(ForceSyncMessage message) and|fileeventmanager#public-void-onforcesyncforcesyncmessage-message-and]]
    * [[public void onForceSyncComplete(ForceSyncCompleteMessage message)|fileeventmanager#public-void-onforcesynccompleteforcesynccompletemessage-message]]
  * [[Selective synchronization|fileeventmanager#selective-synchronization]]
    * [[public void onLocalFileSoftDeleted(final Path path)|fileeventmanager#public-void-onfilesoftdeletedfinal-path-path]]
    * [[public void onFileSynchronized(final Path path, boolean isFolder)|fileeventmanager#public-void-onfilesynchronizedfinal-path-path-boolean-isfolder]]

***

##Properties

* `Set<Path> pendingEvents`: used to store events which occur during the [[force synchronization phase|force-synchronization]].

* `Set<Path> failedOperations`: used to store files with failed operations. Primarily used for GUI feedback (tray icon indicates failed operations if this set is not empty).

* `FileTree fileTree`: reference to the file tree, needed to get the `FileComponent` to which a event belongs.

* `FileComponentQueue fileComponentQueue`: stores `FileComponents` with pending operations resulting from previously handled events (see [[aggregation queue|aggregation-queue]]).

##Handlers
This section describes the event handlers in the `FileEventManager` grouped by the source of the event.

##File System
The file system produces events when files are created, deleted, or modified. These events are captured by the `FolderWatchService`.

####public void onLocalFileCreated(final Path path)

Occurs when a new file or folder appears on the hard-disk.

1. Get the `FileComponent` from the `FileTree`
2. Mark it as synchronized (`fileComponent.setSynchronized(true)`)
3. If it is a folder, use the `FileWalker` to discover the folder's structure (to detect a [folder move|folder-move]].
4. Forward the event to the `FileComponent`'s State Machine (`Action.handleLocalCreateEvent()`).
5. If step 4 suggests that this folder is new and not a moved one, use the `FileWalker` to recursively discover all it's content.


####public void onLocalFileModified(final Path path)

Used to handle update events from the file system. 

1. Get the `FileComponent` from the `FileTree`
2. If at least one of the following requirements is met, discard the update:
  * the object does not exist on disk
  * the object is a folde
  * the objects content hash did not change
3. Otherwise, forward the event to its State Machine (`Action.handleLocalUpdateEvent()`)


####public void onLocalFileDeleted(final Path path)

Occurs when a file is deleted from the hard-disk.

1. Get the `FileComponent` from the `FileTree`
2. Publish a message about the event to inform the GUI using the `MessageBus` (`LocalFileSoftDeleteMessage`)
3. Forward the event to its State Machine (`Action.handleLocalSoftDeleteEvent()`)



####public void onLocalFileHardDeleted(final Path path)

Occurs when the user decides to hard-delete a file using the context menus in the Windows Explorer or the view "Settings > Synchronization".

1. Get the `FileComponent` from the `FileTree`
2. Forward the event to its State Machine (`Action.handleLocalHardDeleteEvent()`

***

###Message bus
Events are transmitted over the `MessageBus` usually originate from the Hive2Hive framework or PeerWasp GUI components.

####public synchronized void onFileAdd(final IFileAddEvent fileEvent)

1. Get the `FileComponent` from the `FileTree`
2. Is the next existing ancestor of the  `FileComponent` synchronized? If yes:
  * Set the `FileComponent` to synchronized (`fileComponent.setIsSynchronized(true)`)
  * Forward the event to its State Machine (`Action.handleRemoteCreateEvent()`
3. Else set the `FileComponent` to soft-deleted (`fileComponent.setIsSynchronized(true)`, as it should not be downloaded.


####public void onFileDelete(final IFileDeleteEvent fileEvent)
Triggered by a hard-delete (complete remove) operation of a file on another device

1. Get the `FileComponent` from the `FileTree`
2. Forward the event to its State Machine (`Action.handleRemoteDeleteEvent()`
3. Publish a message about the event to inform the GUI with `messageBus.publish(new RemoteFileDeletedMessage(FileHelper));


####public void onFileUpdate(final IFileUpdateEvent fileEvent)

Triggered by a new version of an existing file in the network.

1. Get the `FileComponent` from the `FileTree`
2. Forward the event to its State Machine (`Action.handleRemoteUpdateEvent()


####public void onFileMove(final IFileMoveEvent fileEvent)

Triggered when a file has been moved on another machine.

1. Get the source `FileComponent` from the `FileTree`
2. Forward the event to its State Machine (`Action.handleRemoteMoveEvent(Path target)
3. Publish a message about the event to inform the GUI with `messageBus.publish(new RemoteFileMovedMessage(FileInfo srcFile, FileInfo dstFile))`;


####public void onFileShare(IFileShareEvent fileEvent)

Triggered when another PeerWasp uses shares a folder with this user. Sharing in the first PeerWasp release is very simplistic, as the currently provided sharing mechanism in Hive2Hive does not allow a more sophisticated implementation. The user is only informed about the sharing and _NOT_ invited, thus the folder is automatically synchronized onto his machine. Hence, this handler only needs to inform the GUI about the new folder:

1. Publish an `InformationNotification` for the tray bubble message
2. Publish a `RemoteShareFolderMessage` to inform the Activity Log and the Synchronization view


####public void onForceSync(ForceSyncMessage message) and
####public void onForceSyncComplete(ForceSyncCompleteMessage message)

These two handlers are called by the `ForceSyncHandler` and initialize (or conclude) the force synchronization phase. This is important as events occuring during that phase are not handled the same way in the `FileEventManager`.

***

### Selective synchronization
These handlers are used in the `Synchronization`, which is the presenter of the view "Settings > Synchronization" to translate changes in the selective synchronization into file events to either download or locally delete files.

####public void onFileSoftDeleted(final Path path)

Triggered by the user using the view "Settings > Synchronization" by unchecking checkboxes, and confirming with "Accept". This handler deletes the corresponding file or folder recursively.

1. Get the `FileComponent` from the `FileTree`
2. Set the `FileComponent` to soft-deleted (`fileComponent.setIsSynchronized(false)`)
3. Delete the files on the hard-disk. This generate local delete events, which invoke the `FileEventManager.onLocalFileDeleted(final Path)` discussed above.


####public void onFileSynchronized(final Path path, boolean isFolder)
Triggered by the user in the view "Settings > Synchronization" by re-checking unchecked checkboxes, and confirming with "Accept." 

1. Get the `FileComponent` from the `FileTree`
2. Set the `FileComponent` to synchronized (`fileComponent.setIsSynchronized(true)`)
3. Trigger the `onFileAdd(FileAddEvent)` to fake a remote create event and initiate the download of the file.

***

Next page: [[State machine| State-Machine]]