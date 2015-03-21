# Graphical User Interface (GUI)
This page describes the GUI of PeerWasp.
The following figure shows an overview of the GUI components. Each component is further described below.
Most of the GUI parts are written in Java using the [JavaFX]() **TODO: set link** framework. Exceptions are the context menu and the tray because the former has to be written in a native language and integrated into the operating system. The latter is written in AWT because JavaFX does not feature  tray integration yet (see [feature request]() **TODO: set link**).

The JavaFX GUI is written following the model-view-presented approach where the visible elements are separated from the logic and the model. 
The views are written using [FXML]() **TODO: set link**. Each FXML view has an associated controller, which implements the logic in Java.

![GUI Overview](https://github.com/Hive2Hive/PeerBox/blob/master/documentation/gui.png)


## Components 
### Main GUI
- setup network
- user registration / login

### Tray
- status
- balloon messages

### Settings and Synchronization
- bootstrapping nodes
- synchronization view, selective sync, status, ...

### Activity Log
The activity log contains information about events such as file operations that succeeded or failed.
* The internals are described in details on the following wiki page: [Activity log]() **TODO: set link**

### Shell Extension 
The context menu shell extension consists of two parts: a server part in the Java application and a shell extension written in C++, which integrates with the Windows Explorer. 
* The server is described on the following wiki page: [Server]() **TODO: set link**
* The context menu shell extension is described on the following wiki page: [Shell Extension]() **TODO: set link**
