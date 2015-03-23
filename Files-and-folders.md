This page describes how files and folder are represented in PeerWasp.

***

* [[The composite| files-and-folders#the-composite]]
  * [[AbstractFileComponent | files-and-folders#AbstractFileComponent]]
    * [[AbstractFileComponent properties| files-and-folders#abstractfilecomponent-properties]]
    * [[AbstractFileComponent methods| files-and-folders#abstractfilecomponent-methods]]
  * [[FolderComposite| files-and-folders#foldercomposite]]
    * [[FolderComposite properties| files-and-folders#foldercomposite-properties]]
    * [[FolderComposite methods| files-and-folders#foldercomposite-methods]]
* [[FileTree| files-and-folders#filetree]]
  * [[Why a tree?|files-and-folders#why-a-tree]]
  * [[FileTree properties|files-and-folders#filetree-properties]]
  * [[FileTree methods| files-and-folders#filetree-methods]]

***

## The composite

The relationship between a folder containting files and additional folders is reasonably implemented with help of the [compsite pattern](Composite pattern). The following classes represent the roles of the pattern in our implementation:

* _Component_: FileComponent (interface)
* _Leaf_: FileLeaf (for files)
* _Composite_: FolderComposite (for folders)

Common attributes and methods have been merged into an abstract base class `AbstractFileComponent` as shown in the figure below. Since the `FileLeaf` does not add much to the base class, its documentation is omitted here.

![](https://github.com/Hive2Hive/PeerBox/blob/master/documentation/FileComposite_simple.png)

### AbstractFileComponent


#### AbstractFileComponent properties:
* `IAction action`: Binds this `AbstractFileComponent` to an `Action instance (and vice-versa). `Action` encapsulates the state machine from the `AbstractFileComponent and is responsible to handle events and switch the state as described [[here|TODO]].
* `String contentHash`: A hash representing the content of an `AbstractFileComponent`. The computation of this content hash is different for files (`FileLeaf`) and folders (`FolderComposite`). Where as the content hash of a file is simply computed by reading the whole file content (no meta data) and computing the hash over it, the content hash of a folder is a hash over all the content hashes of it's children. This makes computing content hashes for folders very easy and fast once the content hashs for all contained files are computed. The content hash is important for two operations. First of all, equal content hashes are a prerequisite to detect move operations from delete and create events as described [[here|TODO]]. Addtionally, the content hash makes it possible to track down changes to verify if modify events triggered by the file system did originate from content changes. This is important since changes of the meta data of a file trigger modify events as well. Content hashes are used for folders as well to easily track down changes in the file tree. It is very easy to verify that a certain subtree did not change by checking the content hash of the subtree's root folder.

* `boolean isSynchronized`: This boolean flag indicates if the file or folder is synchronized onto this machine. This is important because of the selective synchronization feature allowing to locally delete files. Since events for such files still need to be handled in certain cases, they are kept in the file tree, but are clearly marked as not synchronized (or, interchangably, soft-deleted.) 

* `boolean isUploaded`: This boolean flad indicates if the file was uploaded to the network yet or not. Hence, it is initially false for locally created files and is set to true once the upload was successful. This property is needed to enforce a specific order in uploading files. This is important since Hive2Hive does not allow to add files if the containing folder has not been manually created in the network yet. This, it is mandatory that the parent folder was uploaded before if a new file should be uploaded.

* `FolderComposite parent`: A file often needs access to its parent folder, e.g. to check if it was uploaded before as discussed in the last paragraph. Another case is a changing content hash. Since the parent folders content hash is defined as a hash over the content hashes of all it's children, the child triggers a content hash update on the parent once its own content hash changes.

***

### FolderComposite
This class is used to represent folders. We document the major differences to the base class `AbstractFileComponent` here.

#### Properties

* `SortedMap<Path, FileComponent> children`: This map is used to store references to all folder and files contained in this folder, ordered by their paths. This map is important in the methods to manipulate the content of the folder, which are discussed below.

* `String structureHash`: This hash is only defined for folders since it is meaningless for simple files. It is a hash over the paths of all contained files and folders which is used to represent the content of the folder on a higher level, without considering the content of simple files. `structureHash` is important to detect folder moves as described [[here|TODO]].

#### Methods

* `void putComponent(Path path, FileComponent toPut)`:
This method is used by `FileTree` or recursively by itself to traverse the folder structure and put a new file or folder into the tree. If there already exists a file with this path, it is removed and replaced.

* `FileComponent getComponent(Path path)`: Returns the `FileComponent` with the provided path or `null` if it does not exist.

* `FileComponent deleteComponent(path path)`: Deletes the `FileComponent` with the provided path and returns it or `null` if it did not exist.

## FileTree

The file tree represents all files in the user's PeerWasp domain and is implemented in the `FileTree` class. The file tree forms the union of all local files and files in the network that are currently not synchronized to the local machine.

The root of the file tree is defined by the path of the user's PeerWasp folder. The relation between a folder and its content is implemented using the Composite Pattern as shown [[here|TODO]]

The file tree is not only used to keep the representation of the user's file up-to-date. The `FileTree` class does also provide `SetMultimap`s needed to detect and perform move operations. Move operations, as well as the `SetMultimap`s are described [[here|TODO]].

### Why a tree?
Using a tree-like structure makes operations that depend on the hierarchy of the files much easier. For example, consider moving a folder. The file tree makes it possible to detach a sub-tree from one branch and and add it to another, which is a very straightforward and convernient handling. Other data structures (we considered simple `List<FileComponent>` and `Map<Path, FileComponent>` as well) make the handling of this operation cumbersome, as all elements contained in the subtree need to be searched and replaced accordingly accordingly.

### FileTree properties

* `FolderComposite rootOfFileTree`: This represents the root folder, i.e. the folder selected by the user containing all the synchronized files.

* `SetMultimap<String, FileComponent> deletedByContentHash`: This SetMultimap is used to store a recently deleted `FileComponent` instance by its content hash. This is important to detect move operations as described [[here|TODO]]
* SetMultimap<String, FileComponent> createdByContentHash: Similar to `deletedByContentHash`, this property is used to detect swapped move operations, where the create event preceeds the delete event as described [[here|TODO]].


### FileTree methods
The following methods are just wrapper for very similar methods invoked on the `FolderComposite rootOfFileTree`, since manipulating the content of a folder is implemented as the corresponding folder's responsibility.

* `void putFile(Path dstPath, FileComponent fileToPut)`: Used to attach a file or folder to the tree, internally calls `rootOfFileTree.putComponent(dstPath, fileToPut);`.

* `FileComponent getFile(Path fileToGet)`:  Used to get a file or folder from the tree, internally calls rootOfFileTree.getComponent(fileToGet);

* `FileComponent getOrCreateFileComponent(Path path, Boolean isFile, IFileEventManager eventManager)`: Also calls `rootOfFileTree.getComponent(fileToGet);` to return an existing file or folder. However, in case it does not exist yet, it is created and returned, **__but not yet attached to the tree__**. This is done later in the event handling procedure.

* `FileComponent deleteFile(Path fileToDelete)`: Used to delete a file from the tree, internally calls rootOfFileTree.deleteComponent(fileToDelete);`.