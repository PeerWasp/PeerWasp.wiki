# Configuration Files
There exist several configuration files that persist settings for the application. 

## Where are the files stored?
The files are stored in a folder called `appdir`. By default, it points to a folder in the user's home directory: `.../userhome/.PeerWasp/` (hidden folder).

### Change location with command line parameter 
There exists a command line parameter to change the location: `--appdir=location`. 
It can be used during development in order to run multiple instances at the same time and separating their files. 
Hence, it should not be set by end-users.

#### Example
```
java -jar peerwasp.jar --appdir=/home/MyUser/PeerWasp_AppDir
```

## App Config
The `AppConfig` stores settings that are valid application-wide. Hence, properties in the app config should not be tied to a specific user or user session.
The config is available from the beginning when the application starts.

### Relevant Properties: 
- ApiServerPort

    specifies the port on which the HTTP server is listening. Note that it is not possible to force a specific port. The port is selected automatically during the initialization of the application.

- isTrayNotificationEnabled

    specifies whether tray balloon messages are enabled or not.
 
## Bootstrapping Nodes

## User Config


