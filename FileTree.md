The `FileTree` class is used to represent all files in the user's PeerWasp domain and is the union of all local files and files in the network that are currently not synchronized to the local machine.

##Implementation

`FolderComposite rootOfFileTree`
SetMultimap<String, FolderComposite> deletedByStructureHash
SetMultimap<String, FolderComposite> createdByStructureHash
SetMultimap<String, FileComponent> deletedByContentHash
SetMultimap<String, FileComponent> createdByContentHash
boolean maintainContentHashes

void putFile(Path dstPath, FileComponent fileToPut)

FileComponent getFile(Path fileToGet)

FileComponent getOrCreateFileComponent(Path path, Boolean isFile, IFileEventManager eventManager)

FileComponent deleteFile(Path fileToDelete) 