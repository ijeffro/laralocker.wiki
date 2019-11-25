Get all the Learning Locker® roles.
```php 
LearningLocker::roles()->get();
```

Get a single Learning Locker® role by a role's `$id`.
```php 
LearningLocker::role($id)->get();
```

Delete a single Learning Locker® role by a role's `$id`.
```php 
LearningLocker::role($id)->delete();
```

Create a single Learning Locker® role by a role's `$id`.
```php 
LearningLocker::role()->create($data);
```

Update a single Learning Locker® role by a role's `$id`.
```php 
LearningLocker::role($id)->update($data);
```

<h2>Data Structure</h2>
You can use either an object or an array when creating or updating a Learning Locker® Role.

<h3>Example Object</h3>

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


<h3>Example Array</h3>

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