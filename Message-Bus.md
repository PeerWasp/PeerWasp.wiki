# Event Delivery with Message Bus
A crucial component of the application is a `MessageBus`, which is responsible for event
delivery within and between components. 
Instead of directly linking listeners and event sources, the message bus acts as mediator between
senders and receivers. Senders publish messages to the message bus while receivers
register themselves (subscription). Thus, senders and receivers do not know each other directly and the message bus is responsible for delivering messages to all recipients that are interested in certain message types. 

This page describes the message bus concept and shows how to implement new messages. 

## Message Bus Concept

The message bus is backed by the [MBassador message bus](https://github.com/bennidi/mbassador) library.
The following figure shows the concept of the message bus.

There exist one message bus in PeerWasp, i.e. it is implemented as a singleton.

Senders publish messages. Each message has a different type (class), but all of them eventually implement the `IMessage` interface, which is a marker interface for all PeerWasp messages. This is important because the message bus only accepts such messages.

Receivers must register themselves such that the message bus can deliver messages.
Furthermore, receivers implement methods with specific signatures in order to receive messages. The methods must (1) accept a message as parameter and (2) be annotated with the `@Handler` annotation.  
Usually, there exist specific listener interfaces that group and define required methods and signatures for certain message types. For instance, the `IUserMessageListener` defines the methods for receiving messages related to user events.


 


In theory, the event bus supports synchronous and asynchronous event delivery. Due to simplicity, PeerWasp only uses synchronous delivery.

![Message Bus](https://github.com/Hive2Hive/PeerBox/blob/master/documentation/message_bus.png)



## Usage
### Message Bus

### Handler

### Listener subscriptions

### Message publication and delivery