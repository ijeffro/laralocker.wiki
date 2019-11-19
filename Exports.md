<h1>Exports</h1>

Get all the Learning Locker® downloads.
```php 
LearningLocker::exports()->get();
```

Get a single Learning Locker® download by the download's `$id`.
```php 
LearningLocker::export($id)->get();
```

Delete a single Learning Locker® download by the download `$id`.
```php 
LearningLocker::export($id)->delete();
```

Create a single Learning Locker® download by the download `$id`.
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