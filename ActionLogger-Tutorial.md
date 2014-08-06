This tutorial describes how to set up and use the ActionLogger in the context of scaffolding apps and labs in the Go-Lab project. The ActionLogger is a middleware component to ease developers the implementation of action logging features; not caring about the actual sending of actions.

### Preparations
To make use of the ActionLogger, it is neccessary to include the following Javascript sources:
* the jquery.cookie library, e.g. from http://plugins.jquery.com/cookie/
* the ILS library, https://github.com/go-lab/ils/blob/master/main/ils.js
* the MetadataHandler, https://github.com/go-lab/ils/blob/master/metadata/MetadataHandler.js
* and the ActionLogger itself, https://github.com/go-lab/ils/blob/master/applog/ActionLogger.js

### Creating an ActionLogger instance