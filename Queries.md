This holds saved statement queries.

It is accessible through the following HTTP interfaces:
* <a href="https://docs.learninglocker.net/http-rest/">REST HTTP Interface</a> via `http://www.example.org/api/v2/query`.
<br>

Get all the Learning Locker® downloads.
```php 
LearningLocker::queries()->get();
```
<br>

Get a single Learning Locker® query by the query's `$id`.
```php 
LearningLocker::query($id)->get();
```
<br>

Delete a single Learning Locker® query with a query's `$id`.
```php 
LearningLocker::query($id)->delete();
```
<br>

Create a single Learning Locker® query with an array of `$data`.
```php 
LearningLocker::query()->create($data);
```
<br>

Update a single Learning Locker® query with a query's `$id` and an array of `$data`.
```php 
LearningLocker::query($id)->update($data);
```

<br><br>


<h2>Data Structure</h2>

<a href="https://docs.learninglocker.net/http-queries/" target="_blank">Learning Locker® Queries Documentation</a>
<br>
<p>You can use an array when updating or creating a Learning Locker® Queries</p>


<details><summary>Query Example</summary>

```php
[
  "_id" => "59c2371c16bc715f83c34501",
  "name" => "All comments",
  "owner" => "59c2371c16bc715f83c34502",
  "organisation" => "59c2371c16bc715f83c34503",
  "isPublic" => false,
  "conditions" => "{\"statement.verb.id\":\"http://adlnet.gov/expapi/verbs/commented\"}"
]
```

</details>

<details><summary>Query Model</summary>

```json
{
  "_id" : "59c2371c16bc715f83c34501",
  "name" : "All comments",
  "owner" : "59c2371c16bc715f83c34502",
  "organisation" : "59c2371c16bc715f83c34503",
  "isPublic" : false,
  "conditions" : "{\"statement.verb.id\":\"http://adlnet.gov/expapi/verbs/commented\"}"
}

```
</details>