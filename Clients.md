Get all the Learning Locker® clients.
```php 
LearningLocker::clients()->get();
```
<br>

Get a single Learning Locker® client by a client's `$id`.
```php 
LearningLocker::client($id)->get();
```
<br>

Update a single Learning Locker® client by a client's `$id` and update `$data`.
```php 
LearningLocker::client($id)->update($data);
```
<br>

Delete a single Learning Locker® client by a client's `$id`.
```php 
LearningLocker::client($id)->delete();
```
<br>

Create a single Learning Locker® client by a client's `$id`.
```php 
LearningLocker::client()->create($data);
```
<br>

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
