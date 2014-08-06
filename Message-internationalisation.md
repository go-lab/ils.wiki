# Message internationalisation

## Concept
Currently three types of messages are supported, namely suggestion, explanation/reflection and special messages. 

### Suggestions
A suggestion must contain an activity and a specific object which is evolved in the activity, 
for example, "a hypothesis". 
A suggestion can contain additionally a target, a goal and a value. 
Targets refer to the entity where the activity should be performed on, for example, "to your concept map" or 
"to this space". 
Goals can be used to further justify the suggestion, for example, "in order to get a better overview".
Values are specific entities that remain unchanged during the message translation process. 
Values cannot be represented in the codebook because everything can be a value. It is up to the message generating instance to make sure that words and number formats are localised. 
For words as values the message generating instance can: 
* Use internationalized version of Go-Lab big ideas taxonomy.
* Use internationalized version of Go-Lab big ideas taxonomy.
* Use internationalized onthologies.
* Use app configurations.

## Example notification with message ids for internationalization purposes
    {
        type : "prompt",  // other possible types are "configuration" or "resource."
        importance : "8",  // importance level with range [1, ..., 10].
        target : {
            type : "app",  
            id : "provider_id-actor_id-generator_id"   // unique id to adress a particular app.
        },
        content : {
            messageId : "sug:sug1"  // message with id sug:sug1 is of type suggestion.
            messageParams : {
                "activities": ["act:add"], // ids of activity components
                "objects": ["obj:concept2"], // ids of activity components
                "targets": ["tar:tyc"], // ids of activity components
                "goals": [], // ids of activity components
                "values": ["Energy"] // a specific value
            }
        }
    }

See the test application for more examples.

## Using the message translator
Whenever an app receives a notification object like the one above, the following code translates 
the message into the desired language.

var mt = new MessageTranslation();
/*
* notification: The notification object.
* lang: The language code of the desired language (ISO 639-1 Code).
* callback: Function called with the constructed message as parameter.
* errFunc: Function called on error.
*/
mt.constructMessage(notification, lang, callback, errFunc);