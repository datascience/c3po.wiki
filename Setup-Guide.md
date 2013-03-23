# Setup Guide
This is an installation guide for C3PO 0.3.0. It will help you setup and run the command line application as well as the web app in a server of your choice. If you don't want to build the application yourself, please download the binaries [here](https://github.com/peshkira/c3po/wiki/Downloads).

## Requirements
* Java 1.6
* MongoDB 2.0.5 or higher (64 Bit!!!)
* Some Application Server (Tomcat/Jetty/JBoss 7) (if you want to run the web app)
* Play Framework (if you want to run the web app)
* FITS 0.6 (optional)

## Setup
Install Java, MongoDB (http://www.mongodb.org) and FITS(0.6) (https://github.com/openplanets/fits), if you haven't. Take a note of the port where the mongo daemon is running (27017 by default).
Clone this repository to a location of your choice. (For this guide we assume ~/c3po)

### General
C3PO relies on some simple configuration parameters, like the db name, db host, db port, etc.
Defaults are supplied within the jar. However, if you want to override them create a file called ```.c3poconfig``` in your home directory and replace the properties you want. C3PO will use the defaults for all properties that you skip.

```
c3po.thread.count=8  # specifies how many threads will be used during parsing.
db.host=localhost      # the host where mongo is running
db.port=27017          # the port where mongo is listening
db.name=c3po           # the mongo db name
```

### Command Line Application
You can achieve a few things with the CLI. First, you can parse FITS files and import them to the mongo db. Second, you can generate a profile (xml file) that contains the data in an aggregated fashion. And third, you can export the data in a csv file, that can be analyzed with spreadsheet processors.

**Build**

In order to build the command line application (CLI), you will have to navigate to the cloned repository, build the projects and create a runnable jar for the CLI. To do that, do the following
```
cd ~/c3po/
mvn clean install -Dmaven.test.skip  # skip the tests and wait for maven to download the internet
cd c3po-cmd                          # navigate to the cli project
mvn assembly:assembly                # build the runnable jar
cp target/c3po-cmd-0.3.0-jar-with-dependencies ~/Desktop/c3po-cmd-0.3.0.jar  #optionally copy the runnable jar to your desktop or another location
```

**Run**

In order to run the application and see some useful output you will need to start mongo (if you haven't) and
you will need some FITS files. Please refer to the [mongo](http://docs.mongodb.org/manual/) and [FITS](http://code.google.com/p/fits/wiki/user_guide) documentation to see how to do this.

Provided, you have build the executable jar, just run this command ```java -jar c3po-cmd-0.2.0.jar```. If you run the CLI without any parameters an error will be thrown and the help will be printed out. In general there are a couple of modes for the command line.

```
-c  # defines the name of the collection on which to operate (required)
-g  # parse the FITS files from a directory
-i  # defines the type of metadata. Currently we support 'FITS' (default) and 'TIKA'.
-r  # traverses the supplied directory recursively (optional) (use in combination with -g)

-p  # generates a xml profile of the specified collection
-ie # includes a list of element identifiers within the profile (optional)

-e  # exports a csv file of the specified collection

-h  # prints a help message
-v  # prints version information
```

### Web Application
The Web App provides a UI for the data and allows you to filter the data, select some sample records, export data (xml profile and csv), but also to integrate with tools like [PLATO](https://github.com/openplanets/plato) and [SCOUT](https://github.com/openplanets/scout).

**Build and Deploy**

The Web App is developed with the [Play Framework](http://www.playframework.com) and so you will have to decide how you want to deploy the application. There are two options:
1. natively (with play)
2. deploy a war in a servlet container

Note that version 0.3.0 uses Play 2.0.4, so make sure you install the correct version.

**Native**

If you want to run C3PO native in Netty (provided by the PlayFramework), then you have to install play on your system. Afterwards navigate to the webapi directory with ```cd ~/c3po/c3po-webapi```. Execute the following command ```play clean compile stage```. This will generate everything you need. Just run the generated start script ```target/start &```. This will run the app in production. 
Fire up a Browser and navigate to ```localhost:9000/c3po```. You should see the application running.

This is tested under Linux and Unix, so Windows users might need to do something different. Please refer to the play guide or deploy in a servlet container.

**JBoss/Tomcat**

Normally the war should be deployable in any servlet container, however it is tested only in JBoss 7.0.2, 7.1.0 and 7.1.1 and Tomcat 7. If you want to try another version or another server follow this guide, but you might need to do some things differently. For more information also check [this](https://github.com/dlecan/play2-war-plugin/) guide. (Thanks to [dlecan](https://github.com/dlecan))

If you choose JBoss, then you will have to navigate to ```cd ~/c3po/c3po-webapi``` and execute ```play package```. This will generate a .war in your target folder. Take the war and rename it to ROOT.war. (Read dlecans guide for more information, why this is necessary). 
Depending on the version of JBoss you have chosen, you will also have to do some minor adjustments to the JBoss standalone.xml configuration file. Refer to dlecans guide for the actual steps (https://github.com/dlecan/play2-war-plugin/wiki/Deployment).
Once you have done all this, just copy the war in the JBoss deployment folder and start the server.
Fire up a Browser and navigate to ```localhost:8080/c3po```. You should see the application running.


If you have any questions, contact me!