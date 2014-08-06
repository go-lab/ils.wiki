This tutorial describes how to set up and use the ActionLogger in the context of scaffolding apps and labs in the Go-Lab project. The ActionLogger is a middleware component to ease developers the implementation of action logging features; not caring about the actual sending of actions.

### Preparations
To make use of the ActionLogger, it is neccessary to include the following Javascript sources:
* the jquery.cookie library, e.g. from http://plugins.jquery.com/cookie/
* the ILS library, https://github.com/go-lab/ils/blob/master/main/ils.js
* the MetadataHandler, https://github.com/go-lab/ils/blob/master/metadata/MetadataHandler.js
* and the ActionLogger itself, https://github.com/go-lab/ils/blob/master/applog/ActionLogger.js

### Creating an ActionLogger instance
To create an ActionLogger instance, an instance of the GoLabMetadataHandler has to be created first. The MetadataHandler holds information about the current user, document, tool and ILS. This metadata will be automatically added to every log action. The MetadataHandler needs to be initialized with a default set of metadata, where some items will be automatically overridden with information from the ILS metawidget. A developer has to provide a document name and a tool name with the default metadata set, as these information is specific for each tool. 