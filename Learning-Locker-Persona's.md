### Learning Locker Persona's
A persona represents a person with many identifiers and attributes across systems.

#### Creating a Persona
Create a new persona in Learning Locker with the following example.

1. Organisation: The id of the organisation that this persona belongs to - (optional).
2. Name: The display name of this persona.

```php
LearningLocker::persona()->create([
  "organisation" : "59c1219936229d4ce9634602",
  "name" : "Example Persona",
]);
```
[https://docs.learninglocker.net/http-personas/](Learning Locker Persona Docs)

Delete a persona in Learning Locker.
```php
LearningLocker::persona($persona_id)->delete();
```
'Note: personas can only be deleted if no attributes and identifiers have saved with against the persona.'

Update a persona in Learning Locker.
```php
LearningLocker::persona($persona_id)->update();
```