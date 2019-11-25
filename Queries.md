Get all the Learning Locker® downloads.
```php 
LearningLocker::queries()->get();
```
<br>

Get a single Learning Locker® download by the download's `$id`.
```php 
LearningLocker::query($id)->get();
```
<br>

Update a single Learning Locker® organisation by a organisation's `$id` and `$data`.
```php 
LearningLocker::query($id)->update($data);
```
<br>

Delete a single Learning Locker® download by the download `$id`.
```php 
LearningLocker::query($id)->delete();
```
<br>

Create a single Learning Locker® download by the download `$id`.
```php 
LearningLocker::query()->create($data);
```
<br>


<h2>Data Structure</h2>

[Learning Locker® Queries Documentation](https://docs.learninglocker.net/http-queries/)

<p>You can use either an object or an array when updating or creating a Learning Locker® Queries</p>

<details><summary>Example Object</summary>
<p>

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
</p>
</details>

<details><summary>Example Array</summary>
<p>

```php

```

</p>
</details>