# Shell Extension
The shell extension allows interacting with the application from the Windows Explorer. Files can be marked and operations can be executed using the context menu.
Currently, the following operations are possible: (1) recovering previous versions of a file, (2) deleting files permanently (hard delete) and (3) sharing a folder with other users.

This page describes how the shell extension concept works and describes the implementation of the context menu.

## Architecture
The following figure shows the architecture of the shell extension. The extension is written in C++ and is embedded in the shell of Windows. It communicates with the server over HTTP POST requests with JSON payload.

In summary, the extension is initialized by the shell as soon as the user opens the context menu. The initialization determines whether the extension is further considered or not, i.e. whether the extension is enabled or not.
In a next step, the shell queries the extension for a context menu. This allows adding custom menu elements to the context menu. 
Finally, the shell will call invoke on the extension if the user selects a menu item of the custom menu. 
The extension will then execute the desired operation by issuing a request to the server. 

![Context Menu Extension](https://github.com/Hive2Hive/PeerBox/blob/master/documentation/context_menu.png)

## Implementation
Two interfaces are crucial and have to be implemented for a context menu shell extension. 
- [IShellExtInit](https://msdn.microsoft.com/en-us/library/windows/desktop/bb775096(v=vs.85).aspx): `Initialize` method
- [IContextMenu](https://msdn.microsoft.com/en-us/library/windows/desktop/bb776095(v=vs.85).aspx): `QueryContextMenu` and `InvokeCommand` methods

### IShellExtInit 
#### Initialize
The extension is initialized when the user opens the context menu. Thus, the menu is created on demand, which allows enabling and disabling menu items depending on the context. During the initialization, the extension determines the number of files that are marked and the actual paths to each file or folder in the user selection.

At the end of the initialization it must be clear whether the context menu should be shown or not. This depends on the selected files by the user as the context menu is only shown in the root path (it would not make sense to perform operations on files outside the root folder). The current root path is read dynamically from the Windows registry.
Furthermore, the current marked objects can be used to enable and disable menu items later depending on whether a file or folder is selected and whether a single or multiple objects are selected.

### IContextMenu
The `IContextMenu` interface specifies how the extension can add the custom menu to the context menu and how commands are invoked.

#### QueryContextMenu
The shell calls the `QueryContextMenu` method which allows adding the custom menu. Depending on the selected objects, some menu items are disabled (e.g. it is not possible to share a file or multiple folders at the same time).

#### InvokeCommand
If the user selects an operation of the menu, the shell calls `InvokeCommand`. The extension then creates a request depending on the selected files and the operation to be executed.
The request is issued to the server and the responsibility for completing the operation is handed over to the Java application.

##### Communication (HTTP Requests)
The [Casablanca C++ REST SDK](https://casablanca.codeplex.com/) is used to create HTTP POST requests with JSON payload. It should be downloaded automatically in Visual Studio with NuGet.

The port of the server is read from the Windows registry dynamically.

## Server
The server is described in detail on the following page of the wiki: [API Server](https://github.com/Hive2Hive/PeerBox/wiki/API-Server).

# Development 
## Registry Entries
### Register / Unregister Extension
The extension has to be registered in the Windows registry. This is usually done by the installer (i.e. for end-users). The extension can be added manually during development with the following commands executed as Administrator in a command line window.
 
- To register the extension:

```regsvr32 /s ContextMenu.dll```

- To unregister the extension: 

```regsvr32 /s /u ContextMenu.dll```

### Root Path
The extension queries the Windows registry for the root path in order to decide whether it should be displayed or not. The following key is required: 

```HKCU\Software\PeerWasp\rootpath ```

Thus, create and set it to an existing path (e.g. C:\PeerWasp) or edit and use the provided `.reg` file:

```regedit .\Utils\registry\rootpath.reg ```

### Server Port
The communication between the extension and the Java application is based on simple HTTP POST requests with JSON payload. 
Thus, the extension has to know the port where the HTTP server is listening at runtime. The extension queries the Windows registry for the following key:

```HKCU\Software\PeerWasp\api_server_port ```

Thus, create and set it to a valid port (integer), e.g. 30000. Alternatively, use the provided `.reg` file: 

```regedit .\Utils\registry\api_server_port.reg ```

# Debugging
In order to debug the shell extension, register the extension in the registry and set the required values in the registry (root path, server port). Afterwards, launch the Windows Explorer and attach the debugger to the process ```explorer.exe``` (Visual Studio: Debug -> Attach to Process).

## Helper Utilities
### HTTP Server for Development

There is a simple python based HTTP server that can be used during development and for debugging purposes. It prints JSON requests to standard output. 

- Run (python3 required):

```python.exe .\Utils\httpserver.py localhost 30000 ```

- shutdown the server with: 

```CTRL+C ```

### HTTP Client for Development
The script ```.\Utils\httpclient.py``` can be used to issue HTTP POST requests with JSON messages.
It script sends the requests to localhost on port 30000.

#### Example usage:
```
python httpclient.py delete /file/to/delete1.txt/file/to/delete2.txt 
python httpclient.py versions /file/to/recover.txt
python httpclient.py share /folder/to/share
```

