This chapter discusses the architecture and the implementation of the PeerWasp core. It is divided into the following sub-chapters:


1. [[Files and folders | Files-and-folders]] describes how files and folders are represented in the PeerWasp core and in particular, how they are organised in a hierarchical data structure called the _file tree_. It also discusses important properties of the implementing classes.

2. [[File event aggregation | File-event-aggregation]] is the biggest part of this documentation as it describes the entire life time of file events, from the creation to the successful operation in the Hive2Hive network. This part explains all the components used to build the aggregation, such as the file event manager, the per-file state machine, or the file event aggregator.

3. [[Force synchronization | TODO]] describes a concept to remedy possible file inconsistencies between the local machine and the network. These are usually induced by errors in the file event aggregation or failed network operations.

4. [[States | AbstractActionState]] documents all states used to implement the aforementioned state machine. To separate the introduction of concepts from the little details, this is discussed in an own sub-chapter. 

Next page: [[List of file events|List-of-file-events]]