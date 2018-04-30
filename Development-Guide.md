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

In order to build the app use ```sbt clean compile assembly```. This will create a jar with dependencies in the target folder.

To run/debug the web-app, just execute ```sbt "project c3po-webapi" run``` from the root folder. All changes you make to the webapi will be immediately visible upon refresh.

## Tips
 - For the tests, mongo will need to run
