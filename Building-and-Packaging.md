# Windows Installer

## Requirements
In order to package the application and create a Windows installer for distribution, the following additional software is required. 

Note: build script is taylored to Windows x64 

- [ant] (https://ant.apache.org/): extract and include ```/bin``` folder in ```PATH``` variable.
- [maven] (https://maven.apache.org/): extract and include ```/bin``` folder in ```PATH``` variable.
- [Visual C++] (http://www.visualstudio.com/): Microsoft Visual Studio environment with Visual C++ 2013 compiler.
- [launch4j] (http://launch4j.sourceforge.net/): install the Launch4j Executable Wrapper.
- [Inno Setup 5] (http://www.jrsoftware.org/isinfo.php): install the *QuickStart Pack*.

## Creating Windows Installer - How it works
Creating the installer works as follows. In general, the ant build script is responsible for the coordination of all subtasks. First, the Java code is compiled and a jar package is created (using *maven*). Furthermore, all Java dependencies are copied into an external folder (```lib/```).
Second, the shell extension is compiled (using the *Visual C++ Compiler*) and packaged in a DLL. Two versions are created: x86 and x64 DLL. The DLLs and their dependencies are copied as well.
Next, an exe launcher for the Java application respectively the jar is created (using *launch4j*). The launcher is responsible for launching the Java VM with the correct parameters. 
Finally, everything is wrapped in an installer (using *Inno Setup*) that can be distributed.

## Create Installer for Windows - Step by Step
### Preparations and Configuration (property files) 

#### Version
- Open ```App.properties``` and set the property ```app.version``` to the current version (same as in the ```pom.xml``` file). It should have the form ```x.x.x``` (integers only).
- The Java version is specified in the ```launch4j.properties``` file. The required minimal version can be set with the variable ```launch4j.java_version_min```.

#### Miscellaneous
- Paths to additional applications (e.g. Visual Studio and Inno Setup) are specified in *.properties files. Usually, it is not required to adapt these files if default locations are used (such as C:\Program Files\\...). Otherwise, the paths should be set accordingly.
- Make sure that the ```JAVA_HOME``` variable is set. It should point to the JDK (e.g. ```C:\Program Files\Java\jdk1.8.0\```). Maven will use the JDK specified by the ```JAVA_HOME``` variable to compile the Java code and package the application.
- If it is the first time the installer is built, an additional step is required because Visual Studio respectively [NuGet](https://www.nuget.org/) must download additional dependencies for the shell extension first. Thus, open the Visual Studio solution ```.\WindowsShellExtensions\ContextMenu.sln``` and wait until nuget finishes downloading the required dependencies. Afterwards, build the project and make sure that building succeeds. Once done, compiling is done by the ant build script for future builds.
 
### Building and Packaging
- ```cd``` into the ```build``` folder.
- run ```ant win_package``` in order to package the application and create an installer.
- Note: the installer works with Windows x64 and x86 and contains all files required to run on either platform. Hence, packaging must be done on a Windows x64 machine due to 64-bit compilation.

# Java Package without Installer
Maven can be used to create a simple Java package (.jar) without an installer and without the shell extension. 

Run: 
```
mvn package -DskipTests
```

The package will be created in the `target/` folder. In addition, all further Java dependencies are copied into the `lib/` folder. 

# Development
## Snapshots
To build an installer using the current ```x.x.x-SNAPSHOT``` version, temporarily set the property ```app.jarname``` in ```App.properties``` to the name of the jar file.

## H2H Packaging
If snapshot versions of dependencies are required (e.g. during development or testing), the H2H processframework and core must be installed in the local maven repository. This is only required during development. 

H2H processframework:
```
cd into process framework folder
mvn install -DskipTests -Dmaven.javadoc.skip=true
```

H2H core:
```
cd into Hive2Hive folder
mvn install -DskipTests -Dmaven.javadoc.skip=true
```

Create installer:
```
cd into build folder
ant win_package
```


