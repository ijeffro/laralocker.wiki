Get all the Learning Locker® Persona Attributes.
```php 
LearningLocker::persona()->attributes()->get();
```

Get a single Learning Locker® download by the download's `$id`.
```php 
LearningLocker::persona($id)->attributes()->get();
```

Update a single Learning Locker® persona attribute by a persona attributes `$id` and `$data`.
```php 
LearningLocker::persona()->attribute($id)->update($data);
```

Delete a single Learning Locker® download by the download `$id`.
```php 
LearningLocker::persona($id)->attribute()->delete();
```

Create a single Learning Locker® download by the download `$id`.
```php 
LearningLocker::persona()->attribute()->create($data);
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