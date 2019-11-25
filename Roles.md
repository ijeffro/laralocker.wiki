Get all the Learning Locker® statements.
```php 
LearningLocker::roles()->get();
```

Get a single Learning Locker® roles by a role's `$id`.
```php 
LearningLocker::role($id)->get();
```

Delete a single Learning Locker® roles by a role's `$id`.
```php 
LearningLocker::role($id)->delete();
```

Create a single Learning Locker® roles by a role's `$id`.
```php 
LearningLocker::role()->create($data);
```

<h2>Data Structure</h2>


```json
{
  "_id" : "59c2371c16bc715f83c34501",
  "createdAt" : "2017-09-19T12:58:58.884Z",
  "updatedAt" : "2017-09-19T12:58:58.884Z",
  "title" : "Example Role",
  "owner_id" : "59c2371c16bc715f83c34502",
  "organisation" : "59c2371c16bc715f83c34503",
  "scopes" : [
    "all"
  ]
}
```

```php
[
  "_id" => "59c2371c16bc715f83c34501",
  "createdAt" => "2017-09-19T12:58:58.884Z",
  "updatedAt" => "2017-09-19T12:58:58.884Z",
  "title" => "Example Role",
  "owner_id" => "59c2371c16bc715f83c34502",
  "organisation" => "59c2371c16bc715f83c34503",
  "scopes" => [
    "all"
  ]
]
```