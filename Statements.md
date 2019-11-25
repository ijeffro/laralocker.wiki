Statements hold all of the xAPI records that have been inserted into the database via the xAPI Statements HTTP interface.

It is accessible through the following HTTP interfaces:
* <a href="https://docs.learninglocker.net/http-rest/">REST HTTP Interface</a> via `http://www.example.org/api/v2/statement`.

<p>Whilst statements can be inserted via the Models HTTP interface, this is not recommended as it bypasses all validation, reference and void checking, leading to invalid xAPI records.</p>

<p>Statements can be deleted by the REST API. See Statement Deletion API for more information.</p>
<br>

Get all the Learning Locker® statements.
```php 
LearningLocker::statements()->get();
```

Get a single Learning Locker® statements by a statement's `$id`.
```php 
LearningLocker::statements($id)->get();
```

Delete a single Learning Locker® statements by a statements's `$id`.
```php 
LearningLocker::statement($id)->delete();
```

Create a single Learning Locker® statements by a statement's `$id`.
```php 
LearningLocker::statement()->create($data);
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