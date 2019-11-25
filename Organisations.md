<p>Organisations are a logical grouping of statements.</p>

It is accessible through the following HTTP interfaces:
* REST HTTP Interface via `http://www.example.org/api/v2/organisation`.
<br>

Get all the Learning Locker® organisation.
```php 
LearningLocker::organisations()->get();
```
<br>

Get a single Learning Locker® organisation with a organisation's `$id`.
```php 
LearningLocker::organisation($id)->get();
```
<br>

Delete a single Learning Locker® organisation with a organisation's `$id`.
```php 
LearningLocker::organisation($id)->delete();
```
<br>

Create a single Learning Locker® organisation with an array of `$data`.
```php 
LearningLocker::organisation()->create($data);
```
<br>

Update a single Learning Locker® organisation by a organisation's `$id` and an array of `$data`.
```php 
LearningLocker::organisation($id)->update($data);
```
<br>


<h2>Data Structure</h2>

[Learning Locker® Organisations Documentation](https://docs.learninglocker.net/http-organisations/)

<p>You can use either an object or an array when updating or creating a Learning Locker® Organisation</p>



<a href="https://docs.learninglocker.net/http-organisations/" target="_blank">Learning Locker® Organisations Documentation</a>
<br>

<p>You can use an array when updating or creating a Learning Locker® Organisation</p>

<details><summary>Organisation Example</summary>
<p>

```php
[
  'createdAt' => '2017-04-27T15:45:34.298Z',
  'updatedAt' => '2017-04-27T15:45:38.138Z',
  'parent' => '59c2371c16bc715f83c34502',
  'owner' => '59c2371c16bc715f83c34503',
  'settings' => [
    'PASSWORD_CUSTOM_MESSAGE' => NULL,
    'PASSWORD_CUSTOM_REGEX' => NULL,
    'PASSWORD_USE_CUSTOM_REGEX' => false,
    'PASSWORD_REQUIRE_NUMBER' => false,
    'PASSWORD_REQUIRE_ALPHA' => true,
    'PASSWORD_MIN_LENGTH' => 8,
    'PASSWORD_HISTORY_TOTAL' => 3,
    'PASSWORD_HISTORY_CHECK' => true,
    'LOCKOUT_SECONDS' => 1800,
    'LOCKOUT_ATTEMPS' => 5,
    'LOCKOUT_ENABLED' => true,
  ],
  'name' => 'Example Organisation',
]
```

</p>
</details>

<details><summary>Organisation Model</summary>

```json
{
  "_id" : "59c2371c16bc715f83c34501",
  "createdAt" : "2017-04-27T15:45:34.298Z",
  "updatedAt" : "2017-04-27T15:45:38.138Z",
  "parent" : "59c2371c16bc715f83c34502",
  "owner" : "59c2371c16bc715f83c34503",
  "settings" : {
    "PASSWORD_CUSTOM_MESSAGE" : null,
    "PASSWORD_CUSTOM_REGEX" : null,
    "PASSWORD_USE_CUSTOM_REGEX" : false,
    "PASSWORD_REQUIRE_NUMBER" : false,
    "PASSWORD_REQUIRE_ALPHA" : true,
    "PASSWORD_MIN_LENGTH" : 8,
    "PASSWORD_HISTORY_TOTAL" : 3,
    "PASSWORD_HISTORY_CHECK" : true,
    "LOCKOUT_SECONDS" : 1800,
    "LOCKOUT_ATTEMPS" : 5,
    "LOCKOUT_ENABLED" : true
  },
  "name" : "Example Organisation"
}

```
</details>
