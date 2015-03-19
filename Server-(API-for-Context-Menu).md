# Server
The API server enables communication between PeerWasp and components outside the Java application or even other applications. This page describes the architecture of the server and how the API calls can be extended.  
## Architecture
The following figure depicts the architecture of the server component and the participants of the communication procedure. There are three building blocks that participate in an API call. First, there is a *client* that initiates the communication. Second, the *server* listens for incoming requests and processes them. Internally, the server has a set of associated *servlets*. Each servlet is responsible for a specific API call specified by an URL. Third and last, there exists a *handler* for each API call. Handlers execute the requests using the core components of the application.

![Server Architecture Overview](https://github.com/Hive2Hive/PeerBox/blob/master/documentation/server.png)

### Clients 

### Server and Servlets

### Handlers

### Configuration

## Extending API

