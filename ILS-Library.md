This library provides javascript APIs for app developers to access data from the current ILS where they are running in.<br>
### What is the structure of an ILS?
An ILS by default contains five phases (Orientation, Conceptualization, Investigation, Conclusion, Discussion), a Vault space, and an About space.
Each phase could contain a few apps, and the Vault is used for data exchange between apps. For instance, one app could save a data file in the Vault, and another app could read this file from the Vault. This library will allow apps to exchange data via the APIs. 

### API
<hr>
#### getCurrentUser(cb)
Get the nickname of the current student in the callback.<br><br>
<hr>
#### getIls(cb)
Returns the current Ils in the callback.<br><br>
<hr>
#### getVault(cb)
Returns the Vault space of the current Ils in the callback.<br><br>
<hr>
#### readResource(resourceId,cb)
Returns the resource with the resourceId in the callback.<br><br>
<hr>
#### listResources(cb)
Returns all the resources in the Vault in the callback.<br><br>
<hr>
#### createResource(params)
Create a resource in the Vault.<br><br>
<hr>
#### getNotificationClient(cb)
Returns the notification client in the callback.<br><br>
<hr>
#### getActionLogger(cb)
Returns ActionLogger object in the callback.<br><br>
<hr>
### How to use
> > `    ils.getIls(function(ils_space){
> >       console.log(ils_space);
> >       $('#get_ils').append("ILS id " + ils_space.id);
> >     });`