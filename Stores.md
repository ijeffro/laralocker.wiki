<p>A store holds collections of statements. (may be referred to as lrs).</p>

It is accessible through the following HTTP interfaces:
* <a href="https://docs.learninglocker.net/http-rest/">REST HTTP Interface</a> via `http://www.example.org/api/v2/lrs`.
<br>

Get all the Learning Locker® stores - (LRS).
```php 
LearningLocker::stores()->get();
```
<br>

Get a single Learning Locker® stores with a store's `$id`.
```php 
LearningLocker::store($id)->get();
```
<br>

Delete a single Learning Locker® stores with a store's `$id`.
```php 
LearningLocker::store($id)->delete();
```
<br>

Create a single Learning Locker® with an array of `$data`.
```php 
LearningLocker::store()->create($data);
```
<br>

Update a single Learning Locker® store with a store's `$id` and an array of `$data`.
```php 
LearningLocker::store($id)->update($data);
```
<br><br>


<h2>Data Structure</h2>

<a href="https://docs.learninglocker.net/http-stores/" target="_blank">Learning Locker® Stores Documentation</a>
<br>
<p>You can use an array when updating or creating a Learning Locker® Stores</p>


<details><summary>Store Example</summary>

```php
[
  "title" => "Example Store",
  "createdAt" => "2017-04-27T09:40:44.920Z",
  "updatedAt" => "2017-04-27T09:40:49.139Z",
  "organisation" => "59c2371c16bc715f83c34507",
  "statementCount" => 500
]
```

</details>

<details><summary>Store Model</summary>

```json
{
  "_id" : "59c2371c16bc715f83c34508",
  "title" : "Example Store",
  "createdAt" : "2017-04-27T09:40:44.920Z",
  "updatedAt" : "2017-04-27T09:40:49.139Z",
  "organisation" : "59c2371c16bc715f83c34507",
  "statementCount" : 500
}
```
</details>