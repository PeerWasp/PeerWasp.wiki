The file tree represents all files in the user's PeerWasp domain and is implemented in the `FileTree` class. The file tree forms the union of all local files and files in the network that are currently not synchronized to the local machine.

The root of the file tree is defined by the path of the user's PeerWasp folder. The relation between a folder and its content is implemented using the Composite Pattern as shown [[here|TODO]]

The file tree is not only used to keep the representation of the user's file up-to-date. The `FileTree` class does also provide `SetMultimap`s needed to detect and perform move operations. Move operations, as well as the `SetMultimap`s are described [[here|TODO]].

## Why a tree an not a simple file list

* Hierarchical relations (move / hierarchical hashes)

##Implementation

`FolderComposite rootOfFileTree`
SetMultimap<String, FolderComposite> deletedByStructureHash
SetMultimap<String, FolderComposite> createdByStructureHash
SetMultimap<String, FileComponent> deletedByContentHash
SetMultimap<String, FileComponent> createdByContentHash
boolean maintainContentHashes


### Operations

Put files:
void putFile(Path dstPath, FileComponent fileToPut)
Call putComponent on root, see [[FolderComposite.putComponent()|TODO]] for more. (same for other operations)
Get files:
FileComponent getFile(Path fileToGet)

FileComponent getOrCreateFileComponent(Path path, Boolean isFile, IFileEventManager eventManager)

Delete files:

FileComponent deleteFile(Path fileToDelete) 