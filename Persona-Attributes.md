Get all the Learning Locker® Persona Attributes.
```php 
LearningLocker::persona()->attributes()->get();
```
<br>

Get a single Learning Locker® download by the download's `$id`.
```php 
LearningLocker::persona($id)->attributes()->get();
```
<br>

Update a single Learning Locker® persona attribute by a persona attributes `$id` and `$data`.
```php 
LearningLocker::persona()->attribute($id)->update($data);
```
<br>

Delete a single Learning Locker® download by the download `$id`.
```php 
LearningLocker::persona($id)->attribute()->delete();
```
<br>

Create a single Learning Locker® download by the download `$id`.
```php 
LearningLocker::persona()->attribute()->create($data);
```
<br>

<h2>Data Structure</h2>

[Learning Locker® Persona Attributes Documentation](https://docs.learninglocker.net/http-persona-attributes/)

<p>You can use either an object or an array when updating or creating a Learning Locker® Organisation</p>

<details><summary>Example Object</summary>
<p>

```json
{
  "_id" : "59c1219936229d4ce9634601",
  "organisation" : "59c1219936229d4ce9634602",
  "personaId": "59c1219936229d4ce9634603",
  "key": "hair-colour",
  "value": "brown"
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