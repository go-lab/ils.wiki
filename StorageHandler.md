The StorageHandler provides a wrapper to access different storage implementations for client-side (guidance) apps in Go-Lab. Currently, a MemoryStorageHandler (storing resources in memory) and a LocalStorageHandler (storing resources in the browser's local storage) are implemented; a "vault" storage (storing resources to Graasp) will follow.

### What is a resource?
In Go-Lab, in the context of the StorageHandler, a resource is a data artefact created by a guidance app or a lab. Examples are a set of hypotheses, a concept map, or a numerical dataset. A resource has a unique identifier, a metadata section (based on information from the MetadataHandler), and a content section, which contains arbitrary, tool specific data in JSON format. An example resource can be found [here](example resource).

Using the StorageHandler is closely connected to the [MetadataHandler](MetadataHandler), which stores and gives access to information like username, object name and type, id of the current ILS etc., which is needed by the StorageHandler to create the object's metadata.

### Creating a StorageHandler

When creating a StorageHandler object, you can choose between a MemoryStorageHandler and a LocalStorageHandler (and a VaultStorageHandler in future). All three handlers require a [MetadataHandler](MetadataHandler) at construction time.

<pre>
var storageHandler = new golab.ils.storage.MemoryStorageHandler(metadataHandler)
</pre>
or
<pre>
var storageHandler = new golab.ils.storage.LocalStorageHandler(metadataHandler)
</pre>

### API
<hr>
#### getMetadataHandler(): MetadataHandler
Returns the MetadataHandler.
<hr>
#### readResource(resourceId: string, callback: function(error: string, resource: object): void
Returns a resource through a callback, identified by its resourceId.<br><br>
`resourceId: string` The (unique) identifier of the resource to be retrieved.<br>
`callback(error: string, resource: object)` A callback function to return the result. On success, 'error' is undefined, else 'resource' is undefined.<br>
<hr>
#### storageHandler.createResource(content, callback)
Creates a resource by bundling the given content and metadata, and stores it.<br><br>
<i>content:</i> an arbitrary JSON representation of the data to be stored<br>
<i>callback(error, resource):</i> a callback function to return the result. On success, 'error' is undefined, else 'resource' is undefined.<br><br>
Note: When creating a resource, the StorageHandler creates and assigns an identifier (version 4 random UUID) to the resource, which can be accessed through the returned resource object (resource.id, see example below).
<hr>
#### storageHandler.updateResource(resourceId, content, callback)
Updates a resource with new content.<br><br>
<i>resourceId:</i> the identifier of the resource to be updated<br>
<i>content:</i> the new content of the resource<br>
<i>callback(error, resource):</i> a callback function to return the result. On success, 'error' is undefined, else 'resource' is undefined
<hr>
#### storageHandler.listResourceMetaDatas(callback)
Returns an array with all available resource metadata (in an ILS).<br><br>
<i>callback(error, arrayOfMetadata):</i> a callback function to handle the returned result. On success, 'error' is undefined, else 'arrayOfMetadata' is undefined. the returned array contains objects of the form {id: "...", metadata: {...}}
<hr>
#### storageHandler.listResourceIds(callback)
Returns an array of all available resource identifiers.<br><br>
<i>callback(error, ids):</i> a callback function to handle the returned result. On success, 'error' is undefined, else 'ids' is undefined.
<hr>
#### storageHandler.resourceExists(resourceId, callback)
Checks if a resource with a given identifier exists.<br><br>
<i>resourceId:</i> the identifier of the resource to check<br>
<i>callback(error, exists)</i> a callback function to handle the returned result. On a successful call, 'error' is undefined, else 'exists' is undefined. 'exists' is 'true', if a resource with the given resource identifier exists, 'false' otherwise.
<hr>
#### storageHandler.readLatestResource(resourceType, callback)
A convenience function that returns the latest stored resource of a given type. This function searches for resources where 'metadata.target.objectType' equals the parameter 'resourceType' and returns the latest resource.<br><br>
<i>objectType:</i> the type of the resource (cf. metadata.target.objectType)<br>
<i>callback(error, resource):</i> a callback function to return the result. On success, 'error' is undefined, else 'resource' is undefined.
<hr>
### Usage example
<pre>
// assuming we have created a 'metadataHandler' earlier...
var storageHandler = new golab.ils.storage.LocalStorageHandler(metadataHandler);

// generating a JSON respresentation of my document/model/resource
var myDocumentJSON = ....;

storageHandler.createResource(myDocumentJSON, function(error, resource) {
  if (error != undefined) {
    console.warn("something went wrong:");
    console.warn(error);
  } else {
    console.log("the resource has been created successfully.");
    console.log("id:"+resource.id);
  }
});

</pre>

### Notes
- A tool using the StorageHandler is responsible to propagate potential changes in the metadata to the MetadataHandler. E.g., if the document name (metadata.target.displayName) changes during a save operation, the tool needs to update this information in the MetadataHandler. If a resource is retrieved from the StorageHandler, and if this resource will be the main working document for a tool, the retrieved metadata has to be set in the MetadataHandler. This is necessary for a consistent handling of resource metadata (which is also being used in e.g. the ActionLogger).   
