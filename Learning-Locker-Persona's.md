### Learning Locker Persona's
A persona represents a person with many identifiers and attributes across systems. 

#### Creating a Persona
Create a new persona in Learning Locker with the following example.
```php
LearningLocker::persona()->create([
  "organisation" : "59c1219936229d4ce9634602",
  "name" : "Example Persona",
]);
```
[Persona Docs](https://docs.learninglocker.net/http-personas/)

Delete a persona in Learning Locker.
```php
LearningLocker::persona($persona_id)->delete();
```
'Note: personas can only be deleted if no attributes and identifiers have saved with against the persona.'

Update a persona in Learning Locker.
```php
LearningLocker::persona($persona_id)->update();
```