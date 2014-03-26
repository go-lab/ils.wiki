# Go-Lab StorageHandler

The StorageHandler provides a wrapper to access different storage implementations for client-side (guidance) apps in Go-Lab. Currently, a MemoryStorageHandler (storing objects in memory) and a LocalStorageHandler (storing objects in the browser's local storage) are implemented; a "vault" storage (storing objects to Graasp) will follow.


Using the StorageHandler is closely connected to the [MetadataHandler](https://github.com/go-lab/metadata), which stores and gives access to information like username, object name and type, id of the current ILS etc., which is needed to the StorageHandler to create the object's metadata.

## Creating a StorageHandler

When creating a StorageHandler object, you can choose between a MemoryStorageHandler and a LocalStorageHandler (and a VaultStorageHandler in future). All three handlers require a [MetadataHandler](https://github.com/go-lab/metadata) at construction time.

<pre>
var storageHandler = new golab.ils.storage.MemoryStorageHandler(metadataHandler)
</pre>
or
<pre>
var storageHandler = new golab.ils.storage.LocalStorageHandler(metadataHandler)
</pre>

## API

<pre>
// returns the handler's MetadataHandler
<b>storageHandler.getMetadataHandler()</b>

// returns a resource, identified by its Id
<b>storageHandler.readResource(resourceId, callback)</b>
  // resourceId - Id of the requested resource
  // callback(error, resource) - callback to handle the returned error or the resource. on a successful call, 'error' is undefined, else 'resource' is undefined.
  
// creates and stores a resource
// this function creates a resource bundle (metadata+content) and stores it 
<b>storageHandler.createResource(content, callback)</b>
  // content - an arbitrary JSON representation of the data to be stored
  // callback(error, resource) - callback to handle the returned error or the created resource. on a successful call, 'error' is undefined, else 'resource' is undefined.
  
// updates the resource with the given resourceId with new content
<b>storageHandler.updateResource(resourceId, content, cb)</b>
  // resourceId - the Id of the resource to be updated
  // content - the new content of the resource
  // callback(error, resource) - callback to handle the returned error or the created resource. on a successful call, 'error' is undefined, else 'resource' is undefined.

// returns an array with all available resource metadata (in an ILS)
<b>storageHandler.listResourceMetaDatas(callback)</b>
  // callback(error, metadatas) - callback to handle the returned error or the array of metadata. on a successful call, 'error' is undefined, else 'metadatas' is undefined.
  // the array contains objects of the form {id: "...", metadata: {...}}

// returns an array of all available resource identifiers
<b>storageHandler.listResourceIds(callback)</b>
  // callback(error, ids) - callback to handle the returned error or the array of ids. on a successful call, 'error' is undefined, else 'ids' is undefined.
  
// checks if a resource with a given id exists
<b>storageHandler.resourceExists(resourceId, callback)</b>
  // resourceId - the id of the resource to check
  // callback(error, exists) - callback to handle the returned boolean result. on a successful call, 'error' is undefined, else 'exists' is undefined.

// a convenience function that returns the latest stored resource of a given type (i.e. metadata.target.objectType)
<b>storageHandler.readLatestResource(resourceType, callback)</b>
  // objectType - the type of the resource (cf. metadata.target.objectType)
  // callback(error, resource) - callback to handle the returned error or the created resource. on a successful call, 'error' is undefined, else 'resource' is undefined.
</pre>

## Usage example

<pre>

// assuming we have created a 'metadataHandler' before...
var storageHandler = new golab.ils.storage.LocalStorageHandler(metadataHandler);

// generating a JSON respresentation of my document/model/resource
var myDocumentJSON = ....;

storageHandler.createResource(myDocumentJSON, function(error, resource) {
  if (error != null) {
    console.warn("something went wrong:");
    console.warn(error);
  } else {
    console.log("the resource has been created successfully.");
    console.log("id:"+resource.id);
  }
});

</pre>

## Notes
- A tool using the StorageHandler is responsible to propagate potential changes in the metadata to the MetadataHandler. E.g., if the document name (metadata.target.displayName) changes during a save operation, the tool needs to update this information in the MetadataHandler. If a resource is retrieved from the StorageHandler, and if this resource will be the main working document for a tool, the retrieved metadata has to be set in the MetadataHandler. This is neccessary for a consistent handling of resource metadata (which is also being used in e.g. the ActionLogger).   
