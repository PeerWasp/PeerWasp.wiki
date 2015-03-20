The `InitialState` is usednfor two categories of files. The first category is files which are new to the local PeerWasp instance. The first event on a file (evidently a local create event in most cases). is handled in this state. The second category is files which have been soft-deleted, i.e. don't exist on the hard disk anymore, but are still stored in the Hive2Hive network and ready to be downloaded again. Generally, files are not in this state after a event affecting the network has been handled.

###Overridden event handlers

**`handleLocalCreate()`**
The local create handling in this state is quite complex and is used whenever a file is created in the local file system. This handler has to distinguish the following cases:

* ** The file new to the user's PeerWasp domain** as it was created just now and does not exist in the network yet. Upload it now.
* ** The file was moved from another locaction** and is actually known to the system, but only at its old location. Move the file in the network.
* ** The file is a recreation of a soft-deleted file. This happens when 

TODO.

**`handleLocalDelete()`**
This event has no effect at all, so stay in `InitialState`-

**`handleRemoteCreate()`**
Remote create events are generally only meaningful in this state, as all the other states imply previous knowledge about the discussed file's existence. The event handling is pretty simple:

1. Put the file to the `FileTree`
2. Perform the task [[updateTimeAndQueue|TODO]].
3. Change to `RemoteCreateState`.

###Operation to execute


