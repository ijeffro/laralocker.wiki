Get all the Learning Locker® downloads.
```php 
LearningLocker::organisations()->get();
```

Get a single Learning Locker® download by the download's `$id`.
```php 
LearningLocker::organisation($id)->get();
```

Update a single Learning Locker® organisation by a organisation's `$id` and `$data`.
```php 
LearningLocker::organisation($id)->update($data);
```

Delete a single Learning Locker® download by the download `$id`.
```php 
LearningLocker::organisation($id)->delete();
```

Create a single Learning Locker® download by the download `$id`.
```php 
LearningLocker::organisation()->create($data);
```

<h2>Data Structure</h2>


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