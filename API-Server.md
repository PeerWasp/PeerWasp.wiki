# API Server
The API server enables communication between PeerWasp and components outside the Java application or even other applications. This page describes the architecture of the server and how the API calls can be extended.  
## Architecture
The following figure depicts the architecture of the server component and the participants of the communication procedure. There are three building blocks that participate in an API call. First, there is a *client* that initiates the communication. Second, the *server* listens for incoming requests and processes them. Internally, the server has a set of associated *servlets*. Each servlet is responsible for a specific API call specified by an URL. Third and last, there exists a *handler* for each API call. Handlers execute the requests using the core components of the application.

![Server Architecture Overview](https://github.com/Hive2Hive/PeerBox/blob/master/documentation/server.png)


### Server and Servlets
The API server is based on a small embedded HTTP Server (`HttpServer`). The [Jetty](http://eclipse.org/jetty/) HTTP Server and servlet engine provides the implementation of the server.
Hence, each API call is a HTTP request - more precisely a HTTP POST request. 

#### Host and Port
The server is bound to `localhost`. Thus, only local connection attempts are successful. The server is listening on a port, which is searched during the initialization of the application. Since it is not possible to reserve a fixed port and the default port may already be in use, a free port is determined each time the application starts. The port is written into the application configuration file (`api_server_port`) and in the Windows registry if the application is running on Windows (`HKCU\Software\PeerWasp\api_server_port`). Furthermore, the server is running even if no user is logged in. 

#### Servlets

### Handlers

### Clients 

### Configuration


## Example: Recover File
The following setting shows the API call for recovering a file. Once the request is issued, a window will appear in which the file versions are listed. The user can select a version to recover and the file is recovered (downloaded). 
 
* File to recover: `/home/user/PeerWasp/myfile.txt`
* URL of Server: `http://localhost:30000/contextmenu/versions` 
* Request: 
    * HTTP POST request 
    * Header field `Content-Type` set to `application/json`
    * Request payload (json):

    ```json
    {
        "path":"/home/user/PeerWasp/myfile.txt"
    }
    ```

## Extending API
