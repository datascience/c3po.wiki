# Installation Guide
This is an installation guide for c3po. It will help you setup and run the command line application as well as the web app in a server of your choice.

## Requirements
* Java 1.6
* MongoDB 2.0.5 or higher
* Some Application Server (Tomcat/Jetty/JBoss 7) (Tested with JBoss 7)
* c3po command line app 0.1.1 (https://github.com/downloads/peshkira/c3po/c3po-cmd-0.1.1.zip ~3MB)
* c3po war (https://github.com/downloads/peshkira/c3po/c3po-webapp-0.1.0-CR.war ~31MB)
* FITS 0.6 (optional)

## Setup
Install Java, MongoDB (http://www.mongodb.org) and FITS(0.6) (https://github.com/openplanets/fits), if you haven't.
Take a note of the port where the mongo daemon is running (27017 by default)

## c3po

### General
c3po relies on some simple configuration parameters, like the db name, db host, db port, etc.
Defaults are supplied within the jar. However, if you want to override them create a file called '.c3poconfig'
in your home directory and replace the following properties. The thread count specifies how many threads will be used during the parsing of the fits files.


```
c3po.thread.count = 8
db.host=localhost
db.port=27017
db.name=c3po
```

### Command Line Application
If you have downloaded the command line application (https://github.com/peshkira/c3po/downloads), you can run it with
java -jar c3po.jar or the script provided. When you run the app without any parameters an error will be thrown and the help will be printed out. In general there are a couple of modes for the command line.
You can parse the FITS files from a directory of your choice (-g switch). You will also have to supply a collection name (-c switch), which will be an identifier of the data you just parsed. If your data is distributed into sub folders use the recursive option (-r switch).
The command line app also has the ability to generate a profile and to export the data in a csv file, that can be analyzed with tools like Microsoft Excel or OpenOffice/LibreOffice.

### Web App
In order to deploy the web app get the .war file (https://github.com/peshkira/c3po/downloads) and deploy it into a application server of your choice.
The web app is created with PlayFramework version 2.0.1 and might not run in all containers.
The generated war is created according to [this](https://github.com/dlecan/play2-war-plugin/tree/release-0.5#how-to-deploy-in-my-favorite-application-server-) guide (Thanks to [dlecan](https://github.com/dlecan)). If you follow the setup for the server of your choice, the application should be up and running. (Tested on JBoss 7.0.2)

If you have any questions, contact me!