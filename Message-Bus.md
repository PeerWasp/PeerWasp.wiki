# Event Delivery with Message Bus
A crucial component of the application is a `MessageBus`, which is responsible for event
delivery within and between components. 
Instead of directly linking listeners and event sources, the message bus acts as mediator between
senders and receivers. Senders publish messages to the message bus while receivers
register themselves (subscription). Thus, senders and receivers do not know each other directly and the message bus is responsible for delivering messages to all recipients that are interested in certain message types. 

This page describes the message bus concept and shows how to implement new messages. 

## Message Bus Concept

![Message Bus](https://github.com/Hive2Hive/PeerBox/blob/master/documentation/message_bus.png)
[MBassador message bus](https://github.com/bennidi/mbassador)


## Usage
### Message Bus

### Handler

### Listener subscriptions

### Message publication and delivery