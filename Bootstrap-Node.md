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
Run the following command (replace `y.y.y` with the current version): 
```
java -Djava.net.preferIPv4Stack=true -jar bootstrap-node-y.y.y.jar
```

`-Djava.net.preferIPv4Stack=true` ensures that the node listens on the IPv4 interface and not on IPv6 interfaces (which may be the default).


