The MetadataHandler encapsulates and provides access to a set of metadata items needed by client-side apps in Go-Lab. In particular, these metadata items are also required by the [ActionLogger](ActionLogger) (to add it to the action log) and by the [StorageHandler](StorageHandler) (to add it to stored artefacts). Typical metadata items would be the name and identifier or the current user, name and identifier of the current working document, the current ILS etc.<br>
Every instance of an app creates its own MetadataHandler, and passes it on to the ActionLogger and StorageHandler.<br>
An app is responsible to update the information in the MetadataHandler in case of changes. At the moment of writing this, this is only necessary when an artefact is stored and given a new name (-> setTargetDisplayName()).
### What's in the metadata?
The metadata is based on the [ActivityStream](http://activitystrea.ms) specification, since this is used for action logging and thus brings consistency by design. The metadata consists of the following sections:
* actor: holds information about the current user
* target: holds information about the current working document
* generator: holds information about the current app
* provider: holds information about the current context (i.e., the ILS)
An example can be found here.
### Technical representation
In the current implementation, the metadata is represented as a JSON object. Using JSON integrates well with other technologies for the development of web-based applications, in particular with JavaScript. In addition, JSON can be serialised and parsed easily, while it still remains human-readable. The following MetadataHandler API returns and accepts the metadata items or metadata sections in JSON.