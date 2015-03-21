This page documents how PeerWasp detects move operations on files or folders and how they are handled. The `FolderWatchService` does only observe create, delete, and update events on the file system. Furthermore, it is not aware of related events on different files. This makes the detection of file and folder moves a little tricky, as PeerWasp has to discover this relationship on its own.

The content hash and structure hash properties of files and folder are crucial for the move detection. They are explained [[here|TODO]]. 

### The SetMultimaps
The following `SetMultimaps` enable PeerWasp to detect moves. A `SetMultimap` maps a set of objects as a value to a key in a very convenient way. In this case, the key is the content hash of the file or the structure hash of a folder. The values are sets storing all the files or folders which have recently been deleted or created and match to the corresponding hash.

SetMultimap<String, FolderComposite> deletedByStructureHash
SetMultimap<String, FolderComposite> createdByStructureHash
SetMultimap<String, FileComponent> deletedByContentHash
SetMultimap<String, FileComponent> createdByContentHash

### Simple move

#### Move a file
PeerWasp stores a deleted `FileComponent` in `deletedByContentHash` using its content hash as a key. When a local create event occurs on a different file, PeerWasp checks this map to find out if recently deleted file with the same content hash is known and reports a move operation in this case. Once this detection was successful, the move event can be handled as described [[here|State-Machine#locally-move-a-file]].

#### Move a folder
Detecting folder moves is pretty similar, but uses the structure hash and `deletedByStructureHash`. When a new folder is created, its structure hash is computed in a first shot by traversing the folder on disk. If this hash matches the structure hash of a previously deleted folder, the move operation can be performed without the need to hash over all the files in the folder, as they are known and don't need to be registered anymore. This prevents hashing over the content, which could be a very intensive task if the moved folder contains many or big files.

### Swapped move
The `FolderWatchService` does not consistently report the events in the same sequence, thus, a create event on the new file is often reported before the delete event on the old one. This makes it impossible to detect the move operation as described above. To solve this problem, PeerWasp used two other `SetMultimap`s, namely `createdByContentHash` and `createdByStructureHash` to keep track of recently created objects. When the delete finally is reported, the move can still be detected
