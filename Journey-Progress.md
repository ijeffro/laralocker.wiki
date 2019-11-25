Get all the Learning Locker® journey's progress.
```php 
LearningLocker::journey()->progress()->get();
```
<br>

Get progress from a single Journey Learning Locker® journey's progress by a Journey's `$id`.
```php 
LearningLocker::journeyProgress($id)->get();
```
<br>

Delete a Learning Locker® Journey's Progress by the client's `$id`.
```php 
LearningLocker::journeyProgress($id)->delete();
```
<br>

Create a single Learning Locker® client by the client's `$id`.
```php 
LearningLocker::journeyProgress()->create($data);
```
<br>

Update a single Learning Locker® journey progress by a journey progress's `$id` and `$data`.
```php 
LearningLocker::journeyProgress($id)->update($data);
```
<br>

<h2>Data Structures</h2>

[Learning Locker® [Enterprise] Journey Progress Documentation](https://docs.learninglocker.net/http-journey-progress/)

<p>You can use either an object or an array when updating or creating a Learning Locker® User</p>

<details><summary>Example Object</summary>
<p>

```json
{
  "_id" : "59c2371616bc715f83c34506",
  "createdAt" : "2017-09-20T09:40:44.962Z",
  "updatedAt" : "2017-09-20T09:40:58.376Z",
  "organisation" : "59c2371c16bc715f83c34507",
  "lrs_id" : "59c2371c16bc715f83c34508",
  "title" : "Example Client",
  "scopes" : [
    "xapi/all",
    "all"
  ],
  "isTrusted" : true,
  "authority" : "{\"objectType\":\"Agent\",\"name\":\"NewClient\",\"mbox\":\"mailto:hello@learninglocker.net\"}",
  "api" : {
    "basic_secret" : "aaa",
    "basic_key" : "bbb"
  }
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