Get all the Learning Locker® exports.
```php 
LearningLocker::exports()->get();
```
<br>

Get a single Learning Locker® export by the export's `$id`.
```php 
LearningLocker::export($id)->get();
```
<br>

Delete a single Learning Locker® export by the export's `$id`.
```php 
LearningLocker::export($id)->delete();
```
<br>

Update a single Learning Locker® export by a export's `$id` and `$data`.
```php 
LearningLocker::export($id)->update($data);
```
<br>

Create a single Learning Locker® export by the export's `$id`.
```php 
LearningLocker::export()->create($data);
```
<br>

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