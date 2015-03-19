# Create package
* Make sure that the last H2H version is specified in the `pom.xml` file. Set `x.x.x` to the current version: 
```xml
<properties>
    <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
    <jdk.version>1.8</jdk.version>
    <h2h.version>x.x.x</h2h.version>
</properties>
```
* `cd` into the `bootstrap-node` folder.
* Create a package. The jar package will be created in the `target/` folder. Furthermore, all dependencies are copied into the `lib/` folder next to the jar package. 
Command:  
```
mvn package -DskipTests
```

# Run Node
There are two ways of running a node. First, an initial node can be created. An initial node does not connect to another node because it is the very first node of a network.
Second, a node can join an existing network. Thus, an address of another node is required in order to establish a connection to the network.

## Create Network (create initial node)
Run the following command. Replace `y.y.y` with the current version:
```
java -Djava.net.preferIPv4Stack=true -jar bootstrap-node-y.y.y.jar
```
## Join Network (connect to existing node) 
Run the following command. Replace `y.y.y` with the current version and specify the address of the node by replacing `address_of_the_node`:
```
java -Djava.net.preferIPv4Stack=true -jar bootstrap-node-y.y.y.jar address_of_the_node
```

# Notes
`-Djava.net.preferIPv4Stack=true` ensures that the node listens on the IPv4 interface and not on IPv6 interfaces (which may be the default).


