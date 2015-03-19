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
Servlets are responsible for processing incoming requests from clients. Each servlet has an associated URL. Furthermore, each servlets expects a specific payload, i.e. a message containing information required to process the request. As a consequence, each servlet is responsibly for one API call.

For instance, the `ShareFolderServlet` responsible for the `share` call expects a `ShareMessage`, which contains the `Path` to the folder as specified by the client respectively the user.

The servlets accept POST requests and require JSON payload. Thus, the `Content-Type` header field of the POST request should be set to `application/json`.
The request payload is deserialized into Java objects (i.e. the message) using the [Google Gson](https://code.google.com/p/google-gson/) library. 

Servlets perform sanity checks and validity checks on incoming requests. These checks are mainly done without relying on other components. Thus, the checks are mostly formal and ensure proper syntax of the message.

As soon as a request is successfully transformed into the corresponding message, a handler instance is created, which further processes and completes the request.
Hence, each servlet has a corresponding handler.
For instance, the `ShareFolderServlet` delegates the request to a `ShareFolderHandler`.
In contrast to the servlets, the handler instances are aware of the internal components such as the file manager. 

### Handlers
Handlers decouple the server logic and the core logic. Thus, they sit between the servlets and the core components of the application.
For each API call, there should exist a corresponding handler.  
The handler implementation is in control of completing the request and forwarding the request to other components or loading GUIs.

For instance, the `ShareFolderHandler` processes a request to share a folder with another user. The handler receives the folder to share and checks that the folder exists. If it does, the handler loads and initializes a GUI where the user can specify the username of the other user.
The actual sharing of the folder is not done in the `ShareFolderHandler`, but in the `ShareFolderController` of the GUI which uses the `FileManager`.

### Configuration
Servlets are created by Guice dependency injection and the [servlet extension] (https://github.com/google/guice/wiki/ServletModule). 
The `ApiServerModule` contains the corresponding configuration of the servlets. 
There are two details for each servlet that need to be specified in the `ApiServerModule`:
* the binding: `bind(MyServlet.class);`
* the association between the URL and the servlet: `serve("/my/url/pattern").with(MyServlet.class);`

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
Extending the API is simple and works as follows:

1. Create a new servlet, inherit from the `BaseServlet` and specify the message type that is expected.
2. Implement the required methods (related to deserializing the message and handling the message). 
3. Create a new handler and give the servlet a provider for that handler type. 
4. Implement the handler (i.e. internal operations to perform if a request is received)
5. In the `ApiServerModule`: configure the new servlet.
    * bind the new servlet
    * specify the URL that should be served with the new servlet.
6. If the handler implements an associated interface, bind the interface to the implementation in the `AppModule`.