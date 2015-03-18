The `InitialState` is usednfor two categories of files. The first category is files which are new to the local PeerWasp instance. The first event on a file (evidently a local create event in most cases). is handled in this state. The second category is files which have been soft-deleted, i.e. don't exist on the hard disk anymore, but are still stored in the Hive2Hive network and ready to be downloaded again. Generally, files are not in this state after a event affecting the network has been handled.

###Overridden event handlers

**`handleLocalCreate()`**

**`handleLocalDelete()`**

**`handleRemoteCreate()`**
Remote create events are generally only meaningful in this state, as all the other state imply previous knowledge about the discussed file's existence. The event handling is pretty simple:

1. FileTree.putFile(_this file_)
2. updateTimeAndQueue();

###Operation to execute


