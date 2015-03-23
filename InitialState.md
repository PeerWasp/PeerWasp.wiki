The `InitialState` is usednfor two categories of files. The first category is files which are new to the local PeerWasp instance. The first event on a file (evidently a local create event in most cases). is handled in this state. The second category is files which have been soft-deleted, i.e. don't exist on the hard disk anymore, but are still stored in the Hive2Hive network and ready to be downloaded again. Generally, files are not in this state after a event affecting the network has been handled.

###Overridden event handlers

#### handleLocalCreate()
The local create handling in this state is quite complex and is used whenever a file is created in the local file system. This handler has to distinguish the following cases:

* **The file new to the user's PeerWasp domain** as it was created just now and does not exist in the network yet. Upload it now.

* **The file was moved from another location** and is actually known to the system, but only at its old location. Move the file in the network.
* **The file is a recreation of a soft-deleted file.** This can happen since the file system of the user is not aware that a file with the same name already exists in the user's PeerWasp domain, as it is not synchronized to this machine. This case is handled as a local update to the network version of the file. This means, the new file is considered as a new version of the same file.

    One could argue that this is not the best handling, since we talk about two different files here, and not about two different versions. Producing a local conflict file would match the user's intention semantically better. We are aware of that. However, we observed that the `FolderWatchService` occasionally reports simple update events as a combination of delete/create instead on certain operating systems. This leads exactly to this case as well because the PeerWasp state machine thinks that the user soft-deleted the file first, and then created it again. Since we don't want to produce additional wrong file conflicts in this case, we stick to handling it as a local update.

#### handleLocalDelete()
This event has no effect at all, so stay in `InitialState`-

####handleRemoteCreate()
Remote create events are generally only meaningful in this state, as all the other states imply previous knowledge about the discussed file's existence. The event handling is pretty simple:

1. Put the file to the `FileTree`
2. Perform the task [[updateTimeAndQueue|Aggregation-Queue#update-an-actions-timestamp-and-restore-the-queue-order]].
3. Change to `RemoteCreateState`.

###Operation to execute
There is no operation to execute in this case.

