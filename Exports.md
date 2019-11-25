<p>This holds queries which are then used to export data form Learning Locker®.</p>

It is accessible through the following HTTP interfaces:
* <a href="https://docs.learninglocker.net/http-rest/">REST HTTP Interface</a> via `http://www.example.org/api/v2/export`.
<br>

Get all the Learning Locker® exports.
```php 
LearningLocker::exports()->get();
```
<br>

Get a single Learning Locker® export with the export's `$id`.
```php 
LearningLocker::export($id)->get();
```
<br>

Delete a single Learning Locker® export with the export's `$id`.
```php 
LearningLocker::export($id)->delete();
```
<br>

Create a single Learning Locker® with an array of `$data`.
```php 
LearningLocker::export()->create($data);
```
<br>

Update a single Learning Locker® export with a export's `$id` and an array of `$data`.
```php 
LearningLocker::export($id)->update($data);
```
<br>

<h2>Data Structures</h2>

[Learning Locker® Exports Documentation](https://docs.learninglocker.net/http-exports/)

<p>You can use either an object or an array when updating or creating a Learning Locker® Exports</p>

<details><summary>Export Example</summary>

```php
[
  "name" => "Example Export",
  "organisation" => "59c2371c16bc715f83c34504",
  "downloads" => [ ],
  "rawMode" => false,
  "projections" => [
    "{\"_id\":1,\"version\":\"\$statement\".version\"}"
  ]
]
```

</details>

<details><summary>Export Model</summary>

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

</details>