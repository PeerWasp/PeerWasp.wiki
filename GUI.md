# Graphical User Interface (GUI)
This page describes the GUI of PeerWasp. The following figure shows an overview of the GUI components. Each component is further described below.

Most of the GUI parts are written in Java using the [JavaFX](http://docs.oracle.com/javase/8/javase-clienttechnologies.htm) framework. Exceptions are the context menu and the tray because the former has to be written in a native language and is integrated into the operating system environment. The latter is written in AWT because JavaFX does not feature tray integration yet (see [feature request](https://javafx-jira.kenai.com/browse/RT-17503)).

The JavaFX GUI is written following the model-view-presented approach where the visible elements are separated from the logic and the model. 
The views are written using [FXML](http://docs.oracle.com/javase/8/javafx/fxml-tutorial/why_use_fxml.htm#JFXMG137). FXML is an XML-based declarative markup language that can be used to define user interfaces for JavaFX. Each FXML view has an associated controller, which implements the logic in Java.

![GUI Overview](https://github.com/PeerWasp/PeerWasp/blob/master/documentation/gui.png)


## Components 
### Main GUI
The Main GUI is responsible for setting up a new network or joining an existing network. Furthermore, new users can be registered and existing users can login.
Thus, the Main GUI is important at the very beginning after launching the application.
Once a user is logged in, the Main GUI is hidden.
Users that are logged in use different GUI components to interact with the application.

### Tray
The Tray has two responsibilities.
- It serves as a feedback channel for information about events that occurred by means of ballon messages and the tray icon. The tray icon is mainly used to indicate whether there are pending or failed operations while baloon messages inform about updated files or errors. 
- The tray allows opening other dialogs such as the settings view and the activity log.


### Settings and Synchronization

- bootstrapping nodes
- synchronization view, selective sync, status, ...

### Activity Log
The activity log contains information about events such as file operations that succeeded or failed.
* The internals are described in details on the following wiki page: [Activity log](https://github.com/PeerWasp/PeerWasp/wiki/Activity-Log)

### Shell Extension 
The context menu shell extension consists of two parts: a server part in the Java application and a shell extension written in C++, which integrates with the Windows Explorer. 
* The server is described on the following wiki page: [Server](https://github.com/PeerWasp/PeerWasp/wiki/API-Server)
* The context menu shell extension is described on the following wiki page: [Shell Extension](https://github.com/PeerWasp/PeerWasp/wiki/Context-Menu-(Windows-Explorer))
