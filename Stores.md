Get all the Learning Locker® stores - (LRS).
```php 
LearningLocker::stores()->get();
```

Get a single Learning Locker® stores by a store's `$id`.
```php 
LearningLocker::store($id)->get();
```

Delete a single Learning Locker® stores by a store's `$id`.
```php 
LearningLocker::store($id)->delete();
```

Create a single Learning Locker® store by a store's `$id`.
```php 
LearningLocker::store()->create($data);
```

<h2>Data Structure</h2>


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