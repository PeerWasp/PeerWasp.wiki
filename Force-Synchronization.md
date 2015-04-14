# Force Synchronization
If the application is running and the user is logged in, new and modified files are uploaded
and downloaded continuously as soon as changes are recognized. Local file events are cap-
tured by the watch service and processed by the state machine to determine the operation
that has to be executed. Similar, remote events are received from the network and pro-
cessed, which keeps the local files synchronized with changes made on other clients or by
other users in case of a shared folder. However, if the application is not running, events are
not received and processed. As a consequence, the files may not be synchronized anymore
if either local files or files in the network change. Thus, the application has to make sure
that the files are in a consistent state again as soon as the application is started and the
user is logged in: all modified or new files on disk must be uploaded and updated files in
the network must be downloaded. Furthermore, files that do not exist anymore should be
removed. 

This procedure is called force synchronization. It is executed directly after login and 
on demand (right click in synchronization view).

## Architecture
The following figure shows the architecture of force synchronization.
It consists of two main components. The first component is responsible for persisting metadata. The second component uses the stored metadata and the files in the network and on disk for synchronization. 

*Metadata* of the files on disk (file tree) as well as the user profile stored in the network are periodically saved in a database.
The database is an embedded [H2 database](http://www.h2database.com/). Each user has its own database which is stored in a file. The database is created or loaded during the login procedure. [sql2o](http://www.sql2o.org/ ) is used to simplify SQL query handling. Furthermore, [HikariCP](https://brettwooldridge.github.io/HikariCP/) provides a JDBC connection pool (respectively a `DataSource`).
The metadata mainly contains the following attributes: file path, boolean flag indicating whether it is a file or a folder, the content hash.
`ForceSynchronization` uses the metadata stored in the database, the files on disk and the user profile form the network to synchronize the files. This is done iteratively by looking at each file or folder and determining a result, i.e. deciding the operation to execute (e.g. upload, download, conflict, ...).

![Force Synchronization Overview](https://github.com/PeerWasp/PeerWasp/blob/master/documentation/persistency.png)

## Synchronization
The synchronization is done in two steps. First, the local file tree is updated. Second, the files are actively synchronized by uploading or downloading files.

### Tree initialization 
Since the file tree may be out of date or not exist yet, a new tree is created. The tree contains all files of the user profile in the network as well as all files on disk. It is not important whether a file exists on disk and in the network or only on disk or only in the network.
The purpose of the initialization is that the tree covers the whole "file universe", i.e. each possible file is represented in the tree regardless of its physical location.

### Synchronization
After building the file tree, 4 views are built:
- local files on disk, i.e. the current view on disk)
- local files according to the database, i.e. the past view on disk
- remote files in the network, i.e. the current view as given by the network
- remote files accroding to the database, i.e. the past view in the network

The four views represent the current and the past view on disk and in the network. These views are used to synchronize the files.
For each file, the following procedure is executed.
First, it is determined whether the file *exists* or *existed* according to the four views. This results in 4 boolean values: exists on disk, exists in the network, existed on disk, existed in the network.
The booleans result in 16 different cases that may occur. 15 of them are considered (it cannot occur that all flags are false). Each case can be used to determine the operation that needs to be executed in order to synchronize the files.

For instance, if a file *exists on disk*, but not in any other view, it should be uploaded, i.e. added to the network.
If a file exists on disk as well as in the network, the content hashes are used to determine how the file is synchronized by uploading, downloading or conflicting the file.

The following [Table](https://cdn.rawgit.com/PeerWasp/PeerWasp/master/documentation/persistence/table.html) (available as [csv](https://github.com/PeerWasp/PeerWasp/blob/master/documentation/persistence/persistence.csv))
lists all cases and how synchronization is performed.

