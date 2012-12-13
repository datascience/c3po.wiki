# Installation Guide
This is an installation guide for c3po. It will help you setup and run the command line application as well as the web app in a server of your choice.

## Requirements
* Java 1.6
* MongoDB 2.0.5 or higher (64 Bit)
* Some Application Server (Tomcat/Jetty/JBoss 7) (Tested with JBoss 7 and Netty)
* c3po command line app 0.2.0 (https://github.com/downloads/peshkira/c3po/c3po-cmd-0.2.0.jar ~3MB)
* c3po war (https://github.com/downloads/peshkira/c3po/c3po-0.2.0.war ~56MB)
* FITS 0.6 (optional)

## Setup
Install Java, MongoDB (http://www.mongodb.org) and FITS(0.6) (https://github.com/openplanets/fits), if you haven't.
Take a note of the port where the mongo daemon is running (27017 by default)

## c3po

### General
c3po relies on some simple configuration parameters, like the db name, db host, db port, etc.
Defaults are supplied within the jar. However, if you want to override them create a file called ```.c3poconfig``` in your home directory and replace the following properties. The thread count specifies how many threads will be used during the parsing of the fits files.


```
c3po.thread.count = 8
db.host=localhost
db.port=27017
db.name=c3po
```

### Command Line Application
If you have downloaded the command line application (https://github.com/peshkira/c3po/downloads), you can run it with ```java -jar c3po.jar```. When you run the app without any parameters an error will be thrown and the help will be printed out. In general there are a couple of modes for the command line.

```
-g parse the FITS files from a directory
-c defines the name of the collection (required)
-r traverses the supplied directory recursively (optional)
```

The command line app also has the ability to generate a profile and to export the data in a csv file, that can be analyzed with spreadsheet processors.

### Web App
In order to deploy the web app get the .war file (https://github.com/peshkira/c3po/downloads) and deploy it into a application server of your choice. Here we describe two options: via JBoss or native via Play Framework

**JBoss**
The web app is created with PlayFramework version 2.0.4 and might not run in all containers but it is tested in JBoss 7.0.2 and 7.1.1.
The generated war is created according to [this](https://github.com/dlecan/play2-war-plugin/tree/release-0.8#jboss-71x--how-to-deploy-at-root-context-) guide (Thanks to [dlecan](https://github.com/dlecan)). If you follow the setup for the server of your choice, the application should be up and running.
There is a known bug, which stops the logs of any other application in the JBoss server as soon as you deploy the play app. Should be fixed in the comming versions of Play.

**Native**
If you want to run c3po native in Netty (provided by the PlayFramework), then you have to install the [play framework](http://playframework.org) on your system. Afterwards clone this repository and enter the c3po-webapi directory. Execute the following command ```play clean compile stage```. This will generate everything you need. Just run the generated start script ```target/start &```. This will run the app in production.



If you have any questions, contact me!