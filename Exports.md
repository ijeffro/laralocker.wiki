Get all the Learning Locker® exports.
```php 
LearningLocker::exports()->get();
```

Get a single Learning Locker® export by the export's `$id`.
```php 
LearningLocker::export($id)->get();
```

Delete a single Learning Locker® export by the export's `$id`.
```php 
LearningLocker::export($id)->delete();
```

Update a single Learning Locker® export by a export's `$id` and `$data`.
```php 
LearningLocker::export($id)->update($data);
```

Create a single Learning Locker® export by the export's `$id`.
```php 
LearningLocker::export()->create($data);
```

<h2>Data Structure</h2>

```json
{
  "_id" : "59c2371c16bc715f83c34501",
  "name" : "Example Export",
  "organisation" : "59c2371c16bc715f83c34502",
  "downloads" : [ ],
  "rawMode" : false,
  "projections" : [
    "{\"_id\":1,\"version\":\"$statement.version\"}"
  ]
}
```