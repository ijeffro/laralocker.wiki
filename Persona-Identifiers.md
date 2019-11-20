Get all the Learning Locker® Persona Identifiers.
```php 
LearningLocker::persona()->identifiers()->get();
```

Get all the Learning Locker® Persona Identifiers by a Persona's `$id`.
```php 
LearningLocker::persona($id)->identifiers()->get();
```

Get a single Learning Locker® Persona Identifier by a Identifier's `$id`.
```php 
LearningLocker::persona()->identifier($id)->get();
```

Update a single Learning Locker® Persona Identifier by a Identifier's `$id` and `$data`.
```php 
LearningLocker::persona()->identifier($id)->update($data);
```

Delete a single Learning Locker® Persona Identifier by the Persona Identifier's `$id`.
```php 
LearningLocker::persona()->identifier($id)->delete();
```

Create a single Learning Locker® Persona Identifier by the Persona Identifier's `$id`.
```php 
LearningLocker::persona($id)->attribute()->create($data);
```

<h2>Data Structure</h2>


```json
{
  "_id" : "59c1219936229d4ce9634601",
  "organisation" : "59c1219936229d4ce9634602",
  "personaId": "59c1219936229d4ce9634603",
  "key": "hair-colour",
  "value": "brown"
}
```