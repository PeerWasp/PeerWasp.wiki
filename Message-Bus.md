# Event Delivery with Message Bus
A crucial component of the application is a `MessageBus`, which is responsible for event
delivery within and between components. 
Instead of directly linking listeners and event sources, the message bus acts as mediator between
senders and receivers. Senders publish messages to the message bus while receivers
register themselves (subscription). Thus, senders and receivers do not know each other directly and the message bus is responsible for delivering messages to all recipients that are interested in certain message types. 

This page describes the message bus concept and shows how to use the message bus and implement new messages. 

## Message Bus Concept

The message bus is backed by the [MBassador message bus](https://github.com/bennidi/mbassador) library.
The following figure shows the concept of the message bus.

![Message Bus](https://github.com/PeerWasp/PeerWasp/blob/master/documentation/message_bus.png)

### Message Bus
There exist one message bus (`MessageBus`) in PeerWasp, i.e. it is implemented as a singleton. The bus accepts only `IMessage` messages. 
In theory, the event bus supports synchronous and asynchronous event delivery. Due to simplicity, PeerWasp only uses synchronous delivery.

### Senders
Senders publish messages by calling `publish(message)`. Each message has a different type, but all of them eventually implement the `IMessage` interface. This interface is a marker interface for all PeerWasp messages. This is important because the message bus only accepts such messages.

### Receivers
Receivers must register themselves by calling `subscribe(instance)` such that the message bus can deliver messages.
Furthermore, receivers implement methods with specific signatures in order to receive messages. The methods must (1) accept a message as parameter and (2) be annotated with the `@Handler` annotation.
The message bus delivers messages depending on the methods of the registered receiver.

For instance, if a component wants to receive a `LoginMessage`, it must implement the corresponding handler method `@Handler void onUserLogin(LoginMessage login);`
 
Usually, there exist specific listener interfaces that group and define required methods and signatures for certain message types. For instance, the `IUserMessageListener` defines the methods for receiving messages related to user events.



## Usage
### Message Bus
The message bus is configured in the `MessageBus` class, which directly extends from the MBassador event bus. It should not be required to change the configuration. 

### Handler and Message
The following example shows the relationship between messages and receivers.
The `MyMessage` message class implements the `IMessage` interface and the receiver has a corresponding method,
which has a `MyMessage` parameter and the `@Handler` annotation. 
   
```java
// the message class
public class MyMessage implements IMessage {
    private String information;
    public MyMessage(String information) { 
        this.information = information; 
    }
    public String getInformation() { 
        return information; 
    }
}

// the receiver class is interested in MyMessage messages
public class MyListener {
    // MyListener wants to receive MyMessage messages and hence, must 
    // implement a corresponding handler method with signature and annotation
    @Handler
    public void onMyMessageReceived(MyMessage message) {
        System.out.println(message.getInformation());
    }
}
```

### Listener subscriptions
Each listener has to be registered in order to receive messages. 

```java
// message bus instance (note: singleton)
MessageBus messageBus;

// register a listener
MyListener receiver = new MyListener();
messageBus.subscribe(receiver);
// receiver will now receive publishes messages if they have the type MyMessage. 
```
### Message publication and delivery
In order to publish messages, a reference to the message bus is required. 
Senders simply create messages and publish them. 

```java
// message bus instance (note: singleton)
MessageBus messageBus;

// create new message and set parameters as desired
MyMessage message = new MyMessage("Hello World"); 
// publish message, blocks until all subscribers received and handled message
messageBus.publish(message);

// the listener instance that was subscribed earlier will
// receive the message and print "Hello World" accordingly. 
```

### Automatic Listener Subscription
If instances are created via dependency injection by Guice, it is not required to register the objects and call `subscribe`.
The `AppModule` has a custom rule in place that registers every instance that is created by Guice automatically. This simplifies the message bus management as every instance directly is able to receive messages. 

Note: this only holds for instances created by Guice. Manually created instances using the `new` keyword must be registered manually.
However, most major components are handled by Guice. 