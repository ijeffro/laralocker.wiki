Get all the Learning Locker® downloads.
```php 
LearningLocker::organisations()->get();
```
<br>

Get a single Learning Locker® download by the download's `$id`.
```php 
LearningLocker::organisation($id)->get();
```
<br>

Update a single Learning Locker® organisation by a organisation's `$id` and `$data`.
```php 
LearningLocker::organisation($id)->update($data);
```
<br>

Delete a single Learning Locker® download by the download `$id`.
```php 
LearningLocker::organisation($id)->delete();
```
<br>

Create a single Learning Locker® download by the download `$id`.
```php 
LearningLocker::organisation()->create($data);
```
<br>


<h2>Data Structure</h2>

[Learning Locker® Persona Documentation](https://docs.learninglocker.net/http-personas/)

<p>You can use either an object or an array when updating or creating a Learning Locker® Organisation</p>

<details><summary>Example Object</summary>
<p>

```json
{
{
  "_id" : "59c1219936229d4ce9634601",
  "organisation" : "59c1219936229d4ce9634602",
  "name" : "Example Persona",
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