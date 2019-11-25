Get all the Learning Locker® statement forwarding.
```php 
LearningLocker::statement()->forwarding()->get();
```

Get a single Learning Locker® user by the user's `$id`.
```php 
LearningLocker::statement($id)->forwarding()->get();
```

Delete a single Learning Locker® user by the user's `$id`.
```php 
LearningLocker::statement($id)->forwarding()->delete();
```

Create a single Learning Locker® user by the user's `$id`.
```php 
LearningLocker::statement()->forwarding()->create($data);
```

<h2>Data Structure</h2>


```json
{
  "_id" : "59c8d14b0d82b3864a450604",
  "createdAt" : "2017-09-25T09:50:03.880Z",
  "updatedAt" : "2017-11-06T14:07:27.212Z",
  "owner" : "59198183d8ea540933227030",
  "query" : "{}",
  "organisation" : "59c209c4ad95fd50960c0362",
  "isPublic" : false,
  "configuration" : {
      "authType" : "no auth",
      "protocol" : "https",
      "url" : "example.org/endpoint",
      "maxRetries" : 10,
      "headers" : "{\"Test-Header-Key\":\"Test-Header-Value\"}",
      "secret" : "Dave"
  },
  "__v" : 0,
  "active" : true,
  "description" : "Statement forwarder"
}
```