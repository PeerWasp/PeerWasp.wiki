# Configuration Files
There exist several configuration files that persist settings of the application. 

## Where are the files stored?
The files are stored in a folder called `appdir`. It points to a folder in the user's home directory by default: `.../userhome/.PeerWasp/` (hidden folder).

### Change location with command line parameter 
There exists a command line parameter that allows changing the location of the `appdir`: `--appdir=location`. 
It can be used during development in order to run multiple instances at the same time and separating their files. 
Hence, it should not be set by end-users.

**Example**
```
java -jar peerwasp.jar --appdir=/home/MyUser/PeerWasp_AppDir
```

## App Config
The `AppConfig` stores settings that are valid application-wide. Hence, properties in the app config should not be tied to a specific user or user session.
The config is available from the beginning when the application starts.

Default values are stored in the resource file: `/config/default_app`

**Relevant Properties:**
- ApiServerPort

    specifies the port on which the HTTP server is listening. Note that it is not possible to force a specific port. The port is selected automatically during the initialization of the application.

- isTrayNotificationEnabled

    specifies whether tray balloon messages are enabled or not.
 
## Bootstrapping Nodes
The `BootstrappingNodes` configuration contains a list of addresses of other nodes.
The list is displayed in the GUI and allows the user to select a node to connect to.
Furthermore, the last node to which a successful connection was established during the join procedure is stored in order to select it the next time. 

Default values are stored in the resource file: `/config/default_bootstrappingnodes`

**Relevant Properties:**
- BootstrappingNodes

    specifies a list of bootstrapping nodes. 

- LastNode

    specifies the last node to which a successful connection was established.

## User Config
The `UserConfig` contains user specific properties. Each user that is logged in has its own configuration file.

Default values are stored in the resource file: `/config/default_user`

**Relevant Properties:**
- Username

    specifies the username of the user (H2H userId)

- RootPath

    specifies the path to the root folder of this user.