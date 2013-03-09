# Developers Guide
This is a short development guide that offers some insights into the structure and architecture of C3PO.
If you want to contribute or develop your own features, take a look here.

## Want to contribute
Well, thank You! You are awesome!
First, fork this repository and clone your fork.
Afterwards finish reading this guide and start hacking. If you have any questions please contact me. Also, if you find any issues, please report them here in this repository (issues are enabled).

## Project Structure
C3PO is built and organised with Maven. Well, most of it. Here is the current structure.
```
c3po 
|-- c3po-api
|-- c3po-core
|-- c3po-cmd
|-- c3po-webapi
```

The first three subfolders are maven modules (api, core and cmd). The last one is not, because it is a play project and I didn't find any good maven play plugins at the time of creation. If you want to do this, feel free.

In order to build the app use ```mvn clean install```.
In order to create the command line, navigate to the cmd project and run ```mvn assembly:assembly```. This will create a jar with dependencies in the target folder.

In order to run the play app, you will need the play framework (currently we use 2.0.4).
Once you install it, just navigate to the webapi folder and execute ```play run```. This will build the
app and run it in development mode. All changes you make to the webapi will be immediately visible upon refresh.

## Tips
 - For the tests, mongo will need to run
 - In version 0.2.0 one test is failing if you do not setup a mongo test database with a couple of elements inside. So either skip the test or create a test database, until this [issue](https://github.com/peshkira/c3po/issues/34) is resolved.
 - If you hack on the web app and for some reason you need to change something in the other projects api or core, you will have to regenerate the jars again and copy them to the lib folder of the webapi project. (This has to be done, because there is no maven repository for the c3po libraries.) If you do this, you will have to restart the app unfortunately.
 - There is one experimental configuration property ```adaptor.inference.date`` that can be used to infer the date of a object from its file name. By default it is set to false. It can come in handy if you test data coming from the SB webarchive.
